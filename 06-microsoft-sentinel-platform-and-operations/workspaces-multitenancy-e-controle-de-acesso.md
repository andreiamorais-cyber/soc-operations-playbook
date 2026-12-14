# Workspaces, Multitenancy e Controle de Acesso

> **Objetivo pedagógico:** decidir o **desenho de workspaces** (um ou vários), conceder **acesso com privilégio mínimo** por função, por tabela e por recurso, atender cenários de **múltiplos locatários** (grupos empresariais e MSSP) e **auditar** as permissões da plataforma.

> **Nota:** funções, recursos de multitenancy e limites mudam. **Confirme na documentação vigente.** Os comandos são de leitura, com identificadores fictícios.

## 1. Um workspace ou vários

| Critério | Favorece um workspace | Favorece vários workspaces |
|---|---|---|
| **Residência de dados** | Um único requisito regional | Requisitos legais distintos por região ou país |
| **Propriedade e gestão** | Um SOC central | Unidades com equipes de segurança independentes |
| **Custo** | Aproveita compromissos de capacidade e simplifica a gestão | Cobranças separadas por unidade, quando necessário |
| **Controle de acesso** | Funções e acesso por tabela suficientes | Isolamento forte entre unidades ou clientes |
| **Correlação** | Detecção e investigação em todos os dados | Consultas entre workspaces (mais lentas e limitadas) |
| **Operação** | Menor sobrecarga | Mais gestão de conteúdo e de conectores |
| **Retenção** | Política uniforme | Políticas distintas por unidade |

**Regra prática:** comece com **um workspace central** por região regulatória e só divida com motivo claro (residência, propriedade, isolamento ou regulação), porque cada workspace adicional multiplica a gestão de conteúdo.

### Consultas entre workspaces

```kusto
// Consulta que une dados de dois workspaces (nomes fictícios); use com moderação, pelo custo de desempenho
union
    workspace("ws-sentinel-brasil").SigninLogs,
    workspace("ws-sentinel-filial").SigninLogs
| where TimeGenerated > ago(1h)
| where ResultType != 0
| summarize Falhas = count() by UserPrincipalName
| top 10 by Falhas desc
```

## 2. Funções do Microsoft Sentinel (controle de acesso por papel)

| Função | Permissões (resumo) | Quem |
|---|---|---|
| **Microsoft Sentinel Reader** | Ler dados, incidentes, workbooks e regras | Auditores, gestores e analistas em formação |
| **Microsoft Sentinel Responder** | Reader mais gerenciar incidentes (atribuir, comentar e alterar status) | Analistas L1 e L2 |
| **Microsoft Sentinel Contributor** | Responder mais criar e editar regras, workbooks e listas | Engenheiros de detecção |
| **Microsoft Sentinel Automation Contributor** | Permite que o Sentinel use playbooks (atribuída à conta de serviço do Sentinel) | Conta de serviço do Sentinel |
| **Microsoft Sentinel Playbook Operator** | Executar playbooks manualmente | Analistas autorizados |
| **Logic App Contributor** | Criar e editar playbooks (Logic Apps) | Engenheiros de automação |
| **Log Analytics Reader e Contributor** | Acesso às consultas e à configuração do workspace | Conforme a necessidade |
| **Funções de administração do Azure** (Owner e outras) | Controle total do recurso | Número mínimo, com PIM |

Atribua as funções ao **menor escopo possível** (workspace ou grupo de recursos) e por **grupos** (pasta 03).

## 3. Acesso por tabela e por recurso

| Mecanismo | Descrição | Uso |
|---|---|---|
| **RBAC por tabela** | Permissões de leitura em tabelas específicas do workspace | Restringir tabelas sensíveis (por exemplo, dados de RH ou de saúde) |
| **Contexto de recurso** | O acesso aos logs segue as permissões sobre o recurso de origem | Equipes de aplicações acessam apenas seus recursos |
| **Funções personalizadas** | Funções com ações específicas | Necessidades que as funções padrão não cobrem |
| **Workspaces separados** | Isolamento total | Unidades com requisitos legais ou de confidencialidade |
| **Acesso por finalidade** | Fluxo restrito para investigações sobre pessoas | Pasta 17 |

## 4. Multitenancy e provedores de serviços gerenciados

| Cenário | Abordagem |
|---|---|
| **Grupo com vários locatários do Microsoft Entra** | Gestão multilocatário (Azure Lighthouse e visualização unificada do portal), com delegação de acesso por função |
| **MSSP e MDR** | Delegação com **Azure Lighthouse**, funções mínimas e prazo; fornecedor trabalha no workspace do cliente ou em um workspace próprio |
| **Gerenciador de workspaces do Sentinel** | Conteúdo centralizado (regras e automações) distribuído a workspaces filhos (confirmar a disponibilidade) |
| **Conteúdo como código** | Repositórios implantam o mesmo conteúdo em vários workspaces |
| **Governança** | Contrato, registro de acessos e revisão trimestral dos acessos delegados |

## 5. Acessos privilegiados e contas de serviço

