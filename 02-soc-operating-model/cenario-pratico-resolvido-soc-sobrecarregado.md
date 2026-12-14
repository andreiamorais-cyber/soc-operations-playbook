# Cenário Prático Resolvido: SOC Sobrecarregado

> **Objetivo pedagógico:** resolver, passo a passo, o problema de um SOC sobrecarregado por alertas: medir a situação com consultas em KQL, identificar as causas do ruído, aplicar soluções (ajuste de regras, listas de exceção, automação segura, agrupamento, modelo de capacidade e governança), verificar os resultados e evitar as armadilhas da solução.

> **Cenário realista, composto e fictício**, baseado em padrões comuns de operação. Organização, números e eventos foram inventados para treinamento. Recursos do Microsoft Sentinel e do Defender podem mudar: confirme a documentação vigente.

## 1. O problema

A **Ágata Digital**, banco digital com 3.100 colaboradores, usa Microsoft Sentinel, Defender XDR e uma segunda nuvem. O SOC tem 12 analistas em 3 turnos.

| Sintoma | Situação inicial |
|---|---|
| Incidentes por dia | Cerca de 480 (de 2.100 alertas por dia) |
| Falsos positivos e positivos benignos | 91% |
| Tempo até o primeiro tratamento de incidentes de alta severidade (mediana) | 190 minutos |
| Fila aberta | 1.300 incidentes, com 400 abertos há mais de 7 dias |
| Equipe | 3 analistas saíram em 6 meses; horas extras frequentes |
| Evento grave | Uma conta de finanças comprometida por phishing com proxy reverso passou dois dias sem tratamento; o atacante criou uma regra de caixa de entrada para ocultar mensagens |

**Pergunta:** o problema é falta de pessoas ou excesso de ruído? Que mudanças reduzem o risco de forma mensurável?

## 2. Passo 1: medir a situação (KQL)

### 2.1 Quais regras geram mais incidentes?

```kusto
let total = toscalar(
    SecurityIncident
    | where TimeGenerated > ago(30d)
    | summarize dcount(IncidentNumber));
SecurityIncident
| where TimeGenerated > ago(30d)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| summarize Incidentes = count() by Title
| top 10 by Incidentes desc
| extend PercentualDoTotal = round(100.0 * Incidentes / total, 1)
```

**Resultado (fictício):** as 10 principais regras geram **71%** dos incidentes.

### 2.2 Qual a qualidade de cada regra?

```kusto
SecurityIncident
| where TimeGenerated > ago(30d)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status == "Closed"
| summarize Incidentes = count(),
            FalsosPositivos = countif(Classification == "FalsePositive"),
            BenignosPositivos = countif(Classification == "BenignPositive"),
            VerdadeirosPositivos = countif(Classification == "TruePositive")
        by Title
| extend TaxaRuido = round(100.0 * (FalsosPositivos + BenignosPositivos) / Incidentes, 1)
| where Incidentes > 100
| order by TaxaRuido desc
```

**Resultado (fictício):** 6 das 10 principais regras têm taxa de ruído acima de 97%.

### 2.3 Quanto tempo os incidentes levam?

```kusto
SecurityIncident
| where TimeGenerated > ago(30d)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status == "Closed"
| extend MinutosAteFechar = datetime_diff('minute', ClosedTime, CreatedTime)
| summarize Incidentes = count(),
            Mediana = percentile(MinutosAteFechar, 50),
            P90 = percentile(MinutosAteFechar, 90)
        by Severity
```

### 2.4 Qual a idade da fila?

```kusto
SecurityIncident
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status != "Closed"
| extend IdadeHoras = datetime_diff('hour', now(), CreatedTime)
| summarize Abertos = count(), IdadeMediana = percentile(IdadeHoras, 50) by Severity
```

### 2.5 Dimensionamento (DuckDB, arquivo 4)

Com 480 incidentes por dia e 22 minutos de tratamento, a carga é de **176 horas por dia**: para uma ocupação de 60%, seriam necessários cerca de **64 FTE**. A equipe de 12 jamais conseguiria tratar tudo. **Conclusão do diagnóstico:** o problema é o **volume de ruído**.

## 3. Passo 2: classificar as causas do ruído

Analisando os incidentes das 10 principais regras, o SOC encontrou:

| Causa | Exemplos | Participação no ruído |
|---|---|---|
| **Contas de serviço e automações conhecidas** | Entradas repetidas de contas técnicas e de ferramentas de varredura | 31% |
| **Atividade autorizada** | Varreduras de vulnerabilidade, testes de intrusão e administradores em manutenção | 18% |
| **Lógica da regra ampla demais** | Regra de "execução de script" sem filtrar o gerenciamento de TI | 27% |
| **Dados incorretos** | Geolocalização imprecisa de endereços de provedores de VPN corporativos | 9% |
| **Alertas duplicados do mesmo evento** | O mesmo comportamento gerando incidentes por produtos diferentes | 15% |

