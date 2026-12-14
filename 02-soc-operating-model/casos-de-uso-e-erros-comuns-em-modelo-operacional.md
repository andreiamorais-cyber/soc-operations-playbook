# Casos de Uso e Erros Comuns em Modelo Operacional

> **Objetivo pedagógico:** consolidar o modelo operacional do SOC com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: a matriz de autoridade que não existia

| Item | Descrição |
|---|---|
| Situação | Um analista detectou um servidor com ransomware em execução às 02:00 |
| Problema | Sem autoridade definida, aguardou 90 minutos a aprovação de um gestor que não atendia; o ransomware se espalhou para outros servidores |
| Correções | Matriz de autoridade com ações autônomas para endpoints e servidores não críticos, aprovação por plantão para críticos, canal de emergência testado e registro posterior |

**Lição:** a autoridade pré-definida economiza minutos que valem dias de recuperação.

## 2. Caso 2: o SLA impossível

| Item | Descrição |
|---|---|
| Situação | O SOC prometeu MTTA de 5 minutos para todas as severidades |
| Problema | Com a carga real, o SLA foi violado em 60% dos casos; o relatório mensal perdeu credibilidade; analistas passaram a "reconhecer" alertas sem tratá-los |
| Correções | Metas por severidade calibradas pela capacidade, definição precisa do tempo (primeiro tratamento humano registrado) e auditoria por amostragem |

**Lição:** SLAs devem refletir a capacidade real, e a métrica deve medir tratamento, e não cliques.

## 3. Caso 3: o OLA sem dono

| Item | Descrição |
|---|---|
| Situação | O SOC pediu à TI o isolamento de um servidor, mas não havia OLA nem plantão definido |
| Problema | O pedido ficou 4 horas em uma fila comum de chamados |
| Correções | OLA com meta por severidade, fila prioritária, plantão com contatos testados e revisão trimestral |

**Lição:** interfaces sem acordo geram atraso justamente quando o tempo importa.

## 4. Caso 4: a equipe dimensionada pelo orçamento

| Item | Descrição |
|---|---|
| Situação | O orçamento definiu 6 analistas para uma carga de 300 incidentes por dia |
| Problema | Ocupação acima de 100%, fila crescente e rotatividade |
| Correções | Dimensionamento por carga e por piso de cobertura, ação sobre o volume de ruído, automação de baixo risco e plano de contratação por etapas |

**Lição:** dimensione pela carga e trate a causa do volume antes de dimensionar pessoas.

## 5. Caso 5: a lista de exceções abusada

| Item | Descrição |
|---|---|
| Situação | Para reduzir ruído, o SOC criou listas de contas "isentas" sem dono nem revisão |
| Problema | Um atacante comprometeu uma conta de serviço da lista e operou por semanas sem alertas |
| Correções | Dono, justificativa e prazo para cada exceção; detecção específica para comportamento anômalo de contas isentas; revisão trimestral e auditoria |

**Lição:** exceção sem governança é um ponto cego.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Sem matriz de autoridade | Contenção atrasada | Matriz aprovada e testada |
| SLAs impossíveis ou mal definidos | Perda de credibilidade e métricas manipuladas | Metas calibradas e definições precisas |
| Interfaces sem OLA | Atrasos em ações críticas | OLAs e plantões testados |
| Dimensionar pelo orçamento, e não pela carga | Sobrecarga e rotatividade | Modelo de capacidade e piso de cobertura |
| Tratar o volume com contratações em vez de reduzir ruído | Custo alto e ruído permanece | Medição, ajuste e automação segura |
| Listas de exceção sem governança | Pontos cegos | Dono, prazo, revisão e detecção sobre as exceções |
| Automação de fechamento sem salvaguardas | Incidentes reais fechados | Restrição por severidade e revisão por amostragem |
| Classificação opcional ao encerrar | Sem dados para ajustar regras | Classificação obrigatória e revisão |
| Modelo operacional sem documentação ou dono | Dependência de pessoas | Documento versionado e revisão anual |
| Ignorar a carga de pessoas | Rotatividade e perda de conhecimento | Ocupação-alvo, tempo protegido e trilhas de carreira |
| Não testar o plantão e os contatos | Falhas no acionamento | Exercícios trimestrais |
| Governança só reativa | Melhoria lenta | Comitê semanal de ajuste e relatórios periódicos |

