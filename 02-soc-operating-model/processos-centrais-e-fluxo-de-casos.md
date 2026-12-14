# Processos Centrais e Fluxo de Casos

> **Objetivo pedagógico:** mapear os **processos centrais** do SOC, definir o **fluxo de vida de um caso** (estados, campos obrigatórios e classificações de encerramento) e relacioná-lo aos incidentes do Microsoft Sentinel, para que os dados sirvam à medição e à melhoria.

> **Nota:** a interface do Microsoft Sentinel está sendo integrada ao portal do Microsoft Defender, e nomes de campos e de telas podem mudar. **Confirme na documentação vigente.**

## 1. Processos centrais

| Processo | Objetivo | Entradas | Saídas |
|---|---|---|---|
| **Gestão de alertas** | Receber, priorizar e tratar alertas | Alertas de SIEM, EDR e outras fontes | Alertas classificados e incidentes |
| **Gestão de incidentes** | Conter, investigar, recuperar e aprender | Incidentes confirmados | Incidentes resolvidos e relatórios |
| **Gestão de mudanças de detecção** | Alterar regras e automações com controle | Pedidos de ajuste, novas ameaças | Regras versionadas e testadas |
| **Gestão de problemas de detecção** | Tratar causas recorrentes de ruído ou de falhas | Falsos positivos, lacunas e incidentes perdidos | Correções e novas detecções |
| **Gestão de conhecimento** | Manter runbooks, lições e artigos | Incidentes e revisões | Base de conhecimento (pasta 28) |
| **Integração de fontes** | Incluir e manter fontes de log | Solicitações e inventário | Fontes saudáveis (pasta 05) |
| **Gestão de acessos do SOC** | Controlar acessos às ferramentas | Pedidos e revisões | Acessos mínimos e registrados |
| **Gestão de exceções** | Controlar listas de exclusão e supressões | Pedidos justificados | Exceções com dono e prazo |
| **Melhoria contínua** | Aprender e ajustar | Métricas e revisões | Iniciativas (pasta 27) |

## 2. Estados de um caso

```mermaid
stateDiagram-v2
    [*] --> Novo
    Novo --> EmAnalise: Analista assume
    EmAnalise --> Escalado: Escalonamento
    Escalado --> EmAnalise: Retorno com contexto
    EmAnalise --> Contido: Contencao efetuada
    Contido --> Resolvido: Erradicacao e recuperacao
    EmAnalise --> Encerrado: Falso positivo ou benigno
    Resolvido --> Encerrado: Revisao concluida
    Encerrado --> [*]
```

| Estado | Descrição | Registro obrigatório |
|---|---|---|
| **Novo** | Incidente criado e ainda não tratado | Hora de criação (início do MTTA) |
| **Em análise** | Um analista assumiu o caso | Proprietário e hora do primeiro tratamento (fim do MTTA) |
| **Escalado** | Transferido a outro nível ou equipe | Destino, motivo e resumo do que foi feito |
| **Contido** | Ações de contenção realizadas | Hora e ações (fim do MTTC) |
| **Resolvido** | Erradicação e recuperação concluídas | Hora e responsável |
| **Encerrado** | Caso concluído, com classificação | Classificação, justificativa e lições |

## 3. Relação com os incidentes do Microsoft Sentinel

| Conceito | No Sentinel (referência) |
|---|---|
| Status | **Novo**, **Ativo** e **Fechado** |
| Severidade | Informativa, baixa, média e alta |
| Proprietário | Campo de atribuição do incidente |
| Classificação ao fechar | **Verdadeiro positivo** (atividade suspeita), **positivo benigno** (suspeito, mas esperado), **falso positivo** (lógica incorreta do alerta ou dados incorretos) e **indeterminado** |
| Etiquetas | Marcadores para fluxos, campanhas e análises |
| Tarefas | Passos a executar no incidente, úteis para padronizar playbooks |
| Comentários e atividade | Registro de decisões e de evidências |
| Tabelas de consulta | `SecurityIncident` e `SecurityAlert`, para análise de métricas em KQL |

Use os campos de **classificação e justificativa** de forma consistente: eles alimentam o ajuste de regras e as métricas de qualidade.

