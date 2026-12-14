# Modelos, Métricas e Checklist

> **Objetivo pedagógico:** oferecer **modelos prontos** (descrição de cargo, matriz de competências, plano de 30, 60 e 90 dias, dossiê de promoção e PDI), definir os **indicadores de pessoas** do SOC com consultas de exemplo e usar um **checklist** completo.

## 1. Modelo de descrição de cargo: Analista de SOC I

| Seção | Conteúdo |
|---|---|
| Missão | Validar e classificar alertas de segurança com rapidez e consistência, protegendo os ativos e os dados da organização |
| Responsabilidades | Monitorar a fila; enriquecer e classificar alertas; executar playbooks básicos; registrar casos; escalar incidentes confirmados; participar da passagem de turno |
| Requisitos essenciais | Fundamentos de redes, sistemas operacionais e segurança; capacidade analítica; comunicação escrita clara |
| Desejáveis | Experiência com SIEM, EDR ou consultas de dados; certificações de entrada; laboratórios práticos |
| Competências comportamentais | Ceticismo, curiosidade, integridade, colaboração e tolerância a ambiguidade |
| Formação oferecida | Onboarding de 90 dias, mentoria, laboratórios e orçamento de treinamento |
| Carreira | Trilha para Analista II e III, especialidades e liderança |
| Condições | Escala de turnos, plantão e compensações conforme a legislação |

Evite listas extensas de requisitos: contrate pelo **potencial e pelas competências essenciais**, e forme o restante.

## 2. Modelo de matriz de competências (por pessoa)

| Competência | Nível atual | Nível esperado | Evidências | Ações de desenvolvimento | Prazo |
|---|---|---|---|---|---|
| (preencher) | 1 a 4 | 1 a 4 | Casos, laboratórios e feedbacks | Treinamento, mentoria e rodízio | Data |

## 3. Modelo de plano de 30, 60 e 90 dias

| Período | Objetivos | Atividades | Evidência de conclusão | Responsável |
|---|---|---|---|---|
| Dias 1 a 7 | Acessos e orientação | Checklist de acessos, carta do SOC e matriz | Acessos validados | Líder de turno |
| Dias 8 a 30 | Fundamentos e ferramentas | Laboratórios, KQL e sombra | 10 casos acompanhados | Buddy |
| Dias 31 a 60 | Prática supervisionada | Triagem com revisão de 100% | Acerto acima de 80% | Líder de turno |
| Dias 61 a 90 | Autonomia | Triagem independente e exercício de mesa | Validação de autonomia e PDI | Gestor |

## 4. Modelo de dossiê de promoção

| Seção | Conteúdo |
|---|---|
| Identificação | Nome, papel atual, nível proposto e data |
| Resumo de impacto | 3 a 5 resultados concretos com métricas |
| Casos relevantes | Incidentes conduzidos e resultados |
| Competências | Níveis atuais e evidências |
| Desenvolvimento de pessoas | Mentoria, treinamentos e conteúdo criado |
| Feedback | De pares, de interfaces e do gestor |
| Pontos a desenvolver | Lacunas e plano |
| Recomendação | Do gestor e decisão do comitê de calibração |

## 5. Modelo de plano de desenvolvimento individual (PDI)

| Campo | Conteúdo |
|---|---|
| Objetivo de carreira (12 a 24 meses) | Descrição |
| Competências prioritárias | Até 3, ligadas à matriz |
| Ações e recursos | Cursos, laboratórios, mentoria, rodízio e projetos, com tempo protegido |
| Indicadores de progresso | Como medir |
| Revisões | Trimestrais, com registro |

## 6. Indicadores de pessoas do SOC

| Indicador | Definição | Meta ilustrativa |
|---|---|---|
| **Rotatividade anual** | Saídas em 12 meses ÷ pessoas ativas no período | Abaixo de 15% a 20% |
| **Tempo até a autonomia** | Dias entre a entrada e a validação de autonomia | Abaixo de 90 dias |
| **Erro de classificação** | Casos revisados com erro ÷ casos revisados | Abaixo de 10% |
| **Horas de treinamento** | Horas por pessoa por ano | Acima de 40 |
| **Cobertura da matriz** | Pessoas com avaliação de competências em dia ÷ pessoas | 100% |
| **Concentração de escalonamentos** | Participação das duas pessoas mais acionadas | Abaixo de 40% |
| **Promoções internas** | Promoções por ano ÷ pessoas elegíveis | Estável e previsível |
| **Horas extras** | Horas extras por pessoa por mês | Abaixo de 5 |
| **Engajamento** | Respostas positivas na pesquisa | Acima de 75% |
| **Preenchimento interno** | Vagas preenchidas por promoção ou transferência interna | Crescente |

### Rotatividade em DuckDB (dados sintéticos)

`movimentacao.csv` (fictício):

```
pessoa,entrada,saida
Ana,2023-02-01,
Bruno,2025-06-10,2026-05-20
Carla,2022-08-15,
Diego,2026-01-05,2026-09-30
Eva,2026-03-01,
Marta,2020-04-01,
```

```sql
-- Rotatividade em 2026: saídas no ano ÷ pessoas ativas em algum momento do ano
WITH base AS (
  SELECT count(*) FILTER (WHERE saida BETWEEN DATE '2026-01-01' AND DATE '2026-12-31') AS saidas,
         count(*) FILTER (WHERE entrada <= DATE '2026-12-31'
                          AND (saida IS NULL OR saida >= DATE '2026-01-01')) AS ativos_no_periodo
  FROM read_csv_auto('movimentacao.csv')
)
SELECT saidas, ativos_no_periodo,
       round(100.0 * saidas / ativos_no_periodo, 1) AS rotatividade_pct
FROM base;
```

Uma abordagem mais precisa usa o **quadro médio** de pessoas no período; use a definição adotada pela área de RH.

## 7. Checklist de papéis, competências e carreira

**Organização:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 7.1 Estrutura

- [ ] Catálogo de papéis, separação de funções e estrutura adequada ao tamanho do SOC
- [ ] Matriz de competências com níveis, evidências e avaliação periódica
- [ ] Escadas técnica e de gestão, com critérios comportamentais e ciclo de promoção

### 7.2 Formação

- [ ] Onboarding de 30, 60 e 90 dias com buddy, laboratórios e validação de autonomia
- [ ] Programa de treinamento contínuo, tempo protegido e orçamento
- [ ] Trilhas de certificação por papel, sem substituir a avaliação prática

### 7.3 Sustentação

- [ ] Processo seletivo com exercício prático, rubrica e entrevista estruturada
- [ ] Política de plantão e de turnos; descompressão e apoio após incidentes graves
- [ ] Indicadores de pessoas revisados mensalmente; proteção dos dados de desempenho
- [ ] Revisão semestral do programa de pessoas

## 8. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem impacto na qualidade de triagem e na retenção, com plano e prazos |
| Não conforme | Ausência de onboarding, de matriz e de carreira; concentração crítica de conhecimento; plantão injusto; ou uso de métricas de pessoas para punição; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 9. Normas e frameworks relevantes

- NIST SP 800-181 Rev. 1; ENISA ECSF; SOC-CMM; ISO 30414 (relatórios de capital humano)
- ISO/IEC 27001:2022 (competência); LGPD (dados de pessoas)

## 10. Referências

- NIST. SP 800-181 Rev. 1.
- SOC-CMM. Modelo de maturidade de SOC.
- Pastas 02, 04, 27 e 28 deste repositório.
