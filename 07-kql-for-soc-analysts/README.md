# 07 KQL para Analistas de SOC

## Objetivo

Dar ao analista de SOC fluência na linguagem de consulta Kusto (KQL) para triar alertas, investigar incidentes, caçar ameaças e escrever detecções: fundamentos da linguagem, tempo e agregação, dados dinâmicos e *parsing*, junções, correlação e desempenho, e uma biblioteca de padrões de detecção e de investigação. A pasta inclui um **cenário prático resolvido** de pulverização de senhas que leva a uma conta comprometida, com a investigação completa em KQL, a contenção, a nova detecção e a verificação.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Fundamentos"] --> B["2. Tempo e agregação"]
    B --> C["3. Dados dinâmicos e parsing"]
    C --> D["4. Junções e desempenho"]
    D --> E["5. Padrões de detecção e investigação"]
    E --> F["6. Cenário resolvido"]
    F --> G["7. Modelos e checklist"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [fundamentos-da-linguagem-kql.md](fundamentos-da-linguagem-kql.md) | Estrutura, operadores, tipos, texto e comparação com SQL |
| 2 | [tempo-agregacao-e-series-temporais.md](tempo-agregacao-e-series-temporais.md) | Janelas de tempo, `summarize`, séries e anomalias |
| 3 | [dados-dinamicos-json-e-parsing.md](dados-dinamicos-json-e-parsing.md) | Campos dinâmicos, JSON, expressões regulares e enriquecimento |
| 4 | [juncoes-correlacao-e-desempenho.md](juncoes-correlacao-e-desempenho.md) | Junções, `union`, `lookup`, sequências e otimização |
| 5 | [padroes-de-deteccao-e-investigacao.md](padroes-de-deteccao-e-investigacao.md) | Biblioteca de consultas de detecção e de investigação |
| 6 | [cenario-pratico-resolvido-pulverizacao-de-senhas-e-conta-comprometida.md](cenario-pratico-resolvido-pulverizacao-de-senhas-e-conta-comprometida.md) | Investigação ponta a ponta, solução e resultados |
| 7 | [modelos-metricas-e-checklist.md](modelos-metricas-e-checklist.md) | Modelos, guia rápido, métricas e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-kql.md](casos-de-uso-e-erros-comuns-em-kql.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- Filtrar cedo e por tempo: a primeira linha de toda consulta limita o período e a tabela
- Consultas legíveis, comentadas e testadas com dados conhecidos
- Toda consulta de detecção precisa de revisão de falsos positivos e de desempenho
- Resultados de consulta são evidências: registrar a consulta, o período e o resultado no caso
- Esquemas de tabelas e campos mudam: validar sempre no seu workspace de laboratório

## Relação com outras pastas

- 05 e 06: telemetria e plataforma Sentinel
- 08 e 09: engenharia de detecção e cobertura ATT&CK
- 10 e 15: triagem, investigação e playbooks de identidade
- 20: caça a ameaças

## Referências

- Documentação da linguagem Kusto (KQL) e do Azure Monitor Logs
- Documentação do Microsoft Sentinel e do Microsoft Defender XDR (caça avançada)
- MITRE ATT&CK
