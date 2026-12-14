# Arquitetura da Plataforma e Componentes

> **Objetivo pedagógico:** compreender a **arquitetura do Microsoft Sentinel** (SIEM e SOAR nativos de nuvem), seus **componentes** e o fluxo dos dados, a relação com o **Microsoft Defender XDR** e com o portal unificado, e as decisões de arquitetura que afetam custo, desempenho e operação.

> **Nota:** o Microsoft Sentinel está sendo integrado ao portal do Microsoft Defender (operações de segurança unificadas), e recursos, camadas de armazenamento e nomes mudam com frequência. **Confirme as datas e as capacidades na documentação vigente.**

## 1. Visão geral

O **Microsoft Sentinel** é uma plataforma de **SIEM** (coleta, correlação, detecção e investigação) e de **SOAR** (orquestração e automação de respostas), construída sobre o **Log Analytics** do Azure Monitor. Os dados ficam em um **workspace** do Log Analytics com o Sentinel habilitado; a linguagem de consulta é a **KQL**.

```mermaid
flowchart TD
    A["Fontes: Microsoft 365, Entra ID, Defender XDR, Azure, AWS, GCP, rede, endpoints e SaaS"] --> B["Conectores de dados e regras de coleta"]
    B --> C["Workspace do Log Analytics com Sentinel: tabelas e retenção"]
    C --> D["Detecção: regras analíticas, UEBA, anomalias e inteligência de ameaças"]
    D --> E["Alertas e incidentes"]
    E --> F["Investigação: entidades, linha do tempo, gráfico e consultas"]
    E --> G["Automação: regras de automação e playbooks (Logic Apps)"]
    C --> H["Caça: consultas, favoritos e notebooks"]
    C --> I["Painéis: workbooks"]
    G --> J["Resposta: Defender, identidade, rede, nuvem e tickets"]
```

## 2. Componentes principais

| Componente | Função | Observações |
|---|---|---|
| **Conectores de dados** | Ingestão de fontes (serviços Microsoft, nuvens, dispositivos e SaaS) | Nativos, por agente, por API e personalizados (pasta 05) |
| **Workspace do Log Analytics** | Armazenamento e consulta dos dados; base de retenção, acesso e custo | Desenho de workspaces (arquivo 2) |
| **Regras analíticas** | Detectam atividade suspeita e geram alertas e incidentes | Agendadas, quase em tempo real, anomalia e outras (arquivo 3) |
| **Incidentes** | Agrupam alertas relacionados para investigação | Atribuição, status, severidade, tarefas e comentários |
| **Regras de automação** | Executam ações simples e orquestram playbooks quando incidentes ou alertas ocorrem | Atribuir, etiquetar, fechar e acionar playbooks |
| **Playbooks** | Fluxos de automação baseados em **Azure Logic Apps** | Enriquecimento e respostas (pasta 21) |
| **Pastas de trabalho (workbooks)** | Painéis interativos | Operação, qualidade e gestão |
| **Caça (hunting)** | Consultas, favoritos, transmissão ao vivo e notebooks | Pasta 20 |
| **Listas de observação (watchlists)** | Tabelas de referência (ativos críticos, exceções e contatos) | Governança (arquivo 4) |
| **UEBA** | Análise de comportamento de usuários e de entidades | Tabelas de comportamento e de anomalias (arquivo 4) |
| **Inteligência de ameaças** | Indicadores para correlação e enriquecimento | Pasta 19 |
| **Hub de conteúdo** | Soluções prontas (conectores, regras, workbooks e playbooks) | Atualizar e revisar antes de ativar |
| **Repositórios** | Integração com Git para implantar conteúdo como código | Arquivos 5 e pasta 08 |
| **Notebooks** | Análises em Python (Jupyter) | Investigação e ciência de dados |
| **Regras de resumo** | Agregações programadas de dados volumosos para tabelas menores | Reduz custo de consulta e de retenção (confirmar a disponibilidade) |
| **Data lake de segurança** | Armazenamento de longo prazo e análise em larga escala | Confirmar a oferta vigente (pasta 05, arquivo 4) |

## 3. Relação com o Microsoft Defender XDR e com o portal unificado

