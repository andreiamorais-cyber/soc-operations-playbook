# Cenário Prático Resolvido: Pontos Cegos na Telemetria de Nuvem e Identidade

> **Objetivo pedagógico:** resolver, passo a passo, um caso em que lacunas de telemetria (contas de nuvem não integradas e entradas não interativas do Entra ID ausentes) permitiram que um ataque de reutilização de token passasse despercebido: diagnosticar com consultas, corrigir a coleta, controlar custos, validar a detecção e verificar os resultados.

> **Cenário realista, composto e fictício**, baseado em padrões comuns de operação. Organização, números e eventos foram inventados para treinamento. Tabelas e conectores do Sentinel podem mudar: confirme a documentação vigente.

## 1. O problema

O **Grupo Atlântico Varejo**, rede de varejo com 5.600 colaboradores, usa Microsoft Sentinel, Defender XDR, Azure e AWS (14 contas). O SOC considera que "tem tudo integrado".

| Fato | Situação |
|---|---|
| Incidente reportado por um gerente | Um fornecedor recebeu e-mails com dados bancários alterados, vindos da caixa de um usuário do financeiro |
| O que o SOC encontrou | Nenhum alerta relevante nos 9 dias anteriores |
| Fonte do problema (descoberta depois) | Um atacante reutilizou um **token de sessão** roubado por phishing com proxy reverso, sem gerar entradas interativas |
| Outros achados | O atacante criou uma chave de acesso em uma conta AWS que **não estava integrada** |
| Custo | A ingestão do SIEM crescia 8% ao mês, impulsionada por logs de firewall (tráfego permitido) e de depuração |

**Pergunta:** que dados faltavam, por que ninguém percebeu e como corrigir sem estourar o orçamento?

## 2. Passo 1: diagnosticar a cobertura

### 2.1 Fontes esperadas versus recebidas

```kusto
let Esperadas = datatable(Tabela: string)
[
    "SigninLogs", "AADNonInteractiveUserSignInLogs", "AADServicePrincipalSignInLogs", "AuditLogs",
    "OfficeActivity", "AzureActivity", "AWSCloudTrail", "EmailEvents", "DeviceProcessEvents", "DnsEvents"
];
let Recebidas = Usage
    | where TimeGenerated > ago(7d)
    | summarize Volume = sum(Quantity) by Tabela = DataType;
Esperadas
| join kind=leftouter Recebidas on Tabela
| project Tabela, VolumeMB = coalesce(Volume, 0.0), Situacao = iff(isnull(Volume), "SEM DADOS", "ok")
| order by Situacao desc
```

**Resultado (fictício):** `AADNonInteractiveUserSignInLogs`, `AADServicePrincipalSignInLogs` e `DnsEvents` estavam **sem dados**.

### 2.2 Contas AWS integradas

```kusto
// Contas AWS que enviam eventos do CloudTrail nos últimos 7 dias
AWSCloudTrail
| where TimeGenerated > ago(7d)
| summarize Eventos = count(), UltimoEvento = max(TimeGenerated) by RecipientAccountId
| order by Eventos desc
```

**Resultado:** 8 das 14 contas aparecem; 6 contas, incluindo a de uma unidade adquirida, **nunca foram integradas**.

### 2.3 Saúde da ingestão e latência

```kusto
// Latência de ingestão (mediana e P95) por tabela nas últimas 24 horas
union withsource=Tabela SigninLogs, AuditLogs, OfficeActivity, AzureActivity, AWSCloudTrail
| where TimeGenerated > ago(24h)
| extend AtrasoMinutos = datetime_diff('minute', ingestion_time(), TimeGenerated)
| summarize Mediana = percentile(AtrasoMinutos, 50), P95 = percentile(AtrasoMinutos, 95) by Tabela
```

**Resultado:** a latência do CloudTrail tinha P95 de 47 minutos (acima do limite de 15), por causa de uma fila de leitura subdimensionada.

### 2.4 Custo: onde está o volume

```kusto
Usage
| where TimeGenerated > ago(30d)
| where IsBillable == true
| summarize VolumeGB = round(sum(Quantity) / 1024, 1) by DataType
| order by VolumeGB desc
| take 8
```

**Resultado (fictício):** `CommonSecurityLog` (firewall) representa 42% do volume, sendo 94% de **tráfego permitido**; uma tabela de depuração de aplicação representa 11%.

### 2.5 Cobertura de técnicas (DuckDB, arquivo 5)

Com o arquivo `tecnicas_prioritarias.csv`, a cobertura de visibilidade das 40 técnicas prioritárias era de **62%**; técnicas de acesso a credenciais e de persistência em nuvem eram pontos cegos.

## 3. Passo 2: causas raiz

