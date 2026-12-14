# Papéis e Funções do SOC

> **Objetivo pedagógico:** descrever os **papéis** de um SOC moderno (triagem, investigação, resposta, engenharia de detecção, caça, inteligência, automação, liderança e apoio), com missão, atividades, entregas, ferramentas, interfaces e indicadores, e mostrar como combiná-los conforme o tamanho da equipe.

> **Nota:** títulos variam entre organizações e frameworks. O que importa é que as **responsabilidades** estejam atribuídas. Confirme as versões vigentes do NICE Framework e do ECSF.

## 1. Mapa de papéis

```mermaid
flowchart TD
    A["Gestor do SOC"] --> B["Líderes de turno"]
    A --> C["Engenharia de detecção e automação"]
    A --> D["Inteligência e caça a ameaças"]
    A --> E["Qualidade, treinamento e métricas"]
    B --> F["Analistas de triagem (L1)"]
    B --> G["Analistas de investigação (L2)"]
    B --> H["Analistas seniores e resposta (L3)"]
    H --> I["Gerente de incidente (sob demanda)"]
    H --> J["Forense digital (DFIR)"]
    C --> K["Engenheiros de detecção"]
    C --> L["Engenheiros de automação (SOAR)"]
    D --> M["Analistas de inteligência (CTI)"]
    D --> N["Caçadores de ameaças"]
```

## 2. Catálogo de papéis

| Papel | Missão | Atividades principais | Entregas | Ferramentas |
|---|---|---|---|---|
| **Analista de triagem (L1)** | Validar e classificar alertas com rapidez e consistência | Revisar fila, enriquecer, aplicar playbooks básicos, classificar e escalar | Incidentes classificados com justificativa; escalonamentos com resumo | SIEM, EDR, consoles de e-mail e identidade, base de conhecimento |
| **Analista de investigação (L2)** | Investigar incidentes confirmados e conter | Correlação entre fontes, consultas avançadas, contenção conforme autoridade, coordenação com TI | Linha do tempo, escopo, ações de contenção, recomendações | KQL, EDR, análise de logs de nuvem e identidade |
| **Analista sênior e resposta (L3)** | Conduzir incidentes complexos e orientar a equipe | Investigação profunda, decisões de contenção, mentoria, revisão de casos | Relatórios técnicos, lições aprendidas, melhorias de playbooks | Todas as anteriores, análise de malware e forense básica |
| **Gerente de incidente** | Coordenar a resposta a incidentes de alta severidade | Comando, comunicação, decisões e registro | Plano de resposta, atualizações, relatório | Canal de crise, matriz de autoridade |
| **Engenheiro de detecção** | Criar e manter detecções eficazes | Casos de uso, regras, testes, ajuste, mapeamento ATT&CK | Regras versionadas e documentadas, painel de cobertura | KQL, Sigma, repositório, ambiente de testes |
| **Caçador de ameaças** | Encontrar atividade maliciosa não detectada | Hipóteses, buscas, análise de anomalias, novas detecções | Relatórios de caça e detecções propostas | KQL, notebooks, inteligência |
| **Analista de inteligência (CTI)** | Fornecer contexto sobre ameaças e atores | Coleta, análise, indicadores, relatórios, priorização | Relatórios, indicadores e perfis de ameaça | Plataforma de inteligência, fontes abertas e fechadas |
| **Engenheiro de automação (SOAR)** | Automatizar tarefas repetitivas com segurança | Fluxos de enriquecimento e de resposta, integrações, testes | Fluxos versionados, métricas de economia de tempo | Plataforma de automação e APIs |
| **Analista forense (DFIR)** | Preservar e analisar evidências | Coleta, análise de disco e memória, cadeia de custódia | Relatórios forenses e pacotes de evidências | Ferramentas forenses (pasta 26) |
| **Líder de turno** | Garantir a operação e a qualidade do turno | Distribuir fila, resolver bloqueios, escalar, passagem de turno | Painel do turno e registro de passagem | Fila de casos, canais de plantão |
| **Gestor do SOC** | Liderar a operação e a evolução do SOC | Estratégia, orçamento, pessoas, governança e relatórios | Plano anual, indicadores e relatórios | Painéis e processos de gestão |
| **Gestor de qualidade e treinamento** | Elevar a qualidade e a competência | Revisões por amostragem, coaching, programa de treinamento | Relatórios de qualidade e plano de capacitação | Casos revisados, plataforma de aprendizado |
| **Arquiteto de segurança e telemetria** | Projetar a visibilidade do SOC | Fontes, esquemas, retenção, custos e integrações | Arquitetura e plano de cobertura | SIEM, data lake e conectores |

## 3. Combinação de papéis por tamanho do SOC

