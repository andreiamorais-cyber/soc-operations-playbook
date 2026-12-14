# 02 Modelo Operacional do SOC

## Objetivo

Transformar a missão e o escopo do SOC em um **modelo operacional** executável: componentes do modelo-alvo, governança e acordos de nível de serviço, processos centrais e fluxo de casos, dimensionamento de capacidade e custos, integração com TI, nuvem, jurídico e terceiros, e um **cenário prático resolvido** de um SOC sobrecarregado, com investigação por consultas, solução e verificação.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Modelo-alvo"] --> B["2. Governança, SLAs e OLAs"]
    B --> C["3. Processos e fluxo de casos"]
    C --> D["4. Capacidade e custos"]
    D --> E["5. Integrações"]
    E --> F["6. Cenário resolvido"]
    F --> G["7. Modelos e checklist"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [modelo-operacional-alvo.md](modelo-operacional-alvo.md) | Componentes, princípios e decisões de desenho do modelo |
| 2 | [governanca-slas-e-olas.md](governanca-slas-e-olas.md) | Fóruns, RACI, SLAs, OLAs e relatórios |
| 3 | [processos-centrais-e-fluxo-de-casos.md](processos-centrais-e-fluxo-de-casos.md) | Processos do SOC, estados do caso e classificação de encerramento |
| 4 | [capacidade-dimensionamento-e-custos.md](capacidade-dimensionamento-e-custos.md) | Cálculo de carga e de equipe, custo de telemetria e orçamento |
| 5 | [integracao-com-ti-nuvem-juridico-e-terceiros.md](integracao-com-ti-nuvem-juridico-e-terceiros.md) | Matriz de autoridade, interfaces e acordos operacionais |
| 6 | [cenario-pratico-resolvido-soc-sobrecarregado.md](cenario-pratico-resolvido-soc-sobrecarregado.md) | Problema, investigação em KQL, solução e resultados |
| 7 | [modelos-metricas-e-checklist.md](modelos-metricas-e-checklist.md) | Modelos, indicadores e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-modelo-operacional.md](casos-de-uso-e-erros-comuns-em-modelo-operacional.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- O modelo operacional é desenhado a partir da carga real e do risco, e não do organograma desejado
- Decisões de alto impacto têm autoridade e aprovação explícitas
- Medir antes de mudar: dados do próprio SOC orientam as correções
- Qualidade dos alertas e capacidade da equipe são dois lados do mesmo problema
- Produtos e recursos mudam: confirme sempre a documentação vigente

## Relação com outras pastas

- 01: missão, escopo, serviços e modelos de sourcing
- 03 e 04: papéis, competências, turnos e passagem de turno
- 06 a 09: Sentinel, KQL e engenharia de detecção
- 10 a 12: triagem, severidade e escalonamento
- 21, 27 e 28: automação, métricas e melhoria

## Referências

- NIST SP 800-61 Rev. 3 e NIST CSF 2.0
- MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center
- FIRST: CSIRT Services Framework; SOC-CMM
- Documentação do Microsoft Sentinel e do Microsoft Defender XDR
