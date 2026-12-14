# Casos de Uso e Erros Comuns em Sentinel

> **Objetivo pedagógico:** consolidar o conteúdo da pasta com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: a regra que falhava em silêncio

| Item | Descrição |
|---|---|
| Situação | Uma regra crítica de movimentação lateral passou a exceder o tempo limite da consulta após o crescimento de dados |
| Problema | A regra ficou 5 semanas sem executar com sucesso, mas aparecia como "ativa"; um teste de equipe roxa a revelou |
| Correções | Alertas de falha de regras pela tabela de saúde, otimização da consulta e verificação de saúde no início do turno |

**Lição:** regra ativa não é regra funcionando; monitore a saúde.

## 2. Caso 2: o pacote de conteúdo ativado sem revisão

| Item | Descrição |
|---|---|
| Situação | Uma solução do hub de conteúdo foi instalada com 38 regras ativadas de uma vez |
| Problema | O volume de incidentes triplicou em um dia e os analistas ficaram sobrecarregados |
| Correções | Revisão e teste antes de ativar, ativação por lotes, ajuste dos limiares e avaliação do ruído em laboratório |

**Lição:** conteúdo pronto precisa de revisão e de ajuste ao ambiente.

## 3. Caso 3: o playbook com poder demais

| Item | Descrição |
|---|---|
| Situação | Um playbook de resposta tinha permissões amplas e desabilitava contas automaticamente em qualquer incidente de entrada de risco |
| Problema | Uma conta de serviço crítica foi desabilitada por um falso positivo, interrompendo um processo de pagamento |
| Correções | Classes de risco para playbooks, ações impactantes com aprovação, exclusão de contas críticas e testes antes da produção |

**Lição:** a automação deve ter privilégio mínimo e aprovação para ações de alto impacto.

## 4. Caso 4: o acesso do fornecedor sem prazo

| Item | Descrição |
|---|---|
| Situação | Um fornecedor de MDR recebeu acesso de contribuidor ao workspace sem prazo |
| Problema | Após o fim do contrato, o acesso continuou ativo por 8 meses, e uma conta do fornecedor foi comprometida |
| Correções | Acesso delegado com prazo e revisão trimestral, função mínima, registro e remoção no encerramento do contrato |

**Lição:** acessos de terceiros precisam de prazo, escopo mínimo e revisão.

## 5. Caso 5: a mudança que apagou a detecção

| Item | Descrição |
|---|---|
| Situação | Um engenheiro editou diretamente uma regra em produção para reduzir ruído e removeu um filtro essencial |
| Problema | A regra deixou de detectar um padrão importante, sem registro de quem alterou nem de por quê |
| Correções | Conteúdo como código, revisão por pares, teste de regressão com dados históricos, bloqueio de edições manuais e registro de mudanças |

**Lição:** detecção é código; mudanças exigem revisão, teste e reversão.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Não monitorar a saúde de regras, conectores e automações | Falhas silenciosas e janelas cegas | Tabelas de saúde, alertas e rotina diária |
| Duplicidade de incidentes entre Sentinel e Defender XDR | Ruído e erros de tratamento | Desativar regras redundantes e conferir a sincronização |
| Ativar conteúdo do hub sem revisão | Sobrecarga de ruído | Revisão, teste e ativação por lotes |
| Consultas pesadas e janelas inadequadas | Falhas, atrasos e custo | Otimização, resumos e janelas com sobreposição |
| Entidades não mapeadas | Investigação e agrupamento deficientes | Mapeamento padrão por regra |
| Playbooks com privilégios amplos | Danos por falsos positivos | Classes de risco, aprovação e privilégio mínimo |
| Funções amplas e usuários individuais | Superfície de privilégio ampla | Grupos, menor escopo e acesso sob demanda |
| Acessos de fornecedores sem prazo | Acessos persistentes | Delegação com prazo e revisão |
| Edição manual de regras em produção | Perda de detecção e de rastreabilidade | Conteúdo como código, revisão e testes |
| Watchlists sem dono e sem revisão | Pontos cegos e abuso | Governança e monitoramento |
| Ignorar custos e crescimento de ingestão | Orçamento estourado e filtros apressados | Revisão mensal por tabela e decisões registradas |
| Sem plano de recuperação da configuração | Perda de regras e automações | Repositório, exportações e testes semestrais |

## 7. Exercícios práticos

1. No seu workspace de laboratório, escreva a consulta de saúde de regras e conectores e classifique as falhas por tipo (arquivo 5).
2. Crie um `regras_saude.csv` fictício com 20 regras e calcule em DuckDB a taxa de falha por regra; proponha a ordem de correção.
3. Escreva a consulta de duplicidade de incidentes (cenário do arquivo 6) e o procedimento de validação antes de desativar regras redundantes.
4. Elabore a matriz de acessos do seu SOC (arquivo 7) e identifique as atribuições a rever.
5. Preencha a ficha de uma regra analítica e a de um playbook de enriquecimento (arquivo 7).
6. Desenhe o fluxo de conteúdo como código do seu SOC e liste os testes de cada etapa.
7. Escreva a regra de automação "atribuição por tipo de incidente" com condições, ações e expiração, e uma salvaguarda de revisão.
8. Otimize, em laboratório, uma consulta com junção entre duas tabelas grandes, aplicando as técnicas do arquivo 6.
9. Crie o painel de plataforma (arquivo 7) com seis indicadores e as consultas correspondentes.
10. Planeje o teste semestral de recuperação da configuração do Sentinel a partir do repositório, com critérios de sucesso.

Use somente workspaces de laboratório ou autorizados e dados sintéticos.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| O que é o Microsoft Sentinel? | Plataforma de SIEM e SOAR nativa de nuvem, construída sobre o Log Analytics, com KQL |
| Para que serve o mapeamento de entidades? | Para investigar, agrupar alertas e correlacionar contas, hosts e IPs |
| Por que desativar regras de criação de incidentes de produtos Microsoft com o conector do Defender XDR? | Para evitar incidentes duplicados, após validar a sincronização |
| Como saber se uma regra está funcionando? | Pela tabela de saúde, pelas execuções e pelos testes de validação |
| Qual a diferença entre regra de automação e playbook? | A regra executa ações simples e aciona playbooks; o playbook é um fluxo (Logic Apps) |
| Por que o playbook precisa de privilégio mínimo? | Para limitar o dano de erros e de abusos; ações impactantes exigem aprovação |
| O que é conteúdo como código? | Regras e automações versionadas, revisadas e implantadas por pipeline |
| Como controlar o acesso por tabela? | Com RBAC por tabela e acesso por contexto de recurso |
| Por que usar watchlists com governança? | Porque exceções sem dono e sem revisão viram pontos cegos |
| Que indicadores mostram a saúde da plataforma? | Regras saudáveis, duplicidade, sucesso de automações, mudanças por pipeline, atribuições amplas e ruído |

## 9. Casos de uso corporativos

- Treinamento de engenheiros de detecção, de plataforma e de analistas sobre a operação do Sentinel.
- Revisão crítica de uma plataforma existente, com plano de 60 dias de estabilização.
- Base para as pastas seguintes de KQL, engenharia de detecção e automação.

## 10. Normas e frameworks relevantes

- NIST SP 800-53 Rev. 5; ISO/IEC 27002:2022; MITRE ATT&CK; MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center
- Documentação do Microsoft Sentinel e do Microsoft Defender XDR; LGPD

## 11. Referências

- Microsoft. Documentação do Microsoft Sentinel (versões vigentes).
- NIST. SP 800-53 Rev. 5.
- Arquivos 1 a 7 desta pasta.
