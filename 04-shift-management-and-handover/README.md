# 04 Turnos e Passagem de Turno

## Objetivo

Garantir que o SOC opere de forma contínua, segura e sustentável: modelos de turnos e escalas dimensionados pela demanda, funções claras durante o turno, passagem de turno estruturada e verificável, continuidade em incidentes longos e em falhas das próprias ferramentas, e comunicação padronizada. A pasta inclui um **cenário prático resolvido** de um incidente perdido na passagem de turno, com investigação por consultas, solução e verificação.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Turnos e escalas"] --> B["2. Funções no turno"]
    B --> C["3. Passagem de turno"]
    C --> D["4. Continuidade e incidentes longos"]
    D --> E["5. Comunicação e registro"]
    E --> F["6. Cenário resolvido"]
    F --> G["7. Modelos e checklist"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [modelos-de-turnos-e-escalas.md](modelos-de-turnos-e-escalas.md) | Modelos de escala, curva de demanda, cobertura por hora e fadiga |
| 2 | [funcoes-no-turno-e-coordenacao.md](funcoes-no-turno-e-coordenacao.md) | Papéis rotativos, rotina de início e de fim de turno e coordenação |
| 3 | [passagem-de-turno-estruturada.md](passagem-de-turno-estruturada.md) | Protocolo, conteúdo, relatório automático e verificação |
| 4 | [continuidade-de-operacao-e-incidentes-longos.md](continuidade-de-operacao-e-incidentes-longos.md) | Comando de incidentes, revezamento e falha das ferramentas do SOC |
| 5 | [comunicacao-canais-e-registro.md](comunicacao-canais-e-registro.md) | Canais, convenções, modelos de mensagem e registro |
| 6 | [cenario-pratico-resolvido-incidente-perdido-na-passagem-de-turno.md](cenario-pratico-resolvido-incidente-perdido-na-passagem-de-turno.md) | Problema, investigação, solução e resultados |
| 7 | [modelos-metricas-e-checklist.md](modelos-metricas-e-checklist.md) | Modelos, indicadores e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-turnos-e-passagem.md](casos-de-uso-e-erros-comuns-em-turnos-e-passagem.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- A passagem de turno é o ponto de maior risco de perda de informação: padronize, registre e verifique
- A escala segue a demanda real e respeita limites de fadiga
- Todo incidente de alta severidade tem um dono nomeado em cada instante
- Falhas das ferramentas do próprio SOC têm procedimentos manuais ensaiados
- Legislação trabalhista e acordos coletivos mudam: confirmar com RH e jurídico

## Relação com outras pastas

- 02 e 03: modelo operacional, capacidade, papéis e carreira
- 10 a 12: triagem, severidade, escalonamento e comunicação
- 27 e 28: métricas, qualidade e runbooks

## Referências

- NIST SP 800-61 Rev. 3 e NIST CSF 2.0
- MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center
- FIRST: CSIRT Services Framework
- Documentação do Microsoft Sentinel (incidentes, comentários, tarefas e pastas de trabalho)
