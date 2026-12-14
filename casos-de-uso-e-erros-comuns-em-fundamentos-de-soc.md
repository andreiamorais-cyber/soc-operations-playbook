# Casos de Uso e Erros Comuns em Fundamentos de SOC

> **Objetivo pedagógico:** consolidar os fundamentos de SOC com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: o SOC sem escopo

| Item | Descrição |
|---|---|
| Situação | Um SOC foi criado após um incidente, com a missão genérica de "monitorar tudo", sem carta nem escopo |
| Problema | Quando um incidente ocorreu em uma subsidiária, ninguém sabia se o SOC deveria ter detectado; sistemas legados e de nuvem não tinham fontes integradas |
| Correções | Carta do SOC com escopo e constituency, inventário de ativos e de fontes, priorização por criticidade e critérios de entrada de novas fontes |

**Lição:** escopo explícito evita lacunas de cobertura e expectativas irreais.

## 2. Caso 2: o MDR sem integração

| Item | Descrição |
|---|---|
| Situação | A empresa contratou um MDR 24x7 e considerou o problema resolvido |
| Problema | O fornecedor monitorava apenas endpoints; identidade e nuvem ficaram de fora; um incidente de conta comprometida na nuvem passou despercebido por 5 dias |
| Correções | Escopo contratual detalhado, integração de identidade e nuvem, SLAs por severidade, reuniões de governança e portabilidade de regras |

**Lição:** terceirizar a operação não terceiriza a responsabilidade; defina escopo, dados, SLAs e governança.

## 3. Caso 3: alertas em excesso

| Item | Descrição |
|---|---|
| Situação | O SOC recebia 2.500 alertas por dia, com 92% de falsos positivos |
| Problema | Fadiga dos analistas, alertas críticos tratados com atraso e alta rotatividade |
| Correções | Medição de falsos positivos por regra, ajuste ou desativação de regras ruidosas, enriquecimento automático, priorização por contexto e revisão semanal de regras (pastas 08 e 09) |

**Lição:** qualidade dos alertas importa mais que volume; meça e ajuste.

## 4. Caso 4: a passagem de turno que perdeu um incidente

| Item | Descrição |
|---|---|
| Situação | Um incidente de alta severidade foi iniciado no fim do turno da noite |
| Problema | A informação foi passada oralmente, sem registro; o turno seguinte tratou o caso como rotina e atrasou a contenção em 3 horas |
| Correções | Passagem estruturada (casos abertos, ações pendentes e riscos), registro no sistema de casos e verificação de casos em andamento no início do turno (pasta 04) |

**Lição:** os pontos de transferência concentram riscos; padronize e registre.

## 5. Caso 5: a telemetria que parou sem ninguém perceber

| Item | Descrição |
|---|---|
| Situação | A coleta de logs de auditoria de uma nuvem parou por mudança de configuração |
| Problema | Durante 11 dias, nenhuma detecção foi possível para essa nuvem; um abuso de credenciais foi percebido por custo, e não pelo SOC |
| Correções | Alertas de saúde das fontes (ausência de eventos), painel de cobertura, responsável por cada fonte e verificação semanal |

**Lição:** a ausência de dados não é ausência de ataque; monitore a saúde da telemetria.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| SOC sem carta, escopo e constituency | Lacunas e conflitos de responsabilidade | Carta aprovada, com escopo e autoridade |
| Foco em ferramentas, e não em processos e pessoas | Tecnologia subutilizada | Ciclo de operação, playbooks e capacitação |
| Terceirizar sem escopo, dados, SLAs e saída | Lacunas, dependência e custos ocultos | Contrato detalhado e governança do fornecedor |
| Fontes críticas fora da cobertura (identidade e nuvem) | Ataques não detectados | Priorização por criticidade e painel de cobertura |
| Medir apenas volume de alertas | Incentivos errados | Métricas de qualidade, tempo e cobertura |
| Tempos sem definição precisa | Comparações incorretas | Definições formais (pasta 26) |
| Falta de autoridade de contenção | Atrasos na resposta | Autoridade e critérios documentados |
| Passagem de turno informal | Perda de informações | Passagem estruturada e registrada |
| SOC sem segurança própria | Comprometimento do próprio SOC | Acessos, MFA, segregação e registro das ações |
| Ignorar a privacidade nos dados do SOC | Riscos legais | Minimização, controle de acesso e retenção |
| Sem revisão periódica e sem melhoria contínua | Estagnação | Cadência de revisões e ciclo de aprendizado |
| Copiar frameworks sem adaptar | Processos desconectados do negócio | Mapear referências ao contexto e aos riscos |

