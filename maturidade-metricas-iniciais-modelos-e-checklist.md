# Maturidade, Métricas Iniciais, Modelos e Checklist

> **Objetivo pedagógico:** avaliar a **maturidade** de um SOC por domínio, definir as **métricas iniciais** mais úteis (com definições precisas e consultas de exemplo), e usar **modelos** (carta do SOC e ficha de serviço) e um **checklist** de fundamentos.

## 1. Domínios de avaliação de maturidade

Os domínios abaixo seguem a lógica de modelos como o **SOC-CMM**, adaptados a este repositório.

| Domínio | Perguntas-chave | Pastas |
|---|---|---|
| **Negócio** | Há missão, escopo, patrocínio, orçamento e alinhamento aos riscos? | 01 e 02 |
| **Pessoas** | Papéis, competências, treinamento, retenção e carga de trabalho estão definidos? | 03 e 04 |
| **Processos** | Triagem, severidade, escalonamento e playbooks são padronizados? | 09 a 17 |
| **Tecnologia** | Telemetria, SIEM, EDR e automação cobrem os riscos? | 05, 06 e 20 a 22 |
| **Serviços** | Detecção, resposta, inteligência e caça são entregues com qualidade? | 07, 08, 18 e 19 |
| **Medição e melhoria** | Há métricas confiáveis, revisões e melhoria contínua? | 26 e 27 |

### Escala de maturidade (cinco níveis)

| Nível | Descrição | Evidência |
|---|---|---|
| 1. Inicial | Ações reativas, sem processos definidos | Relatos e exemplos isolados |
| 2. Repetível | Processos básicos e responsáveis definidos | Procedimentos simples e execução recorrente |
| 3. Definido | Processos documentados, padronizados e integrados | Políticas, playbooks e registros de execução |
| 4. Gerenciado | Medido, com metas e correção de desvios | Métricas, metas e revisões |
| 5. Otimizado | Melhoria contínua, automação e testes de eficácia | Automação, validação de detecções e melhoria registrada |

Exija **evidência** para cada pontuação, e defina o **nível-alvo** por domínio conforme o risco e a capacidade, e não "nível 5 em tudo".

## 2. Métricas iniciais recomendadas

| Métrica | Definição | Por que importa |
|---|---|---|
| **Cobertura de fontes críticas** | Fontes críticas integradas e saudáveis ÷ fontes críticas | Sem visibilidade, não há detecção |
| **Volume de alertas e taxa de falsos positivos** | Alertas por dia; falsos positivos ÷ alertas triados, por regra | Mede ruído e carga dos analistas |
| **MTTA** | Mediana do tempo entre o alerta gerado e o primeiro tratamento, por severidade | Mede a capacidade de resposta inicial |
| **MTTC** | Mediana do tempo entre a confirmação do incidente e a contenção | Mede a eficácia da resposta |
| **Incidentes por categoria e causa** | Contagem por tipo (phishing, malware, conta e nuvem) e causa raiz | Orienta prevenção e detecção |
| **Casos revisados sem desvios** | Casos de uma amostra revisados e conformes ÷ casos revisados | Mede a qualidade |
| **Cobertura de detecções (ATT&CK)** | Técnicas prioritárias com detecção validada ÷ técnicas prioritárias | Mede a cobertura de ameaças |

Defina **precisamente** os tempos (início e fim) e use **mediana e percentil 90**, separados por severidade; as definições e as demais métricas estão na pasta 26.

## 3. Análise em DuckDB (dados sintéticos)

`alertas.csv` (fictício):

```
id,severidade,regra,criado_em,reconhecido_em,resultado
A-1001,alta,Login de administrador de IP novo,2026-12-01 02:10,2026-12-01 02:18,verdadeiro_positivo
A-1002,media,Execucao de script suspeito,2026-12-01 09:00,2026-12-01 09:40,falso_positivo
A-1003,alta,Criacao de credencial em servico,2026-12-01 14:05,2026-12-01 14:30,verdadeiro_positivo
A-1004,baixa,Varredura de portas externa,2026-12-01 16:20,2026-12-02 09:00,falso_positivo
A-1005,media,Execucao de script suspeito,2026-12-02 10:10,2026-12-02 10:50,falso_positivo
```

```sql
-- MTTA (mediana, em minutos) por severidade e quantidade de alertas
SELECT severidade, count(*) AS alertas,
       round(quantile_cont(date_diff('minute', CAST(criado_em AS TIMESTAMP), CAST(reconhecido_em AS TIMESTAMP)), 0.5), 1) AS mtta_mediano_min
FROM read_csv_auto('alertas.csv')
GROUP BY severidade
ORDER BY CASE severidade WHEN 'critica' THEN 1 WHEN 'alta' THEN 2 WHEN 'media' THEN 3 ELSE 4 END;

-- Taxa de falsos positivos por regra (regras com mais de um alerta)
SELECT regra, count(*) AS alertas,
       round(100.0 * count(*) FILTER (WHERE resultado = 'falso_positivo') / count(*), 1) AS falsos_positivos_pct
FROM read_csv_auto('alertas.csv')
GROUP BY regra
HAVING count(*) > 1
ORDER BY falsos_positivos_pct DESC;
```

