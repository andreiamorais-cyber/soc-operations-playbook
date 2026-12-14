# 05 Fontes de Log e Telemetria

## Objetivo

Construir a base de dados da detecção: inventariar e priorizar as fontes de log por valor de detecção e criticidade, conhecer as fontes por domínio (identidade, endpoint, e-mail, rede, nuvem e aplicações) e as tabelas correspondentes no Microsoft Sentinel, coletar e normalizar os dados com qualidade, governar retenção, camadas e custos, e medir a cobertura frente ao MITRE ATT&CK. A pasta inclui um **cenário prático resolvido** de pontos cegos na telemetria de nuvem e identidade, com investigação por consultas, solução e verificação.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Inventário e priorização"] --> B["2. Fontes por domínio"]
    B --> C["3. Coleta e qualidade"]
    C --> D["4. Retenção e custos"]
    D --> E["5. Cobertura ATT&CK"]
    E --> F["6. Cenário resolvido"]
    F --> G["7. Modelos e checklist"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [inventario-e-priorizacao-de-fontes-de-log.md](inventario-e-priorizacao-de-fontes-de-log.md) | Inventário, critérios de valor e modelo de priorização |
| 2 | [fontes-por-dominio-e-tabelas-do-sentinel.md](fontes-por-dominio-e-tabelas-do-sentinel.md) | O que coletar por domínio e as tabelas correspondentes |
| 3 | [coleta-conectores-normalizacao-e-qualidade.md](coleta-conectores-normalizacao-e-qualidade.md) | Conectores, agentes, regras de coleta, normalização e saúde dos dados |
| 4 | [retencao-camadas-custos-e-governanca-de-dados.md](retencao-camadas-custos-e-governanca-de-dados.md) | Camadas de armazenamento, retenção, custos, privacidade e acesso |
| 5 | [cobertura-attack-e-lacunas-de-visibilidade.md](cobertura-attack-e-lacunas-de-visibilidade.md) | Técnicas, fontes necessárias, lacunas e validação |
| 6 | [cenario-pratico-resolvido-pontos-cegos-na-telemetria.md](cenario-pratico-resolvido-pontos-cegos-na-telemetria.md) | Problema, investigação, solução e resultados |
| 7 | [modelos-metricas-e-checklist.md](modelos-metricas-e-checklist.md) | Modelos, indicadores e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-telemetria.md](casos-de-uso-e-erros-comuns-em-telemetria.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- Sem dados não há detecção: a cobertura das fontes críticas vem antes de regras sofisticadas
- Qualidade antes de volume: poucas fontes de alto valor, bem integradas, superam muitas fontes ruidosas
- A ausência de dados é um evento de segurança e deve ser detectada
- Custo e privacidade são governados por valor de detecção e por minimização
- Produtos, tabelas e camadas de armazenamento mudam: confirmar sempre a documentação vigente

## Relação com outras pastas

- 01 e 02: arquitetura e custos do modelo operacional
- 06 e 07: plataforma Sentinel e KQL
- 08 e 09: engenharia de detecção e cobertura ATT&CK
- 25 e 27: validação de detecções e métricas

## Referências

- MITRE ATT&CK (fontes de dados e estratégias de detecção)
- NIST SP 800-92 (gestão de logs; confirmar a revisão vigente) e NIST SP 800-53 Rev. 5 (AU e SI-4)
- CIS Controls v8 (controle 8)
- Documentação do Microsoft Sentinel, do Azure Monitor e do Microsoft Defender XDR
