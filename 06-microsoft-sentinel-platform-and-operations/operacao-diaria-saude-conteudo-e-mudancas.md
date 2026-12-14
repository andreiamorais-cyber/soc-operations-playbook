# Operação Diária, Saúde, Conteúdo e Mudanças

> **Objetivo pedagógico:** definir as **rotinas operacionais** da plataforma (diárias, semanais e mensais), monitorar a **saúde** de conectores, regras e automações, gerir **conteúdo** (hub e repositórios), controlar as **mudanças** e preparar a **resiliência** e a **recuperação** da plataforma.

> **Nota:** tabelas de saúde e recursos de conteúdo e de resiliência mudam. **Confirme na documentação vigente** e habilite o monitoramento de saúde e de auditoria no workspace.

## 1. Rotinas operacionais da plataforma

| Frequência | Atividade | Responsável |
|---|---|---|
| **Diária (início de turno)** | Verificar fontes sem dados, falhas de conectores, regras com falha e playbooks com erro | Líder de turno e plataforma |
| **Diária** | Revisar incidentes altos sem atualização e a fila envelhecida | Líder de turno |
| **Semanal** | Comitê de ajuste de detecções: regras ruidosas, exceções e pedidos de mudança | Engenharia de detecção |
| **Semanal** | Revisar volume e crescimento de ingestão por tabela | Plataforma |
| **Mensal** | Revisar custos, atualizações do hub de conteúdo e novas versões de conectores | Plataforma e gestão |
| **Mensal** | Revisar listas de exceção vencidas e permissões de automações | Engenharia e segurança |
| **Trimestral** | Revisão de acessos, de regras críticas e de cobertura ATT&CK | Gestão e engenharia |
| **Semestral** | Teste de recuperação e de continuidade da plataforma | Plataforma |

## 2. Monitoramento de saúde

O Sentinel oferece tabelas de **saúde** e de **auditoria** (por exemplo, `SentinelHealth` e `SentinelAudit`), que precisam ser **habilitadas** nas configurações da plataforma.

### 2.1 Falhas de regras analíticas e de conectores

```kusto
// Execuções com falha ou parciais de regras analíticas e de conectores nas últimas 24 horas
SentinelHealth
| where TimeGenerated > ago(1d)
| where Status != "Success"
| summarize Falhas = count(), UltimaFalha = max(TimeGenerated), Amostra = take_any(Description)
    by SentinelResourceType, SentinelResourceName, OperationName
| order by Falhas desc
```

### 2.2 Falhas de playbooks (execuções de automação)

```kusto
// Execuções de regras de automação com falha (para investigar permissões e erros de playbooks)
SentinelHealth
| where TimeGenerated > ago(1d)
| where SentinelResourceType == "Automation rule"
| where Status != "Success"
| project TimeGenerated, SentinelResourceName, OperationName, Status, Description
| order by TimeGenerated desc
```

### 2.3 Alterações de configuração (auditoria)

```kusto
// Alterações recentes em regras e configurações (auditoria do Sentinel)
SentinelAudit
| where TimeGenerated > ago(7d)
| project TimeGenerated, SentinelResourceType, SentinelResourceName, OperationName, Status, Description
| order by TimeGenerated desc
```

Os nomes de campos e de valores podem variar: valide no seu workspace. Complemente com o registro de atividades do Azure para saber **quem** alterou recursos.

### 2.4 Regras que mais consomem tempo ou geram mais alertas

```kusto
// Regras com maior número de incidentes e maior taxa de ruído (priorização do ajuste)
SecurityIncident
| where TimeGenerated > ago(30d)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| summarize Incidentes = count(),
            Ruido = countif(Classification in ("FalsePositive", "BenignPositive"))
        by Title
| extend TaxaRuidoPct = round(100.0 * Ruido / Incidentes, 1)
| where Incidentes > 50
| order by TaxaRuidoPct desc
```

## 3. Gestão do conteúdo

| Fonte de conteúdo | Uso | Cuidados |
|---|---|---|
| **Hub de conteúdo (soluções)** | Instalar conectores, regras, workbooks e playbooks prontos | Revisar a consulta, os dados necessários e o ruído **antes** de ativar; as atualizações podem sobrescrever personalizações |
| **Conteúdo próprio** | Regras e automações do SOC | Versionado em repositório |
| **Repositórios (integração com Git)** | Implantar conteúdo a partir de GitHub ou de Azure DevOps | Pipeline com revisão, validação e implantação controlada |
| **Comunidade e fornecedores** | Regras compartilhadas | Avaliar e testar antes de usar |

### Fluxo de conteúdo como código

```mermaid
flowchart LR
    A["Branch: alteração de regra, automação ou workbook"] --> B["Validação automática: sintaxe KQL e metadados"]
    B --> C["Revisão por pares"]
    C --> D["Teste em workspace de laboratório"]
    D --> E["Merge e implantação em produção por pipeline"]
    E --> F["Monitoramento: ruído, falhas e desempenho"]
    F --> A
```

Cada alteração exige: **dono, justificativa, teste e plano de reversão**. A engenharia de detecção como código é aprofundada na pasta 08.

