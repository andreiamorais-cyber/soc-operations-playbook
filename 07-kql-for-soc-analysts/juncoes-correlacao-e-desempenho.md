# Junções, Correlação e Desempenho

> **Objetivo pedagógico:** correlacionar fontes com **`join`**, **`union`** e **`lookup`**, detectar **sequências de eventos**, e escrever consultas **eficientes** (reduzir dados cedo, evitar junções pesadas, usar `materialize` e verificar o custo), incluindo como encontrar as consultas mais pesadas do workspace.

> **Nota:** o desempenho depende do volume e do esquema do seu workspace. **Meça no seu ambiente de laboratório.** A tabela `LAQueryLogs` exige a configuração de diagnóstico correspondente.

## 1. Tipos de `join`

| Tipo | Resultado | Uso em segurança |
|---|---|---|
| `inner` | Linhas com correspondência nos dois lados | Correlacionar dois eventos que devem coexistir |
| `leftouter` | Todas as linhas do lado esquerdo, com dados do direito quando existem | Enriquecimento |
| `leftanti` | Linhas do esquerdo **sem** correspondência no direito | Detecções de "novidade" e de ausência |
| `leftsemi` | Linhas do esquerdo **com** correspondência, sem trazer colunas do direito | Filtrar por existência |
| `rightouter`, `fullouter`, `rightanti`, `rightsemi` | Variações para o lado direito e para ambos | Casos específicos |

```kusto
// Entradas com sucesso de IPs que antes tiveram muitas falhas (inner com limite de tempo)
let IPsComFalhas = SigninLogs
    | where TimeGenerated > ago(1d)
    | where ResultType == "50126"
    | summarize Falhas = count(), Ultima = max(TimeGenerated) by IPAddress
    | where Falhas >= 20;
SigninLogs
| where TimeGenerated > ago(1d)
| where ResultType == "0"
| join kind=inner IPsComFalhas on IPAddress
| where TimeGenerated between (Ultima .. (Ultima + 1h))
| project TimeGenerated, UserPrincipalName, IPAddress, AppDisplayName, Falhas
```

## 2. Regras de desempenho para `join`

| Regra | Motivo |
|---|---|
| **Reduza os dois lados antes** (`where`, `project` e `summarize`) | Menos dados para unir |
| **Tabela menor à esquerda** | O lado esquerdo é a base do processamento; o direito pode ser limitado |
| **Junte por chaves estáveis e de cardinalidade adequada** | Chaves de baixa cardinalidade geram explosão de linhas |
| **Use `hint.strategy = shuffle` ou `hint.shufflekey`** | Para junções grandes, distribui o trabalho |
| **Prefira `lookup`** para dimensões pequenas | Consulta eficiente de tabelas de referência |
| **Evite `join` sem filtro de tempo** | Varre o histórico inteiro |
| **Use `materialize()`** | Reaproveita um subresultado usado mais de uma vez |

```kusto
// Junção grande com distribuição por chave (shuffle) e redução prévia dos dois lados
let Falhas = SigninLogs
    | where TimeGenerated > ago(1d)
    | where ResultType != "0"
    | summarize NFalhas = count() by UserPrincipalName;
let Sucessos = SigninLogs
    | where TimeGenerated > ago(1d)
    | where ResultType == "0"
    | summarize NSucessos = count() by UserPrincipalName;
Falhas
| join hint.shufflekey = UserPrincipalName kind=inner Sucessos on UserPrincipalName
| extend Razao = round(todouble(NFalhas) / NSucessos, 2)
| where NFalhas > 20
| order by Razao desc
```

## 3. `lookup` e listas de referência

```kusto
// Enriquecer com a criticidade do usuário, vinda de uma lista de observação (dimensão pequena)
let Criticidade = _GetWatchlist('UsuariosCriticos') | project UserPrincipalName = tostring(SearchKey), Criticidade = tostring(Criticidade);
SigninLogs
| where TimeGenerated > ago(1h)
| where ResultType == "0"
| lookup kind=leftouter Criticidade on UserPrincipalName
| extend Criticidade = coalesce(Criticidade, "normal")
| project TimeGenerated, UserPrincipalName, IPAddress, Criticidade
```

O operador `lookup` assume que o lado direito é uma **dimensão pequena** e o carrega na memória de cada nó: use-o para tabelas de referência, e não para eventos volumosos.