## 4. Campos mínimos de um caso

| Campo | Finalidade |
|---|---|
| Identificador, título e fonte | Rastreabilidade |
| Severidade e prioridade | Ordem de tratamento (pasta 11) |
| Ativos, usuários e indicadores envolvidos | Contexto e correlação |
| Proprietário e equipe | Responsabilidade |
| Carimbos de tempo (criação, primeiro tratamento, contenção e encerramento) | Medição |
| Técnicas ATT&CK associadas | Cobertura e análise |
| Ações realizadas e evidências | Auditoria e aprendizado |
| Classificação e justificativa de encerramento | Ajuste de detecções |
| Ações de melhoria | Ciclo de aprendizado |
| Dados sensíveis e restrições | Privacidade e acesso |

## 5. Regras de qualidade do registro

| Regra | Descrição |
|---|---|
| Registro no momento da ação | Comentários curtos e objetivos, com hora |
| Classificação obrigatória ao fechar | Sem classificação, o caso não é encerrado |
| Justificativa para falsos positivos | Indicar a causa (dados, lógica da regra ou contexto) |
| Evidências referenciadas | Links e identificadores, e não capturas soltas |
| Dados pessoais minimizados | Registrar o necessário (LGPD) |
| Revisão por amostragem | Percentual de casos revisados por um segundo analista (pasta 28) |

## 6. Consultas de acompanhamento (KQL)

```kusto
// Incidentes fechados dos últimos 30 dias, por classificação (deduplicando as alterações de cada incidente)
SecurityIncident
| where TimeGenerated > ago(30d)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status == "Closed"
| summarize Incidentes = count() by Classification
| order by Incidentes desc
```

```kusto
// Incidentes abertos há mais de 24 horas, por severidade (fila envelhecida)
SecurityIncident
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status != "Closed"
| extend IdadeHoras = datetime_diff('hour', now(), CreatedTime)
| where IdadeHoras > 24
| summarize Abertos = count(), MaiorIdadeHoras = max(IdadeHoras) by Severity
```

A tabela `SecurityIncident` registra **cada alteração** do incidente; por isso a consulta usa `arg_max(TimeGenerated, *)` para obter o estado mais recente.

## 7. Exemplo prático: fluxo de um incidente de phishing

| Etapa | Registro |
|---|---|
| Novo | Alerta de e-mail com URL maliciosa; severidade média; criado às 09:02 |
| Em análise | Analista L1 assume às 09:10; verifica destinatários e cliques |
| Escalado | Dois usuários clicaram: escalonado ao L2 às 09:25 com resumo e indicadores |
| Contido | Mensagem removida das caixas, URL bloqueada e sessões revogadas às 09:50 |
| Resolvido | Redefinição de credenciais e verificação de regras de caixa às 11:30 |
| Encerrado | Classificação: verdadeiro positivo; lição: ajuste da regra de campanhas semelhantes |

## 8. Casos de uso corporativos

- Padronização do fluxo de casos e dos campos em todos os turnos.
- Revisões semanais de classificação para ajuste de regras.
- Dados de casos como base de métricas e de auditoria.

## 9. Normas e frameworks relevantes

- NIST SP 800-61 Rev. 3; ISO/IEC 27035; ITIL (gestão de incidentes e de problemas, como referência)
- MITRE ATT&CK (associação de técnicas); NIST CSF 2.0 (Respond)
- LGPD (minimização de dados em registros de casos)

## 10. Checklist operacional: processos e fluxo

- [ ] Processos centrais mapeados, com donos
- [ ] Estados do caso, campos mínimos e carimbos de tempo definidos
- [ ] Classificação e justificativa obrigatórias ao encerrar
- [ ] Padrão de registro e de evidências, com minimização de dados pessoais
- [ ] Consultas de acompanhamento e painéis da fila
- [ ] Revisão por amostragem dos casos
- [ ] Revisão semestral dos processos

## 11. Referências

- NIST. SP 800-61 Rev. 3.
- ISO/IEC. ISO/IEC 27035.
- Microsoft. Documentação do Microsoft Sentinel (incidentes e tabelas `SecurityIncident` e `SecurityAlert`).
