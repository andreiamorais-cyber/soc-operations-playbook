# Capacidade, Dimensionamento e Custos

> **Objetivo pedagógico:** calcular a **carga de trabalho** do SOC, dimensionar a **equipe** (postos por turno e equivalentes de tempo integral), entender os **custos de telemetria** e construir um **modelo orçamentário**, com uma planilha de cálculo reproduzível em DuckDB.

> **Nota:** os parâmetros (ocupação, afastamentos e tempos de tratamento) são **ilustrativos**: use os dados do seu SOC. Preços e camadas de armazenamento do Sentinel mudam: **confirme na documentação e no contrato vigentes**.

## 1. Carga de trabalho

| Elemento | Definição |
|---|---|
| **Volume** | Incidentes (ou alertas) por dia, por severidade e por turno |
| **Tempo médio de tratamento (TMA)** | Minutos de trabalho por incidente, incluindo triagem, investigação e registro |
| **Horas de trabalho por dia** | Volume × TMA ÷ 60 |
| **Variabilidade** | Picos por horário, por dia da semana e por campanhas |
| **Trabalho fora da fila** | Reuniões, treinamento, ajuste de regras, caça e melhoria |

```
horas_de_trabalho_por_dia = incidentes_por_dia x tma_minutos / 60
```

## 2. Ocupação e reserva de capacidade

Um SOC com analistas ocupados 100% do tempo **não consegue absorver picos nem melhorar**. A **ocupação-alvo** da fila costuma ficar entre **50% e 70%** do tempo disponível, reservando o restante para incidentes graves, picos, caça, treinamento e ajuste de regras.

| Faixa de ocupação | Efeito |
|---|---|
| Abaixo de 40% | Capacidade ociosa; possível excesso de equipe ou automação eficaz |
| 50% a 70% | Equilíbrio entre eficiência e resiliência |
| Acima de 80% | Risco de fila crescente, atrasos e exaustão |

## 3. Dimensionamento da equipe

```
analistas_simultaneos = horas_de_trabalho_por_dia / ocupacao_alvo / 24
fte_necessarios = analistas_simultaneos x 168 x (1 + afastamentos) / horas_semanais_contratadas
```

| Parâmetro | Significado | Valor ilustrativo |
|---|---|---|
| 168 | Horas em uma semana, para cobertura 24x7 | 168 |
| Afastamentos (*shrinkage*) | Férias, folgas, licenças, treinamento e absenteísmo | 20% a 30% |
| Horas semanais contratadas | Jornada | 40 |
| Piso de cobertura | Mínimo de postos 24x7 independentemente da carga (por exemplo, 2 analistas por turno) | 2 |

O resultado é o maior valor entre o **cálculo de carga** e o **piso de cobertura**. Um posto 24x7 exige, com 40 horas semanais e 25% de afastamentos, cerca de **5,25 pessoas**.

### Cálculo em DuckDB (dados sintéticos)

`cenarios_de_carga.csv` (fictício):

```
cenario,incidentes_por_dia,tma_minutos
antes,480,22
depois,110,14
```

```sql
WITH parametros AS (
  SELECT 0.60 AS ocupacao_alvo, 0.25 AS afastamentos, 40.0 AS horas_semanais, 2 AS piso_postos_24x7
),
carga AS (
  SELECT cenario, incidentes_por_dia, tma_minutos,
         incidentes_por_dia * tma_minutos / 60.0 AS horas_de_trabalho_dia
  FROM read_csv_auto('cenarios_de_carga.csv')
)
SELECT c.cenario,
       round(c.horas_de_trabalho_dia, 1) AS horas_de_trabalho_dia,
       round(c.horas_de_trabalho_dia / p.ocupacao_alvo / 24, 2) AS analistas_simultaneos,
       round(c.horas_de_trabalho_dia / p.ocupacao_alvo / 24 * 168 * (1 + p.afastamentos) / p.horas_semanais, 1) AS fte_pela_carga,
       round(p.piso_postos_24x7 * 168 * (1 + p.afastamentos) / p.horas_semanais, 1) AS fte_pelo_piso
FROM carga c CROSS JOIN parametros p
ORDER BY c.cenario;
```

Resultado esperado com os dados do exemplo: no cenário "antes", cerca de **64 FTE** pela carga (inviável); no "depois", cerca de **9,4 FTE** pela carga e **10,5 FTE** pelo piso. O exemplo mostra que **o problema era o volume**, e não a falta de pessoas.

## 4. Custo de telemetria

