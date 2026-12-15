# Modelos, Métricas e Checklist

> **Objetivo pedagógico:** oferecer **modelos prontos** (cabeçalho padrão de consulta, ficha de detecção, revisão de consulta e plano de treinamento em KQL), um **guia rápido** da linguagem, as **métricas** de qualidade das consultas e um **checklist** completo.

## 1. Cabeçalho padrão de consulta (documentação no próprio código)

```kusto
// ID: CONS-0021
// Nome: Pulverização de senhas por IP
// Objetivo: detectar um IP que testa poucas senhas em muitos usuários
// Hipótese: atacantes usam pulverização contra autenticação legada ou sem MFA
// Técnicas ATT&CK: T1110.003
// Fontes: SigninLogs
// Janela e frequência sugeridas: 1 hora; a cada 15 minutos
// Entidades: IP (IPAddress), contas (ContasComSucesso)
// Falsos positivos conhecidos: proxies corporativos; aplicações com credenciais antigas
// Resposta: playbook de conta comprometida (pasta 15)
// Dono: Engenharia de detecção
// Versão: 1.2 | Revisado em: 2026-12-09
SigninLogs
| where TimeGenerated > ago(1h)
| ...
```

## 2. Modelo de ficha de detecção (resumo)

| Campo | Conteúdo |
|---|---|
| Identificador e nome | DET-0042 |
| Hipótese e ameaça | Descrição |
| Técnicas ATT&CK | Identificadores |
| Fontes e tabelas | Tabelas e campos necessários |
| Consulta e versão | Referência no repositório |
| Entidades e detalhes personalizados | Colunas mapeadas |
| Janela, frequência e limiar | Valores e justificativa |
| Testes | Dados históricos, simulação e resultados |
| Ruído esperado | Estimativa e exceções |
| Resposta | Playbook e tarefas |
| Dono e revisão | Nome e data |

## 3. Modelo de revisão de consulta (por pares)

| Critério | Pergunta | Aprovado |
|---|---|---|
| Correção | A consulta faz o que a hipótese descreve? | |
| Desempenho | Filtros de tempo e de tabela no início? Junções reduzidas? `has` em vez de `contains`? | |
| Resultados | Saída com entidades e contexto? | |
| Ruído | Teste em 30 dias de dados com taxa de ruído aceitável? | |
| Exceções | Listas controladas com dono e revisão? | |
| Segurança e privacidade | Evita expor dados pessoais desnecessários? | |
| Documentação | Cabeçalho completo? | |
| Testes | Casos positivos e negativos conhecidos? | |

## 4. Guia rápido (cola)

| Tarefa | Padrão |
|---|---|
| Filtrar por tempo | `| where TimeGenerated > ago(24h)` |
| Contar por categoria | `| summarize count() by Campo` |
| Top N | `| top 10 by Contagem desc` |
| Contagem distinta | `dcount(Campo)` |
| Último estado por chave | `summarize arg_max(TimeGenerated, *) by Chave` |
| Intervalo de tempo | `bin(TimeGenerated, 1h)` |
| Conter termos | `has_any ("a", "b")` |
| Lista de valores | `in~ ("a", "b")` |
| Acessar JSON | `tostring(Obj.campo)` |
| Expandir lista | `mv-expand x = Lista to typeof(string)` |
| Novidade (primeira vez) | `join kind=leftanti Historico on Chave` |
| Enriquecer | `lookup kind=leftouter Dimensao on Chave` |
| Reunir fontes | `union withsource=Origem A, B` |
| Condição | `iff(cond, a, b)` e `case(...)` |
| Séries e anomalias | `make-series ... | extend (...) = series_decompose_anomalies(...)` |
| Reuso | `let x = materialize( ... );` |
| Estrutura da tabela | `Tabela | getschema` |

## 5. Plano de treinamento em KQL (8 semanas)

