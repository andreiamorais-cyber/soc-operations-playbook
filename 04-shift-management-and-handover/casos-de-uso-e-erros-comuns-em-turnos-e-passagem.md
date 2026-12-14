# Casos de Uso e Erros Comuns em Turnos e Passagem

> **Objetivo pedagógico:** consolidar o conteúdo da pasta com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: o turno que saiu na hora

| Item | Descrição |
|---|---|
| Situação | O turno da noite saía às 07h00 em ponto; o turno do dia entrava às 07h00 |
| Problema | Sem sobreposição, a passagem acontecia na porta; incidentes em andamento ficavam sem contexto |
| Correções | Sobreposição de 30 minutos, formulário padronizado e verificação de cumprimento |

**Lição:** a passagem exige tempo reservado.

## 2. Caso 2: o dono que foi para casa

| Item | Descrição |
|---|---|
| Situação | Um incidente de alta severidade permaneceu atribuído a um analista que encerrou o turno |
| Problema | Ninguém agiu por 5 horas; o analista só percebeu no dia seguinte |
| Correções | Reatribuição obrigatória no fim do turno, com aceite registrado, e alerta de incidente alto sem atualização |

**Lição:** todo incidente aberto precisa de um dono presente.

## 3. Caso 3: o SIEM mudo

| Item | Descrição |
|---|---|
| Situação | A ingestão de logs de identidade parou durante a noite por falha em um conector |
| Problema | Ninguém percebeu a ausência de dados; um ataque de pulverização de senhas passou sem alertas |
| Correções | Verificação de saúde das fontes no início do turno, alerta operacional de ausência de dados e runbook de falha do SIEM |

**Lição:** a ausência de dados também é um evento de segurança.

## 4. Caso 4: o incidente longo sem comando

| Item | Descrição |
|---|---|
| Situação | Um incidente de 30 horas teve três analistas diferentes conduzindo, sem registro de comando |
| Problema | Decisões se repetiram, ações foram duplicadas e a comunicação com a diretoria foi inconsistente |
| Correções | Gerente de incidente nomeado, registro de comando, revezamento planejado e ciclo de atualizações |

**Lição:** em incidentes longos, comando e registro evitam retrabalho e ruído.

## 5. Caso 5: o cansaço que virou erro

| Item | Descrição |
|---|---|
| Situação | Um analista trabalhou 18 horas seguidas em um incidente crítico |
| Problema | Executou uma ação de contenção no ativo errado, interrompendo um serviço de produção |
| Correções | Limites de fadiga, revezamento obrigatório, revisão por segunda pessoa para ações críticas e descompressão pós-incidente |

**Lição:** fadiga causa erros; limites e revezamento protegem a operação e as pessoas.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Passagem só verbal | Perda de contexto | Verbal e escrita, com formulário |
| Sem sobreposição | Passagem apressada | 15 a 30 minutos reservados |
| Incidentes sem dono atual | Casos parados | Reatribuição com aceite e alerta de falta de atualização |
| Formulário longo demais | Preenchimento superficial | Conteúdo mínimo, foco em casos críticos |
| Escala sem base na demanda | Picos subdimensionados e ociosidade | Curva por hora e cobertura necessária |
| Ignorar fadiga e rodízio | Erros e rotatividade | Limites de noites, descanso e rotação |
| Sem verificação de saúde das fontes | Janelas cegas | Rotina de início de turno e alertas de ausência de dados |
| Sem comando em incidentes longos | Retrabalho e comunicação inconsistente | Gerente de incidente, registro e ciclo de atualizações |
| Sem runbooks para falha das ferramentas | Paralisia durante uma falha | Procedimentos e exercícios |
| Canais sem convenções | Mensagens perdidas | Convenções, modelos e canal alternativo |
| Compartilhar informações sem TLP | Divulgação indevida | Marcação e respeito às marcações |
| Medir a passagem para punir | Maquiagem de registros | Uso para melhoria e reconhecimento |

## 7. Exercícios práticos

1. Com dados fictícios de incidentes por hora, calcule em DuckDB a cobertura necessária (ocupação de 60% e piso de 2) e identifique as horas subdimensionadas (arquivo 1).
2. Desenhe uma escala de 3x8 e uma de 12x36 para 12 pessoas e compare riscos de fadiga, passagens e cobertura de competências.
3. Preencha o formulário de passagem (arquivo 7) para um incidente fictício de conta comprometida, usando o formato SBAR.
4. Escreva as consultas em KQL de relatório de casos abertos e de incidentes altos sem atualização para o seu ambiente de laboratório (arquivo 3).
5. Redija o runbook de falha do SIEM em 8 passos, com contatos e modo alternativo (arquivo 4).
6. Crie um modelo de registro de comando e simule uma passagem de comando em um incidente de 24 horas.
7. Escreva três convenções de mensagem e dois modelos de atualização de incidente para o seu SOC (arquivo 5).
8. Com `trocas.csv` fictício, calcule o cumprimento da sobreposição e discuta ações (arquivo 7).
9. Analise o caso 5 e redija a regra de revisão por segunda pessoa para ações críticas (autoridade e exceções).
10. Planeje um exercício de passagem de turno com um incidente que atravessa a troca e os critérios de avaliação.

Use somente dados sintéticos ou autorizados e ambientes de laboratório.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| Por que a passagem de turno é crítica? | É o ponto em que o contexto dos casos mais se perde |
| Que conteúdo mínimo deve ter a passagem? | Situação geral, incidentes altos (com dono e próxima ação), outros casos, riscos, pendências, mudanças, ferramentas, comunicações e confirmação |
| O que é o formato SBAR? | Situação, contexto, avaliação e recomendação, uma estrutura breve de comunicação |
| Por que reatribuir os incidentes na troca? | Para que cada incidente aberto tenha um dono presente que aceitou o caso |
| Para que serve a sobreposição de turnos? | Para permitir uma passagem completa, com perguntas e confirmação |
| Como dimensionar a escala? | Pela curva de demanda por hora, ocupação-alvo, piso de cobertura e afastamentos |
| O que fazer quando o SIEM falha? | Registrar a janela cega, usar consoles alternativos, priorizar ativos críticos e reexecutar detecções após a restauração |
| Qual o papel do gerente de incidente? | Conduzir a resposta, decidir, coordenar a comunicação e registrar |
| Por que limitar a duração dos turnos de trabalho intenso? | A fadiga aumenta erros e prejudica decisões |
| Que indicadores mostram uma boa passagem? | Completude, incidentes altos com dono e ação, tempo de retomada, incidentes sem atualização e satisfação |

## 9. Casos de uso corporativos

- Treinamento de líderes de turno e de analistas sobre passagem e comunicação.
- Revisão crítica da escala e da passagem de turno de um SOC existente, com plano de 90 dias.
- Base para as pastas seguintes de telemetria, plataforma e triagem.

## 10. Normas e frameworks relevantes

- NIST SP 800-61 Rev. 3; ISO/IEC 27035; ISO 22301; ISO 45003
- FIRST: TLP 2.0 e CSIRT Services Framework; MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center
- Legislação trabalhista e acordos coletivos aplicáveis (confirmar)

## 11. Referências

- NIST. SP 800-61 Rev. 3.
- FIRST. Traffic Light Protocol.
- Arquivos 1 a 7 desta pasta.
