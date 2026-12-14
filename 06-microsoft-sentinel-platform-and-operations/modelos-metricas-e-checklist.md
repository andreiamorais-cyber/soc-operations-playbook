# Modelos, Métricas e Checklist

> **Objetivo pedagógico:** oferecer **modelos prontos** (inventário de componentes, matriz de acessos, ficha de regra analítica, ficha de playbook e pedido de mudança), definir as **métricas da plataforma** com consultas de exemplo e usar um **checklist** completo.

## 1. Inventário de componentes da plataforma

| Componente | Identificador | Dono | Estado | Última revisão | Observações |
|---|---|---|---|---|---|
| Conector de dados | Entra ID (entradas e auditoria) | Identidade | Ativo | 2026-11 | Categorias habilitadas |
| Conector de dados | Defender XDR (incidentes e tabelas selecionadas) | Segurança | Ativo | 2026-11 | Sem duplicidade de incidentes |
| Regra analítica | Entrada de risco alto | Engenharia de detecção | Ativa | 2026-10 | Revisão trimestral |
| Regra de automação | Atribuição por tipo de incidente | Engenharia de automação | Ativa | 2026-11 | Com ordem e expiração |
| Playbook | Enriquecimento de IP | Engenharia de automação | Ativo | 2026-10 | Identidade gerenciada |
| Workbook | Operação do SOC | Líder de turno | Ativo | 2026-11 | Versão no repositório |
| Watchlist | ContasDeServicoAprovadas | Segurança | Ativa | 2026-11 | Revisão semestral |

## 2. Modelo de matriz de acessos

| Papel | Grupo | Função no Sentinel | Escopo | Acesso privilegiado sob demanda | Revisão |
|---|---|---|---|---|---|
| Analista L1 e L2 | grp-soc-triagem | Responder | Workspace | Não | Trimestral |
| Engenharia de detecção | grp-soc-deteccao | Contributor | Workspace | Não (pipeline para produção) | Trimestral |
| Engenharia de automação | grp-soc-automacao | Playbook Operator e Logic App Contributor | Grupo de recursos | Não | Trimestral |
| Administração da plataforma | grp-plataforma-admin | Owner ou Contributor | Assinatura e grupo de recursos | Sim | Mensal |
| Auditoria | grp-auditoria | Reader | Workspace | Não | Semestral |
| Fornecedor MDR | grp-mdr | Responder delegado | Workspace | Prazo definido | Trimestral |

## 3. Modelo de ficha de regra analítica

| Campo | Conteúdo |
|---|---|
| Identificador e nome | DET-0042, Entrada de risco alto em conta não isenta |
| Objetivo e ameaça | Detectar uso de credenciais comprometidas |
| Técnicas ATT&CK | T1078, T1078.004 |
| Fontes de dados | `SigninLogs`, lista de contas aprovadas |
| Consulta e versão | Referência no repositório e hash |
| Frequência, janela e limiar | 15 minutos, 1 hora, maior que 0 |
| Entidades mapeadas | Conta e IP |
| Severidade e tratamento | Alta; tarefas do playbook de conta comprometida |
| Exceções e justificativas | Lista de contas aprovadas, com dono e revisão |
| Testes e validação | Casos de teste e data da última validação |
| Métricas | Incidentes, taxa de ruído e verdadeiros positivos |
| Dono e revisão | Engenharia de detecção; trimestral |

## 4. Modelo de ficha de playbook

| Campo | Conteúdo |
|---|---|
| Nome e finalidade | Enriquecimento de reputação de IP |
| Gatilho | Incidente criado, com entidade de IP |
| Ações | Consultar reputação, comentar no incidente e adicionar etiqueta |
| Classe de risco | Baixo |
| Identidade e permissões | Identidade gerenciada, leitura de inteligência e escrita de comentários |
| Aprovações | Nenhuma |
| Tratamento de erros | Novas tentativas e comentário de falha |
| Testes | Incidente de teste e resultado |
| Dono e versão | Engenharia de automação; versão no repositório |
| Revisão | Semestral |

## 5. Modelo de pedido de mudança