| Elemento | Considerações |
|---|---|
| **Volume ingerido** | GB por dia, por fonte; é o principal fator de custo em SIEMs baseados em volume |
| **Camadas e retenção** | Dados de detecção em camada de análise; dados de investigação e de conformidade em camadas de menor custo ou em *data lake* (confirmar as opções vigentes do Sentinel) |
| **Valor de detecção por GB** | Fontes de alto volume e baixo valor (por exemplo, registros de depuração) devem ser filtradas ou enviadas a camadas baratas |
| **Contratos por compromisso** | Reservas de capacidade podem reduzir o custo unitário; exigem previsão confiável |
| **Custos associados** | Consultas, automação (execuções de fluxos), armazenamento e licenças de produtos de segurança |

### Consulta de volume por tabela no Sentinel (KQL)

```kusto
// Volume ingerido por tabela nos últimos 30 dias (em GB), para orientar decisões de custo
Usage
| where TimeGenerated > ago(30d)
| where IsBillable == true
| summarize VolumeGB = round(sum(Quantity) / 1024, 1) by DataType
| order by VolumeGB desc
```

A tabela `Usage` informa a ingestão faturável por tipo de dados (o campo `Quantity` está em MB).

## 5. Modelo orçamentário do SOC

| Categoria | Componentes | Observações |
|---|---|---|
| **Pessoas** | Salários, benefícios, treinamento, certificações, rotatividade e contratação | Em geral, a maior parcela; considere a reposição |
| **Plataformas** | SIEM, EDR e XDR, SOAR, inteligência, gestão de casos e nuvem | Licenças e consumo |
| **Telemetria** | Ingestão, retenção e armazenamento | Governar por valor de detecção |
| **Terceiros** | MDR, inteligência, consultoria e testes | Contratos e SLAs |
| **Laboratório e melhoria** | Ambiente de testes, validação de detecções e exercícios | Muitas vezes esquecido |
| **Contingência** | Resposta a incidentes e picos | Reserva |

Apresente o orçamento ligado a **resultados** (cobertura, tempos e riscos reduzidos), e não apenas a custos.

## 6. Planejamento de contratação e de capacitação

| Atividade | Prática |
|---|---|
| Lead time de contratação | Considere 3 a 6 meses entre a aprovação e a produtividade plena |
| Curva de aprendizado | Novos analistas levam semanas até a autonomia; planeje acompanhamento (pasta 03) |
| Retenção | Trilhas de carreira, rodízio entre triagem e especialidades e carga sustentável |
| Redução de dependência | Documentação, runbooks e capacitação cruzada |

## 7. Exemplo prático: justificativa de orçamento

| Item | Antes | Depois |
|---|---|---|
| Incidentes por dia | 480 | 110 |
| Horas de trabalho por dia | 176 | 25,7 |
| FTE exigidos para ocupação de 60% | Cerca de 64 | Cerca de 9,4 (piso de 10,5) |
| Pessoas atuais | 12 | 12 |
| Conclusão | Contratar 52 pessoas seria inviável | Reduzir o volume torna a equipe atual suficiente e libera 20% para caça e melhoria |

## 8. Casos de uso corporativos

- Planilha de capacidade atualizada trimestralmente com os dados reais do SOC.
- Plano de custos de telemetria revisado semestralmente por valor de detecção.
- Justificativa de contratação com cenários de carga e de piso de cobertura.

## 9. Normas e frameworks relevantes

- MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center (capacidade e retenção de pessoas); SOC-CMM (domínios de pessoas e de negócio)
- NIST CSF 2.0 (Govern: recursos); ISO/IEC 27001:2022 (recursos e competência)

## 10. Checklist operacional: capacidade e custos

- [ ] Volume, TMA e horas de trabalho medidos com dados reais, por severidade e por turno
- [ ] Ocupação-alvo, afastamentos e piso de cobertura definidos
- [ ] Cálculo de FTE reproduzível e revisado trimestralmente
- [ ] Custos de telemetria analisados por valor de detecção; camadas e retenção definidas
- [ ] Orçamento por categoria, ligado a resultados
- [ ] Plano de contratação e de capacitação, com lead time realista
- [ ] Revisão anual do modelo de custos

## 11. Referências

- MITRE. 11 Strategies of a World-Class Cybersecurity Operations Center.
- Microsoft. Documentação de preços, camadas e retenção do Microsoft Sentinel (versão vigente).
- Pastas 03, 05, 06 e 27 deste repositório.