## 4. Gestão de mudanças da plataforma

| Tipo de mudança | Exemplo | Controle |
|---|---|---|
| **Padrão** | Ajuste de uma regra ruidosa | Pull request e revisão |
| **Normal** | Novo conector ou nova automação | Avaliação de impacto, teste e aprovação |
| **Emergencial** | Correção urgente por incidente | Aprovação do plantão e revisão posterior |
| **Mudanças de acesso** | Novas funções e permissões | Solicitação aprovada e registro |
| **Mudanças de custo e retenção** | Alterar camadas e retenções | Aprovação do gestor e do jurídico, quando aplicável (pasta 05) |

Registre cada mudança com **data, autor, motivo, teste e resultado**, e correlacione incidentes de plataforma com as mudanças recentes.

## 5. Resiliência e recuperação da plataforma

| Cenário | Ação |
|---|---|
| **Perda de configuração (exclusão acidental de regras)** | Restaurar a partir do repositório; exportar a configuração periodicamente |
| **Falha de região ou do serviço** | Procedimento alternativo (runbook de falha do SIEM, pasta 04); considerar opções de resiliência de workspace (confirmar a disponibilidade) |
| **Comprometimento de contas administrativas** | Contas de emergência, revogação, revisão de regras e automações alteradas |
| **Perda de dados** | Retenções, arquivo e exportação para armazenamento imutável de dados críticos |
| **Falha do conteúdo implantado** | Reversão pelo repositório |
| **Testes** | Exercício semestral de restauração a partir do repositório e simulação de falha |

### Inventário de regras ativas e desativadas (exportação por API ou por CLI; leitura)

```bash
# Listar regras analíticas do workspace (requer a extensão "sentinel" da CLI do Azure) — somente leitura, identificadores fictícios
az sentinel alert-rule list --resource-group rg-seguranca --workspace-name ws-sentinel-brasil \
  --query "[].{nome:displayName, tipo:kind, habilitada:enabled}" --output table
```

## 6. Análise de saúde em DuckDB (dados sintéticos)

`regras_saude.csv` (fictício):

```
regra,execucoes_7d,falhas_7d,motivo_da_ultima_falha,habilitada
Entrada de risco alto,672,0,,sim
Regras de caixa de entrada suspeitas,672,3,tempo limite da consulta,sim
Criacao de credencial em nuvem,168,0,,sim
Execucao de script suspeito,2016,640,limite de resultados,sim
Varredura externa,168,168,tabela inexistente,nao
```

```sql
-- Taxa de falha por regra e priorização da correção
SELECT regra, habilitada, execucoes_7d, falhas_7d,
       round(100.0 * falhas_7d / execucoes_7d, 1) AS taxa_falha_pct,
       motivo_da_ultima_falha
FROM read_csv_auto('regras_saude.csv')
WHERE falhas_7d > 0
ORDER BY taxa_falha_pct DESC;
```

Regras com **falhas recorrentes** não detectam nada, mas parecem "ativas": trate como incidente operacional (pasta 02).

## 7. Exemplo prático: reunião mensal de plataforma

| Item | Pauta |
|---|---|
| Saúde | 2 regras com falhas, 1 conector com latência alta, 0 playbooks com erro |
| Conteúdo | 6 atualizações do hub revisadas; 2 aprovadas; 1 adiada por conflito com regra própria |
| Custos | Crescimento de 6% no mês; duas tabelas movidas para a camada econômica |
| Mudanças | 14 mudanças padrão, 2 normais e 0 emergenciais |
| Acessos | 3 atribuições revisadas; 1 usuário removido |
| Ações | Corrigir regra com tempo limite; documentar o novo conector; testar restauração |

## 8. Casos de uso corporativos

- Calendário operacional da plataforma, com responsáveis.
- Pipeline de conteúdo como código com testes e reversão.
- Revisão semestral de continuidade e de recuperação.

## 9. Normas e frameworks relevantes

- NIST SP 800-53 Rev. 5 (CM-3, CM-5, CP-2 e AU-6); ISO/IEC 27002:2022 (8.9, 8.32 e 8.14); ITIL (gestão de mudanças, como referência)
- MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center

## 10. Checklist operacional: operação

- [ ] Rotinas diárias, semanais, mensais, trimestrais e semestrais definidas, com responsáveis
- [ ] Monitoramento de saúde e de auditoria habilitado, com alertas
- [ ] Hub de conteúdo gerido com revisão antes da ativação
- [ ] Conteúdo como código com validação, revisão, teste e reversão
- [ ] Gestão de mudanças com registro e correlação com incidentes de plataforma
- [ ] Resiliência: configuração exportada, runbooks e testes semestrais
- [ ] Revisão mensal de custos, de acessos e de regras com falhas

## 11. Referências

- Microsoft. Monitoramento de saúde e auditoria do Microsoft Sentinel; hub de conteúdo; repositórios (versões vigentes).
- NIST. SP 800-53 Rev. 5.
- Pastas 02, 04, 05 e 08 deste repositório.
