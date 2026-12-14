# Retenção, Camadas, Custos e Governança de Dados

> **Objetivo pedagógico:** definir **retenção** e **camadas de armazenamento** por valor e por exigência legal, **controlar custos** de telemetria, aplicar **privacidade e minimização**, controlar o **acesso** aos dados e organizar a **residência dos dados**, com consultas de custo.

> **Nota:** camadas de tabelas (analítica, básica e auxiliar), o data lake do Sentinel, retenções incluídas e preços mudam. **Confirme na documentação e no contrato vigentes.** Os números deste arquivo são ilustrativos.

## 1. Camadas de armazenamento (conceitos)

| Camada (conceito) | Uso | Características gerais |
|---|---|---|
| **Analítica (quente)** | Detecção, investigação e caça frequentes | Consulta completa, regras e correlação; custo mais alto por volume |
| **Econômica (básica ou auxiliar)** | Dados de alto volume e de uso ocasional (por exemplo, tráfego permitido e logs de depuração) | Consultas limitadas e custo menor; adequada para investigação e conformidade |
| **Arquivo e *data lake* de segurança** | Retenção longa, investigações históricas, auditoria e análise em larga escala | Custo muito menor; consulta por pesquisa, restauração ou mecanismos de análise |

As ofertas e os nomes exatos variam por versão e por contrato (por exemplo, tipos de tabela do Log Analytics e o *data lake* do Sentinel): **confirme o que está disponível** antes de planejar.

## 2. Regras de decisão por tipo de dado

| Tipo de dado | Camada | Retenção ilustrativa |
|---|---|---|
| Identidade (entradas, auditoria) | Analítica | 90 a 180 dias, com arquivo por 12 a 24 meses |
| Alertas e incidentes | Analítica | 12 meses ou mais |
| EDR e telemetria de endpoint relevante às detecções | Analítica (tabelas selecionadas) | 30 a 90 dias, com arquivo por 12 meses |
| Atividade de nuvem (auditoria) | Analítica | 90 a 180 dias, com arquivo por 12 a 24 meses |
| Firewall, tráfego permitido | Econômica | 30 a 90 dias, com arquivo por 12 meses |
| Logs de depuração de aplicações | Econômica ou descarte | Mínimo necessário |
| Evidências de incidentes | Armazenamento imutável (pasta 26) | Conforme a política e a necessidade legal |

Alinhe a retenção a **requisitos legais, regulatórios e contratuais** (por exemplo, setor financeiro) e à necessidade de **investigação retroativa**: ataques sofisticados podem ficar meses sem serem detectados.

## 3. Governança de custos

| Alavanca | Descrição |
|---|---|
| **Valor por GB** | Revisar mensalmente as tabelas de maior volume e o valor de detecção (arquivo 1) |
| **Filtragem na ingestão** | Descartar eventos e colunas sem uso (arquivo 3) |
| **Camadas econômicas** | Mover dados de baixo uso e alto volume |
| **Compromisso de capacidade** | Reservas de volume podem reduzir o custo unitário; exigem previsão confiável |
| **Retenção ajustada** | Evitar retenções longas na camada analítica sem necessidade |
| **Orçamento e alertas** | Alertas de crescimento anormal de ingestão (por exemplo, acima de 20% da média) |
| **Proprietários de fontes** | Donos recebem relatórios de volume e custo |
| **Revisões trimestrais** | Decisões de manter, filtrar, mover ou descontinuar |

### Volume por tabela e crescimento (KQL)

```kusto
// Volume diário por tabela (GB) nos últimos 30 dias e variação entre as últimas duas semanas
Usage
| where TimeGenerated > ago(30d)
| where IsBillable == true
| summarize VolumeGB = round(sum(Quantity) / 1024, 2) by DataType, Semana = startofweek(TimeGenerated)
| order by DataType asc, Semana asc
```

```kusto
// Tabelas cujo volume nos últimos 7 dias é mais de 20% maior que nos 7 dias anteriores
let Atual = Usage | where TimeGenerated between (ago(7d) .. now()) | where IsBillable == true | summarize AtualGB = sum(Quantity) / 1024 by DataType;
let Anterior = Usage | where TimeGenerated between (ago(14d) .. ago(7d)) | where IsBillable == true | summarize AnteriorGB = sum(Quantity) / 1024 by DataType;
Atual
| join kind=leftouter Anterior on DataType
| extend VariacaoPct = round(100.0 * (AtualGB - AnteriorGB) / AnteriorGB, 1)
| where VariacaoPct > 20
| project DataType, AnteriorGB = round(AnteriorGB, 1), AtualGB = round(AtualGB, 1), VariacaoPct
| order by VariacaoPct desc
```

### Modelo de custo em DuckDB (parâmetros ilustrativos)

`volumes_por_tabela.csv` (fictício):

```
tabela,camada,gb_dia
SigninLogs,analitica,6
AADNonInteractiveUserSignInLogs,analitica,28
DeviceProcessEvents,analitica,55
CommonSecurityLog_bloqueios,analitica,18
CommonSecurityLog_permitidos,economica,290
```

