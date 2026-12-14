# Catálogo de Serviços do SOC

> **Objetivo pedagógico:** descrever os **serviços** que um SOC pode oferecer, definir **níveis de serviço** (SLAs e metas operacionais), estabelecer **critérios de entrada** de novas fontes e clientes, e mapear as **interfaces** com outras equipes.

## 1. Por que um catálogo de serviços

O catálogo de serviços torna explícito **o que o SOC entrega**, para quem, com que qualidade e com que dependências. Ele alinha expectativas, orienta a priorização de investimentos e serve de base para métricas e auditorias (pasta 26).

## 2. Serviços típicos de um SOC

| Serviço | Descrição | Entregas |
|---|---|---|
| **Monitoramento e detecção** | Observação contínua da telemetria e geração de alertas | Alertas e casos |
| **Triagem e análise de alertas** | Validação, enriquecimento e classificação | Decisão: falso positivo, evento ou incidente |
| **Resposta inicial a incidentes** | Contenção, coleta de dados e escalonamento | Ações de contenção e incidente aberto |
| **Engenharia de detecção** | Criação, teste e ajuste de regras e casos de uso | Regras versionadas e documentadas (pastas 07 e 08) |
| **Caça a ameaças (*threat hunting*)** | Busca proativa por atividade maliciosa não detectada | Hipóteses, resultados e novas detecções (pasta 19) |
| **Inteligência de ameaças** | Coleta, análise e aplicação de informações sobre ameaças | Indicadores, relatórios e priorização (pasta 18) |
| **Gestão de fontes e telemetria** | Integração, saúde e qualidade das fontes de log | Inventário e painel de cobertura (pasta 05) |
| **Automação e orquestração** | Playbooks automatizados de enriquecimento e resposta | Fluxos SOAR (pasta 20) |
| **Validação de detecções** | Testes (equipe roxa e simulações) | Relatórios de cobertura (pasta 24) |
| **Relatórios e métricas** | Reportes operacionais, táticos e executivos | Painéis e relatórios (pasta 26) |
| **Consultoria e conscientização** | Orientação a equipes e a usuários; relatos de phishing | Orientações e treinamentos |
| **Apoio à forense e à comunicação de incidentes** | Preservação de evidências e apoio jurídico | Pacotes de evidências (pasta 25) |

Os serviços podem ser agrupados em **essenciais** (monitoramento, triagem e resposta inicial), **evolutivos** (engenharia de detecção, caça e inteligência) e **de suporte** (métricas, automação e qualidade).

## 3. Níveis de serviço

| Indicador | Definição | Meta ilustrativa (por severidade) |
|---|---|---|
| **Tempo para reconhecer (MTTA)** | Do alerta ao primeiro tratamento por um analista | Crítica: 15 minutos; alta: 30 minutos; média: 4 horas; baixa: 1 dia útil |
| **Tempo para escalar** | Do reconhecimento à transferência ao nível ou equipe adequada | Crítica: 15 minutos após a confirmação |
| **Tempo para conter (MTTC)** | Da confirmação do incidente à contenção efetiva | Crítica: 1 hora; alta: 4 horas |
| **Cobertura de fontes** | Fontes críticas integradas e saudáveis ÷ fontes críticas | Acima de 95% |
| **Disponibilidade do SOC** | Janela de operação garantida | 24x7 para críticas e altas |
| **Qualidade** | Casos revisados sem desvios relevantes | Acima de 90% |

As metas são **ilustrativas**: calibre-as conforme o risco, a capacidade e o contrato, e defina os tempos com precisão (início e fim de cada medição; pasta 26).

## 4. Critérios de entrada de uma nova fonte de log

| Critério | Pergunta |
|---|---|
| Valor de segurança | Que ameaças ou comportamentos a fonte permite detectar? |
| Criticidade do ativo | O sistema é crítico para o negócio? |
| Qualidade | Os logs têm campos úteis, carimbo de tempo confiável e formato estável? |
| Volume e custo | Qual o volume diário e o custo de ingestão e retenção? |
| Detecções planejadas | Há casos de uso que dependem da fonte? |
| Dono e contato | Quem responde pela fonte? |
| Retenção e privacidade | Qual a retenção necessária e há dados pessoais? |

## 5. Critérios de entrada de novos clientes ou unidades (SOC como serviço interno)

| Etapa | Atividade |
|---|---|
| Solicitação | Unidade de negócio solicita cobertura |
| Avaliação | Escopo, criticidade, fontes e capacidade do SOC |
| Integração | Conectar fontes, mapear ativos e donos, definir contatos e escalonamento |
| Validação | Testes de detecção e de comunicação |
| Operação | Início do monitoramento com período de ajuste |
| Revisão | Avaliação após 90 dias |

## 6. Interfaces com outras equipes

| Equipe | Interface | Documento |
|---|---|---|
| TI e plataforma | Contenção, correção e mudanças | Acordo de nível operacional e contatos de plantão |
| Gestão de vulnerabilidades | Contexto de exposição e priorização | Fluxo de integração (pasta 23) |
| Jurídico, privacidade e comunicação | Notificações e decisões | Matriz de comunicação (pasta 11) |
| RH | Casos de ameaça interna | Fluxo de acionamento restrito (pasta 16) |
| Auditoria e risco | Evidências e relatórios | Relatórios periódicos |
| Fornecedores (MDR, nuvem e SaaS) | Alertas e suporte | Contratos e contatos |

## 7. Exemplo prático: catálogo resumido de um SOC corporativo

| Serviço | Cobertura | Meta de serviço |
|---|---|---|
| Monitoramento e triagem | Endpoints, identidade, e-mail, rede e nuvem; 24x7 | MTTA de alta: 30 minutos |
| Resposta inicial | Contenção de endpoints e contas de baixo risco | MTTC de alta: 4 horas |
| Engenharia de detecção | 120 regras ativas, revisão trimestral | Regras críticas validadas a cada 6 meses |
| Caça a ameaças | 2 campanhas por mês | Resultados documentados em 5 dias úteis |
| Inteligência | Indicadores e relatórios semanais | Aplicação em 24 horas dos indicadores críticos |
| Relatórios | Painel semanal, relatório mensal e trimestral | Entrega até o 5º dia útil |

## 8. Casos de uso corporativos

- Publicação do catálogo de serviços no portal interno, com contatos e formas de acionamento.
- Acordos de nível operacional com TI, nuvem e jurídico.
- Processo padrão de integração de novas fontes e unidades.

## 9. Normas e frameworks relevantes

- FIRST CSIRT Services Framework (áreas de serviço); NIST SP 800-61 Rev. 3; NIST CSF 2.0
- ISO/IEC 20000-1 (gestão de serviços, como referência de práticas); ITIL (acordos de nível de serviço)
- MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center

## 10. Checklist operacional: catálogo de serviços

- [ ] Serviços essenciais, evolutivos e de suporte listados e aprovados
- [ ] Metas de nível de serviço definidas com medição precisa
- [ ] Critérios de entrada de fontes e de novas unidades documentados
- [ ] Interfaces e acordos operacionais com as equipes vizinhas
- [ ] Catálogo publicado, com contatos e canais de acionamento
- [ ] Revisão semestral do catálogo e das metas

## 11. Referências

- FIRST. CSIRT Services Framework.
- NIST. SP 800-61 Rev. 3.
- Pastas 05, 11, 23 e 26 deste repositório.