| Aspecto | Descrição |
|---|---|
| **Conector do Defender XDR** | Sincroniza incidentes e alertas dos produtos Defender e pode transmitir as tabelas de caça avançada (por exemplo, de endpoint e de e-mail) ao Sentinel |
| **Incidentes unificados** | No portal do Defender, os incidentes do Sentinel e do XDR aparecem em uma única fila e correlacionados |
| **Regras de criação de incidentes da Microsoft** | Com a sincronização de incidentes ativa, as antigas regras que criavam incidentes a partir de alertas Microsoft tendem a **duplicar** incidentes: desative-as após a validação |
| **Automação** | As regras de automação e os playbooks do Sentinel continuam a ser usados no portal unificado; confirme as diferenças de gatilhos |
| **Experiência de operação** | Analistas podem operar tudo no portal do Defender; a administração de alguns recursos permanece em experiências específicas |
| **Migração** | Planeje a mudança de portal (treinamento, permissões e consultas), conforme o calendário vigente da Microsoft |

## 4. Decisões de arquitetura

| Decisão | Opções | Critérios |
|---|---|---|
| **Quantidade de workspaces** | Um workspace central ou vários | Regulação e residência de dados, propriedade, custo, equipes e latência (arquivo 2) |
| **Camadas e retenção** | Analítica, econômica e arquivo | Valor de detecção e requisitos legais (pasta 05) |
| **Fonte de incidentes** | Regras do Sentinel, detecções do Defender ou ambas | Evitar duplicidade; definir a fonte autoritativa por tipo |
| **Automação** | Regras de automação, playbooks e SOAR externo | Complexidade, custo e governança (pasta 21) |
| **Conteúdo como código** | Repositórios, ARM e Terraform | Maturidade da equipe e controle de mudanças |
| **Multinuvem** | Conectores de AWS e de GCP | Cobertura, custo e latência |
| **Integração com ITSM** | Tickets bidirecionais | Fluxo de trabalho do SOC e da TI |

## 5. Limites e considerações de desempenho

| Aspecto | Consideração |
|---|---|
| **Consultas e regras** | Consultas pesadas aumentam o tempo de execução e podem falhar por limite de tempo ou de resultados |
| **Frequência de regras** | Regras muito frequentes e com janelas longas consomem recursos |
| **Limites por workspace** | Há limites de regras, de entidades por regra, de alertas por execução e de consultas simultâneas, que mudam: consulte a documentação |
| **Latência** | Tempo entre o evento e a disponibilidade no workspace afeta as regras de janela curta |
| **Custos de consulta** | Camadas econômicas e dados arquivados têm custos específicos de consulta |

## 6. Exemplo prático: arquitetura de um SOC médio

| Item | Decisão |
|---|---|
| Workspaces | Um workspace principal de produção na região do Brasil, e outro para laboratório |
| Fontes | Entra ID, Microsoft 365, Defender XDR (tabelas selecionadas), Azure, AWS (CloudTrail organizacional), firewall (bloqueios) e DNS |
| Incidentes | Sincronização do Defender XDR ativa; regras de criação de incidentes da Microsoft desativadas; regras do Sentinel para casos que o XDR não cobre |
| Automação | Regras de automação para atribuição e etiquetas; playbooks para enriquecimento e notificação; ações de contenção com aprovação |
| Conteúdo | Repositório Git com regras, automações e workbooks implantados por pipeline |
| Painéis | Workbooks de operação, de custo, de saúde e de cobertura |

## 7. Casos de uso corporativos

- Documento de arquitetura da plataforma, com decisões e justificativas, revisado anualmente.
- Plano de migração para o portal unificado, com treinamento e testes.
- Mapa de componentes e de donos (conectores, regras, playbooks e painéis).

## 8. Normas e frameworks relevantes

- NIST SP 800-92 e NIST SP 800-53 Rev. 5 (AU e SI-4); CIS Controls v8 (controle 8)
- MITRE ATT&CK (cobertura); ISO/IEC 27001:2022 (8.15 e 8.16)
- Documentação do Microsoft Sentinel e do Microsoft Defender XDR

## 9. Checklist operacional: arquitetura

- [ ] Componentes, donos e fluxo de dados documentados
- [ ] Decisões de workspaces, camadas e retenção justificadas
- [ ] Relação entre Sentinel e Defender XDR definida, sem duplicidade de incidentes
- [ ] Estratégia de automação e de conteúdo como código
- [ ] Limites e desempenho conhecidos e monitorados
- [ ] Plano de migração para o portal unificado
- [ ] Revisão anual da arquitetura

## 10. Referências

- Microsoft. Documentação do Microsoft Sentinel e do Microsoft Defender XDR (versões vigentes).
- NIST. SP 800-92.
- Pastas 02, 05 e 21 deste repositório.
