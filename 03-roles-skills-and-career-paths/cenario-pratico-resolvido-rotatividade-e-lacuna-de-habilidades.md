# Cenário Prático Resolvido: Rotatividade e Lacuna de Habilidades

> **Objetivo pedagógico:** resolver, passo a passo, o problema de um SOC com **alta rotatividade** e **lacunas de habilidades**: diagnosticar com dados (revisões de qualidade, distribuição de carga e entrevistas de desligamento), identificar as causas, aplicar soluções (papéis, matriz, onboarding, carreira, plantão, runbooks e qualidade) e verificar os resultados.

> **Cenário realista, composto e fictício**, baseado em padrões comuns de operação. Organização, números e eventos foram inventados para treinamento.

## 1. O problema

A **Nova Aurora Seguros** tem um SOC de 14 pessoas que opera com Microsoft Sentinel e Defender XDR.

| Sintoma | Situação inicial |
|---|---|
| Rotatividade anual | 43% (6 saídas em 12 meses) |
| Tempo até a autonomia de novos analistas | 5,5 meses |
| Erros de classificação em casos revisados | 22%, concentrados em incidentes de identidade e de nuvem |
| Concentração de escalonamentos | 70% dos escalonamentos caem em duas pessoas (L3) |
| Promoções nos últimos 2 anos | Nenhuma |
| Plantão | Fim de semana a cada 2 semanas para a mesma equipe |
| **Evento grave** | Um analista com 4 meses de casa classificou como benigna a criação de uma chave de acesso privilegiada em nuvem; o atacante operou por 36 horas antes de a detecção ser reavaliada por outro analista |

**Pergunta:** o problema é "falta de pessoas qualificadas no mercado" ou **falhas na forma como o SOC forma, distribui e retém** suas pessoas?

## 2. Passo 1: diagnóstico com dados

### 2.1 Qualidade por categoria de incidente (DuckDB)

`revisoes_qa.csv` (fictício; revisões de 5% dos casos nos últimos 6 meses):

```
caso_id,analista,meses_de_casa,categoria,erro_classificacao,erro_contencao
C-2001,Ana,14,endpoint,nao,nao
C-2002,Bruno,3,identidade,sim,nao
C-2003,Bruno,3,nuvem,sim,sim
C-2004,Carla,26,nuvem,nao,nao
C-2005,Diego,5,identidade,sim,nao
C-2006,Eva,2,email,nao,nao
C-2007,Diego,5,nuvem,sim,sim
C-2008,Ana,14,identidade,nao,nao
```

```sql
-- Taxa de erro de classificação e de contenção por categoria
SELECT categoria,
       count(*) AS casos_revisados,
       round(100.0 * count(*) FILTER (WHERE erro_classificacao = 'sim') / count(*), 1) AS erro_classificacao_pct,
       round(100.0 * count(*) FILTER (WHERE erro_contencao = 'sim') / count(*), 1) AS erro_contencao_pct
FROM read_csv_auto('revisoes_qa.csv')
GROUP BY categoria
ORDER BY erro_classificacao_pct DESC;

-- Taxa de erro por faixa de tempo de casa
SELECT CASE WHEN meses_de_casa < 6 THEN 'menos de 6 meses'
            WHEN meses_de_casa < 18 THEN '6 a 18 meses'
            ELSE 'mais de 18 meses' END AS faixa,
       count(*) AS casos_revisados,
       round(100.0 * count(*) FILTER (WHERE erro_classificacao = 'sim') / count(*), 1) AS erro_classificacao_pct
FROM read_csv_auto('revisoes_qa.csv')
GROUP BY faixa
ORDER BY faixa;
```

**Achados (fictícios):** os erros se concentram em **identidade e nuvem** (taxa acima de 35%), e em analistas com **menos de 6 meses de casa**, o que aponta para **falha de formação**, e não de "perfil" das pessoas.

### 2.2 Concentração de escalonamentos (DuckDB)

`escalonamentos.csv` (fictício):

```
caso_id,de,para
C-3001,Bruno,Marta
C-3002,Diego,Marta
C-3003,Eva,Paulo
C-3004,Ana,Marta
C-3005,Bruno,Paulo
C-3006,Diego,Marta
C-3007,Carla,Rafael
```

```sql
-- Participação de cada destinatário nos escalonamentos
SELECT para AS destinatario,
       count(*) AS escalonamentos,
       round(100.0 * count(*) / sum(count(*)) OVER (), 1) AS participacao_pct
FROM read_csv_auto('escalonamentos.csv')
GROUP BY para
ORDER BY escalonamentos DESC;
```

