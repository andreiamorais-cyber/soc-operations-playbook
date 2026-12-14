# 06 Plataforma Microsoft Sentinel e Operação

## Objetivo

Dominar a plataforma Microsoft Sentinel como SIEM e SOAR do SOC: arquitetura e componentes, desenho de workspaces e controle de acesso, regras analíticas, incidentes e automação, workbooks, caça, listas de observação e UEBA, e a operação diária (saúde, conteúdo e mudanças). A pasta inclui um **cenário prático resolvido** de uma plataforma Sentinel degradada, com investigação por consultas, solução e verificação.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Arquitetura e componentes"] --> B["2. Workspaces e acesso"]
    B --> C["3. Regras, incidentes e automação"]
    C --> D["4. Workbooks, caça e UEBA"]
    D --> E["5. Operação diária e mudanças"]
    E --> F["6. Cenário resolvido"]
    F --> G["7. Modelos e checklist"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [arquitetura-da-plataforma-e-componentes.md](arquitetura-da-plataforma-e-componentes.md) | Componentes, fluxo de dados e a integração ao portal do Defender |
| 2 | [workspaces-multitenancy-e-controle-de-acesso.md](workspaces-multitenancy-e-controle-de-acesso.md) | Desenho de workspaces, funções, acesso por tabela e multitenancy |
| 3 | [regras-analiticas-incidentes-e-automacao.md](regras-analiticas-incidentes-e-automacao.md) | Tipos de regra, configuração, incidentes, automação e playbooks |
| 4 | [workbooks-hunting-watchlists-e-ueba.md](workbooks-hunting-watchlists-e-ueba.md) | Painéis, caça, listas de observação, UEBA e inteligência de ameaças |
| 5 | [operacao-diaria-saude-conteudo-e-mudancas.md](operacao-diaria-saude-conteudo-e-mudancas.md) | Rotinas, saúde da plataforma, conteúdo, mudanças e resiliência |
| 6 | [cenario-pratico-resolvido-plataforma-sentinel-degradada.md](cenario-pratico-resolvido-plataforma-sentinel-degradada.md) | Problema, investigação, solução e resultados |
| 7 | [modelos-metricas-e-checklist.md](modelos-metricas-e-checklist.md) | Modelos, indicadores e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-sentinel.md](casos-de-uso-e-erros-comuns-em-sentinel.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- A plataforma é um produto operado: tem dono, rotina, saúde monitorada e gestão de mudanças
- Acesso com privilégio mínimo, inclusive para analistas, automações e fornecedores
- Conteúdo de detecção e de automação é código: versionado, revisado e implantado de forma controlada
- Qualquer falha das próprias regras, conectores e automações é um incidente operacional
- O Microsoft Sentinel está sendo integrado ao portal do Microsoft Defender, e recursos mudam com frequência: confirmar sempre a documentação vigente

## Relação com outras pastas

- 02 e 05: modelo operacional, custos e telemetria
- 07 e 08: KQL e engenharia de detecção
- 09 a 11: casos de uso, triagem e severidade
- 21: SOAR e automação segura
- 27 e 28: métricas e qualidade

## Referências

- Documentação do Microsoft Sentinel, do Azure Monitor (Log Analytics) e do Microsoft Defender XDR
- MITRE ATT&CK e MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center
- NIST SP 800-92 e NIST SP 800-61 Rev. 3