## 7. Exercícios práticos

1. Redija a carta de um SOC fictício (missão, escopo, constituency, autoridade e patrocinador) usando o modelo do arquivo 7.
2. Monte o catálogo de serviços de um SOC com 8 serviços e metas de nível de serviço por severidade, definindo início e fim de cada tempo (arquivo 2).
3. Compare três modelos de SOC (interno, MDR e híbrido) para uma organização fictícia usando os critérios e pesos do arquivo 3, e justifique a decisão.
4. Desenhe o ciclo de operação de uma organização fictícia com os pontos de transferência, os responsáveis e os canais (arquivo 4).
5. Crie o arquivo `fontes_de_log.csv` com 12 fontes fictícias, execute as consultas do arquivo 5 e escreva as ações para as fontes sem coleta recente.
6. Mapeie quatro técnicas do MITRE ATT&CK relevantes para o seu ambiente a fontes de log necessárias (arquivo 6) e verifique se essas fontes estão cobertas.
7. Crie o arquivo `alertas.csv` com 20 alertas fictícios, calcule o MTTA por severidade e a taxa de falsos positivos por regra (arquivo 7), e proponha dois ajustes de regras.
8. Avalie a maturidade de um SOC fictício nos seis domínios do arquivo 7, com evidências, e proponha um plano de 90 dias.
9. Analise o caso 2 e liste cinco cláusulas contratuais que teriam evitado o problema.
10. Redija uma ficha de serviço (arquivo 7) para o serviço de "resposta inicial a incidentes".

Use somente dados sintéticos ou autorizados e ambientes de laboratório.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| Qual a missão de um SOC? | Monitorar, detectar, analisar e responder a ameaças de forma contínua, reduzindo o tempo até a contenção e o impacto ao negócio |
| O que é a *constituency* do SOC? | O público e os ativos atendidos pelo SOC |
| Qual a diferença entre SOC e CSIRT? | O SOC foca em monitoramento, detecção e triagem; o CSIRT coordena a resposta e a investigação aprofundada, podendo estar dentro ou fora do SOC |
| Quais as vantagens do modelo híbrido? | Equilibra custo, cobertura 24x7 e contexto do negócio, com interfaces mais complexas |
| Por que definir autoridade do SOC? | Para que ações de contenção sejam rápidas e legítimas, com critérios claros |
| O que são pontos de transferência e por que importam? | Momentos em que o caso muda de etapa ou de equipe; concentram riscos de perda de informação e de atraso |
| Por que monitorar a saúde das fontes? | Porque a ausência de dados impede a detecção e pode passar despercebida |
| Que métricas iniciais priorizar? | Cobertura de fontes, volume e falsos positivos, MTTA, MTTC, incidentes por categoria, qualidade dos casos e cobertura ATT&CK |
| Para que serve o SOC-CMM? | Autoavaliar a capacidade e a maturidade do SOC e planejar a evolução |
| Por que não basta terceirizar para um MDR? | Escopo, dados, integração, SLAs e governança continuam sendo responsabilidade da organização |

## 9. Casos de uso corporativos

- Treinamento de novos analistas e gestores sobre os fundamentos do SOC.
- Revisão crítica da carta, do escopo e do catálogo de serviços de um SOC existente.
- Base para as pastas seguintes de modelo operacional, papéis, telemetria e detecção.

## 10. Normas e frameworks relevantes

- NIST SP 800-61 Rev. 3 e NIST CSF 2.0; ISO/IEC 27001:2022 e 27035
- MITRE ATT&CK e 11 Strategies of a World-Class Cybersecurity Operations Center; FIRST CSIRT Services Framework; SOC-CMM
- LGPD; Resolução CMN 4.893/2021 (quando aplicável; confirmar os textos vigentes)

## 11. Referências

- NIST. SP 800-61 Rev. 3.
- MITRE. 11 Strategies of a World-Class Cybersecurity Operations Center.
- FIRST. CSIRT Services Framework.
- Arquivos 1 a 7 desta pasta.
