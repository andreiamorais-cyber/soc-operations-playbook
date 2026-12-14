# Cenário Prático Resolvido: Plataforma Sentinel Degradada

> **Objetivo pedagógico:** resolver, passo a passo, o caso de uma plataforma Sentinel que **parece funcionar**, mas está degradada: regras com falha, incidentes duplicados com o Defender XDR, automações sem permissão e acessos excessivos. Diagnosticar com consultas, corrigir, instituir governança e verificar os resultados.

> **Cenário realista, composto e fictício**, baseado em padrões comuns de operação. Organização, números e eventos foram inventados para treinamento. Recursos do Microsoft Sentinel e do Defender mudam: confirme a documentação vigente.

## 1. O problema

A **Indústria Vale Verde**, indústria com 7.800 colaboradores, opera o Microsoft Sentinel há dois anos, com o conector do Defender XDR ativado recentemente.

| Sintoma | Situação inicial |
|---|---|
| Incidentes por dia | Subiram de 140 para 310 após a ativação do conector do Defender XDR |
| Incidentes duplicados | Analistas relatam "dois incidentes para o mesmo ataque" |
| Regras analíticas | 18 de 96 regras com falhas recorrentes, mas exibidas como "ativas" |
| Automação | Playbooks de enriquecimento falham em silêncio há semanas |
| Acesso | 11 usuários com a função de proprietário no grupo de recursos do workspace |
| Evento grave | Um comprometimento de conta de administrador local, detectado pelo Defender, gerou dois incidentes; um foi fechado como "duplicado" pelo turno da noite e o outro ficou sem dono por 14 horas |

**Pergunta:** o que está degradando a plataforma e como estabilizá-la sem perder cobertura?

## 2. Passo 1: diagnóstico

### 2.1 Regras com falha (KQL)

```kusto
SentinelHealth
| where TimeGenerated > ago(7d)
| where SentinelResourceType == "Analytics Rule"
| summarize Execucoes = count(),
            Falhas = countif(Status != "Success"),
            UltimoMotivo = take_anyif(Description, Status != "Success")
        by SentinelResourceName
| extend TaxaFalhaPct = round(100.0 * Falhas / Execucoes, 1)
| where Falhas > 0
| order by TaxaFalhaPct desc
```

**Resultado (fictício):** 18 regras com falhas; 5 com taxa de falha acima de 50%, por **tempo limite da consulta** e **limite de resultados**; 2 referenciam uma tabela que deixou de existir.

### 2.2 Incidentes duplicados (KQL)

```kusto
// Alertas associados a mais de um incidente nos últimos 14 dias (indício de duplicidade entre fontes de incidentes)
SecurityIncident
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| mv-expand AlertId = AlertIds to typeof(string)
| summarize Incidentes = dcount(IncidentNumber), Numeros = make_set(IncidentNumber, 5), Provedores = make_set(ProviderName, 5) by AlertId
| where Incidentes > 1
| order by Incidentes desc
```

```kusto
// Incidentes por provedor de origem e título (volume e duplicidade provável)
SecurityIncident
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| summarize Incidentes = count() by ProviderName, Title
| order by Incidentes desc
| take 15
```

**Resultado (fictício):** 41% dos incidentes do conector do Defender XDR têm um correspondente criado pelas regras de **criação de incidentes de produtos Microsoft** que continuaram ativas.

### 2.3 Falhas de automação (KQL)

```kusto
SentinelHealth
| where TimeGenerated > ago(14d)
| where SentinelResourceType == "Automation rule"
| where Status != "Success"
| summarize Falhas = count(), Amostra = take_any(Description) by SentinelResourceName, OperationName
| order by Falhas desc
```

**Resultado (fictício):** as regras que acionam playbooks de enriquecimento falham porque a conta de serviço do Sentinel **não tem permissão** no grupo de recursos dos playbooks (migrado recentemente).

### 2.4 Permissões (CLI e DuckDB)

```bash
# Atribuições no escopo do workspace, inclusive herdadas — somente leitura (identificadores fictícios)
az role assignment list \
  --scope /subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-seguranca/providers/Microsoft.OperationalInsights/workspaces/ws-sentinel-brasil \
  --include-inherited \
  --query "[].{principal:principalName, tipo:principalType, funcao:roleDefinitionName}" --output table
```

```sql
-- atribuicoes.csv: usuários com funções amplas
SELECT funcao, tipo, count(*) AS atribuicoes
FROM read_csv_auto('atribuicoes.csv')
WHERE funcao IN ('Owner', 'Contributor') OR tipo = 'User'
GROUP BY funcao, tipo
ORDER BY atribuicoes DESC;
```

**Resultado (fictício):** 11 usuários com **Owner** e 6 usuários individuais com **Microsoft Sentinel Contributor**, inclusive duas pessoas que mudaram de área.

### 2.5 Ruído e alterações

Das 96 regras, 9 geram 64% dos incidentes (arquivo 3, consulta de ruído). A auditoria mostra **23 alterações manuais** em regras no último mês, sem registro de motivo ou de teste.