**Achado:** as duas pessoas L3 recebem 70% dos escalonamentos: **dependência crítica**, risco de saída e de esgotamento.

### 2.3 Distribuição de carga no SIEM (KQL)

```kusto
SecurityIncident
| where TimeGenerated > ago(30d)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| extend Analista = tostring(Owner.assignedTo)
| where isnotempty(Analista)
| summarize Incidentes = count(), IncidentesAltos = countif(Severity == "High") by Analista
| order by IncidentesAltos desc
```

**Achado:** quase todos os incidentes de severidade alta são atribuídos às mesmas quatro pessoas.

### 2.4 Entrevistas de desligamento (síntese qualitativa)

| Tema citado | Ocorrências (6 saídas) |
|---|---|
| Falta de perspectiva de crescimento | 5 |
| Plantões frequentes e desiguais | 4 |
| Sensação de despreparo em nuvem e identidade e medo de errar | 4 |
| Ruído excessivo e trabalho repetitivo | 3 |
| Remuneração abaixo do mercado | 2 |

### 2.5 Linha do tempo do onboarding atual

Não havia plano estruturado: o novo analista recebia acessos, lia a documentação e começava a triagem em 2 semanas, com pouca revisão. A autonomia, na prática, surgia depois de **5 a 6 meses**, por tentativa e erro.

## 3. Passo 2: causas raiz

| Porquê | Resposta |
|---|---|
| Por que ocorrem erros em identidade e nuvem? | Poucos analistas têm competência nessas áreas e não há runbooks nem treinamento específico |
| Por que os novos analistas erram mais? | Onboarding informal, sem laboratórios, sem acompanhamento e sem revisão de 100% dos casos iniciais |
| Por que as pessoas saem? | Sem trilha de carreira, plantões injustos e medo constante de errar |
| Por que o conhecimento está concentrado? | Sem matriz de competências, mentoria ou runbooks, os casos complexos vão sempre às mesmas pessoas |
| Por que o evento grave não foi percebido? | A qualidade dos casos novos não era revisada em tempo útil e o runbook de credenciais em nuvem não existia |

**Causa raiz:** falta de um **sistema de desenvolvimento de pessoas** (papéis, competências, formação e carreira) e de **sustentabilidade da carga**, e não escassez de talento.

## 4. Passo 3: soluções

| Solução | Ações | Pastas e arquivos |
|---|---|---|
| **1. Papéis e níveis redefinidos** | Catálogo de papéis; níveis Analista I, II e III; pods de identidade e e-mail e de nuvem e endpoint | Arquivo 1 |
| **2. Matriz de competências** | Avaliação inicial de todos, com evidências; análise de lacunas coletivas e individuais | Arquivo 2 |
| **3. Onboarding estruturado** | Plano de 30, 60 e 90 dias; buddy; laboratórios; revisão de 100% dos casos nos primeiros 60 dias; validação de autonomia | Arquivo 4 |
| **4. Trilha de carreira** | Escadas técnica e de gestão; critérios e ciclo semestral de promoção; rodízio para engenharia de detecção e caça | Arquivo 3 |
| **5. Plantão e carga** | Escala de 1 em 6 semanas; compensação; limites; balanceamento por pods; redução do ruído | Arquivo 5 e pasta 02 |
| **6. Runbooks de identidade e nuvem** | Runbooks de conta comprometida, de chave de acesso e de atividade privilegiada em nuvem; aprovação do L3 | Pasta 28 |
| **7. Programa de qualidade com coaching** | Revisão semanal de 10% dos casos novos e de 5% dos demais; feedback individual; casos-tipo discutidos em grupo | Pasta 28 |
| **8. Redução da dependência de L3** | Mentoria, revisão por pares e criação de um terceiro L3 por promoção interna | Arquivo 3 |
| **9. Remuneração e reconhecimento** | Revisão de faixas por nível; reconhecimento de contribuições | Arquivo 5 |
| **10. Governança** | Revisão mensal dos indicadores de pessoas pelo gestor; trimestral pelo comitê | Pasta 27 |

### 4.1 Ação de resposta ao evento grave

| Ação | Descrição |
|---|---|
| Revisão sem atribuição de culpa | A análise do caso apontou falhas de runbook, de supervisão e de formação |
| Detecção ajustada | Alerta de criação de credencial em nuvem passou a **severidade alta**, com tarefa de resposta obrigatória |
| Revisão obrigatória | Todo incidente de identidade e de nuvem de severidade média ou alta exige segundo par de olhos nos primeiros 60 dias de um analista |
| Aprendizado | Caso-tipo incorporado ao treinamento (laboratório) |

