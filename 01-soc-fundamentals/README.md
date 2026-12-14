# 01 Fundamentos do SOC

## Objetivo

Estabelecer a base conceitual e prática de um Centro de Operações de Segurança: sua missão e escopo, o catálogo de serviços, os modelos de operação e de contratação, o ciclo de operação, a arquitetura de referência de tecnologia, as normas e frameworks que o orientam e uma forma simples de avaliar a maturidade e acompanhar as primeiras métricas.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Missão e escopo"] --> B["2. Catálogo de serviços"]
    B --> C["3. Modelos e sourcing"]
    C --> D["4. Ciclo de operação"]
    D --> E["5. Arquitetura de tecnologia"]
    E --> F["6. Normas e frameworks"]
    F --> G["7. Maturidade e checklist"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [missao-e-escopo-do-soc.md](missao-e-escopo-do-soc.md) | Missão, escopo, constituency e diferenças entre SOC, CSIRT, NOC e MDR |
| 2 | [catalogo-de-servicos-do-soc.md](catalogo-de-servicos-do-soc.md) | Serviços, níveis de serviço, interfaces e critérios de entrada de fontes |
| 3 | [modelos-de-soc-e-decisao-de-sourcing.md](modelos-de-soc-e-decisao-de-sourcing.md) | Modelos interno, terceirizado, híbrido e critérios de decisão |
| 4 | [ciclo-de-operacao-do-soc.md](ciclo-de-operacao-do-soc.md) | Do monitoramento à melhoria contínua, com pontos de transferência |
| 5 | [arquitetura-de-referencia-de-tecnologia.md](arquitetura-de-referencia-de-tecnologia.md) | Camadas de tecnologia, fontes de dados e integração |
| 6 | [normas-frameworks-e-referencias.md](normas-frameworks-e-referencias.md) | NIST, ISO, MITRE, FIRST e demais referências |
| 7 | [maturidade-metricas-iniciais-modelos-e-checklist.md](maturidade-metricas-iniciais-modelos-e-checklist.md) | Maturidade, métricas iniciais, modelos e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-fundamentos-de-soc.md](casos-de-uso-e-erros-comuns-em-fundamentos-de-soc.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- O SOC existe para reduzir o risco do negócio, e não para gerar alertas
- Escopo e serviços explícitos: o que o SOC faz, para quem e com que nível de serviço
- Pessoas, processos e tecnologia evoluem juntos; tecnologia sem processo não detecta nada
- Medir desde o início, com definições claras (pasta 26)
- Nomes de produtos, versões de normas e requisitos regulatórios mudam: confirmar sempre os textos vigentes

## Relação com outras pastas

- 02 a 04: modelo operacional, papéis e turnos
- 05 a 08: telemetria e engenharia de detecção
- 09 a 17: triagem, severidade, escalonamento e playbooks
- 26 e 27: métricas e melhoria contínua

## Referências

- NIST SP 800-61 Rev. 3 e NIST Cybersecurity Framework 2.0
- MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center
- FIRST: CSIRT Services Framework
- SOC-CMM (modelo de capacidade e maturidade de SOC)
