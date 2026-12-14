# Ciclo de Operação do SOC

> **Objetivo pedagógico:** descrever o **ciclo de operação** de um SOC, do monitoramento à melhoria contínua, identificar os **pontos de transferência** (*handoffs*) entre etapas e equipes, e relacionar cada etapa aos produtos, às métricas e às pastas do repositório.

## 1. Visão geral do ciclo

```mermaid
flowchart LR
    A["1. Coletar e monitorar telemetria"] --> B["2. Detectar: regras, análises e inteligência"]
    B --> C["3. Triar: validar, enriquecer e classificar"]
    C --> D{"Incidente confirmado?"}
    D -- "Não" --> E["Encerrar como falso positivo ou evento benigno e ajustar a detecção"]
    D -- "Sim" --> F["4. Responder: conter, investigar e escalar"]
    F --> G["5. Recuperar e comunicar"]
    G --> H["6. Aprender: lições, novas detecções e melhorias"]
    E --> H
    H --> B
```

## 2. Etapas

| Etapa | Objetivo | Atividades principais | Produtos | Pastas |
|---|---|---|---|---|
| **1. Coletar e monitorar** | Ter visibilidade confiável | Integrar e monitorar a saúde das fontes; normalizar dados | Inventário de fontes e painel de cobertura | 05 e 06 |
| **2. Detectar** | Identificar atividade suspeita ou maliciosa | Regras, análises de comportamento, inteligência e caça | Alertas e detecções versionadas | 07, 08, 18 e 19 |
| **3. Triar** | Decidir rapidamente se há um incidente | Validar, enriquecer, correlacionar e classificar | Decisão e caso documentado | 09 e 10 |
| **4. Responder** | Limitar o impacto | Contenção, coleta de evidências, análise e escalonamento | Ações de contenção e incidente aberto | 11 a 17 |
| **5. Recuperar e comunicar** | Restaurar a operação e informar as partes | Apoio à erradicação e à recuperação; comunicação | Relatório e comunicações | 11 e 25 |
| **6. Aprender** | Melhorar o SOC | Revisão pós-incidente, ajuste de regras e playbooks | Ações de melhoria e novas detecções | 26 e 27 |

## 3. Pontos de transferência (*handoffs*)

| Transferência | Quem para quem | Riscos | Controles |
|---|---|---|---|
| Alerta para analista | SIEM ou SOAR para L1 | Alertas perdidos ou atrasados | Fila monitorada, alertas de fila parada e metas de MTTA |
| L1 para L2 | Triagem para investigação | Perda de contexto | Caso com resumo, evidências e ações já realizadas (pasta 09) |
| SOC para CSIRT | Incidente confirmado para coordenação | Demora e duplicação | Critérios de escalonamento e contato de plantão (pasta 11) |
| SOC para TI | Solicitação de contenção ou correção | Falta de resposta | Acordo de nível operacional, canal de emergência |
| Turno para turno | Equipe que sai para a que entra | Perda de informações sobre casos abertos | Passagem estruturada (pasta 04) |
| SOC para jurídico e comunicação | Incidentes com impacto legal | Prazos regulatórios | Matriz de comunicação e *checklist* (pasta 11) |
| SOC para engenharia de detecção | Lições e falsos positivos | Aprendizado perdido | Fluxo de pedidos de ajuste (pasta 08) |

## 4. Fluxo de vida de um alerta

| Estado | Descrição | Tempo de referência |
|---|---|---|
| **Gerado** | O SIEM ou outra ferramenta cria o alerta | Marca o início do MTTA |
| **Reconhecido** | O analista assume o alerta | Fim do MTTA |
| **Em análise** | Validação e enriquecimento | Parte do tempo de triagem |
| **Classificado** | Falso positivo, verdadeiro positivo benigno ou incidente | Decisão registrada com justificativa |
| **Escalado** | Transferido para nível ou equipe adequada | Registro de hora e de destinatário |
| **Contido** | Ações de contenção efetuadas | Fim do MTTC |
| **Resolvido e encerrado** | Incidente tratado, lições registradas | Fim do tempo de resolução |

Cada transição deve ser registrada no sistema de casos, com autor e carimbo de tempo, para permitir medição e auditoria.

## 5. Resultados possíveis de um alerta

| Resultado | Definição | Ação |
|---|---|---|
| **Verdadeiro positivo** | Atividade realmente maliciosa ou violadora | Abrir incidente e responder |
| **Verdadeiro positivo benigno** | Atividade detectada corretamente, mas autorizada ou esperada (por exemplo, teste de intrusão) | Documentar e, se recorrente, ajustar a regra |
| **Falso positivo** | A regra disparou sem que houvesse atividade relevante | Ajustar a regra ou o contexto |
| **Indeterminado** | Dados insuficientes | Registrar a lacuna, escalar ou solicitar coleta |

## 6. Ritmo de operação

| Cadência | Atividade |
|---|---|
| Contínua | Monitoramento, triagem e resposta |
| A cada turno | Passagem de turno, revisão da fila e dos casos abertos |
| Diária | Revisão de incidentes das últimas 24 horas e de alertas de fila parada |
| Semanal | Revisão de falsos positivos, ajustes de regras e painel de cobertura |
| Mensal | Relatório operacional, revisão de métricas e de casos |
| Trimestral | Revisão de tendências, de playbooks e de capacidade; relatório executivo |
| Semestral ou anual | Exercícios, validação de detecções e revisão do modelo operacional |

## 7. Exemplo prático: ciclo em um incidente de credencial comprometida

| Etapa | O que ocorreu |
|---|---|
| Detectar | Alerta de entrada de risco alto em conta de administrador, a partir de IP novo |
| Triar | O analista L1 correlacionou com autenticação por MFA e com a atividade na nuvem; classificou como verdadeiro positivo; MTTA: 8 minutos |
| Responder | Escalonamento ao L2; revogação de sessões e desabilitação temporária da conta conforme o playbook (pasta 14); contenção em 35 minutos |
| Recuperar e comunicar | Redefinição de credenciais e revisão de atividades; comunicação ao gestor e ao CISO |
| Aprender | Nova detecção para criação de credenciais adicionais; ajuste de política de MFA |

## 8. Casos de uso corporativos

- Mapa do ciclo e das transferências, usado no treinamento de novos analistas.
- Painel de estados dos casos, para identificar gargalos entre etapas.
- Revisão periódica dos pontos de transferência com TI, jurídico e CSIRT.

## 9. Normas e frameworks relevantes

- NIST SP 800-61 Rev. 3 (resposta a incidentes alinhada ao CSF 2.0); NIST CSF 2.0 (Detect, Respond e Recover)
- ISO/IEC 27035 (gestão de incidentes); MITRE ATT&CK (detecções e cobertura)
- FIRST CSIRT Services Framework

## 10. Checklist operacional: ciclo de operação

- [ ] Etapas do ciclo e produtos de cada uma documentados
- [ ] Estados do alerta e do caso definidos, com registro de tempo em cada transição
- [ ] Pontos de transferência com critérios, responsáveis e canais
- [ ] Resultados de alerta padronizados (verdadeiro positivo, benigno, falso positivo e indeterminado)
- [ ] Cadência de revisões definida (turno, diária, semanal, mensal e trimestral)
- [ ] Ciclo de aprendizado ligado à engenharia de detecção e aos playbooks
- [ ] Revisão anual do ciclo

## 11. Referências

- NIST. SP 800-61 Rev. 3.
- ISO/IEC. ISO/IEC 27035.
- Pastas 04, 09, 11, 26 e 27 deste repositório.
