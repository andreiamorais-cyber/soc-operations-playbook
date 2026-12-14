# Modelos de Turnos e Escalas

> **Objetivo pedagógico:** comparar os **modelos de turnos** usados em SOCs, construir a **curva de demanda por hora** com dados reais, dimensionar a **cobertura mínima**, gerir **fadiga** e planejar a escala, com consultas em KQL e DuckDB.

> **Nota:** jornada, adicional noturno, intervalos, regimes como 12x36 e sobreaviso dependem da legislação e de acordos coletivos. **Confirme com RH e jurídico trabalhista.** Os exemplos são ilustrativos.

## 1. Modelos de cobertura

| Modelo | Descrição | Vantagens | Riscos |
|---|---|---|---|
| **Horário comercial com sobreaviso** | Equipe diurna; plantão fora do horário | Custo menor | Detecção e resposta noturnas lentas; sobrecarga do plantão |
| **Três turnos de 8 horas** | Manhã, tarde e noite | Jornada curta; passagens frequentes | Três passagens por dia; noites recorrentes |
| **Dois turnos de 12 horas** | Dia e noite (por exemplo, 12x36 ou escalas 4x3) | Menos passagens; mais dias de folga | Fadiga em 12 horas; regras trabalhistas específicas |
| ***Follow-the-sun*** | Equipes em fusos diferentes cobrem as 24 horas em horário diurno local | Sem trabalho noturno regular | Coordenação, consistência e passagens entre equipes |
| **MDR ou parceiro na madrugada** | Fornecedor cobre a janela noturna; equipe interna cobre o dia | Cobertura 24x7 com custo previsível | Contexto limitado; governança do fornecedor (pasta 01) |
| **Híbrido** | Equipe interna em 2 turnos e parceiro em picos ou feriados | Flexibilidade | Interfaces a gerir |

A escolha depende da **demanda por hora**, do **risco**, da **disponibilidade de pessoas** e dos **custos**.

## 2. Curva de demanda por hora

A demanda de um SOC não é uniforme: há picos no início do dia (e-mails de phishing), em horários de negócio e em janelas de manutenção. Dimensione a escala a partir da **curva real**.

### Consulta em KQL (volume por hora, fuso de Brasília)

```kusto
// Incidentes por hora do dia (UTC-3) e dia da semana nos últimos 90 dias
SecurityIncident
| where TimeGenerated > ago(90d)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| extend CriadoBRT = datetime_add('hour', -3, CreatedTime)
| summarize Incidentes = count() by Hora = hourofday(CriadoBRT), DiaSemana = dayofweek(CriadoBRT) / 1d
| order by DiaSemana asc, Hora asc
```

Use a **média por hora** (volume ÷ número de dias observados) e a distribuição por severidade para apoiar o dimensionamento.

### Cobertura por hora em DuckDB (dados sintéticos)

`demanda_por_hora.csv` (fictício):

```
hora,incidentes_medios,tma_minutos,analistas_escalados
0,3,14,2
2,2,14,2
6,10,15,2
8,24,16,3
10,31,16,3
14,26,15,3
18,12,14,2
22,5,14,2
```

```sql
-- Analistas necessários por hora (ocupação-alvo de 60%, piso de 2) e saldo em relação à escala
SELECT hora, incidentes_medios, analistas_escalados,
       greatest(2, ceil(incidentes_medios * tma_minutos / 60.0 / 0.60)) AS analistas_necessarios,
       analistas_escalados - greatest(2, ceil(incidentes_medios * tma_minutos / 60.0 / 0.60)) AS saldo
FROM read_csv_auto('demanda_por_hora.csv')
ORDER BY hora;
```

Saldos negativos indicam horas **subdimensionadas**; saldos muito positivos indicam capacidade ociosa que pode ser usada para caça, treinamento e melhoria.

## 3. Dimensionamento da equipe por modelo

```
fte_por_posto_24x7 = 168 x (1 + afastamentos) / horas_semanais_contratadas
```

| Parâmetro | Valor ilustrativo |
|---|---|
| Horas por semana de um posto 24x7 | 168 |
| Afastamentos (férias, licenças, treinamento e faltas) | 20% a 30% |
| Horas semanais contratadas | 40 (ou conforme o regime) |
| Resultado | Cerca de 5 a 5,5 pessoas por posto 24x7 |

