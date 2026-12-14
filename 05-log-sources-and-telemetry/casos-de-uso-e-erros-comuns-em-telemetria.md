# Casos de Uso e Erros Comuns em Telemetria

> **Objetivo pedagógico:** consolidar o conteúdo da pasta com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: o conector que parou em silêncio

| Item | Descrição |
|---|---|
| Situação | O conector de e-mail parou por expiração de um segredo de integração |
| Problema | 12 dias sem eventos de e-mail no SIEM; uma campanha de phishing passou sem alertas |
| Correções | Alerta de ausência de dados, inventário de segredos com datas de expiração e responsável, e painel de saúde dos conectores |

**Lição:** conectores falham; a ausência de dados deve gerar alerta.

## 2. Caso 2: o filtro que removeu o sinal

| Item | Descrição |
|---|---|
| Situação | Para reduzir custos, um engenheiro filtrou eventos de logon de determinados servidores |
| Problema | Uma regra de movimentação lateral deixou de disparar; o ataque só foi detectado em um exercício |
| Correções | Registro de decisões de filtragem, teste de impacto nas detecções antes de ativar e revisão em 90 dias |

**Lição:** cada filtro é uma decisão de risco; teste antes de ativar.

## 3. Caso 3: a conta de nuvem esquecida

| Item | Descrição |
|---|---|
| Situação | Uma empresa adquirida manteve sua conta de nuvem fora do processo padrão |
| Problema | Uma chave comprometida gerou atividade de mineração por semanas sem registros no SIEM |
| Correções | Descoberta organizacional de contas, trilha organizacional, checklist de integração em aquisições e alerta de contas sem telemetria |

**Lição:** o crescimento cria pontos cegos; automatize a descoberta.

## 4. Caso 4: o relógio errado

| Item | Descrição |
|---|---|
| Situação | Servidores com relógios desajustados em 14 minutos |
| Problema | A linha do tempo de um incidente ficou inconsistente e as correlações falharam |
| Correções | Sincronização de relógios (NTP), verificação de desvio e registro de fusos |

**Lição:** o horário dos eventos é um dado crítico para correlação e para evidências.

## 5. Caso 5: o custo que sufocou a detecção

| Item | Descrição |
|---|---|
| Situação | O volume cresceu e o orçamento do SIEM foi cortado em 25% |
| Problema | Foram descartadas, sem análise, fontes importantes de rede e de nuvem |
| Correções | Análise de valor de detecção por GB, camadas econômicas, filtros testados e decisões registradas |

**Lição:** controle custos por valor de detecção, e não por cortes lineares.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Sem inventário de fontes | Percentuais de cobertura sem sentido | Inventário e fontes esperadas |
| Ausência de dados não monitorada | Janelas cegas longas | Alertas de ausência de dados e de latência |
| Integrar tudo sem prioridade | Custo alto e ruído | Priorização por valor e criticidade |
| Ignorar entradas não interativas e entidades de serviço | Ataques de token e de aplicações invisíveis | Habilitar as categorias e criar detecções |
| Filtros sem teste e sem registro | Perda de detecções | Registro de decisões e testes de impacto |
| Sem normalização | Regras duplicadas por fonte | ASIM ou padrão equivalente |
| Contas de nuvem fora da trilha organizacional | Pontos cegos | Descoberta e trilha organizacional |
| Retenção definida sem base legal e sem necessidade | Custos ou dados insuficientes | Política por tipo de dado, com o jurídico |
| Coletar dados pessoais em excesso | Risco de privacidade | Minimização e controle de acesso |
| Relógios sem sincronização | Correlações incorretas | NTP e verificação de desvio |
| Cobertura ATT&CK sem validação | Falsa confiança | Testes autorizados e revisão |
| Dependência de um único conector ou de uma única pessoa | Interrupção da telemetria | Documentação, donos e monitoramento |

## 7. Exercícios práticos

1. Com o `fontes_candidatas.csv` fictício (arquivo 1), execute a priorização em DuckDB e proponha o roteiro de integração de 6 meses.
2. Escreva a consulta de ausência de dados para as 8 tabelas críticas do seu ambiente fictício e o procedimento de resposta do líder de turno.
3. Crie o `tecnicas_prioritarias.csv` com 15 técnicas e classifique cada uma em ponto cego, dados sem regra, regra sem validação ou cobertura validada (arquivo 5).
4. Preencha o registro de decisão de filtragem (arquivo 7) para uma fonte de alto volume e proponha o teste de impacto.
5. Simule o custo de três cenários de camadas (tudo analítico, filtragem e camadas econômicas) com preços fictícios (arquivo 4).
6. Escreva uma política de retenção para sete tipos de dados, com base e finalidade (sem inventar prazos legais).
7. Redija o checklist de integração de telemetria para uma empresa adquirida.
8. Desenhe o painel de saúde da telemetria com seis indicadores e as consultas correspondentes.
9. Analise o caso 2 e liste as detecções que seriam afetadas pela filtragem de eventos de logon e como testar.
10. Elabore os requisitos de log para o desenvolvimento de uma nova aplicação crítica (campos, eventos, formato e retenção).

Use somente dados sintéticos ou autorizados e ambientes de laboratório.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| Por que inventariar as fontes de log? | Para medir a cobertura real, priorizar integrações e detectar ausência de dados |
| O que é valor de detecção? | A contribuição de uma fonte para detectar as ameaças priorizadas, considerando fidelidade e unicidade |
| Por que as entradas não interativas importam? | Registram o uso de tokens e de aplicações em nome do usuário, essenciais para detectar roubo e reutilização de tokens |
| O que são as regras de coleta de dados (DCR)? | Regras do Azure Monitor que definem o que coletar e permitem transformar os dados na ingestão |
| Quando usar camadas econômicas? | Para dados de alto volume e baixo uso em detecção, mantendo-os para investigação e conformidade |
| Por que testar os filtros? | Porque removem dados que as detecções podem usar |
| O que é o ASIM? | Modelo de informação do Sentinel que padroniza esquemas para detecções independentes da fonte |
| Como detectar que uma fonte parou? | Consultas de ausência de dados e de latência, tabela de saúde do Sentinel e batimentos de agentes |
| Qual a diferença entre visibilidade e detecção? | Visibilidade é ter os dados; detecção é ter uma regra eficaz que os usa |
| Por que a minimização de dados é importante? | Reduz riscos de privacidade e custos, em conformidade com a LGPD |

## 9. Casos de uso corporativos

- Treinamento de engenheiros de telemetria, de plataforma e de desenvolvimento sobre requisitos de log.
- Revisão crítica do inventário e da cobertura de um SOC existente, com plano de 90 dias.
- Base para as pastas seguintes de plataforma (Sentinel), KQL e engenharia de detecção.

## 10. Normas e frameworks relevantes

- NIST SP 800-92; NIST SP 800-53 Rev. 5; CIS Controls v8 (controle 8); ISO/IEC 27002:2022 (8.15 a 8.17)
- MITRE ATT&CK; Microsoft ASIM; LGPD
- ISO/IEC 27004 (medição)

## 11. Referências

- NIST. SP 800-92.
- MITRE. ATT&CK.
- Arquivos 1 a 7 desta pasta.