## 3. Passo 2: causas raiz

| Porquê | Resposta |
|---|---|
| Por que os incidentes dobraram? | O conector do Defender XDR foi ativado sem desativar as regras de criação de incidentes de produtos Microsoft |
| Por que as regras falham sem ninguém ver? | Não havia monitoramento da tabela de saúde e das falhas de regras |
| Por que os playbooks falham? | Migração de grupo de recursos sem refazer as permissões da conta de serviço do Sentinel |
| Por que há tantos proprietários? | Concessões históricas sem revisão e sem acesso sob demanda |
| Por que as regras mudam sem controle? | Edição manual no portal em produção, sem pipeline, sem revisão e sem registro |
| Por que o incidente grave ficou 14 horas parado? | Duplicidade, fechamento por engano e ausência de alertas de incidente alto sem dono (pasta 04) |

**Causa raiz:** a plataforma é **operada sem gestão de produto**: sem monitoramento de saúde, sem governança de mudanças e sem revisão de acessos.

## 4. Passo 3: soluções

### 4.1 Eliminar a duplicidade de incidentes

| Ação | Detalhe |
|---|---|
| Validar a sincronização de incidentes do Defender XDR | Confirmar que alertas e incidentes dos produtos Defender estão sincronizados |
| **Desativar as regras de criação de incidentes de produtos Microsoft** | Após conferir que não há detecção exclusiva delas; registrar a decisão |
| Revisar regras próprias que duplicam detecções nativas | Manter a regra do Sentinel apenas se houver valor adicional (contexto, correlação ou fonte não coberta) |
| Reconciliação | Consulta de duplicidade (item 2.2) executada semanalmente |
| Regra de automação | Etiquetar incidentes que contêm alertas já vinculados a outro incidente aberto, para revisão (sem fechar automaticamente) |

### 4.2 Corrigir regras com falha

| Causa | Correção |
|---|---|
| **Tempo limite** | Otimizar a consulta: filtros de tempo e de tabela no início, reduzir junções, usar `summarize` antes do `join`, resumos de dados (regras de resumo) |
| **Limite de resultados** | Agregar por entidade, reduzir a janela ou aumentar o limiar; tratar a causa do volume |
| **Tabela inexistente** | Remover a regra ou ajustá-la à fonte vigente |
| **Falhas intermitentes** | Ajustar a frequência e a janela com sobreposição |

Exemplo de otimização:

```kusto
// Antes (pesado): junção de duas tabelas grandes sem agregar antes
// SigninLogs | join (AuditLogs) on UserPrincipalName ...

// Depois: reduzir cada lado e agregar antes de unir
let Alvos = AuditLogs
    | where TimeGenerated > ago(1h)
    | where OperationName == "Add member to role"
    | extend Conta = tostring(TargetResources[0].userPrincipalName)
    | summarize Eventos = count() by Conta;
SigninLogs
| where TimeGenerated > ago(1h)
| where ResultType == 0
| summarize Entradas = count(), IPs = dcount(IPAddress) by Conta = UserPrincipalName
| join kind=inner Alvos on Conta
| project Conta, Entradas, IPs, Eventos
```

### 4.3 Restaurar a automação

| Ação | Detalhe |
|---|---|
| Permissões | Atribuir à conta de serviço do Sentinel a função de colaborador de automação no grupo de recursos dos playbooks |
| Alertas de falha de automação | Consulta de falhas (item 2.3) como regra operacional |
| Testes | Executar cada playbook com um incidente de teste e registrar o resultado |
| Documentação | Inventário de playbooks, donos, conexões e permissões |

### 4.4 Acessos com privilégio mínimo

| Ação | Detalhe |
|---|---|
| Remover usuários individuais; usar grupos | Funções Responder para L1 e L2; Contributor para engenharia de detecção |
| Reduzir Owners | De 11 para 2, com acesso privilegiado sob demanda e MFA resistente a phishing |
| Revisão trimestral | Atribuições e acessos delegados a fornecedores |
| Registro | Alertas de alterações de funções |

### 4.5 Conteúdo como código e governança de mudanças

| Ação | Detalhe |
|---|---|
| Repositório Git | Todas as regras, automações e workbooks exportados e versionados |
| Pipeline | Validação, revisão por pares, teste em laboratório e implantação em produção |
| Bloqueio de edição manual | Edição manual em produção restrita à função de emergência, com registro |
| Revisão semanal | Comitê de ajuste de detecções |

### 4.6 Alertas operacionais da plataforma

```kusto
// Alerta operacional: regras analíticas com 3 ou mais falhas nas últimas 6 horas
SentinelHealth
| where TimeGenerated > ago(6h)
| where SentinelResourceType == "Analytics Rule"
| where Status != "Success"
| summarize Falhas = count(), Motivo = take_any(Description) by SentinelResourceName
| where Falhas >= 3
```