| Tema | Prática |
|---|---|
| **Administradores** | Poucos, com acesso privilegiado sob demanda (PIM) e MFA resistente a phishing (pasta 03) |
| **Conectores e automações** | Identidades gerenciadas ou entidades de serviço com privilégio mínimo; sem segredos de longa duração quando possível |
| **Playbooks com ações de resposta** | Permissões limitadas ao necessário (por exemplo, revogar sessões, mas não excluir usuários) |
| **Contas de emergência** | Procedimento e alerta de uso |
| **Registro** | Atividade administrativa e consultas registradas e monitoradas |
| **Revisões de acesso** | Trimestrais para funções do Sentinel e do workspace |

## 6. Auditoria de permissões

### Comando de leitura (CLI do Azure)

```bash
# Atribuições de funções no escopo do workspace, inclusive herdadas — somente leitura (identificadores fictícios)
az role assignment list \
  --scope /subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-seguranca/providers/Microsoft.OperationalInsights/workspaces/ws-sentinel-brasil \
  --include-inherited \
  --query "[].{principal:principalName, tipo:principalType, funcao:roleDefinitionName, escopo:scope}" \
  --output table
```

### Análise das atribuições em DuckDB (dados sintéticos)

`atribuicoes.csv` (fictício; exportado do comando acima):

```
principal,tipo,funcao,escopo
grp-soc-l1,Group,Microsoft Sentinel Responder,workspace
grp-soc-l2,Group,Microsoft Sentinel Responder,workspace
grp-deteccao,Group,Microsoft Sentinel Contributor,workspace
usuario.a@exemplo.org,User,Owner,assinatura
usuario.b@exemplo.org,User,Microsoft Sentinel Contributor,workspace
sp-conector-aws,ServicePrincipal,Contributor,assinatura
grp-auditoria,Group,Microsoft Sentinel Reader,workspace
```

```sql
-- Atribuições diretas a usuários e funções muito amplas (candidatas a revisão)
SELECT principal, tipo, funcao, escopo
FROM read_csv_auto('atribuicoes.csv')
WHERE tipo = 'User'
   OR funcao IN ('Owner', 'Contributor')
ORDER BY funcao, principal;

-- Distribuição das funções por tipo de principal
SELECT funcao, tipo, count(*) AS atribuicoes
FROM read_csv_auto('atribuicoes.csv')
GROUP BY funcao, tipo
ORDER BY atribuicoes DESC;
```

O resultado destaca **Owner** e **Contributor** amplos e atribuições a **usuários individuais**, que devem migrar para grupos, funções mais restritas e escopos menores.

## 7. Exemplo prático: modelo de acesso de um SOC médio

| Papel | Função no Sentinel | Escopo | Observações |
|---|---|---|---|
| Analistas L1 e L2 | Responder | Workspace | Via grupos |
| Engenharia de detecção | Contributor | Workspace de produção; em laboratório, mais amplo | Mudanças via pipeline |
| Engenharia de automação | Logic App Contributor e Playbook Operator | Grupo de recursos dos playbooks | Revisão de ações |
| Auditoria e risco | Reader | Workspace | Sem acesso às tabelas sensíveis |
| Equipes de aplicações | Acesso no contexto de recurso | Seus recursos | Sem acesso ao SIEM completo |
| Administradores | Owner e Contributor sob demanda | Assinatura e grupo de recursos | PIM e MFA resistente a phishing |
| Fornecedor MDR | Responder delegado | Workspace, com prazo | Registro e revisão trimestral |

## 8. Casos de uso corporativos

- Matriz de acessos aprovada e revisada trimestralmente.
- Processo de concessão temporária a fornecedores, com Lighthouse e prazo.
- Relatório trimestral de atribuições e de atividades administrativas.

## 9. Normas e frameworks relevantes

- NIST SP 800-53 Rev. 5 (AC-2, AC-5 e AC-6); ISO/IEC 27002:2022 (5.15, 5.18, 8.2 e 8.3); CIS Controls v8 (controles 5 e 6)
- LGPD (controle de acesso a dados pessoais nos logs); ISO/IEC 27036 (fornecedores)

## 10. Checklist operacional: workspaces e acesso

- [ ] Decisão de workspaces justificada (residência, propriedade, custo e correlação)
- [ ] Funções do Sentinel por grupos, no menor escopo, e sem atribuições a usuários individuais
- [ ] RBAC por tabela e acesso por contexto de recurso onde necessário
- [ ] Acesso delegado a fornecedores com Lighthouse, prazo e revisão
- [ ] Contas de serviço de conectores e de automações com privilégio mínimo
- [ ] Administradores com PIM e MFA resistente a phishing
- [ ] Revisão trimestral de acessos, com evidências

## 11. Referências

- Microsoft. Funções e permissões do Microsoft Sentinel; Azure Lighthouse; controle de acesso no Log Analytics (versões vigentes).
- NIST. SP 800-53 Rev. 5.
- Pastas 03, 05 e 17 deste repositório.