## 4. Passo 3: soluções

### 4.1 Listas de exceção controladas (*watchlists*)

Em vez de editar cada regra, crie listas de **contas de serviço aprovadas** e de **IPs de varredura autorizados**, com dono, justificativa e data de revisão.

| Campo da lista | Exemplo |
|---|---|
| Chave de busca | `svc-backup-01@agata.example` |
| Justificativa | Conta de backup, atividade esperada |
| Dono | Plataforma |
| Aprovado por | Gestor do SOC |
| Revisar em | 2027-03-01 |

```kusto
// Regra ajustada: entradas de risco alto, ignorando contas técnicas aprovadas (lista de exceção)
let ContasAprovadas = _GetWatchlist('ContasDeServicoAprovadas') | project UserPrincipalName = tostring(SearchKey);
SigninLogs
| where TimeGenerated > ago(1h)
| where ResultType == 0
| where RiskLevelDuringSignIn == "high"
| where UserPrincipalName !in (ContasAprovadas)
| project TimeGenerated, UserPrincipalName, IPAddress, AppDisplayName, Location, RiskLevelDuringSignIn
```

### 4.2 Ajuste da lógica das regras amplas

| Regra | Problema | Ajuste |
|---|---|---|
| Execução de script suspeito | Incluía ferramentas de gerenciamento de TI | Excluir processos pais e contas da plataforma de gestão aprovadas; manter a detecção de comandos codificados de contas comuns |
| Entrada de local incomum | Dados de geolocalização imprecisos de VPN | Usar a lista de endereços corporativos e a combinação com risco de entrada e com MFA |
| Varredura de portas externa | Origem na internet sem relevância operacional | Rebaixar a severidade para informativa e apenas agregar em relatório |

Cada ajuste passa pelo **comitê de ajuste de detecções**, com teste sobre dados históricos antes de ativar (pasta 08): a consulta ajustada deve manter os **verdadeiros positivos** conhecidos.

### 4.3 Agrupamento de alertas em incidentes e enriquecimento

| Medida | Efeito |
|---|---|
| Agrupar alertas relacionados por entidade (usuário, host e IP) em um único incidente | Reduz duplicidade e dá visão de conjunto |
| Mapear **entidades** corretamente nas regras analíticas | Habilita agrupamento, correlação e investigação |
| Severidade por **criticidade do ativo** (via listas de ativos críticos) | Prioriza o que importa |
| Enriquecimento automático (reputação de IP, histórico do usuário e dispositivo) | Reduz tempo de triagem |

### 4.4 Regras de automação (baixo risco, com salvaguardas)

| Regra de automação | Condição | Ação | Salvaguarda |
|---|---|---|---|
| Fechar incidentes benignos conhecidos | Título da regra = "Varredura autorizada" e IP na lista de varredores | Fechar com classificação "positivo benigno" e etiqueta `auto-benigno` | Nunca para severidade alta; revisão mensal de 5% |
| Atribuir proprietário por tipo | Incidentes de identidade | Atribuir à fila de identidade | Registro da atribuição |
| Adicionar tarefas padrão | Incidentes de phishing | Adicionar a lista de tarefas do playbook | n/a |
| Elevar severidade para ativos críticos | Entidade na lista de ativos críticos | Elevar para alta e notificar o plantão | Revisão semanal |

### 4.5 A detecção que importava

O incidente grave (criação de regra de caixa de entrada para esconder mensagens) estava **enterrado em um alerta de severidade média**. A detecção foi reforçada e priorizada:

```kusto
// Regras de caixa de entrada que movem, apagam ou encaminham mensagens (técnica comum após comprometimento de conta de e-mail)
OfficeActivity
| where TimeGenerated > ago(1d)
| where Operation in ("New-InboxRule", "Set-InboxRule", "UpdateInboxRules")
| where Parameters has_any ("DeleteMessage", "MoveToFolder", "ForwardTo", "RedirectTo", "ForwardAsAttachmentTo")
| project TimeGenerated, UserId, ClientIP, Operation, Parameters
```

A regra passou para **severidade alta**, com correlação a entradas de risco da mesma conta nas últimas 24 horas e **tarefa de resposta** (revogar sessões, remover a regra e redefinir credenciais; pasta 15).

### 4.6 Modelo operacional e governança

| Mudança | Descrição |
|---|---|
| Comitê semanal de ajuste de detecções | Revisa as 10 regras mais ruidosas; cada regra tem meta de ruído |
| Qualidade da classificação | Classificação e justificativa obrigatórias ao fechar |
| Fila priorizada | Visão por severidade, ativo crítico e idade |
| Capacidade | Modelo de FTE por carga e piso de cobertura (arquivo 4) |
| Tempo protegido | 20% do tempo para caça, ajuste de regras e treinamento |
| Retenção de pessoas | Rodízio entre triagem, caça e engenharia; limites de horas extras |

