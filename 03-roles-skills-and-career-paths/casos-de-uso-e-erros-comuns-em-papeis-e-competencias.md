# Casos de Uso e Erros Comuns em Papéis e Competências

> **Objetivo pedagógico:** consolidar o conteúdo da pasta com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: o analista L1 sem perspectiva

| Item | Descrição |
|---|---|
| Situação | Um analista excelente passou 3 anos em L1 sem critérios de promoção claros |
| Problema | Saiu para um concorrente; a equipe perdeu conhecimento de contexto |
| Correções | Escada com critérios comportamentais, ciclo semestral de promoção, rodízio para engenharia de detecção e PDI com revisão trimestral |

**Lição:** trilhas visíveis retêm talento e reduzem o custo de reposição.

## 2. Caso 2: o especialista único

| Item | Descrição |
|---|---|
| Situação | Um analista era o único capaz de investigar incidentes em nuvem |
| Problema | Em suas férias, um incidente de nuvem ficou 2 dias sem tratamento adequado |
| Correções | Runbooks de nuvem, pares de investigação, treinamento cruzado, meta de dois especialistas por domínio e métrica de concentração de escalonamentos |

**Lição:** concentração de conhecimento é risco operacional; distribua e documente.

## 3. Caso 3: contratação por certificação

| Item | Descrição |
|---|---|
| Situação | A vaga exigia cinco certificações; foi contratado o candidato com mais certificados |
| Problema | No exercício prático de triagem, ele priorizava mal e escrevia casos confusos; o desempenho ficou abaixo do esperado |
| Correções | Exercício prático e entrevista estruturada com rubrica; certificações como complemento; critérios ligados à matriz de competências |

**Lição:** avalie habilidades reais; certificações complementam, e não substituem.

## 4. Caso 4: o esgotamento depois do incidente

| Item | Descrição |
|---|---|
| Situação | Após um incidente de 5 dias, a equipe voltou à rotina normal no dia seguinte |
| Problema | Erros de triagem aumentaram na semana seguinte e duas pessoas pediram desligamento |
| Correções | Política de descompressão (folga e revezamento), revisão sem atribuição de culpa, reconhecimento e apoio psicológico, e reforço temporário da escala |

**Lição:** cuide da equipe após eventos críticos; a qualidade depende de pessoas descansadas.

## 5. Caso 5: funções sem separação

| Item | Descrição |
|---|---|
| Situação | O engenheiro de detecção que criava uma regra também fechava seus incidentes como falsos positivos e aprovava as exceções |
| Problema | Uma exceção indevida deixou uma técnica de ataque sem detecção por meses |
| Correções | Revisão independente das mudanças, aprovação de exceções por outro papel, registro de decisões e amostragem de fechamentos |

**Lição:** separação de funções e revisão independente evitam pontos cegos.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Papéis indefinidos ou sobrepostos | Lacunas e conflitos | Catálogo de papéis com responsabilidades |
| Competências sem avaliação por evidências | Decisões injustas | Matriz com evidências e calibração |
| Carreira invisível | Saídas por falta de perspectiva | Escadas, critérios e ciclo de promoção |
| Onboarding informal | Autonomia lenta e erros | Plano de 90 dias com buddy e validação |
| Contratar por certificações e listas de requisitos | Candidatos despreparados e exclusão de talentos | Exercício prático, entrevista estruturada e formação interna |
| Concentração de conhecimento | Risco operacional e esgotamento dos especialistas | Mentoria, runbooks e treinamento cruzado |
| Plantão desigual e excesso de horas extras | Esgotamento e rotatividade | Escala justa, limites e dimensionamento |
| Usar métricas de pessoas para punir | Medo e ocultação de erros | Coaching e cultura sem atribuição de culpa |
| Sem tempo protegido para treinamento | Treinamento ignorado | Horas reservadas e orçamento |
| Ignorar o pós-incidente | Fadiga e erros | Descompressão e apoio |
| Falta de separação de funções | Pontos cegos e conflitos | Revisão independente e aprovação por outro papel |
| Ignorar a privacidade de dados de desempenho | Riscos legais | Acesso restrito e retenção definida (LGPD) |

## 7. Exercícios práticos

1. Desenhe a estrutura de papéis de um SOC de 10 pessoas em 24x7, indicando acúmulos de função e riscos de conflito (arquivo 1).
2. Monte a matriz de competências para L1, L2 e engenheiro de detecção com níveis esperados e evidências (arquivo 2).
3. Crie um `competencias.csv` fictício com 10 pessoas, execute as consultas de lacunas em DuckDB e proponha três treinamentos coletivos.
4. Redija critérios de promoção de Analista II para III com cinco evidências mensuráveis (arquivo 3).
5. Elabore o plano de 90 dias para um novo analista e a rubrica de validação de autonomia (arquivos 4 e 7).
6. Crie um exercício prático de seleção (6 alertas fictícios) e a rubrica de avaliação (arquivo 5).
7. Escreva uma política de plantão para 12 pessoas em 24x7, com limites e compensações, e calcule a frequência de plantão por pessoa (arquivo 5).
8. Analise o caso 5 e proponha controles de separação de funções para o ciclo de vida das regras (arquivo 1 e pasta 08).
9. Produza um painel mensal de saúde da equipe com seis indicadores (arquivo 7).
10. Planeje a descompressão pós-incidente para um evento de 3 dias, com escala de revezamento e apoio.

Use somente dados sintéticos ou autorizados e proteja dados de pessoas.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| Por que definir papéis, e não apenas cargos? | Para atribuir responsabilidades e evitar lacunas e conflitos, mesmo quando uma pessoa acumula funções |
| Como avaliar competências de forma justa? | Por evidências (casos, laboratórios e observação), com critérios transparentes e calibração |
| Por que oferecer duas escadas de carreira? | Para valorizar a especialização técnica tanto quanto a gestão |
| O que é um buddy no onboarding? | Um analista experiente que acompanha o novo integrante durante o período inicial |
| Por que não depender só de certificações para contratar? | Porque não garantem habilidade prática; a avaliação prática e a entrevista estruturada são mais preditivas |
| Que sinais indicam fadiga de alertas? | Alertas ignorados, aumento de erros, desengajamento e queda de qualidade |
| Por que medir a concentração de escalonamentos? | Para identificar dependência de poucas pessoas e riscos de esgotamento e de perda de conhecimento |
| O que é separação de funções no SOC? | Impedir que a mesma pessoa crie, aprove e verifique as próprias mudanças ou exceções |
| Por que planejar a descompressão pós-incidente? | Para preservar a qualidade e a saúde da equipe após esforço intenso |
| Que indicadores mostram a saúde das pessoas do SOC? | Rotatividade, tempo até a autonomia, erro de classificação, horas extras, carga de plantão, engajamento e concentração de escalonamentos |

## 9. Casos de uso corporativos

- Treinamento de gestores e de líderes de turno sobre desenvolvimento de pessoas no SOC.
- Revisão crítica do programa de pessoas de um SOC existente, com plano de 90 dias.
- Base para as pastas seguintes de turnos, telemetria e plataforma.

## 10. Normas e frameworks relevantes

- NIST SP 800-181 Rev. 1; ENISA ECSF; SOC-CMM; MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center
- ISO/IEC 27001:2022; ISO 45003; LGPD; legislação trabalhista aplicável (confirmar)

## 11. Referências

- NIST. SP 800-181 Rev. 1.
- MITRE. 11 Strategies of a World-Class Cybersecurity Operations Center.
- Arquivos 1 a 7 desta pasta.
