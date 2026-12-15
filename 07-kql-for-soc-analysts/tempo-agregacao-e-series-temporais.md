# Tempo, Agregação e Séries Temporais

> **Objetivo pedagógico:** dominar as **funções de tempo**, as **agregações** (`summarize`) e as **séries temporais** (`make-series`) para medir volumes, comparar com uma linha de base, detectar **picos e anomalias** e responder a perguntas de tempo (primeira ocorrência, última ocorrência, duração e frequência).

> **Nota:** valide as consultas no workspace de laboratório. Todos os horários em KQL são **UTC**; ajuste para o fuso local ao apresentar.

## 1. Funções de tempo

| Função | Uso | Exemplo |
|---|---|---|
| `ago(24h)` | Tempo relativo ao agora | `where TimeGenerated > ago(24h)` |
| `now()` | Instante atual | `datetime_diff('minute', now(), Ultimo)` |
| `between (a .. b)` | Intervalo | `where TimeGenerated between (ago(2d) .. ago(1d))` |
| `bin(x, 1h)` | Arredonda em intervalos | `summarize count() by bin(TimeGenerated, 1h)` |
| `startofday`, `startofweek`, `startofmonth` | Início de períodos | `startofday(now())` |
| `datetime_diff('minute', a, b)` | Diferença entre datas, na unidade indicada | `datetime_diff('minute', Fim, Inicio)` |
| `datetime_add('hour', -3, t)` | Soma ou subtrai tempo | Converter UTC para UTC-3 |
| `hourofday(t)`, `dayofweek(t)` | Hora do dia e dia da semana | `hourofday(datetime_add('hour', -3, t))` |
| `format_datetime(t, 'yyyy-MM-dd HH:mm')` | Texto formatado | Relatórios |
| `todatetime(texto)` | Conversão | Campos em texto |
| `ingestion_time()` | Hora de ingestão do registro | Latência de ingestão (pasta 05) |

```kusto
// Entradas por hora local (UTC-3) nos últimos 7 dias, para ver o horário normal de atividade
SigninLogs
| where TimeGenerated > ago(7d)
| where ResultType == "0"
| extend HoraLocal = hourofday(datetime_add('hour', -3, TimeGenerated))
| summarize Entradas = count() by HoraLocal
| order by HoraLocal asc
```

## 2. Agregações com `summarize`

| Função | Descrição |
|---|---|
| `count()` e `countif(cond)` | Contagem total e condicional |
| `dcount(x)` e `dcountif(x, cond)` | Contagem de valores distintos (aproximada) |
| `sum`, `avg`, `min`, `max` | Estatísticas básicas |
| `percentile(x, 95)` e `percentiles(x, 50, 90, 99)` | Percentis |
| `make_set(x, N)` e `make_list(x, N)` | Conjunto de valores distintos e lista (com limite de N) |
| `arg_max(coluna, *)` e `arg_min(coluna, *)` | Linha com o maior ou o menor valor da coluna |
| `take_any(x)` | Um valor qualquer do grupo |
| `max(TimeGenerated)` e `min(TimeGenerated)` | Última e primeira ocorrência |

```kusto
// Perfil por usuário nas últimas 24 horas: tentativas, falhas, IPs distintos, países e primeira e última atividade
SigninLogs
| where TimeGenerated > ago(24h)
| summarize
    Tentativas = count(),
    Falhas = countif(ResultType != "0"),
    IPs = dcount(IPAddress),
    Paises = make_set(tostring(LocationDetails.countryOrRegion), 5),
    Primeira = min(TimeGenerated),
    Ultima = max(TimeGenerated)
  by UserPrincipalName
| extend TaxaFalhaPct = round(100.0 * Falhas / Tentativas, 1)
| where Tentativas >= 5
| order by TaxaFalhaPct desc
```

### Último estado por registro: `arg_max`

```kusto
// A tabela SecurityIncident grava cada alteração do incidente; para o estado atual, pegue a última linha de cada incidente
SecurityIncident
| where TimeGenerated > ago(30d)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| summarize Incidentes = count() by Status, Severity
```

## 3. Comparação com uma linha de base

```kusto
// Compara as falhas de entrada na última hora com a mediana das mesmas horas nos 14 dias anteriores
let Atual = SigninLogs
    | where TimeGenerated > ago(1h)
    | where ResultType != "0"
    | summarize FalhasAtuais = count();
let Historico = SigninLogs
    | where TimeGenerated between (ago(15d) .. ago(1d))
    | where ResultType != "0"
    | summarize Falhas = count() by Hora = bin(TimeGenerated, 1h)
    | summarize MedianaHistorica = percentile(Falhas, 50), P95Historico = percentile(Falhas, 95);
Atual
| extend Chave = 1
| join kind=inner (Historico | extend Chave = 1) on Chave
| project FalhasAtuais, MedianaHistorica, P95Historico, AcimaDoP95 = FalhasAtuais > P95Historico
```

Uma comparação com a **linha de base** evita limiares fixos e acompanha o crescimento do ambiente.

## 4. Séries temporais e anomalias

O operador `make-series` cria uma **série** regular (com zeros nos intervalos vazios), adequada para análise de tendência e de anomalias.