| Porquê | Resposta |
|---|---|
| Por que o ataque não foi visto? | Os dados de entradas não interativas, onde o uso de token aparece, não eram coletados |
| Por que não eram coletados? | A integração do Entra ID habilitou apenas as entradas interativas e a auditoria; ninguém revisou as demais categorias |
| Por que seis contas AWS estavam fora? | Integração manual por conta, sem descoberta da organização; aquisição recente |
| Por que ninguém percebeu a ausência? | Sem alerta de ausência de dados nem inventário de fontes esperadas |
| Por que o custo crescia? | Tráfego permitido do firewall e depuração enviados à camada analítica sem filtro |

**Causa raiz:** **governança de telemetria insuficiente**: sem inventário de fontes esperadas, sem verificação contínua e sem decisões de custo baseadas em valor de detecção.

## 4. Passo 3: soluções

### 4.1 Habilitar as categorias de identidade ausentes

| Ação | Detalhe |
|---|---|
| Configurações de diagnóstico do Entra ID | Habilitar as categorias de entradas não interativas, de entidades de serviço e de identidades gerenciadas, enviando-as ao workspace do Sentinel |
| Volume previsto | Cerca de 28 GB por dia para entradas não interativas |
| Camada | Analítica, por 90 dias, com arquivo de 12 meses |

### 4.2 Integrar todas as contas AWS por trilha organizacional

| Ação | Detalhe |
|---|---|
| Trilha organizacional do CloudTrail | Uma trilha da organização, em todas as regiões, gravando em um bucket da conta de arquivamento de registros |
| Conector do Sentinel | Conector de AWS baseado em armazenamento e fila para ler a trilha organizacional |
| Contas novas | Entram automaticamente na trilha |
| Referência | Pasta 25 do repositório de segurança em nuvem |

### 4.3 Coletar DNS

| Ação | Detalhe |
|---|---|
| Fonte | Consultas dos resolvedores corporativos e do DNS de nuvem |
| Normalização | Analisador de DNS do ASIM |
| Camada | Analítica, por 60 dias |

### 4.4 Reduzir custo com filtros e camadas econômicas

| Fonte | Decisão | Efeito |
|---|---|---|
| Firewall, tráfego permitido | Enviar à camada econômica com retenção de 60 dias e arquivo de 12 meses; manter bloqueios e categorias de risco na camada analítica | Redução de cerca de 38% do volume analítico do firewall |
| Depuração de aplicações | Filtrar na ingestão (manter apenas erros e eventos de autenticação) | Redução de 85% |
| Eventos de Windows | Nível "comum" para estações; "completo" apenas em controladores de domínio | Redução de 22% |

### 4.5 Alerta de ausência de dados e verificação diária

```kusto
// Alerta operacional: tabelas críticas esperadas sem dados nos últimos 60 minutos
let Criticas = datatable(Tabela: string)
[
    "SigninLogs", "AADNonInteractiveUserSignInLogs", "AuditLogs", "OfficeActivity", "AzureActivity", "AWSCloudTrail"
];
let Ultimos = union withsource=Tabela SigninLogs, AADNonInteractiveUserSignInLogs, AuditLogs, OfficeActivity, AzureActivity, AWSCloudTrail
    | where TimeGenerated > ago(24h)
    | summarize Ultimo = max(TimeGenerated) by Tabela;
Criticas
| join kind=leftouter Ultimos on Tabela
| extend MinutosSemEventos = coalesce(datetime_diff('minute', now(), Ultimo), 9999)
| where MinutosSemEventos > 60
| project Tabela, MinutosSemEventos
```

O alerta vai para o líder de turno como **incidente operacional** (pasta 04).

### 4.6 Detecção de reutilização de token (com os dados agora disponíveis)

```kusto
// Mesmo identificador de token usado por mais de um endereço IP (indício de reutilização; heurística)
AADNonInteractiveUserSignInLogs
| where TimeGenerated > ago(1d)
| where ResultType == 0
| summarize IPs = dcount(IPAddress), ListaIPs = make_set(IPAddress, 5), Aplicacoes = make_set(AppDisplayName, 5)
    by UserPrincipalName, UniqueTokenIdentifier
| where IPs > 1
| order by IPs desc
```

A heurística tem **falsos positivos** (por exemplo, usuários móveis que trocam de rede e serviços de proxy corporativo): ajuste com listas de exceção controladas, correlação com o risco da entrada e com a geolocalização, e **valide em laboratório** (pasta 25). Combine com a detecção de regras de caixa de entrada (pasta 02, arquivo 6).

### 4.7 Governança contínua

| Medida | Descrição |
|---|---|
| Inventário de fontes esperadas | Lista oficial, com donos, revisada trimestralmente |
| Painel de saúde da telemetria | Latência, ausência de dados, falhas de conectores e agentes |
| Revisão mensal de custo | Volume por tabela e por dono; decisões registradas |
| Verificação de cobertura ATT&CK | Trimestral, com testes autorizados |
| Integração de aquisições | Checklist de telemetria no processo de integração de empresas |

## 5. Passo 4: verificar os resultados

### 5.1 Resultados após 90 dias (fictícios)