| Semana | Tema | Atividade |
|---|---|---|
| 1 | Fundamentos | Exercícios do arquivo 1 |
| 2 | Tempo e agregação | Exercícios do arquivo 2; painel de falhas por hora |
| 3 | Dados dinâmicos | Exercícios do arquivo 3; extrair campos de `AuditLogs` |
| 4 | Junções e desempenho | Exercícios do arquivo 4; otimizar duas consultas |
| 5 | Detecções de identidade | Escrever e testar duas detecções do arquivo 5 |
| 6 | Detecções de e-mail e endpoint | Escrever e testar duas detecções |
| 7 | Investigação | Reproduzir o cenário do arquivo 6 em laboratório |
| 8 | Projeto final | Nova detecção com ficha, testes e revisão por pares |

## 6. Métricas de qualidade das consultas e de proficiência

| Métrica | Definição | Meta ilustrativa |
|---|---|---|
| **Consultas documentadas** | Consultas da biblioteca com cabeçalho completo ÷ consultas | 100% |
| **Consultas revisadas por pares** | Consultas em produção com revisão registrada ÷ consultas | 100% |
| **Taxa de ruído por detecção** | (Falsos positivos + benignos) ÷ incidentes, por detecção | Decrescente |
| **Tempo de execução das regras** | Mediana e P95 do tempo de execução | Abaixo de 20% do intervalo da regra |
| **Consultas com `contains` e `regex` sem filtro prévio** | Contagem em revisão | Zero |
| **Cobertura de testes** | Detecções com casos de teste positivos e negativos ÷ detecções | Acima de 80% |
| **Proficiência da equipe** | Analistas que concluíram a trilha ÷ analistas | 100% em 90 dias |
| **Consultas lentas** | Consultas com duração acima do limite (por exemplo, 60 s) por semana | Decrescente |

### Painel de qualidade em DuckDB (dados sintéticos)

`consultas.csv` (fictício):

```
id,documentada,revisada,casos_de_teste,tempo_execucao_s,usa_regex_sem_filtro
CONS-0001,sim,sim,sim,4,nao
CONS-0002,sim,nao,nao,48,sim
CONS-0003,nao,nao,nao,12,nao
CONS-0004,sim,sim,sim,7,nao
CONS-0005,sim,sim,nao,95,nao
```

```sql
-- Indicadores de qualidade da biblioteca de consultas
SELECT count(*) AS consultas,
       round(100.0 * count(*) FILTER (WHERE documentada = 'sim') / count(*), 1) AS documentadas_pct,
       round(100.0 * count(*) FILTER (WHERE revisada = 'sim') / count(*), 1) AS revisadas_pct,
       round(100.0 * count(*) FILTER (WHERE casos_de_teste = 'sim') / count(*), 1) AS com_testes_pct,
       count(*) FILTER (WHERE tempo_execucao_s > 60) AS consultas_lentas,
       count(*) FILTER (WHERE usa_regex_sem_filtro = 'sim') AS regex_sem_filtro
FROM read_csv_auto('consultas.csv');
```

## 7. Checklist de KQL no SOC

**Equipe:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 7.1 Competência

- [ ] Todos os analistas concluíram a trilha de 8 semanas
- [ ] Guia rápido e biblioteca de consultas acessíveis
- [ ] Exercícios práticos e simulações periódicos

### 7.2 Qualidade das consultas

- [ ] Cabeçalho padrão, ficha e testes para cada consulta de detecção
- [ ] Revisão por pares antes de produção; consultas versionadas
- [ ] Desempenho verificado (filtros cedo, `has`, junções reduzidas)
- [ ] Ruído medido e exceções controladas

### 7.3 Operação

- [ ] Resultados de consultas registrados nos casos, com período e consulta
- [ ] Revisão trimestral das detecções e das consultas lentas
- [ ] Esquemas e campos validados após mudanças de conectores

## 8. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem impacto em detecções críticas, com plano e prazos |
| Não conforme | Detecções críticas sem documentação, sem revisão ou sem teste; consultas lentas em produção sem plano; analistas sem formação mínima; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 9. Normas e frameworks relevantes

- MITRE ATT&CK; NIST SP 800-53 Rev. 5 (SI-4 e AU-6); ISO/IEC 27004 (medição)
- Documentação da linguagem Kusto e do Microsoft Sentinel

## 10. Referências

- Microsoft. Referência da linguagem Kusto (versão vigente).
- MITRE. ATT&CK.
- Pastas 06, 08, 09 e 27 deste repositório.