```kusto
// Alerta operacional: incidentes de alta severidade sem dono ou sem atualização há mais de 30 minutos
SecurityIncident
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status != "Closed" and Severity == "High"
| extend Dono = tostring(Owner.assignedTo),
         MinutosSemAtualizacao = datetime_diff('minute', now(), LastModifiedTime)
| where isempty(Dono) or MinutosSemAtualizacao > 30
| project IncidentNumber, Title, Dono, MinutosSemAtualizacao
```

## 5. Passo 4: verificar os resultados

### 5.1 Resultados após 60 dias (fictícios)

| Indicador | Antes | Depois |
|---|---|---|
| Incidentes por dia | 310 | 128 |
| Incidentes duplicados | 41% | 2% |
| Regras com falhas recorrentes | 18 de 96 | 1 de 94 |
| Execuções de automação com falha | 63% | 3% |
| Usuários com Owner no workspace | 11 | 2 (acesso sob demanda) |
| Alterações manuais de regras em produção | 23 por mês | 2 (emergenciais, com registro) |
| Tempo para perceber uma regra com falha | Indefinido (semanas) | Menos de 6 horas |
| Incidentes de alta severidade sem dono por mais de 30 minutos | 9 por semana | 0 |

### 5.2 Teste de regressão: não perder detecções

| Verificação | Como |
|---|---|
| As detecções dos produtos Microsoft continuam gerando incidentes | Alertas de teste nos produtos Defender e conferência dos incidentes sincronizados |
| As regras otimizadas mantêm os verdadeiros positivos | Reexecutar sobre 30 dias de dados e comparar os alertas antes e depois |
| Cobertura ATT&CK não diminuiu | Comparar o mapa de cobertura (pasta 09) |
| Playbooks funcionam | Incidente de teste e verificação do histórico de execuções |
| Acessos de emergência funcionam | Teste de acesso sob demanda e de contas de emergência |

### 5.3 Acompanhamento semanal (DuckDB)

```sql
-- Evolução semanal de regras com falha e de incidentes duplicados (dados registrados por semana em plataforma_semanal.csv)
SELECT semana, regras_com_falha, incidentes_duplicados_pct, execucoes_automacao_com_falha_pct
FROM read_csv_auto('plataforma_semanal.csv')
ORDER BY semana;
```

## 6. Armadilhas da solução

| Armadilha | Consequência | Prevenção |
|---|---|---|
| Desativar as regras de produtos Microsoft sem validar a sincronização | Perda de incidentes | Alerta de teste e conferência antes de desativar |
| Corrigir regras sem teste de regressão | Perda de verdadeiros positivos | Reexecução histórica e comparação |
| Remover o acesso de administradores sem plano | Bloqueio da operação | Acesso sob demanda e contas de emergência testadas |
| Fechar incidentes como duplicados sem verificar | Incidente real perdido | Consolidar em vez de fechar; registrar a vinculação |
| Bloquear edições sem o pipeline pronto | Frustração e atalhos | Pipeline disponível antes do bloqueio |
| Alertas operacionais sem dono | Ignorados | Responsável e tempo de resposta definidos |

## 7. Lições do cenário

- A plataforma precisa de **gestão de produto**: saúde, acessos, conteúdo e mudanças.
- **Duplicidade** entre Sentinel e Defender XDR é uma causa comum de ruído e de erros operacionais.
- Regras e automações que falham **parecem ativas**: monitore a saúde como incidente operacional.
- **Acessos amplos e edições manuais** são dívidas que se pagam em incidentes.
- Antes de corrigir, **meça**; depois de corrigir, **verifique por regressão**.

## 8. Perguntas para discussão

1. Que critérios usaria para decidir quais regras do Sentinel manter diante de detecções nativas do Defender?
2. Como garantiria que a desativação das regras de incidentes de produtos Microsoft não removeu cobertura?
3. Que métricas de plataforma levaria ao comitê mensal?
4. Como equilibraria agilidade de engenharia de detecção com controles de mudanças?
5. Que plano de comunicação faria às equipes durante a migração para o portal unificado?

## 9. Exercícios

1. Escreva a consulta de saúde de regras do item 2.1 para o seu laboratório e classifique as falhas por tipo de causa.
2. Crie um `regras_saude.csv` fictício com 30 regras e calcule em DuckDB a taxa de falha por regra; proponha as 5 correções de maior impacto.
3. Desenhe o fluxo de conteúdo como código do seu SOC (arquivo 5) com os controles de cada etapa.
4. Redija a matriz de funções e de escopos para os papéis do seu SOC (arquivo 2).
5. Escreva o procedimento de teste de regressão para a desativação das regras de incidentes de produtos Microsoft.

## 10. Normas e frameworks relevantes

- MITRE ATT&CK (cobertura); NIST SP 800-53 Rev. 5 (CM-3, AC-6 e AU-6); NIST SP 800-61 Rev. 3
- ISO/IEC 27002:2022 (8.2, 8.9, 8.15 e 8.32); MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center
- Documentação do Microsoft Sentinel e do Microsoft Defender XDR