## 5. Passo 4: verificar os resultados

### 5.1 Resultados após 12 meses (fictícios)

| Indicador | Antes | Depois |
|---|---|---|
| Rotatividade anual | 43% | 14% |
| Tempo até a autonomia | 5,5 meses | 10 semanas |
| Erros de classificação nos casos revisados | 22% | 7% |
| Erros em identidade e nuvem | 38% | 9% |
| Concentração de escalonamentos nos dois L3 | 70% | 38% |
| Promoções internas | 0 | 4 |
| Horas extras por pessoa por mês | 19 | 4 |
| Pesquisa de engajamento (positivas) | 52% | 81% |
| Tempo para reclassificar um erro de severidade em incidentes graves | 36 horas | 2 horas (revisão obrigatória) |

### 5.2 Consultas de acompanhamento

```sql
-- Evolução trimestral da taxa de erro de classificação (DuckDB), com a data da revisão em revisoes_qa.csv
SELECT date_trunc('quarter', CAST(data_revisao AS DATE)) AS trimestre,
       count(*) AS casos_revisados,
       round(100.0 * count(*) FILTER (WHERE erro_classificacao = 'sim') / count(*), 1) AS erro_classificacao_pct
FROM read_csv_auto('revisoes_qa.csv')
GROUP BY trimestre
ORDER BY trimestre;
```

(Acrescente a coluna `data_revisao` ao CSV de revisões para essa análise.)

### 5.3 Verificações de sustentabilidade

| Verificação | Como |
|---|---|
| Os ganhos se mantêm | Indicadores mensais por 12 meses |
| A qualidade não depende de poucas pessoas | Concentração de escalonamentos abaixo de 40% |
| As promoções são justas | Calibração e registro de critérios |
| A cultura sem culpa funciona | Pesquisa de segurança psicológica e número de erros reportados espontaneamente |

## 6. Armadilhas da solução

| Armadilha | Consequência | Prevenção |
|---|---|---|
| Usar as métricas de erro para punir analistas | Medo, ocultação de erros e saídas | Coaching e cultura sem culpa; dados agregados para decisões |
| Promover por tempo de casa, e não por evidências | Percepção de injustiça | Critérios e calibração |
| Treinar sem tempo protegido | Treinamento ignorado | Horas reservadas por semana |
| Reduzir plantão sem aumentar a capacidade | Cobertura insuficiente | Dimensionamento e apoio de MDR para picos |
| Ignorar a remuneração | Saídas continuam | Revisão de faixas e equidade interna |
| Terceirizar o problema (contratar só experientes) | Custo alto e rotatividade | Formar internamente e contratar para o potencial |

## 7. Lições do cenário

- Erros de analistas novos costumam indicar **falhas de formação e de processo**, e não de talento.
- **Dados** (qualidade, concentração de carga e entrevistas de desligamento) tornam o problema visível e priorizável.
- **Carreira visível, carga sustentável e cultura sem culpa** sustentam a retenção.
- **Runbooks e revisão** protegem o SOC enquanto as pessoas evoluem.
- **Medir pessoas** é um instrumento de desenvolvimento, e não de punição.

## 8. Perguntas para discussão

1. Que outros dados você coletaria para entender as saídas, além das entrevistas de desligamento?
2. Como equilibraria a revisão de 100% dos casos de novos analistas com a capacidade dos revisores?
3. Que critérios usaria para promover o terceiro analista L3?
4. Como reduziria o plantão sem comprometer a cobertura 24x7?
5. Como comunicaria à diretoria que o investimento em formação reduz risco, e não apenas custo?

## 9. Exercícios

1. Crie um `revisoes_qa.csv` fictício com 60 casos e reproduza as duas consultas do item 2.1; escreva as conclusões.
2. Monte a matriz de competências (arquivo 2) para cinco pessoas fictícias e priorize os treinamentos por lacuna.
3. Escreva um plano de onboarding de 90 dias para um analista L1 com experiência em redes, mas sem experiência em SIEM.
4. Desenhe a política de plantão (arquivo 5) para uma equipe de 12 pessoas em 24x7 e calcule a frequência de plantão por pessoa.
5. Redija o runbook de seis passos para a criação de uma credencial privilegiada em nuvem (ligando à pasta 16).

## 10. Normas e frameworks relevantes

- NIST SP 800-181 Rev. 1 (NICE); ENISA ECSF; SOC-CMM (pessoas); MITRE: 11 Strategies
- ISO/IEC 27001:2022 (competência e conscientização); ISO 45003; LGPD (dados de desempenho)