## 4. `union`: reunir fontes

```kusto
// Reunir entradas interativas e não interativas, com a indicação da origem
union withsource = Origem SigninLogs, AADNonInteractiveUserSignInLogs
| where TimeGenerated > ago(1d)
| where ResultType == "0"
| summarize Entradas = count() by Origem, UserPrincipalName
| order by Entradas desc
```

## 5. Sequências e correlação temporal

### 5.1 Eventos em ordem: falhas seguidas de sucesso

```kusto
// Mesma conta e mesmo IP: sucesso dentro de 30 minutos após 10 ou mais falhas (padrão de força bruta bem-sucedida)
let Falhas = SigninLogs
    | where TimeGenerated > ago(1d)
    | where ResultType == "50126"
    | summarize NFalhas = count(), UltimaFalha = max(TimeGenerated) by UserPrincipalName, IPAddress
    | where NFalhas >= 10;
Falhas
| join kind=inner (
    SigninLogs
    | where TimeGenerated > ago(1d)
    | where ResultType == "0"
    | project UserPrincipalName, IPAddress, HoraSucesso = TimeGenerated, AppDisplayName
) on UserPrincipalName, IPAddress
| where HoraSucesso between (UltimaFalha .. (UltimaFalha + 30m))
| project UserPrincipalName, IPAddress, NFalhas, UltimaFalha, HoraSucesso, AppDisplayName
```

### 5.2 Linha do tempo de uma entidade com `union`

```kusto
// Linha do tempo de um usuário em várias fontes, ordenada
let Usuario = "usuario@exemplo.org";
union
    (SigninLogs
        | where UserPrincipalName =~ Usuario
        | project TimeGenerated, Fonte = "Entrada", Detalhe = strcat(AppDisplayName, " | ", IPAddress, " | resultado ", ResultType)),
    (AuditLogs
        | where tostring(InitiatedBy.user.userPrincipalName) =~ Usuario
        | project TimeGenerated, Fonte = "Auditoria", Detalhe = OperationName),
    (OfficeActivity
        | where UserId =~ Usuario
        | project TimeGenerated, Fonte = "Microsoft 365", Detalhe = strcat(Operation, " | ", ClientIP))
| where TimeGenerated > ago(2d)
| sort by TimeGenerated asc
```

### 5.3 Eventos consecutivos com `serialize`, `prev` e `next`

```kusto
// Entradas consecutivas do mesmo usuário em países diferentes em menos de 2 horas (base de "viagem impossível"; refine no arquivo 5)
SigninLogs
| where TimeGenerated > ago(1d)
| where ResultType == "0"
| extend Pais = tostring(LocationDetails.countryOrRegion)
| project TimeGenerated, UserPrincipalName, Pais, IPAddress
| sort by UserPrincipalName asc, TimeGenerated asc
| extend PaisAnterior = prev(Pais), UsuarioAnterior = prev(UserPrincipalName), HoraAnterior = prev(TimeGenerated)
| where UserPrincipalName == UsuarioAnterior and Pais != PaisAnterior
| where datetime_diff('minute', TimeGenerated, HoraAnterior) < 120
```

Se o seu ambiente suportar o operador `scan` para detecção de sequências de estados, avalie-o para padrões mais complexos; confirme a disponibilidade na documentação vigente.

## 6. Boas práticas de desempenho

| Prática | Detalhe |
|---|---|
| **Filtre o tempo primeiro** | `where TimeGenerated > ago(...)` imediatamente após a tabela |
| **Filtre antes de calcular** | `where` antes de `extend`, `parse` e `join` |
| **Escolha as colunas cedo** | `project` reduz o volume transportado |
| **Use `has` em vez de `contains`** | Termos inteiros usam o índice |
| **Deixe `regex` para o fim** | Depois de reduzir os dados |
| **Evite `search *` e `union *`** | Varrem todas as tabelas |
| **Agregue antes de unir** | `summarize` reduz as linhas |
| **Use janelas adequadas** | Janelas longas e frequentes aumentam a carga |
| **`materialize()` para reuso** | Calcula o subresultado uma vez |
| **Teste com `take` e janelas curtas** | Valide a lógica antes de rodar em 30 dias |
| **Resumos para dados volumosos** | Regras de resumo e tabelas agregadas para consultas frequentes (pasta 06) |

