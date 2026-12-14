# Regras Analíticas, Incidentes e Automação

> **Objetivo pedagógico:** conhecer os **tipos de regras analíticas**, configurá-las corretamente (mapeamento de entidades, agrupamento, supressão e detalhes personalizados), definir o **comportamento de incidentes**, usar **regras de automação** e **playbooks** com segurança e organizar o **ciclo de vida** do conteúdo.

> **Nota:** tipos de regra, limites e recursos mudam. **Confirme na documentação vigente** e teste no workspace de laboratório. O desenho de detecções é aprofundado nas pastas 08 e 09; a automação, na pasta 21.

## 1. Tipos de regras analíticas

| Tipo | Descrição | Quando usar |
|---|---|---|
| **Agendada (scheduled)** | Executa uma consulta KQL em intervalos definidos, sobre uma janela de busca | Maioria das detecções |
| **Quase em tempo real (NRT)** | Executa a consulta a cada minuto, sobre o último minuto | Detecções que exigem resposta imediata e consultas simples |
| **Análise de comportamento e anomalias** | Modelos de aprendizado de máquina e de linha de base | Complemento às regras determinísticas |
| **Avançada de ataques em vários estágios (Fusion)** | Correlaciona alertas de várias fontes em incidentes de alta fidelidade | Cenários de ataque de várias etapas |
| **Inteligência de ameaças** | Correlaciona indicadores com os dados | Correspondência de IOCs |
| **Regras de incidentes de produtos Microsoft** | Criam incidentes a partir de alertas de produtos Microsoft | Em geral dispensáveis quando a sincronização de incidentes do Defender XDR está ativa (evitar duplicidade) |

## 2. Configuração de uma regra agendada

| Elemento | Boas práticas |
|---|---|
| **Nome e descrição** | Claros, com o comportamento detectado e o contexto |
| **Severidade e táticas e técnicas** | Severidade por impacto e confiança; mapeamento ao ATT&CK |
| **Consulta** | Eficiente, com filtros de tempo e de tabela logo no início; evitar junções pesadas |
| **Frequência e janela** | Janela maior ou igual à frequência (com sobreposição para cobrir atrasos); frequência compatível com o risco |
| **Limite de alertas** | Número mínimo de resultados para gerar alerta |
| **Mapeamento de entidades** | Contas, hosts, IPs, URLs, arquivos e processos, para investigação e agrupamento |
| **Detalhes personalizados** | Campos da consulta exibidos no alerta (por exemplo, ativo crítico e aplicação) |
| **Agrupamento de eventos** | Um alerta por consulta ou um por evento, conforme o caso |
| **Configuração de incidentes** | Criar incidentes, agrupar alertas por entidades e reabrir incidentes fechados |
| **Supressão** | Evitar alertas repetidos do mesmo padrão, com cuidado para não esconder ataques |
| **Resposta automática** | Regras de automação e playbooks associados |
| **Dono e revisão** | Responsável pela regra e data de revisão |

### Exemplo de regra agendada (consulta e configuração conceitual)

```kusto
// Entradas bem-sucedidas com risco alto, em contas que não são de serviço aprovadas (lista de exceção controlada)
let ContasAprovadas = _GetWatchlist('ContasDeServicoAprovadas') | project UserPrincipalName = tostring(SearchKey);
SigninLogs
| where TimeGenerated > ago(1h)
| where ResultType == 0
| where RiskLevelDuringSignIn == "high"
| where UserPrincipalName !in (ContasAprovadas)
| project TimeGenerated, UserPrincipalName, IPAddress, AppDisplayName, Location, RiskLevelDuringSignIn
```

| Campo da regra | Valor sugerido |
|---|---|
| Frequência e janela | A cada 15 minutos, janela de 1 hora |
| Limite de alertas | Maior que 0 |
| Entidades | Conta (`UserPrincipalName`) e IP (`IPAddress`) |
| Agrupamento | Agrupar alertas por conta, janela de 24 horas |
| Severidade | Alta |
| Técnicas | T1078 (contas válidas) |

## 3. Comportamento dos incidentes

| Configuração | Efeito | Recomendação |
|---|---|---|
| **Criar incidentes a partir de alertas** | Cada alerta (ou grupo) vira um incidente | Habilitar em regras de detecção; desabilitar em regras apenas informativas |
| **Agrupar alertas por entidades** | Alertas da mesma conta ou do mesmo host vão para o mesmo incidente | Reduz fragmentação e duplicidade |
| **Reabrir incidentes fechados** | Novos alertas reabrem o incidente | Use com critério: pode reabrir indevidamente |
| **Severidade e título dinâmicos** | Podem ser ajustados com campos da consulta | Priorização por ativo crítico |
| **Tarefas do incidente** | Lista de passos para o analista | Padroniza a investigação (pasta 10) |

## 4. Regras de automação

As **regras de automação** executam ações simples e consistentes quando incidentes ou alertas são criados ou atualizados, e acionam playbooks.

| Elemento | Opções |
|---|---|
| **Gatilho** | Incidente criado, incidente atualizado ou alerta criado |
| **Condições** | Nome da regra, severidade, entidades, etiquetas, produto de origem e outros |
| **Ações** | Alterar o status, a severidade e o proprietário; adicionar etiquetas, tarefas e comentários; executar um playbook |
| **Ordem** | Ordem de execução entre regras |
| **Expiração** | Data para desativar regras temporárias (por exemplo, janelas de manutenção) |

### Usos recomendados