| Indicador | Antes | Depois |
|---|---|---|
| Cobertura de visibilidade das técnicas prioritárias | 62% | 94% |
| Fontes críticas esperadas com dados | 7 de 10 | 10 de 10 |
| Contas AWS com CloudTrail integrado | 8 de 14 | 14 de 14 |
| Latência P95 do CloudTrail | 47 minutos | 6 minutos |
| Cobertura de detecção validada | 28% | 71% |
| Tempo para detectar um comprometimento de conta por token (em teste de equipe roxa) | Não detectado | 11 minutos |
| Custo mensal de ingestão | Base 100 | 71 (queda de 29%, com mais fontes) |
| Tempo médio para perceber falha de fonte | 9 dias | 20 minutos |

### 5.2 Acompanhamento de custo e de cobertura (DuckDB)

```sql
-- Comparação mensal de custo estimado por camada (volumes e preços fictícios)
WITH precos AS (SELECT 'analitica' AS camada, 5.00 AS preco_gb UNION ALL SELECT 'economica', 0.60)
SELECT v.mes, v.camada,
       round(sum(v.gb_dia) , 1) AS gb_dia_total,
       round(sum(v.gb_dia * p.preco_gb * 30), 0) AS custo_mensal_estimado
FROM read_csv_auto('volumes_mensais.csv') v
JOIN precos p USING (camada)
GROUP BY v.mes, v.camada
ORDER BY v.mes, v.camada;
```

(`volumes_mensais.csv` com as colunas `mes`, `camada` e `gb_dia`, criado por você com dados fictícios.)

### 5.3 Teste de regressão

| Verificação | Como |
|---|---|
| Os filtros não removeram sinais de detecção | Reexecutar as regras críticas sobre dados históricos e comparar os alertas |
| A detecção de token funciona | Simulação autorizada de reutilização de token, em conta de teste |
| Novas contas AWS entram automaticamente | Criar uma conta de teste na organização e verificar a trilha |
| Alertas de ausência de dados | Desabilitar temporariamente uma fonte de teste e verificar o alerta |

## 6. Armadilhas da solução

| Armadilha | Consequência | Prevenção |
|---|---|---|
| Habilitar tudo sem avaliar custo | Estouro de orçamento e filtros apressados | Priorizar por valor e usar camadas |
| Filtrar sem testar o efeito nas detecções | Perda de sinais | Teste de regressão e registro de decisões |
| Alertas de ausência de dados com limites inadequados | Fadiga ou falsos negativos | Limites por fonte, calibrados |
| Heurística de token sem contexto | Muitos falsos positivos | Correlação com risco, exceções controladas e validação |
| Ignorar aquisições e contas "esquecidas" | Pontos cegos persistentes | Descoberta organizacional e checklist de integração |
| Depender só do conector padrão | Categorias importantes desabilitadas | Revisão das categorias e do inventário |

## 7. Lições do cenário

- **Inventário de fontes esperadas** e **alertas de ausência de dados** transformam pontos cegos em incidentes operacionais.
- Categorias "secundárias" (entradas não interativas e entidades de serviço) podem ser **as mais importantes** para ataques modernos de identidade.
- **Integração organizacional** (trilhas e descoberta de contas) evita lacunas por crescimento.
- **Valor de detecção por GB** guia custo sem sacrificar cobertura.
- **Validar** a detecção com testes autorizados fecha o ciclo.

## 8. Perguntas para discussão

1. Como criaria o inventário de fontes esperadas para uma organização com muitas aquisições?
2. Que critérios usaria para decidir quais eventos do firewall vão para a camada econômica?
3. Como reduziria os falsos positivos da regra de reutilização de token sem criar pontos cegos?
4. Que métricas de telemetria apresentaria ao comitê de riscos?
5. Como incluir requisitos de log no desenvolvimento de novas aplicações?

## 9. Exercícios

1. Crie um `tecnicas_prioritarias.csv` fictício com 20 técnicas e reproduza as consultas do arquivo 5; escreva um plano de 90 dias para as lacunas.
2. Escreva a lista de fontes esperadas do seu ambiente fictício e a consulta de ausência de dados correspondente.
3. Monte uma planilha de custos por camada (DuckDB) com preços fictícios e simule a migração do tráfego permitido do firewall para a camada econômica.
4. Redija a política de retenção por tipo de dado para uma organização do setor financeiro (com campos para a base legal e o prazo, sem inventar prazos legais).
5. Escreva o teste de validação (descrição, pré-requisitos, resultado esperado e critérios de sucesso) para a detecção de reutilização de token.

## 10. Normas e frameworks relevantes

- MITRE ATT&CK (T1528 roubo de token de aplicação, T1078.004 contas de nuvem válidas, T1098.001 credenciais adicionais de nuvem, T1114.003 regras de encaminhamento de e-mail)
- NIST SP 800-92; NIST SP 800-53 Rev. 5 (AU e SI-4); CIS Controls v8 (controle 8)
- Documentação do Microsoft Sentinel e do Microsoft Entra ID (configurações de diagnóstico)
