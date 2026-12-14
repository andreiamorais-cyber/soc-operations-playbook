# Integração com TI, Nuvem, Jurídico e Terceiros

> **Objetivo pedagógico:** definir a **matriz de autoridade** do SOC (que ações o SOC pode executar sozinho, com notificação ou com aprovação), organizar as **interfaces** com TI, plataforma de nuvem, identidade, jurídico, privacidade, RH, comunicação e fornecedores, e estabelecer **mudanças emergenciais** e **plantão**.

## 1. Por que a autoridade precisa ser explícita

Durante um incidente, cada minuto de hesitação amplia o dano. Sem autoridade pré-definida, o SOC espera aprovações; com autoridade ampla demais, uma ação equivocada interrompe o negócio. A **matriz de autoridade** equilibra velocidade e controle.

## 2. Matriz de autoridade (exemplo)

| Ação | Condição | Autoridade |
|---|---|---|
| Isolar endpoint não crítico | Alerta confirmado de malware ativo | **Autônoma** (L1 ou L2) |
| Isolar servidor crítico | Incidente de severidade alta | **Aprovação** do gestor de plantão e do dono do sistema (**notificação** imediata em emergências) |
| Bloquear indicador (URL, domínio ou hash) em ferramentas de segurança | Indicador de alta confiança | **Autônoma** |
| Remover mensagens de e-mail de caixas postais | Campanha de phishing confirmada | **Autônoma** (L2), com registro |
| Revogar sessões e redefinir credenciais de usuário comum | Conta comprometida | **Autônoma** (L2) |
| Desabilitar conta privilegiada ou de serviço | Suspeita fundamentada | **Aprovação** do gestor de plantão e da equipe de identidade |
| Alterar regras de firewall ou de nuvem | Contenção de incidente | **Solicitação** à TI ou à nuvem, conforme o OLA |
| Desligar sistema ou serviço de produção | Impacto grave iminente | **Aprovação** do CISO ou do diretor de tecnologia |
| Acessar conteúdo de comunicações de uma pessoa | Investigação de ameaça interna | **Aprovação** do jurídico, de RH e do CISO (fluxo restrito, pasta 17) |
| Contato com autoridades, imprensa ou clientes | Qualquer incidente | **Somente** jurídico e comunicação |

A matriz deve ser **aprovada pelo CISO e pelos donos dos sistemas**, publicada e **revisada trimestralmente**.

## 3. Interfaces com as demais equipes

| Equipe | O que o SOC pede | O que oferece | Instrumento |
|---|---|---|---|
| **TI e infraestrutura** | Contenção, correção e acesso a sistemas | Contexto de ameaça e recomendações | OLA (arquivo 2) |
| **Plataforma de nuvem** | Ações em contas e em recursos de nuvem | Detecções e achados | OLA e runbooks (pasta 16) |
| **Identidade e acesso** | Bloqueio, revogação e revisão de contas | Detecções de identidade | OLA e fluxo de resposta (pasta 15) |
| **Gestão de vulnerabilidades** | Contexto de exposição | Priorização por ameaça ativa | Fluxo integrado (pasta 24) |
| **Jurídico e privacidade** | Decisões sobre notificações e provas | Linha do tempo e evidências | Matriz de comunicação (pasta 12) |
| **RH** | Apoio em casos de ameaça interna | Evidências, em fluxo restrito | Fluxo restrito (pasta 17) |
| **Comunicação e relações públicas** | Mensagens a públicos externos | Fatos verificados | Plano de comunicação (pasta 12) |
| **Auditoria e risco** | Evidências | Relatórios | Relatórios periódicos |
| **Fornecedores (MDR, EDR e nuvem)** | Suporte e dados | Contexto e prioridades | Contratos e canais |

## 4. Plantão e acionamento

| Elemento | Prática |
|---|---|
| Lista de contatos | Atualizada mensalmente, com titular e substituto por equipe, e canais alternativos |
| Escala de plantão | Definida para TI, identidade, nuvem, jurídico e comunicação, em horários críticos |
| Canal de crise | Canal dedicado e independente da infraestrutura possivelmente comprometida |
| Teste de acionamento | Exercícios trimestrais de acionamento para validar telefones e tempos de resposta |
| Registro | Hora de acionamento e de resposta registradas no caso |

## 5. Mudanças emergenciais

| Tema | Prática |
|---|---|
| Critério | Mudança necessária para conter um incidente crítico |
| Aprovação | Aprovador de plantão, com registro posterior se necessário |
| Reversão | Plano de reversão e prazo para a revisão |
| Documentação | Registro no caso e na gestão de mudanças da TI |
| Revisão posterior | Em até 5 dias úteis: a mudança continua necessária? |

## 6. Integração com fornecedores e MDR

| Tema | Prática |
|---|---|
| Responsabilidades | Quem triagem, quem contém, quem comunica: matriz clara |
| Canais | Contatos nominais, canais de emergência e portal |
| Dados | Acesso a casos, evidências e regras; propriedade e portabilidade |
| Reuniões de governança | Mensais, com indicadores e revisão de incidentes |
| Avaliação de desempenho | SLAs medidos e revisados |
| Saída | Plano de transição e de portabilidade (pasta 01) |

## 6.1 Exemplo prático: acordo operacional com a equipe de identidade

| Item | Conteúdo |
|---|---|
| Cenário | Conta de executivo com entrada de risco alto às 03:00 |
| Ação do SOC | Revogar sessões e exigir nova autenticação (autônoma); desabilitar a conta (aprovação) |
| Interface | Canal direto com o plantão de identidade; meta de reconhecimento em 15 minutos |
| Evidências | Registro de entradas, risco e autenticações no caso |
| Fechamento | Revisão da conta e comunicação ao gestor e ao usuário |

## 7. Casos de uso corporativos

- Matriz de autoridade aprovada e usada nos playbooks.
- Exercício trimestral de acionamento de plantão com todas as equipes.
- Processo de mudança emergencial documentado e auditado.

## 8. Normas e frameworks relevantes

- NIST SP 800-61 Rev. 3 (coordenação e comunicação); ISO/IEC 27035; NIST CSF 2.0 (Respond)
- FIRST CSIRT Services Framework; TLP 2.0 (compartilhamento de informações)
- LGPD (comunicação de incidentes e papéis de controlador e de operador)

## 9. Checklist operacional: integração

- [ ] Matriz de autoridade aprovada e publicada
- [ ] Interfaces definidas com TI, nuvem, identidade, jurídico, RH, comunicação e fornecedores
- [ ] OLAs com metas e medição
- [ ] Lista de contatos, escala de plantão e canal de crise testados
- [ ] Processo de mudança emergencial com revisão posterior
- [ ] Governança de fornecedores e de MDR com indicadores
- [ ] Revisão trimestral da matriz e das interfaces

## 10. Referências

- NIST. SP 800-61 Rev. 3.
- FIRST. Traffic Light Protocol e CSIRT Services Framework.
- Pastas 01, 12, 15 a 17 e 24 deste repositório.