```kusto
// Falhas de entrada por hora nos últimos 14 dias, com detecção de anomalias
let Inicio = ago(14d);
SigninLogs
| where TimeGenerated > Inicio
| where ResultType != "0"
| make-series Falhas = count() default = 0 on TimeGenerated from Inicio to now() step 1h
| extend (Anomalias, Pontuacao, Linha) = series_decompose_anomalies(Falhas, 2.5, -1, 'linefit')
| mv-expand TimeGenerated to typeof(datetime), Falhas to typeof(long), Anomalias to typeof(int), Pontuacao to typeof(double), Linha to typeof(double)
| where Anomalias == 1
| project TimeGenerated, Falhas, LinhaEsperada = round(Linha, 1), Pontuacao = round(Pontuacao, 2)
| order by TimeGenerated desc
```

| Parâmetro de `series_decompose_anomalies` | Significado |
|---|---|
| Limiar (por exemplo, 2,5) | Sensibilidade: valores menores geram mais anomalias |
| Sazonalidade (-1) | Detecção automática de ciclos (diários e semanais) |
| Tendência (`linefit`) | Modelo de tendência linear |

Use anomalias como **ponto de partida**, e não como veredito: valide com o contexto (campanhas, janelas de manutenção e mudanças).

## 5. Sessões e duração com `serialize`, `prev` e `row_window_session`

```kusto
// Agrupar eventos do mesmo usuário em "sessões" separadas por mais de 30 minutos de inatividade
OfficeActivity
| where TimeGenerated > ago(1d)
| where UserId == "usuario@exemplo.org"
| project TimeGenerated, UserId, Operation, ClientIP
| sort by UserId asc, TimeGenerated asc
| extend Sessao = row_window_session(TimeGenerated, 1d, 30m, UserId != prev(UserId))
| summarize Inicio = min(TimeGenerated), Fim = max(TimeGenerated), Eventos = count(), IPs = make_set(ClientIP, 5) by UserId, Sessao
| extend DuracaoMin = datetime_diff('minute', Fim, Inicio)
```

A função `row_window_session` exige dados ordenados; teste em laboratório antes de usar em regras.

## 6. Primeira ocorrência (novidade) e rareza

```kusto
// Combinações de usuário e país vistas pela primeira vez na última hora (comparadas aos 30 dias anteriores)
let Historico = SigninLogs
    | where TimeGenerated between (ago(31d) .. ago(1h))
    | where ResultType == "0"
    | summarize by UserPrincipalName, Pais = tostring(LocationDetails.countryOrRegion);
SigninLogs
| where TimeGenerated > ago(1h)
| where ResultType == "0"
| extend Pais = tostring(LocationDetails.countryOrRegion)
| join kind=leftanti Historico on UserPrincipalName, Pais
| project TimeGenerated, UserPrincipalName, Pais, IPAddress, AppDisplayName
```

O padrão **leftanti** (o que é novo e não existe no histórico) é a base de muitas detecções de "primeira vez": país novo, aplicativo novo, processo novo e IP novo.

## 7. Exercícios com respostas

**Exercício 1:** conte as entradas bem-sucedidas por dia nos últimos 14 dias.

```kusto
SigninLogs
| where TimeGenerated > ago(14d)
| where ResultType == "0"
| summarize Entradas = count() by Dia = bin(TimeGenerated, 1d)
| order by Dia asc
```

**Exercício 2:** liste usuários com mais de 5 IPs distintos em uma hora (indício de uso compartilhado ou de ataque).

```kusto
SigninLogs
| where TimeGenerated > ago(1d)
| where ResultType == "0"
| summarize IPs = dcount(IPAddress), Lista = make_set(IPAddress, 8) by UserPrincipalName, Hora = bin(TimeGenerated, 1h)
| where IPs > 5
```

**Exercício 3:** calcule a mediana de tempo, em minutos, entre a criação e o fechamento dos incidentes fechados nos últimos 30 dias, por severidade.

```kusto
SecurityIncident
| where TimeGenerated > ago(30d)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status == "Closed"
| extend Minutos = datetime_diff('minute', ClosedTime, CreatedTime)
| summarize Incidentes = count(), Mediana = percentile(Minutos, 50), P90 = percentile(Minutos, 90) by Severity
```

## 8. Casos de uso corporativos

- Painéis com séries temporais de falhas, de alertas e de ingestão.
- Detecções por **linha de base** em vez de limiares fixos.
- Detecções de "primeira vez" para países, aplicativos, processos e entidades.

## 9. Normas e frameworks relevantes

- MITRE ATT&CK (detecção por comportamento); NIST SP 800-53 Rev. 5 (SI-4 e AU-6)
- Documentação da linguagem Kusto (funções de tempo, agregações e séries)

## 10. Checklist operacional: tempo e agregação

- [ ] Filtro de tempo no início; janelas com sobreposição para regras agendadas
- [ ] `arg_max` usado para obter o último estado de registros com histórico de alterações
- [ ] Comparação com linha de base em vez de limiares fixos, quando possível
- [ ] Séries e anomalias tratadas como pontos de partida, com validação
- [ ] Fuso horário explícito nas apresentações
- [ ] Detecções de "primeira vez" com histórico de tamanho adequado

## 11. Referências

- Microsoft. Referência da linguagem Kusto: funções de data e hora, agregação e séries temporais.
- MITRE. ATT&CK.
- Pastas 05 e 06 deste repositório.