| Tamanho | Estrutura típica | Observações |
|---|---|---|
| **Pequeno (3 a 6 pessoas)** | Analistas generalistas que acumulam triagem, investigação e parte da engenharia de detecção; gestor que acumula liderança de turno | Priorizar playbooks claros, automação de enriquecimento e apoio de MDR para a cobertura noturna |
| **Médio (7 a 20 pessoas)** | L1, L2 e L3; engenheiro de detecção dedicado; líder de turno; inteligência e caça parciais | Modelo híbrido: pods por domínio (identidade e e-mail; nuvem e endpoint) |
| **Grande (mais de 20 pessoas)** | Equipes especializadas: triagem, resposta, engenharia de detecção, caça, inteligência, automação, forense e qualidade | Governança forte, pastas de conhecimento e trilhas de carreira robustas |

## 4. Separação de funções no SOC

| Risco | Controle |
|---|---|
| Quem cria ou ajusta uma regra também fecha os incidentes dela como falso positivo | Revisão por outro analista e registro de mudanças (pasta 08) |
| Quem aprova uma exceção é quem a solicita | Aprovação independente, com dono e prazo |
| Acesso administrativo amplo às ferramentas de segurança | Privilégio mínimo, MFA e registro das ações do SOC |
| Analista com acesso a conteúdo sensível de colaboradores | Fluxo restrito, aprovação do jurídico e de RH (pasta 17) |
| Fornecedor com acesso irrestrito | Escopo, registro e revisão (pasta 02) |

## 5. Interfaces dos papéis

| Papel | Interage com | Exemplo de interface |
|---|---|---|
| L1 | L2 e líder de turno | Escalonamento com resumo, indicadores e ações já realizadas |
| L2 e L3 | TI, identidade e nuvem | Pedidos de contenção por OLA (pasta 02) |
| Engenheiro de detecção | L1, L2 e caçadores | Pedidos de ajuste e feedback de classificações |
| CTI | Detecção, caça e resposta | Indicadores e relatórios priorizados |
| Gestor do SOC | CISO, jurídico, RH e TI | Relatórios e decisões |
| Gerente de incidente | Jurídico, comunicação e diretoria | Atualizações e decisões |

## 6. Referências de frameworks de força de trabalho

| Referência | Uso para papéis |
|---|---|
| **NICE Workforce Framework for Cybersecurity** (NIST SP 800-181 Rev. 1) | Papéis de trabalho, tarefas, conhecimentos e habilidades de defesa cibernética, análise de ameaças e resposta a incidentes (confirme os identificadores vigentes) |
| **ENISA European Cybersecurity Skills Framework (ECSF)** | Perfis profissionais, como *Cyber Incident Responder*, *Cyber Threat Intelligence Specialist* e *Digital Forensics Investigator*, com tarefas, competências e conhecimentos |
| **SOC-CMM** | Avaliação de pessoas (papéis, treinamento, gestão de pessoal) |
| **MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center** | Orientações sobre organização da equipe e retenção |

## 7. Exemplo prático: papéis de um SOC médio

| Item | Estrutura |
|---|---|
| Equipe | 14 pessoas: gestor, 2 líderes de turno, 5 analistas L1, 3 analistas L2, 1 engenheiro de detecção e 1 engenheiro de automação e telemetria; L3 e forense por demanda do CSIRT |
| Turnos | 24x7 com mínimo de 2 analistas por turno |
| Pods | Identidade e e-mail; nuvem e endpoint |
| Caça e inteligência | 20% do tempo dos analistas L2, em rodízio, e relatórios de inteligência de um fornecedor |
| Qualidade | Líder de turno e analista L3 revisam 5% dos casos por semana |

## 8. Casos de uso corporativos

- Catálogo de papéis publicado, usado em descrições de cargos e em planos de carreira.
- Revisão anual dos papéis conforme o modelo operacional e o volume.
- Mapeamento dos papéis ao NICE e ao ECSF, para recrutamento e treinamento.

## 9. Normas e frameworks relevantes

- NIST SP 800-181 Rev. 1 (NICE); ENISA ECSF; SOC-CMM; MITRE: 11 Strategies
- ISO/IEC 27001:2022 (6.1, 7.2 e 7.3: competência e conscientização); NIST CSF 2.0 (Govern)

## 10. Checklist operacional: papéis

- [ ] Catálogo de papéis, com missão, atividades, entregas e interfaces
- [ ] Estrutura adequada ao tamanho do SOC; acúmulos de função documentados
- [ ] Separação de funções e controles para riscos de conflito
- [ ] Mapeamento aos frameworks de força de trabalho
- [ ] Descrições de cargos alinhadas aos papéis
- [ ] Revisão anual dos papéis e das interfaces

## 11. Referências

- NIST. SP 800-181 Rev. 1, NICE Workforce Framework for Cybersecurity.
- ENISA. European Cybersecurity Skills Framework.
- Pastas 01, 02 e 04 deste repositório.