Com dois postos 24x7 (mínimo de 2 analistas por turno), a equipe de triagem e investigação precisa de cerca de **10 a 11 pessoas**, além de líderes de turno e de funções de engenharia (pasta 02).

## 4. Fadiga e saúde nos turnos

| Risco | Medidas |
|---|---|
| **Trabalho noturno** | Rodízio previsível; limite de noites consecutivas; descanso entre jornadas; iluminação e pausas adequadas |
| **Turnos de 12 horas** | Intervalos, rotação de tarefas (fila, investigação e melhoria) e limites para horas extras |
| **Rodízios que invertem o ciclo de sono** | Preferir rotação no sentido horário (manhã, tarde e noite), com folgas após a noite |
| **Plantão e sobreaviso** | Distribuição justa; compensação; limite de acionamentos (pasta 03, arquivo 5) |
| **Incidentes longos** | Revezamento obrigatório (arquivo 4) |

## 5. Planejamento da escala

| Atividade | Prática |
|---|---|
| Publicação | Escala divulgada com pelo menos 4 semanas de antecedência |
| Trocas de turno | Regras claras para trocas entre analistas, com aprovação do líder e verificação de competências |
| Cobertura de competências | Cada turno tem pelo menos uma pessoa com competência em identidade, uma em nuvem e uma em endpoint, quando possível (pasta 03) |
| Feriados e picos | Escala especial e reforço de MDR |
| Férias e licenças | Calendário anual para evitar concentrações |
| Revisão | Trimestral, com os dados de demanda |

## 6. Legislação e acordos (pontos para confirmar)

| Tema | Pontos de atenção |
|---|---|
| Trabalho noturno | Adicional e hora noturna reduzida, conforme a legislação e os acordos aplicáveis |
| Regime 12x36 | Exige base legal ou acordo; verifique intervalos e feriados |
| Intervalos e descanso entre jornadas | Limites legais |
| Sobreaviso e plantão | Condições e remuneração conforme a legislação e o acordo coletivo |
| Banco de horas e horas extras | Limites e compensações |
| Terceirização de cobertura | Responsabilidades e requisitos contratuais |

## 7. Exemplo prático: escolha do modelo de turnos

| Item | Decisão |
|---|---|
| Situação | Demanda média de 110 incidentes por dia, picos entre 08h e 15h, e 12 pessoas |
| Opções | (A) 3 turnos de 8 horas; (B) 2 turnos de 12 horas; (C) 2 turnos de 12 horas com parceiro na madrugada |
| Avaliação | A: três passagens por dia, mais pontos de risco; B: duas passagens, mais folgas, mas fadiga; C: cobertura noturna terceirizada, equipe interna concentrada no pico |
| Decisão | Opção B com mínimo de 2 pessoas por turno, rotação de tarefas e limite de horas extras; revisão em 6 meses com os dados de fadiga e de erros |

## 8. Casos de uso corporativos

- Revisão trimestral da escala com a curva de demanda real.
- Política de trocas de turno e de cobertura de competências.
- Painel de cobertura por hora (necessário versus escalado).

## 9. Normas e frameworks relevantes

- MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center; SOC-CMM (pessoas e processos)
- ISO 45003 (saúde psicossocial); NIST CSF 2.0 (Govern: recursos)
- Legislação trabalhista e acordos coletivos aplicáveis (confirmar)

## 10. Checklist operacional: turnos e escalas

- [ ] Modelo de cobertura escolhido e justificado, com análise de custos e riscos
- [ ] Curva de demanda por hora e cobertura necessária calculadas com dados reais
- [ ] Equipe dimensionada com afastamentos e piso de cobertura
- [ ] Limites de fadiga, rodízio e descanso definidos
- [ ] Escala publicada com antecedência, regras de troca e cobertura de competências
- [ ] Requisitos trabalhistas confirmados com RH e jurídico
- [ ] Revisão trimestral

## 11. Referências

- MITRE. 11 Strategies of a World-Class Cybersecurity Operations Center.
- ISO. ISO 45003.
- Pastas 02 e 03 deste repositório.