```sql
-- Custo mensal estimado com preços fictícios por GB (analítica: 5,00; econômica: 0,60); ajuste aos preços do seu contrato
WITH precos AS (
  SELECT 'analitica' AS camada, 5.00 AS preco_gb UNION ALL
  SELECT 'economica', 0.60
)
SELECT v.camada,
       round(sum(v.gb_dia), 1) AS gb_dia_total,
       round(sum(v.gb_dia * p.preco_gb * 30), 0) AS custo_mensal_estimado
FROM read_csv_auto('volumes_por_tabela.csv') v
JOIN precos p USING (camada)
GROUP BY v.camada
ORDER BY custo_mensal_estimado DESC;
```

Os preços do exemplo são **fictícios**; use os valores do contrato vigente.

## 4. Privacidade e minimização (LGPD)

| Tema | Prática |
|---|---|
| **Base legal e finalidade** | Segurança da informação e prevenção a fraudes e a incidentes, conforme avaliação do jurídico e do encarregado |
| **Minimização** | Coletar apenas o necessário; mascarar ou remover campos sensíveis na ingestão |
| **Dados sensíveis** | Evitar coletar conteúdo de mensagens e de arquivos; preferir metadados |
| **Acesso restrito** | Controle por função, por tabela e por finalidade |
| **Retenção limitada** | Prazos compatíveis com a finalidade |
| **Registro de tratamento** | Inventário de dados e relatório de impacto, quando aplicável |
| **Direitos dos titulares** | Processo para atender solicitações, considerando os limites de segurança |
| **Investigações sobre pessoas** | Fluxo restrito com jurídico e RH (pasta 17) |

## 5. Controle de acesso aos dados

| Mecanismo | Descrição |
|---|---|
| **Funções do Sentinel** | Leitor, respondedor, colaborador e administrador, por papel |
| **RBAC por tabela** | Restringir tabelas sensíveis a quem precisa |
| **Contexto de recurso** | Acesso aos logs de recursos conforme as permissões do recurso |
| **Workspaces separados** | Isolamento por região, por unidade ou por sensibilidade, com o custo e a complexidade correspondentes |
| **Registro do acesso** | Auditoria das consultas e das ações dos analistas |
| **Contas de serviço** | Privilégio mínimo para conectores e automações |

## 6. Residência e soberania dos dados

| Tema | Prática |
|---|---|
| Região do workspace | Definir a região conforme requisitos legais e contratuais (por exemplo, região do Brasil, quando aplicável) |
| Replicação e backups | Confirmar onde os dados são replicados |
| Dados de outras regiões | Conectores de nuvens em outras regiões e eventuais transferências internacionais |
| Fornecedores e MDR | Local de tratamento dos dados e cláusulas contratuais |
| Documentação | Registrar as decisões e as bases legais |

## 7. Exemplo prático: política de retenção em camadas

| Tipo | Camada e retenção |
|---|---|
| Identidade, auditoria e alertas | Analítica por 180 dias; arquivo por 24 meses |
| EDR (tabelas selecionadas) | Analítica por 60 dias; arquivo por 12 meses |
| Firewall: bloqueios e categorias de risco | Analítica por 90 dias |
| Firewall: tráfego permitido | Econômica por 60 dias; arquivo por 12 meses |
| Depuração de aplicações | Descarte após 14 dias, exceto sob investigação |
| Evidências de incidentes | Armazenamento imutável, conforme a política |
| Resultado | Redução esperada de 31% do custo de ingestão com a mesma capacidade de detecção das técnicas priorizadas |

## 8. Casos de uso corporativos

- Política de retenção por tipo de dado, aprovada pelo jurídico e pelo encarregado.
- Revisão trimestral de custos por tabela e por dono, com decisões registradas.
- Alertas de crescimento anormal de ingestão.

## 9. Normas e frameworks relevantes

- NIST SP 800-92; NIST SP 800-53 Rev. 5 (AU-4, AU-9, AU-11); CIS Controls v8 (controle 8)
- ISO/IEC 27002:2022 (8.15); ISO/IEC 27701 (privacidade); LGPD
- Regulação setorial de retenção de registros (confirmar os textos vigentes)

## 10. Checklist operacional: retenção, custos e governança

- [ ] Camadas e retenções definidas por tipo de dado, com base legal e necessidade de investigação
- [ ] Revisão mensal de volume e custo por tabela e por dono
- [ ] Filtragem, camadas econômicas e compromissos de capacidade avaliados
- [ ] Alertas de crescimento anormal de ingestão
- [ ] Privacidade e minimização aplicadas, com avaliação do encarregado
- [ ] Acesso por função e por tabela; auditoria das ações dos analistas
- [ ] Residência dos dados documentada
- [ ] Revisão trimestral

## 11. Referências

- Microsoft. Camadas de tabelas do Log Analytics, retenção e *data lake* do Microsoft Sentinel (versões vigentes).
- NIST. SP 800-92.
- Pastas 02, 05, 17 e 26 deste repositório.
