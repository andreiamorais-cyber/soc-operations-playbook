# Modelos de SOC e Decisão de Sourcing

> **Objetivo pedagógico:** comparar os **modelos de operação** de um SOC (interno, terceirizado, híbrido, centralizado, federado e *follow-the-sun*), avaliar **vantagens e riscos** de cada um, e conduzir a **decisão de sourcing** (construir, comprar ou combinar) com critérios claros.

## 1. Modelos de operação

| Modelo | Descrição | Vantagens | Riscos e limitações |
|---|---|---|---|
| **SOC interno** | Equipe própria opera o SOC | Conhecimento do negócio; controle; integração com TI | Custo alto; dificuldade de contratar e reter; cobertura 24x7 exige escala |
| **SOC terceirizado (MSSP ou MDR)** | Fornecedor opera monitoramento e, no MDR, resposta | Cobertura 24x7 rápida; acesso a especialistas e a inteligência | Menor contexto do negócio; dependência; escopo contratual; acesso a dados sensíveis |
| **SOC híbrido** | Parte interna (por exemplo, L2 e L3) e parte terceirizada (por exemplo, L1 24x7) | Equilíbrio entre custo, cobertura e contexto | Complexidade de interfaces e de responsabilidades |
| **SOC virtual** | Equipe distribuída, sem sala dedicada; acionada por demanda | Flexibilidade e menor custo | Dependência de ferramentas e de disciplina de comunicação |
| **SOC centralizado** | Uma equipe atende toda a organização | Padronização e eficiência | Distância do contexto local |
| **SOC federado ou distribuído** | Equipes regionais ou por unidade, com coordenação central | Contexto local; atende requisitos regionais | Inconsistência; duplicação |
| ***Follow-the-sun*** | Turnos em fusos diferentes cobrem 24 horas | Cobertura 24x7 sem turnos noturnos | Coordenação, passagem de turno e consistência (pasta 04) |

## 2. Níveis de serviço e escopo de um MDR (contratação)

| Item contratual | Pontos de atenção |
|---|---|
| Escopo de monitoramento | Fontes cobertas, ambientes e regiões |
| Escopo de resposta | O que o fornecedor pode fazer sozinho (por exemplo, isolar endpoints) e o que exige aprovação |
| SLAs | MTTA, tempo de notificação e de contenção, por severidade, com penalidades |
| Acesso a dados e privacidade | Onde os dados ficam, quem acessa, retenção, localização e cláusulas da LGPD |
| Propriedade de regras e de conteúdo | Quem é dono das detecções, dos playbooks e dos dados |
| Integração e transparência | Acesso ao SIEM, aos casos e às evidências; relatórios e reuniões |
| Plano de saída | Portabilidade de dados e de regras; transição para outro fornecedor |
| Auditoria e conformidade | Relatórios de terceiros (SOC 2 e ISO/IEC 27001) e direito de auditoria |

## 3. Decisão de sourcing: construir, comprar ou combinar

| Critério | Pergunta | Tende a favorecer |
|---|---|---|
| **Risco e criticidade** | O negócio exige resposta imediata e profunda, com alto contexto? | Interno ou híbrido |
| **Cobertura 24x7** | A organização consegue sustentar turnos noturnos com qualidade? | Terceirizado ou híbrido para L1 |
| **Disponibilidade de talentos** | É possível contratar e reter analistas e engenheiros? | Terceirizado se houver escassez |
| **Custo total** | Qual o custo de pessoas, ferramentas, treinamento e rotatividade comparado ao contrato? | Comparar em 3 a 5 anos |
| **Sensibilidade dos dados** | Há restrições regulatórias ou de sigilo? | Interno ou fornecedor com controles fortes |
| **Maturidade da organização** | Há processos e ferramentas que um fornecedor possa usar? | Qualquer modelo com integração |
| **Velocidade de implantação** | Precisa de cobertura em semanas? | Terceirizado |
| **Estratégia de longo prazo** | O SOC deve ser uma competência estratégica? | Interno ou híbrido |
| **Regulação** | Há exigências sobre terceirização e localização de dados? | Conforme o regulador (confirmar) |

