# Modelo Operacional Alvo

> **Objetivo pedagógico:** descrever o **modelo operacional alvo** (*Target Operating Model*, TOM) de um SOC: seus componentes, os princípios de desenho, as decisões estruturais (modelo em níveis ou por especialidade) e a forma de documentá-lo para que seja executável, medido e revisado.

> **Nota:** nomes de produtos e recursos mudam. O modelo descreve **capacidades** e **responsabilidades**.

## 1. Componentes do modelo operacional

```mermaid
flowchart TD
    A["Estratégia e serviços: missão, escopo, catálogo e metas"] --> B["Governança: fóruns, papéis, autoridade e relatórios"]
    B --> C["Pessoas e organização: papéis, competências, turnos e capacidade"]
    B --> D["Processos: alertas, incidentes, detecção, conhecimento e melhoria"]
    B --> E["Tecnologia e dados: telemetria, SIEM, EDR, SOAR e casos"]
    C --> F["Operação diária"]
    D --> F
    E --> F
    F --> G["Medição e melhoria contínua"]
    G --> B
```

| Componente | Perguntas que o modelo responde | Produtos |
|---|---|---|
| **Estratégia e serviços** | O que o SOC entrega, para quem e com que meta? | Carta e catálogo de serviços (pasta 01) |
| **Governança** | Quem decide, quem aprova, quem é informado? | Fóruns, RACI e matriz de autoridade (arquivos 2 e 5) |
| **Pessoas e organização** | Que papéis, quantas pessoas e em que turnos? | Organograma funcional e plano de capacidade (arquivo 4 e pastas 03 e 04) |
| **Processos** | Como um alerta vira um incidente e como o conteúdo de detecção muda? | Fluxos e procedimentos (arquivo 3) |
| **Tecnologia e dados** | Que ferramentas e fontes sustentam a operação? | Arquitetura de referência (pasta 01) e pastas 05 e 06 |
| **Fornecedores** | O que é feito por terceiros e como é governado? | Contratos e OLAs (arquivos 2 e 5) |
| **Finanças** | Quanto custa e como o orçamento é governado? | Modelo de custos (arquivo 4) |
| **Medição** | Como saber se funciona? | Indicadores e revisões (pasta 27) |

## 2. Princípios de desenho

| Princípio | Descrição | Implicação |
|---|---|---|
| **Baseado em risco** | A cobertura e o esforço seguem os riscos e os ativos críticos | Priorizar fontes, regras e playbooks por criticidade |
| **Dados antes de opinião** | Decisões de capacidade e de ajuste usam métricas reais | Medir carga, qualidade e tempos (arquivo 4) |
| **Qualidade dos alertas é prioridade** | Volume sem qualidade consome a capacidade | Ciclo de ajuste contínuo (pastas 08 e 09) |
| **Automação de baixo risco primeiro** | Automatizar enriquecimento e tarefas repetitivas antes de ações destrutivas | Pasta 21 |
| **Humano nas decisões de impacto** | Ações com impacto relevante exigem critério e aprovação | Matriz de autoridade (arquivo 5) |
| **Detecção como código** | Regras versionadas, revisadas e testadas | Pasta 08 |
| **Padronização com flexibilidade** | Playbooks e fluxos padrão, com espaço para julgamento | Runbooks (pasta 28) |
| **Resiliência do próprio SOC** | Segurança, continuidade e redundância do SOC | Acessos, MFA e plano de continuidade |
| **Privacidade e ética** | Dados pessoais e investigações sobre pessoas são tratados com salvaguardas | Fluxos restritos (pasta 17) |
| **Melhoria contínua** | Lições aprendidas alimentam regras, playbooks e treinamento | Pasta 28 |

## 3. Decisão estrutural: organização em níveis ou por especialidade

| Modelo | Descrição | Vantagens | Riscos |
|---|---|---|---|
| **Em níveis (L1, L2 e L3)** | Triagem, investigação e especialistas em camadas | Escalonamento claro; adequado a equipes grandes e a MDR | Repasses frequentes; perda de contexto; L1 desmotivado |
| **Por especialidade ou por *pod*** | Pequenas equipes multifuncionais responsáveis por domínios (identidade, nuvem e endpoint) | Contexto profundo; menos repasses; melhor aprendizado | Exige analistas mais experientes; padronização mais difícil |
| **Híbrido** | L1 faz triagem com forte automação; pods tratam incidentes por domínio; engenharia de detecção dedicada | Equilíbrio entre escala e profundidade | Interfaces a gerir |

