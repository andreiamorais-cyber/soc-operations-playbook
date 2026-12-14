# Missão e Escopo do SOC

> **Objetivo pedagógico:** definir a missão de um SOC, delimitar seu escopo e sua *constituency* (o público atendido), distinguir o SOC de funções vizinhas (CSIRT, NOC, MDR e equipes de TI) e documentar o mandato em uma carta (*charter*).

> **Nota:** nomes de produtos, regras regulatórias e versões de normas mudam. **Confirme as versões vigentes** antes de adotá-las.

## 1. O que é um SOC

Um **Centro de Operações de Segurança (SOC)** é a capacidade organizacional que **monitora, detecta, analisa e responde** a eventos e incidentes de segurança de forma contínua, usando pessoas, processos e tecnologia. Ele transforma telemetria em decisões: o que é normal, o que é suspeito, o que é incidente e o que fazer.

| Dimensão | Descrição |
|---|---|
| Missão | Reduzir o tempo entre o início de uma ameaça e a sua contenção, limitando o impacto ao negócio |
| Resultado esperado | Detecção rápida e confiável, resposta coordenada e aprendizado contínuo |
| Entradas | Telemetria (logs, endpoints, rede, nuvem, identidade), inteligência de ameaças, relatos de usuários e alertas de terceiros |
| Saídas | Incidentes tratados, casos documentados, novas detecções, recomendações de correção e indicadores |

## 2. Missão, visão e objetivos (exemplo de carta)

| Elemento | Exemplo |
|---|---|
| Missão | Detectar, analisar e responder a ameaças contra os ativos e os dados da organização, 24 horas por dia, de forma rápida, consistente e baseada em evidências |
| Visão | Ser a capacidade de referência em detecção e resposta, integrada ao negócio e à engenharia |
| Objetivos anuais | Reduzir o tempo de contenção de incidentes de alta severidade; cobrir 100% das fontes críticas; validar as detecções prioritárias; reduzir o ruído de alertas |
| Patrocinador | Diretor de segurança da informação (CISO) |
| Mandato | Autoridade para investigar, conter ativos comprometidos (conforme o playbook) e escalar a incidentes |

## 4. Escopo e *constituency*

| Aspecto | Perguntas de definição | Exemplo |
|---|---|---|
| **Ativos cobertos** | Quais ambientes, sistemas e dados são monitorados? | Endpoints corporativos, servidores, identidade, e-mail, redes e três provedores de nuvem |
| **Público atendido** | Quem são os clientes do SOC? | Colaboradores, unidades de negócio e subsidiárias |
| **Horário** | Quando o SOC opera? | 24x7 para alta severidade; horário comercial para triagem de baixa prioridade |
| **Limites** | O que o SOC não faz? | Não administra as ferramentas de TI nem corrige vulnerabilidades (apenas recomenda e acompanha) |
| **Dependências** | De quem o SOC depende? | TI, plataforma de nuvem, jurídico, comunicação, RH e fornecedores |
| **Autoridade** | O que o SOC pode fazer sozinho? | Isolar um endpoint, bloquear um indicador e desabilitar uma conta sob critérios do playbook |

Escopo mal definido gera dois problemas: **lacunas de cobertura** (o que ninguém monitora) e **expectativas irreais** (o que todos acham que o SOC faz).

## 5. SOC e funções vizinhas

| Função | Foco | Relação com o SOC |
|---|---|---|
| **SOC** | Monitoramento contínuo, detecção e triagem; resposta inicial | Núcleo da operação diária |
| **CSIRT** (equipe de resposta a incidentes) | Resposta coordenada a incidentes, investigação aprofundada e comunicação | Pode estar dentro ou fora do SOC; recebe os incidentes escalados |
| **NOC** (centro de operações de rede) | Disponibilidade e desempenho da infraestrutura | Compartilha dados; separação clara de responsabilidades |
| **MDR** (detecção e resposta gerenciadas) | Serviço terceirizado de monitoramento e resposta | Pode complementar ou substituir partes do SOC |
| **Engenharia de detecção** | Criação e manutenção de regras e casos de uso | Parte do SOC ou equipe vizinha |
| **Inteligência de ameaças** | Informações sobre atores e campanhas | Alimenta detecções e priorização |
| **Gestão de vulnerabilidades** | Identificação e correção de falhas | Fornece contexto de exposição ao SOC |
| **Forense digital** | Análise aprofundada de evidências | Recebe casos do SOC (pasta 25) |
| **Gestão de riscos e conformidade** | Governança e requisitos | Define apetite de risco e obrigações |