| Uso | Exemplo |
|---|---|
| Atribuição por tipo | Incidentes de identidade vão para a fila de identidade |
| Etiquetagem | Marcar incidentes de ativos críticos |
| Tarefas padrão | Adicionar a lista de tarefas do playbook do tipo de incidente |
| Janelas de manutenção | Suprimir temporariamente alertas de sistemas em manutenção, com **expiração** |
| Fechamento de benignos conhecidos | Somente com condições estritas, **nunca** para alta severidade, com revisão por amostragem (pasta 02, arquivo 6) |
| Enriquecimento | Acionar playbooks que consultam reputação e contexto |

## 5. Playbooks (Azure Logic Apps)

| Tema | Prática |
|---|---|
| **Gatilhos** | Por incidente, por alerta ou por entidade (acionamento manual no contexto) |
| **Identidade do playbook** | Identidade gerenciada, com permissões mínimas nos recursos que ele altera |
| **Permissões do Sentinel** | A conta de serviço do Sentinel precisa de permissão (função de colaborador de automação) no grupo de recursos para executar playbooks automaticamente |
| **Conexões** | Evitar conexões com credenciais pessoais; usar identidades de serviço |
| **Aprovações** | Ações impactantes (desabilitar contas privilegiadas e isolar servidores críticos) exigem aprovação (pasta 02, arquivo 5) |
| **Tratamento de erros** | Novas tentativas, alertas de falha e registro das execuções |
| **Idempotência** | Executar duas vezes não deve causar dano |
| **Segredos** | Armazenar em cofre; não em parâmetros visíveis |
| **Versionamento** | Definições em repositório e implantação controlada |

### Classes de playbooks

| Classe | Exemplos | Risco |
|---|---|---|
| **Enriquecimento** | Reputação de IP, histórico do usuário e consulta de inventário | Baixo |
| **Notificação e coordenação** | Mensagem ao canal, abertura de chamado e comunicação ao gestor | Baixo |
| **Contenção de baixo risco** | Revogar sessões de usuário comum, remover e-mail malicioso | Médio |
| **Contenção de alto impacto** | Isolar servidores, desabilitar contas privilegiadas | Alto: exige aprovação |

## 6. Ciclo de vida do conteúdo de detecção

```mermaid
flowchart LR
    A["Ideia ou lacuna (ATT&CK, incidente ou inteligência)"] --> B["Desenvolvimento e teste em laboratório"]
    B --> C["Revisão por pares e aprovação"]
    C --> D["Implantação controlada (repositório e pipeline)"]
    D --> E["Operação e monitoramento de qualidade"]
    E --> F["Ajuste, revisão periódica ou desativação"]
    F --> B
```

| Etapa | Evidência |
|---|---|
| Desenvolvimento | Consulta, casos de teste e resultados históricos |
| Revisão | Comentários do revisor e aprovação registrada |
| Implantação | Commit e execução do pipeline |
| Operação | Métricas da regra: volume, taxa de ruído e tempo de execução |
| Revisão periódica | Revisão trimestral das regras ruidosas e semestral das críticas |

## 7. Qualidade das regras: consultas de acompanhamento

```kusto
// Incidentes por regra (título), com taxa de ruído nos últimos 30 dias
SecurityIncident
| where TimeGenerated > ago(30d)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status == "Closed"
| summarize Incidentes = count(),
            Ruido = countif(Classification in ("FalsePositive", "BenignPositive")),
            VerdadeirosPositivos = countif(Classification == "TruePositive")
        by Title
| extend TaxaRuidoPct = round(100.0 * Ruido / Incidentes, 1)
| order by Incidentes desc
```

## 8. Exemplo prático: configuração de uma regra e de uma automação

| Item | Configuração |
|---|---|
| Regra | "Entrada de risco alto em conta não isenta" (arquivo acima): frequência de 15 minutos, entidades mapeadas e agrupamento por conta |
| Incidente | Criado com severidade alta; tarefas do playbook de conta comprometida adicionadas |
| Automação 1 | Atribuir à fila de identidade e etiquetar `identidade` |
| Automação 2 | Se a conta for de executivo (lista de ativos críticos), notificar o plantão e etiquetar `critico-para-negocio` |
| Playbook de enriquecimento | Consultar histórico de entradas e reputação do IP e comentar no incidente |
| Contenção | Revogação de sessões por playbook após a aprovação do analista L2 |

## 9. Casos de uso corporativos

- Padrões de configuração de regras (mapeamento de entidades, agrupamento e dono).
- Biblioteca de regras de automação e de playbooks, com classes de risco.
- Revisão trimestral das regras ruidosas e das automações.

## 10. Normas e frameworks relevantes

- MITRE ATT&CK; NIST SP 800-61 Rev. 3; NIST SP 800-53 Rev. 5 (SI-4 e IR-4)
- Documentação do Microsoft Sentinel (regras analíticas, incidentes, automação e playbooks)

## 11. Checklist operacional: regras, incidentes e automação

- [ ] Tipos de regra adequados; consultas eficientes e testadas
- [ ] Entidades mapeadas, agrupamento de alertas e detalhes personalizados configurados
- [ ] Comportamento de incidentes definido; sem duplicidade com o Defender XDR
- [ ] Regras de automação com condições estritas, ordem e expiração quando temporárias
- [ ] Playbooks com identidade gerenciada, privilégio mínimo, aprovação para ações impactantes e tratamento de erros
- [ ] Ciclo de vida do conteúdo: revisão, implantação controlada e revisão periódica
- [ ] Métricas de qualidade por regra revisadas semanalmente

## 12. Referências

- Microsoft. Documentação do Microsoft Sentinel (versões vigentes).
- MITRE. ATT&CK.
- Pastas 02, 08, 09 e 21 deste repositório.