### Modelo de decisão ilustrativo

```
pontuacao_do_modelo = soma(peso_do_criterio x aderencia_do_modelo_ao_criterio)
```

Atribua pesos aos critérios (por exemplo, de 1 a 5) com o comitê de segurança e avalie cada modelo (por exemplo, de 1 a 5). O resultado orienta a decisão, mas deve ser complementado por análise qualitativa e de riscos.

## 4. Custos: componentes de uma comparação

| Componente | Interno | Terceirizado |
|---|---|---|
| Pessoas (salários, benefícios, treinamento e rotatividade) | Alto | Embutido no contrato |
| Ferramentas (SIEM, SOAR, EDR e inteligência) | Alto (licenças e infraestrutura) | Parte incluída; parte do cliente |
| Contrato | n/a | Mensalidade por volume, por ativo ou por usuário |
| Integração e gestão do fornecedor | Baixo | Médio (governança, relatórios e reuniões) |
| Custos ocultos | Hora extra, turnos e *burnout* | Escopo adicional, volumes excedentes e resposta fora do escopo |

## 5. Transição entre modelos

| Cenário | Cuidados |
|---|---|
| De terceirizado para interno | Transferência de regras, playbooks e dados; contratação e treinamento antes do desligamento |
| De interno para híbrido | Definir fronteiras e responsabilidades; acordos de nível de serviço |
| Troca de fornecedor | Portabilidade de conteúdo e dados; período de execução paralela |
| Crescimento ou aquisição | Reavaliar escopo, volume e cobertura |

## 6. Exemplo prático: decisão de sourcing de uma plataforma de pagamentos

| Item | Decisão |
|---|---|
| Situação | Equipe interna de 6 analistas cobrindo horário comercial; incidentes fora do horário detectados com atraso |
| Opções | (A) contratar 8 analistas para turnos; (B) MDR 24x7 completo; (C) híbrido: MDR para L1 24x7 e equipe interna para L2 e L3 |
| Avaliação | Custo, cobertura, contexto e dados: o híbrido teve a maior pontuação |
| Decisão | Opção C, com SLAs de MTTA (alta: 30 minutos), escopo de resposta limitado a isolar endpoints de baixo risco e portabilidade de regras |
| Resultado esperado | Cobertura 24x7 em 8 semanas e redução do MTTA noturno de horas para 30 minutos |

## 7. Casos de uso corporativos

- Business case para a decisão entre interno, terceirizado e híbrido.
- Especificação de requisitos e avaliação de propostas de MDR.
- Plano de transição e de governança do fornecedor.

## 8. Normas e frameworks relevantes

- ISO/IEC 27036 (relações com fornecedores) e NIST SP 800-161 (cadeia de suprimentos)
- NIST CSF 2.0 (Govern: cadeia de suprimentos); SOC-CMM (avaliação de capacidades)
- LGPD (operadores e transferência de dados); regulação setorial (por exemplo, Resolução CMN 4.893/2021; confirmar os textos vigentes)

## 9. Checklist operacional: modelo e sourcing

- [ ] Modelo de operação escolhido e justificado, com critérios e pesos documentados
- [ ] Comparação de custos em 3 a 5 anos, incluindo custos ocultos
- [ ] Requisitos contratuais definidos (escopo, SLAs, dados, propriedade de regras e saída)
- [ ] Interfaces e responsabilidades entre equipe interna e fornecedor claras
- [ ] Avaliação de segurança e de conformidade do fornecedor (relatórios e auditoria)
- [ ] Plano de transição e de saída documentado
- [ ] Revisão anual do modelo e do desempenho do fornecedor

## 10. Referências

- ISO/IEC. ISO/IEC 27036.
- NIST. SP 800-161.
- SOC-CMM. Modelo de capacidade e maturidade de SOC.