```mermaid
flowchart TD
    A["Telemetria: endpoints, rede, nuvem, identidade, e-mail"] --> S["SOC: monitoramento, detecção, triagem e resposta inicial"]
    B["Inteligência de ameaças e relatos de usuários"] --> S
    S --> C["CSIRT e resposta a incidentes: investigação e coordenação"]
    S --> D["Engenharia de detecção: novas regras e ajustes"]
    S --> E["TI e plataforma: contenção e correção"]
    S --> F["Risco, jurídico e comunicação: decisões e notificações"]
    C --> G["Lições aprendidas e melhoria"]
    D --> G
    G --> S
```

## 6. Responsabilidade compartilhada em ambientes de nuvem

| Tema | Implicação para o SOC |
|---|---|
| Provedor de nuvem | Segurança **da** nuvem; o SOC monitora o que é do cliente (identidade, configuração e dados) |
| Visibilidade | Depende de registros habilitados e centralizados (por exemplo, auditoria de contas e logs de rede) |
| Efemeridade | Recursos aparecem e desaparecem: o inventário e os registros em tempo quase real são essenciais |
| Terceiros | SaaS e integrações exigem monitoramento de tokens e de acessos |

Os detalhes técnicos por provedor estão no repositório de segurança em nuvem; aqui o foco é a operação do SOC.

## 7. Exemplo prático: carta de um SOC corporativo

| Item | Definição |
|---|---|
| Organização | Plataforma de pagamentos com 4.800 colaboradores, em duas nuvens e um datacenter |
| Missão | Detectar e responder a ameaças aos serviços de pagamento 24x7 |
| Escopo | Endpoints, servidores, identidade, e-mail, redes e nuvens; fora do escopo: sistemas de laboratório |
| Constituency | Todas as unidades de negócio |
| Autoridade | Isolar endpoints, bloquear indicadores e desabilitar contas de baixo risco; contas privilegiadas e sistemas críticos exigem aprovação do gestor de plantão |
| Interfaces | CSIRT corporativo, plataforma de nuvem, jurídico e comunicação |
| Patrocínio | CISO, com relatório trimestral ao comitê de riscos |

## 8. Casos de uso corporativos

- Redação da carta do SOC aprovada pelo patrocinador e publicada internamente.
- Revisão anual do escopo, em função de novos sistemas, nuvens e aquisições.
- Alinhamento das expectativas entre SOC, TI, negócio e auditoria.

## 9. Normas e frameworks relevantes

- FIRST CSIRT Services Framework (serviços e funções); NIST SP 800-61 Rev. 3; NIST CSF 2.0 (Detect, Respond e Recover)
- MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center; ISO/IEC 27001:2022 e ISO/IEC 27035
- Resolução CMN 4.893/2021 e regulação setorial (quando aplicável; confirmar os textos vigentes)

## 10. Checklist operacional: missão e escopo

- [ ] Missão, visão e objetivos redigidos e aprovados pelo patrocinador
- [ ] Escopo de ativos, horário, limites e dependências documentados
- [ ] Constituency definida e comunicada
- [ ] Autoridade do SOC e critérios para ações de contenção registrados
- [ ] Relação com CSIRT, NOC, TI, risco, jurídico e comunicação definida
- [ ] Responsabilidade compartilhada em nuvem entendida e refletida na cobertura
- [ ] Revisão anual da carta

## 11. Referências

- FIRST. CSIRT Services Framework.
- NIST. SP 800-61 Rev. 3; Cybersecurity Framework 2.0.
- MITRE. 11 Strategies of a World-Class Cybersecurity Operations Center.