## 5. Passo 4: verificar os resultados

### 5.1 Resultados após 90 dias (fictícios)

| Indicador | Antes | Depois |
|---|---|---|
| Incidentes por dia | 480 | 110 |
| Ruído (falso positivo + benigno) | 91% | 48% |
| Tempo até o primeiro tratamento, alta severidade (mediana) | 190 minutos | 22 minutos |
| Fila aberta | 1.300 | 85 |
| Incidentes abertos há mais de 7 dias | 400 | 0 |
| Verdadeiros positivos detectados (por mês) | 41 | 47 (maior por detecções ajustadas) |
| Horas extras por analista (mês) | 21 | 3 |
| Saídas de analistas | 3 em 6 meses | 0 em 6 meses |

### 5.2 Consulta de acompanhamento semanal (KQL)

```kusto
// Evolução semanal do volume e da taxa de ruído
SecurityIncident
| where TimeGenerated > ago(90d)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status == "Closed"
| summarize Incidentes = count(),
            Ruido = countif(Classification in ("FalsePositive", "BenignPositive"))
        by Semana = startofweek(CreatedTime)
| extend TaxaRuidoPct = round(100.0 * Ruido / Incidentes, 1)
| order by Semana asc
```

### 5.3 Teste de regressão: não perder verdadeiros positivos

| Verificação | Como |
|---|---|
| Os verdadeiros positivos históricos continuam sendo detectados com as regras ajustadas | Reexecutar as regras ajustadas sobre os 90 dias anteriores e conferir os incidentes classificados como verdadeiro positivo |
| A cobertura ATT&CK não diminuiu | Comparar a matriz de cobertura antes e depois (pasta 09) |
| As exceções são revisadas | Listas de exceção com dono e data de revisão |
| As automações são auditadas | Amostra de 5% dos incidentes auto-fechados por mês, revisada por um analista |

## 6. Armadilhas da solução (e como evitá-las)

| Armadilha | Consequência | Prevenção |
|---|---|---|
| Desativar regras ruidosas sem avaliar o risco | Perda de detecção importante | Ajustar a lógica, rebaixar a severidade ou agregar; desativar somente com aprovação e justificativa |
| Listas de exceção sem dono e sem prazo | Atacantes abusam de contas "isentas" | Dono, justificativa, aprovação e revisão periódica; alertar sobre uso anômalo de contas isentas |
| Auto-fechar incidentes sem salvaguardas | Incidentes reais fechados | Nunca para severidade alta; revisão por amostragem; etiquetas |
| Medir só a queda de volume | Falsa sensação de melhora | Acompanhar verdadeiros positivos, cobertura e tempos |
| Contratar para "dar conta" do volume | Custo alto sem resolver a causa | Dimensionar após reduzir o ruído |
| Mudar muitas regras de uma vez | Dificuldade de avaliar efeitos | Mudanças em lotes pequenos, com teste e registro |

## 7. Lições do cenário

- **Medir primeiro:** poucos conjuntos de regras geram a maior parte do ruído.
- O **volume** consumia a capacidade: o dimensionamento mostrou que contratar não resolveria.
- **Listas de exceção controladas** e **automação de baixo risco** reduzem o ruído sem perder governança.
- **Priorizar o que importa** (por exemplo, regras de caixa de entrada após comprometimento) é mais valioso que tratar tudo.
- **Verificar por regressão** garante que a solução não abre lacunas de detecção.

## 8. Perguntas para discussão

1. Que dados você pediria antes de decidir contratar mais analistas?
2. Como garantiria que uma lista de exceção não se torne um caminho para evasão?
3. Que critérios definiriam as regras elegíveis à automação de fechamento?
4. Como comunicaria ao comitê de riscos a redução de volume, evitando a impressão de que "ignoramos alertas"?
5. Que outras detecções de pós-comprometimento de e-mail você priorizaria?

## 9. Exercícios

1. Crie um arquivo `incidentes.csv` fictício com 200 linhas (título, severidade, classificação, criado e fechado) e reproduza as análises 2.1 a 2.3 em DuckDB.
2. Escreva três regras de automação (arquivo 4.4) para o seu ambiente fictício, com condição, ação e salvaguarda.
3. Redija o procedimento do comitê semanal de ajuste de detecções, com os critérios de aprovação de mudanças.
4. Recalcule o dimensionamento (arquivo 4) com TMA de 18 minutos e ocupação de 70% e discuta a diferença.
5. Escreva a tarefa de resposta para a regra de caixa de entrada, em 6 passos, ligando à pasta 15.

## 10. Normas e frameworks relevantes

- MITRE ATT&CK (T1566 phishing, T1114.003 regras de encaminhamento de e-mail, T1078 contas válidas); NIST SP 800-61 Rev. 3
- MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center; SOC-CMM
- Documentação do Microsoft Sentinel (incidentes, regras analíticas, listas de exceção e regras de automação)