```kusto
// Reutilizar um subresultado caro com materialize()
let Falhas = materialize(
    SigninLogs
    | where TimeGenerated > ago(1d)
    | where ResultType != "0"
    | summarize Falhas = count() by UserPrincipalName, IPAddress
);
union
    (Falhas | summarize UsuariosAfetados = dcount(UserPrincipalName) | extend Metrica = "usuarios"),
    (Falhas | summarize IPsDistintos = dcount(IPAddress) | extend Metrica = "ips")
```

## 7. Encontrar as consultas mais pesadas (LAQueryLogs)

```kusto
// Consultas mais demoradas dos últimos 7 dias (requer habilitar os logs de auditoria de consultas do workspace)
LAQueryLogs
| where TimeGenerated > ago(7d)
| where ResponseCode == 200
| project TimeGenerated, UsuarioOuApp = coalesce(AADEmail, AADClientId), DuracaoMs = ResponseDurationMs, CPUms = StatsCPUTimeMs, DadosKB = StatsDataProcessedKB, Consulta = substring(QueryText, 0, 200)
| top 20 by DuracaoMs desc
```

Use o resultado para orientar a otimização das consultas de regras e de painéis.

## 8. Exercícios com respostas

**Exercício 1:** liste os usuários que entraram com sucesso hoje, mas que **nunca** tinham entrado nos 30 dias anteriores.

```kusto
let Historico = SigninLogs
    | where TimeGenerated between (ago(31d) .. startofday(now()))
    | where ResultType == "0"
    | summarize by UserPrincipalName;
SigninLogs
| where TimeGenerated > startofday(now())
| where ResultType == "0"
| join kind=leftanti Historico on UserPrincipalName
| summarize Entradas = count(), IPs = make_set(IPAddress, 5) by UserPrincipalName
```

**Exercício 2:** reescreva uma junção entre `SigninLogs` e `AuditLogs` reduzindo antes os dois lados e unindo por usuário.

```kusto
let Auditoria = AuditLogs
    | where TimeGenerated > ago(1d)
    | where OperationName has "role"
    | extend Conta = tostring(TargetResources[0].userPrincipalName)
    | summarize Alteracoes = count() by Conta;
SigninLogs
| where TimeGenerated > ago(1d)
| where ResultType == "0"
| summarize Entradas = count(), IPs = dcount(IPAddress) by Conta = UserPrincipalName
| join kind=inner Auditoria on Conta
| project Conta, Entradas, IPs, Alteracoes
```

**Exercício 3:** identifique incidentes de severidade alta abertos sem dono, com o tempo sem atualização.

```kusto
SecurityIncident
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status != "Closed" and Severity == "High"
| extend Dono = tostring(Owner.assignedTo), MinutosSemAtualizacao = datetime_diff('minute', now(), LastModifiedTime)
| where isempty(Dono)
| project IncidentNumber, Title, MinutosSemAtualizacao
```

## 9. Casos de uso corporativos

- Guia de otimização de consultas, aplicado na revisão por pares de regras e de painéis.
- Painel mensal das consultas mais pesadas, com plano de otimização.
- Biblioteca de padrões de correlação (sequência, novidade e ausência).

## 10. Normas e frameworks relevantes

- MITRE ATT&CK (correlação de táticas); NIST SP 800-53 Rev. 5 (SI-4 e AU-6)
- Documentação da linguagem Kusto (operadores de junção, `lookup`, `union` e `materialize`) e do Azure Monitor (auditoria de consultas)

## 11. Checklist operacional: junções e desempenho

- [ ] Filtros de tempo e de tabela no início; colunas reduzidas cedo
- [ ] Tipo de junção adequado (`leftanti` para novidade e ausência; `lookup` para dimensões)
- [ ] Junções com lados reduzidos e chaves adequadas
- [ ] `has` e `in` em vez de `contains`; `regex` por último
- [ ] `materialize` para subresultados reutilizados
- [ ] Teste de desempenho em laboratório e revisão das consultas mais pesadas
- [ ] Janelas e frequências de regras justificadas

## 12. Referências

- Microsoft. Referência da linguagem Kusto: `join`, `union`, `lookup`, `materialize` e boas práticas de consulta.
- Pastas 06, 08 e 09 deste repositório.