## 7. Exercícios práticos

1. Escreva a matriz de autoridade do seu SOC fictício com 10 ações (arquivo 5) e justifique cada nível de autoridade.
2. Redija um OLA com a equipe de identidade, com metas por severidade e forma de medição (arquivo 2).
3. Defina os SLAs por severidade para um SOC com 8 analistas e 120 incidentes por dia, justificando as metas com o modelo de capacidade (arquivo 4).
4. Crie o arquivo `cenarios_de_carga.csv` com três cenários e calcule os FTE em DuckDB; discuta qual cenário é viável com 12 analistas.
5. Desenhe o fluxo de estados de casos do seu SOC e liste os campos obrigatórios (arquivo 3).
6. Escreva três regras de automação com salvaguardas para um SOC fictício e as consultas de auditoria por amostragem.
7. Elabore o canvas do modelo operacional (arquivo 7) para uma organização fictícia.
8. Analise o caso 5 e escreva a detecção (em linguagem de alto nível) para comportamento anômalo de contas de serviço isentas.
9. Redija a pauta do comitê semanal de ajuste de detecções com critérios de aprovação.
10. Monte um plano de 90 dias para estabilizar um SOC com ocupação de 110% e 85% de ruído.

Use somente dados sintéticos ou autorizados e ambientes de laboratório.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| O que é um modelo operacional alvo? | A descrição de como o SOC entrega seus serviços: estratégia, governança, pessoas, processos, tecnologia, fornecedores, finanças e medição |
| Qual a diferença entre SLA, OLA e contrato de apoio? | SLA com clientes, OLA com equipes internas e contrato de apoio com fornecedores |
| Por que definir autoridade antecipadamente? | Para permitir ações rápidas e legítimas, com controle |
| Como dimensionar a equipe? | Pela carga (volume × TMA), ocupação-alvo, afastamentos e piso de cobertura 24x7 |
| Por que a ocupação-alvo não é 100%? | Para absorver picos e incidentes graves e liberar tempo para caça, ajuste e treinamento |
| Por que classificar incidentes ao fechar? | Para medir a qualidade das regras e orientar ajustes |
| Que salvaguardas usar na automação de fechamento? | Nunca em alta severidade, etiquetas, revisão por amostragem e registro |
| Por que o volume de ruído é um problema de capacidade? | Porque consome horas de trabalho que poderiam tratar ameaças reais |
| O que torna uma lista de exceção segura? | Dono, justificativa, aprovação, prazo de revisão e monitoramento de abuso |
| Que indicadores mostram a saúde do modelo operacional? | Ocupação da fila, taxa de ruído, MTTA, cumprimento de SLAs e OLAs, idade da fila, qualidade dos casos e retenção de pessoas |

## 9. Casos de uso corporativos

- Treinamento de gestores e de analistas sobre governança, autoridade e capacidade.
- Revisão crítica do modelo operacional de um SOC existente, com plano de 90 dias.
- Base para as pastas seguintes de papéis, turnos, telemetria e plataforma.

## 10. Normas e frameworks relevantes

- MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center; SOC-CMM; FIRST CSIRT Services Framework
- NIST SP 800-61 Rev. 3; ISO/IEC 27001:2022 e 27035
- LGPD; regulação setorial (confirmar os textos vigentes)

## 11. Referências

- MITRE. 11 Strategies of a World-Class Cybersecurity Operations Center.
- NIST. SP 800-61 Rev. 3.
- Arquivos 1 a 7 desta pasta.