## 4. Modelos

### 4.1 Ficha de serviço do SOC

| Campo | Conteúdo |
|---|---|
| Serviço | Monitoramento e triagem de alertas |
| Descrição | Observação contínua, validação, enriquecimento e classificação |
| Clientes | Todas as unidades de negócio |
| Horário | 24x7 |
| Metas | MTTA: crítica 15 minutos, alta 30 minutos |
| Dependências | Fontes de log, SIEM, EDR, contatos de TI |
| Dono e contato | Gerente do SOC |
| Métricas | MTTA, taxa de falsos positivos e cobertura de fontes |
| Revisão | Semestral |

### 4.2 Resumo de carta do SOC (uma página)

| Seção | Conteúdo |
|---|---|
| Missão e escopo | Conforme o arquivo 1 |
| Serviços e metas | Conforme o arquivo 2 |
| Modelo de operação | Conforme o arquivo 3 |
| Autoridade e limites | Ações permitidas ao SOC sem aprovação |
| Governança | Patrocinador, comitê e frequência de relatórios |
| Indicadores | Métricas principais e metas |
| Aprovação | Nomes, cargos e data |

## 5. Plano de evolução inicial (90 dias)

| Período | Foco | Entregas |
|---|---|---|
| Dias 1 a 30 | Base | Carta do SOC, catálogo de serviços, inventário de fontes e métricas iniciais |
| Dias 31 a 60 | Visibilidade | Integração das fontes críticas, painel de cobertura, primeiras detecções mapeadas ao ATT&CK |
| Dias 61 a 90 | Operação | Playbooks de triagem e de escalonamento, rotina de revisão semanal e relatório mensal |

## 6. Checklist de fundamentos do SOC

**Organização:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 6.1 Estratégia e serviços

- [ ] Carta do SOC aprovada, com missão, escopo, constituency e autoridade
- [ ] Catálogo de serviços e metas de nível de serviço definidos
- [ ] Modelo de operação e de sourcing decidido e justificado
- [ ] Relação com CSIRT, TI, risco, jurídico e comunicação formalizada

### 6.2 Operação e tecnologia

- [ ] Ciclo de operação, estados de alerta e pontos de transferência documentados
- [ ] Arquitetura de referência e priorização de fontes definidas, com painel de cobertura
- [ ] Segurança do próprio SOC (acessos, MFA e registro das ações) implantada

### 6.3 Medição e melhoria

- [ ] Métricas iniciais definidas com precisão e coletadas de forma reproduzível
- [ ] Maturidade avaliada por domínio, com evidências e metas
- [ ] Revisões periódicas (semanal, mensal e trimestral) agendadas
- [ ] Referências e versões de normas registradas

## 7. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem impacto na cobertura de fontes críticas e na capacidade de resposta, com plano e prazos |
| Não conforme | Ausência de carta e de escopo, de cobertura das fontes críticas, de processo de triagem e escalonamento ou de métricas mínimas; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 8. Exemplo prático: avaliação inicial de maturidade

| Domínio | Nível atual | Nível-alvo (12 meses) | Observação |
|---|---|---|---|
| Negócio | 2 | 3 | Carta e patrocínio formalizados |
| Pessoas | 2 | 3 | Papéis definidos; falta plano de carreira e capacitação |
| Processos | 2 | 4 | Triagem informal; playbooks a criar |
| Tecnologia | 3 | 4 | SIEM e EDR em uso; cobertura de nuvem parcial |
| Serviços | 2 | 3 | Detecção reativa; caça inexistente |
| Medição | 1 | 3 | Métricas manuais e sem definições |

## 9. Casos de uso corporativos

- Autoavaliação anual de maturidade, apresentada ao comitê de riscos.
- Painel de métricas iniciais com definições versionadas.
- Plano de 90 dias para estruturar um SOC novo ou reorganizar um existente.

## 10. Normas e frameworks relevantes

- SOC-CMM; NIST CSF 2.0 (perfis e níveis); ISO/IEC 27004 (medição); MITRE: 11 Strategies
- ISO/IEC 27001:2022 (9.1); CIS Controls v8
- Pastas 26 e 27 deste repositório

## 11. Referências

- SOC-CMM. Modelo de maturidade de SOC.
- NIST. Cybersecurity Framework 2.0.
- ISO/IEC. ISO/IEC 27004.
