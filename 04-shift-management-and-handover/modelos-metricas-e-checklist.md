# Modelos, Métricas e Checklist

> **Objetivo pedagógico:** oferecer **modelos prontos** (plano de escala, formulário de passagem de turno, registro de comando de incidente e procedimento de falha de ferramenta), definir as **métricas** de turnos e passagem com consultas de exemplo, e usar um **checklist** completo.

## 1. Modelo de plano de escala

| Campo | Conteúdo |
|---|---|
| Período | Mês e trimestre |
| Modelo | 3x8, 12x36, híbrido ou outro |
| Cobertura mínima por turno | Analistas, líder de turno e plantonistas |
| Cobertura de competências | Identidade, nuvem e endpoint em cada turno |
| Trocas e regras | Quem aprova e prazos |
| Feriados e picos | Escala especial e reforços |
| Limites de fadiga | Noites consecutivas, descanso e horas extras |
| Aprovação | Gestor do SOC e RH |

## 2. Modelo de formulário de passagem de turno

| Bloco | Campos |
|---|---|
| Identificação | Data, turno que sai, turno que entra, líderes e hora |
| Situação geral | Volume, eventos relevantes e mudanças |
| Incidentes de alta severidade | Para cada um: S, B, A e R (arquivo 3), dono atual, dono seguinte, interlocutores e próxima atualização |
| Outros casos relevantes | Pendências e prazos |
| Riscos e atenção | Comportamentos observados e ativos críticos |
| Pendências | Aprovações e respostas de terceiros |
| Ferramentas e fontes | Falhas e atrasos |
| Comunicações | Realizadas e pendentes |
| Melhorias | Sugestões |
| Confirmação | Receptor repetiu o essencial: sim ou não; aceite do líder do turno que entra |

## 3. Modelo de registro de comando de incidente

| Hora | Evento ou decisão | Autor | Fonte ou evidência | Próxima ação | Responsável |
|---|---|---|---|---|---|
| (preencher) | (descrição) | (nome) | (referência) | (ação) | (nome) |

Inclua um bloco no topo com: incidente, severidade, gerente atual, equipe, canais e próxima atualização.

## 4. Modelo de procedimento de falha de ferramenta

| Campo | Conteúdo |
|---|---|
| Ferramenta e dono | SIEM, EDR, SOAR, casos ou canal |
| Critério de acionamento | Como confirmar a falha |
| Janela cega | Registro de início e de fim |
| Modo alternativo | Consoles e verificações manuais |
| Contatos e fornecedor | Telefones e contratos |
| Priorização | Ativos e identidades críticas |
| Recuperação | Verificação de perda de dados e reexecução de detecções |
| Revisão | Lições e ações |

## 5. Métricas de turnos e passagem

| Métrica | Definição | Meta ilustrativa |
|---|---|---|
| **Cobertura por hora** | Analistas escalados ÷ necessários por hora | Maior ou igual a 100% |
| **Completude da passagem** | Passagens com todos os blocos obrigatórios ÷ passagens | Acima de 95% |
| **Incidentes altos com dono e próxima ação na passagem** | Incidentes altos abertos com dono e ação ÷ incidentes altos abertos | 100% |
| **Tempo de retomada** | Do início do turno à primeira ação em incidente alto aberto (mediana e P90) | Abaixo de 15 minutos |
| **Incidentes sem atualização** | Incidentes altos abertos sem atualização acima do limite | Zero |
| **Incidentes perdidos na troca** | Incidentes que ficaram sem ação durante a troca ou depois dela | Zero |
| **Horas extras por pessoa** | Horas extras mensais | Abaixo de 5 |
| **Cumprimento da sobreposição** | Trocas com a sobreposição prevista ÷ trocas | Acima de 95% |
| **Passagem de comando em incidentes longos** | Incidentes longos com registro de comando completo ÷ incidentes longos | 100% |
| **Satisfação com a passagem** | Pesquisa com quem recebe | Acima de 4 de 5 |

### Consulta de sobreposição e horas extras em DuckDB (dados sintéticos)

`trocas.csv` (fictício):

```
data,turno_entrada,sobreposicao_minutos,horas_extras_saida_min
2026-12-01,dia,30,0
2026-12-01,noite,10,45
2026-12-02,dia,30,0
2026-12-02,noite,5,60
2026-12-03,dia,25,15
```

```sql
-- Cumprimento da sobreposição mínima (30 minutos) e horas extras na saída, por turno de entrada
SELECT turno_entrada,
       count(*) AS trocas,
       round(100.0 * count(*) FILTER (WHERE sobreposicao_minutos >= 30) / count(*), 1) AS sobreposicao_cumprida_pct,
       round(avg(horas_extras_saida_min), 1) AS media_horas_extras_min
FROM read_csv_auto('trocas.csv')
GROUP BY turno_entrada
ORDER BY turno_entrada;
```

## 6. Checklist de turnos e passagem

**Organização:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 6.1 Escalas e funções

- [ ] Modelo de turnos escolhido com base na curva de demanda e em limites de fadiga
- [ ] Escala publicada com antecedência, regras de troca e cobertura de competências
- [ ] Funções atribuídas no início de cada turno; rotina de início e de fim de turno

### 6.2 Passagem

- [ ] Sobreposição mínima, formulário padronizado e passagem verbal e escrita com confirmação
- [ ] Todo incidente aberto com dono e próxima ação; reatribuição com aceite
- [ ] Relatório automático de casos abertos e alerta de incidente sem atualização

### 6.3 Continuidade e comunicação

- [ ] Comando de incidentes longos, revezamento e registro de comando
- [ ] Runbooks de falha de ferramentas e exercícios periódicos
- [ ] Canais, convenções, TLP, lista de contatos e canal alternativo testados
- [ ] Métricas de passagem revisadas semanalmente; revisão trimestral do modelo

## 7. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem impacto na retomada de incidentes altos e na cobertura crítica, com plano e prazos |
| Não conforme | Ausência de protocolo de passagem, de dono em incidentes altos, de sobreposição, de runbooks de falha ou de canal alternativo; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 8. Normas e frameworks relevantes

- NIST SP 800-61 Rev. 3; ISO/IEC 27035; ISO 22301; MITRE: 11 Strategies
- SOC-CMM; ISO/IEC 27004 (medição)
- Pasta 27 deste repositório (definições de métricas)

## 9. Referências

- NIST. SP 800-61 Rev. 3.
- MITRE. 11 Strategies of a World-Class Cybersecurity Operations Center.
- Pastas 02, 03 e 27 deste repositório.