| Campo | Conteúdo |
|---|---|
| Identificador, data e solicitante | CHG-0187 |
| Descrição e motivo | Ajustar a regra DET-0042 para excluir conta de integração aprovada |
| Tipo | Padrão, normal ou emergencial |
| Impacto e risco | Possível redução de cobertura; mitigação por detecção de comportamento anômalo da conta isenta |
| Teste e resultado | Reexecução sobre 30 dias; sem perda de verdadeiros positivos |
| Plano de reversão | Reverter o commit |
| Aprovação | Engenharia de detecção e líder de turno |
| Implantação e verificação | Pipeline; monitoramento por 7 dias |

## 6. Métricas da plataforma

| Métrica | Definição | Meta ilustrativa |
|---|---|---|
| **Regras saudáveis** | Regras ativas sem falhas recorrentes ÷ regras ativas | Acima de 98% |
| **Tempo para perceber falha de regra ou de conector** | Do início da falha ao alerta operacional | Abaixo de 6 horas |
| **Duplicidade de incidentes** | Incidentes com alerta vinculado a mais de um incidente ÷ incidentes | Abaixo de 3% |
| **Execuções de automação com sucesso** | Execuções bem-sucedidas ÷ execuções | Acima de 97% |
| **Taxa de ruído por regra** | (Falsos positivos + benignos) ÷ incidentes fechados, por regra | Decrescente |
| **Mudanças por pipeline** | Alterações implantadas por pipeline ÷ total de alterações | Acima de 95% |
| **Alterações manuais em produção** | Contagem mensal | Zero (exceto emergenciais registradas) |
| **Atribuições amplas** | Owner e Contributor no workspace (contagem) | Mínimo |
| **Revisão de acessos em dia** | Revisões concluídas ÷ planejadas | 100% |
| **Atualizações do hub revisadas** | Atualizações revisadas no mês ÷ disponíveis | 100% |
| **Crescimento de ingestão** | Variação mensal | Dentro do orçamento |

### Painel de plataforma em DuckDB (dados sintéticos)

`plataforma_mensal.csv` (fictício):

```
mes,regras_ativas,regras_com_falha,execucoes_automacao,execucoes_com_sucesso,alteracoes_total,alteracoes_por_pipeline
2026-10,96,18,820,300,23,0
2026-11,94,3,910,880,31,27
2026-12,94,1,940,918,18,17
```

```sql
-- Indicadores mensais da plataforma
SELECT mes,
       round(100.0 * (regras_ativas - regras_com_falha) / regras_ativas, 1) AS regras_saudaveis_pct,
       round(100.0 * execucoes_com_sucesso / execucoes_automacao, 1) AS automacao_sucesso_pct,
       round(100.0 * alteracoes_por_pipeline / alteracoes_total, 1) AS mudancas_por_pipeline_pct
FROM read_csv_auto('plataforma_mensal.csv')
ORDER BY mes;
```

## 7. Checklist da plataforma Sentinel

**Organização:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 7.1 Arquitetura e acesso

- [ ] Arquitetura, componentes e donos documentados; decisão de workspaces justificada
- [ ] Funções por grupos, no menor escopo; sem usuários individuais com funções amplas
- [ ] Administradores com acesso sob demanda; fornecedores com acesso delegado, prazo e revisão

### 7.2 Detecção e automação

- [ ] Regras com entidades mapeadas, agrupamento, dono e revisão
- [ ] Sem duplicidade de incidentes com o Defender XDR
- [ ] Regras de automação com condições estritas e playbooks com privilégio mínimo e aprovação para ações impactantes

### 7.3 Operação e mudanças

- [ ] Monitoramento de saúde e de auditoria habilitado, com alertas de falha de regras, de conectores e de automações
- [ ] Conteúdo como código, com validação, revisão, teste e reversão
- [ ] Rotinas diárias, semanais, mensais e semestrais cumpridas
- [ ] Testes de recuperação da plataforma e revisão de custos e de acessos

## 8. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem impacto na cobertura de detecção e na resposta, com plano e prazos |
| Não conforme | Regras críticas com falhas sem monitoramento, incidentes duplicados em escala, acessos excessivos sem revisão, automações sem permissões ou mudanças manuais sem controle; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 9. Normas e frameworks relevantes

- NIST SP 800-53 Rev. 5 (AC-6, CM-3, AU-6 e SI-4); ISO/IEC 27002:2022 (8.2, 8.9, 8.15 e 8.32)
- MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center; ISO/IEC 27004 (medição)

## 10. Referências

- Microsoft. Documentação do Microsoft Sentinel (versões vigentes).
- NIST. SP 800-53 Rev. 5.
- Pastas 02, 05, 08 e 27 deste repositório.