A escolha depende da **maturidade**, do **volume** e do **mercado de talentos**: muitos SOCs começam em níveis e evoluem para modelos híbridos com automação de triagem.

## 4. Funções do SOC no modelo-alvo

| Função | Responsabilidade principal | Pasta |
|---|---|---|
| Analista de triagem | Validar e classificar alertas, executar playbooks básicos | 10 |
| Analista de investigação (incidentes) | Investigar incidentes, conter e coordenar com TI | 10 a 18 |
| Engenheiro de detecção | Criar, testar e manter regras | 08 e 09 |
| Caçador de ameaças | Hipóteses e buscas proativas | 20 |
| Analista de inteligência | Contexto sobre ameaças e indicadores | 19 |
| Engenheiro de automação (SOAR) | Fluxos automatizados | 21 |
| Gestor do SOC e coordenador de turno | Operação, escala e escalonamento | 03 e 04 |
| Gestor de qualidade e métricas | Revisões, métricas e melhoria | 27 e 28 |

Uma mesma pessoa pode acumular funções em SOCs pequenos; o importante é que as **responsabilidades** estejam atribuídas.

## 5. Como documentar o modelo operacional

| Seção do documento | Conteúdo |
|---|---|
| Visão e princípios | Missão, princípios de desenho e decisões estruturais |
| Serviços e metas | Catálogo de serviços e SLAs |
| Organização | Funções, turnos, capacidade e plano de contratação |
| Governança | Fóruns, RACI, autoridade e relatórios |
| Processos | Mapa de processos, fluxos e responsáveis |
| Tecnologia | Arquitetura e donos das plataformas |
| Interfaces | Equipes e fornecedores, OLAs e contatos |
| Finanças | Orçamento e custos recorrentes |
| Medição | Indicadores, metas e revisões |
| Plano de evolução | Metas e iniciativas dos próximos 12 meses |

O documento deve ter **dono**, **versão** e **revisão anual**, e ser publicado para as equipes relacionadas.

## 6. Exemplo prático: modelo-alvo de um SOC em evolução

| Item | Decisão |
|---|---|
| Situação | Banco digital com 3.100 colaboradores, Microsoft Sentinel, Defender XDR e uma nuvem adicional |
| Modelo estrutural | Híbrido: L1 com triagem apoiada por automação; dois pods (identidade e e-mail; nuvem e endpoint); engenharia de detecção dedicada |
| Turnos | 24x7 com mínimo de 2 analistas por turno e coordenador de turno |
| Governança | Revisão semanal de ajuste de detecções; comitê mensal de operações; relatório trimestral ao comitê de riscos |
| Automação | Enriquecimento automático em todos os incidentes; contenção automática somente em casos de baixo risco |
| Meta de 12 meses | MTTA de alta severidade abaixo de 30 minutos; taxa de falsos positivos abaixo de 50%; cobertura de fontes críticas de 100% |

## 7. Casos de uso corporativos

- Documento de modelo operacional aprovado pelo patrocinador e usado em auditorias.
- Revisão anual do modelo, com a evolução de níveis para pods.
- Base para o plano de contratação e de capacitação.

## 8. Normas e frameworks relevantes

- MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center; FIRST CSIRT Services Framework; SOC-CMM
- NIST SP 800-61 Rev. 3; NIST CSF 2.0 (Govern); ISO/IEC 27001:2022

## 9. Checklist operacional: modelo-alvo

- [ ] Componentes do modelo documentados, com donos
- [ ] Princípios de desenho aprovados e conhecidos pelas equipes
- [ ] Decisão estrutural (níveis, pods ou híbrido) justificada
- [ ] Funções atribuídas, ainda que acumuladas em SOCs pequenos
- [ ] Documento publicado, com versão e revisão anual
- [ ] Plano de evolução de 12 meses com metas

## 10. Referências

- MITRE. 11 Strategies of a World-Class Cybersecurity Operations Center.
- FIRST. CSIRT Services Framework.
- Pastas 01, 03, 04 e 27 deste repositório.
