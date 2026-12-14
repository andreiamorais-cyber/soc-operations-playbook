# Modelos, Métricas e Checklist

> **Objetivo pedagógico:** oferecer **modelos prontos** (canvas do modelo operacional, matriz de autoridade, planilha de capacidade e OLA), definir as **métricas** do modelo operacional e usar um **checklist** completo.

## 1. Canvas do modelo operacional (uma página)

| Bloco | Conteúdo a preencher |
|---|---|
| Missão e serviços | Carta e catálogo (pasta 01) |
| Clientes e interfaces | Unidades, TI, nuvem, identidade, jurídico e fornecedores |
| Estrutura | Níveis, pods ou híbrido; funções e turnos |
| Governança | Fóruns, RACI, autoridade e relatórios |
| Processos | Alertas, incidentes, mudanças de detecção, problemas e conhecimento |
| Tecnologia e dados | Plataformas e fontes prioritárias |
| Capacidade | Carga, ocupação-alvo, FTE e piso de cobertura |
| Custos | Pessoas, plataformas, telemetria e terceiros |
| Indicadores | Métricas principais e metas |
| Riscos do modelo | Dependências, pessoas-chave e fornecedores |
| Evolução | Metas e iniciativas dos próximos 12 meses |

## 2. Modelo de matriz de autoridade

| Ação | Quem pode executar | Condição | Aprovação necessária | Notificação | Registro |
|---|---|---|---|---|---|
| (preencher) | (nível) | (critério) | (papel) | (quem) | (onde) |

Preencha pelo menos: isolamento de endpoint, bloqueio de indicadores, remoção de e-mail, revogação de sessões, desabilitar conta comum, desabilitar conta privilegiada, alterar regra de firewall e desligar serviço.

## 3. Modelo de OLA

| Campo | Conteúdo |
|---|---|
| Partes | SOC e equipe interna |
| Objetivo e escopo | Serviços cobertos |
| Metas | Tempos por severidade |
| Canais e contatos | Plantão, fila e telefone |
| Medição | Fonte dos dados e relatório |
| Exceções | Situações fora do acordo |
| Revisão | Frequência e responsáveis |

## 4. Planilha de capacidade (campos)

| Campo | Fonte |
|---|---|
| Incidentes por dia e por severidade | `SecurityIncident` |
| TMA por severidade | Carimbos de tempo do caso |
| Ocupação-alvo | Política do SOC |
| Afastamentos | RH |
| Piso de cobertura | Política do SOC |
| FTE necessários | Fórmulas do arquivo 4 |
| FTE atuais | RH |
| Lacuna | Necessários menos atuais |

## 5. Métricas do modelo operacional

| Métrica | Definição | Meta ilustrativa |
|---|---|---|
| **Volume por analista** | Incidentes por analista por turno | Dentro da capacidade modelada |
| **Ocupação da fila** | Horas de trabalho ÷ horas disponíveis | 50% a 70% |
| **Taxa de ruído** | (Falsos positivos + positivos benignos) ÷ incidentes fechados | Decrescente (por regra) |
| **MTTA por severidade** | Mediana e P90 | Dentro dos SLAs |
| **Cumprimento de SLAs e OLAs** | Atendimentos no prazo ÷ atendimentos | Acima de 90% |
| **Idade da fila** | Incidentes abertos acima do prazo | Zero além do prazo |
| **Casos revisados sem desvios** | Amostra revisada e conforme | Acima de 90% |
| **Regras revisadas no trimestre** | Regras ruidosas revisadas ÷ regras ruidosas | 100% |
| **Retenção e carga de pessoas** | Rotatividade e horas extras | Estáveis e baixas |
| **Custo de telemetria por valor** | GB ingeridos por fonte versus detecções úteis | Decrescente nas fontes de baixo valor |

### Consulta de ocupação de fila em DuckDB (dados sintéticos)

`fila_diaria.csv` (fictício):

```
dia,incidentes,tma_minutos,analistas_disponiveis_por_dia
2026-12-01,110,14,2.0
2026-12-02,125,15,2.0
2026-12-03,98,13,2.0
```

```sql
-- Ocupação diária: horas de trabalho ÷ horas disponíveis (24 horas por analista simultâneo)
SELECT dia,
       round(incidentes * tma_minutos / 60.0, 1) AS horas_de_trabalho,
       round(analistas_disponiveis_por_dia * 24.0, 1) AS horas_disponiveis,
       round(100.0 * (incidentes * tma_minutos / 60.0) / (analistas_disponiveis_por_dia * 24.0), 1) AS ocupacao_pct
FROM read_csv_auto('fila_diaria.csv')
ORDER BY dia;
```

## 6. Checklist do modelo operacional

**Organização:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 6.1 Modelo e governança

- [ ] Modelo-alvo documentado, com princípios, estrutura e plano de evolução
- [ ] Fóruns, RACI, SLAs, OLAs e relatórios definidos e em funcionamento
- [ ] Matriz de autoridade aprovada e publicada

### 6.2 Processos e capacidade

- [ ] Processos centrais mapeados; estados do caso, campos e classificações padronizados
- [ ] Carga, ocupação, FTE e piso de cobertura calculados com dados reais
- [ ] Custos de telemetria por valor de detecção; orçamento ligado a resultados

### 6.3 Integração e melhoria

- [ ] Interfaces e OLAs com TI, nuvem, identidade, jurídico, RH e fornecedores
- [ ] Plantão, canal de crise e mudanças emergenciais testados
- [ ] Comitê de ajuste de detecções semanal; revisão por amostragem dos casos
- [ ] Revisão trimestral do modelo, das métricas e da capacidade

## 7. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem impacto nos SLAs críticos e na autoridade de contenção, com plano e prazos |
| Não conforme | Ausência de matriz de autoridade, de governança, de dimensionamento ou de OLAs críticos; ocupação da fila acima de 80% sem plano; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 8. Normas e frameworks relevantes

- SOC-CMM; MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center
- NIST CSF 2.0 (Govern e Respond); ISO/IEC 27001:2022 (9.1); ISO/IEC 27004
- Pasta 27 deste repositório (definições de métricas)

## 9. Referências

- SOC-CMM. Modelo de maturidade de SOC.
- Pastas 01, 03, 04 e 27 deste repositório.
