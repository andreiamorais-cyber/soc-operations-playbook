# Workbooks, Hunting, Watchlists e UEBA

> **Objetivo pedagógico:** usar **pastas de trabalho (workbooks)** para painéis operacionais, a **caça (hunting)** e os **favoritos** para investigação proativa, as **listas de observação (watchlists)** com governança, o **UEBA** para análise de comportamento e a **inteligência de ameaças** integrada ao Sentinel.

> **Nota:** recursos, tabelas e nomes mudam. **Confirme na documentação vigente** e valide as consultas no workspace de laboratório.

## 1. Pastas de trabalho (workbooks)

| Uso | Conteúdo | Público |
|---|---|---|
| **Operação do SOC** | Fila de incidentes, idade, severidade, tempos e carga por analista | Líderes de turno (pasta 04) |
| **Saúde da plataforma** | Latência, ausência de dados, falhas de regras e de conectores | Plataforma e engenharia |
| **Cobertura** | Técnicas ATT&CK cobertas, fontes e regras | Engenharia de detecção |
| **Custos** | Volume por tabela e crescimento | Gestão |
| **Investigação** | Visões de identidade, de e-mail ou de nuvem para casos específicos | Analistas |
| **Executivo** | Tendências e indicadores de riscos | Direção |

Boas práticas: parametrizar por período e por severidade; limitar consultas pesadas; versionar a definição (JSON ou modelos); revisar permissões; e documentar a finalidade.

## 2. Caça (hunting)

| Recurso | Função |
|---|---|
| **Consultas de caça** | Consultas prontas e personalizadas, organizadas por tática do ATT&CK |
| **Favoritos (bookmarks)** | Guardar resultados interessantes e associá-los a entidades e a incidentes |
| **Transmissão ao vivo (livestream)** | Executar uma consulta em tempo quase real e ser notificado dos resultados |
| **Notebooks** | Análises avançadas em Python |
| **Promoção a regra** | Transformar uma caça bem-sucedida em regra analítica (pasta 20) |

### Exemplo de consulta de caça: contas com muitas falhas seguidas de sucesso

```kusto
// Contas com muitas falhas de entrada seguidas de um sucesso do mesmo usuário em até 30 minutos (indício de força bruta ou de pulverização de senhas)
let Falhas = SigninLogs
    | where TimeGenerated > ago(1d)
    | where ResultType != 0
    | summarize NFalhas = count(), UltimaFalha = max(TimeGenerated) by UserPrincipalName, IPAddress
    | where NFalhas >= 10;
Falhas
| join kind=inner (
    SigninLogs
    | where TimeGenerated > ago(1d)
    | where ResultType == 0
    | project UserPrincipalName, IPAddress, HoraSucesso = TimeGenerated
) on UserPrincipalName, IPAddress
| where HoraSucesso between (UltimaFalha .. (UltimaFalha + 30m))
| project UserPrincipalName, IPAddress, NFalhas, UltimaFalha, HoraSucesso
```

Use a consulta como ponto de partida; ajuste o limite, valide com o contexto (aplicações legítimas, redes corporativas) e **registre a hipótese e o resultado** (pasta 20).

## 3. Listas de observação (watchlists)

As **watchlists** são tabelas de referência carregadas no Sentinel e acessadas por `_GetWatchlist('alias')`.

| Uso | Exemplo |
|---|---|
| **Ativos críticos** | Servidores e aplicações de alto valor para elevar a severidade |
| **Contas privilegiadas e VIPs** | Executivos e administradores com monitoramento reforçado |
| **Exceções controladas** | Contas de serviço e endereços de varreduras autorizadas |
| **Indicadores internos** | Endereços e domínios de fontes próprias |
| **Mapeamentos** | Centros de custo, responsáveis e contatos de plantão |

### Governança de watchlists

| Controle | Prática |
|---|---|
| **Dono e justificativa** | Cada item com dono, motivo e aprovador |
| **Prazo de revisão** | Data de revisão em cada item; remoção automática ou alerta de itens vencidos |
| **Controle de mudanças** | Alterações por pipeline ou por processo aprovado |
| **Detecção de abuso** | Monitorar atividade anômala de contas isentas (pasta 02, caso 5) |
| **Tamanho e desempenho** | Listas grandes afetam as consultas; considere resumos |
| **Dados sensíveis** | Minimizar dados pessoais |

```kusto
// Itens da lista de exceções com revisão vencida (exemplo; supõe uma coluna 'RevisarEm' na lista)
_GetWatchlist('ContasDeServicoAprovadas')
| extend RevisarEm = todatetime(RevisarEm)
| where RevisarEm < now()
| project SearchKey, Justificativa, Dono, RevisarEm
```

## 4. UEBA (análise de comportamento de usuários e entidades)

O **UEBA** cria **linhas de base** de comportamento e destaca desvios, enriquecendo os incidentes com contexto de risco.

| Tabela (referência) | Conteúdo |
|---|---|
| **`BehaviorAnalytics`** | Atividades com avaliação de anormalidade e prioridade de investigação |
| **`Anomalies`** | Anomalias detectadas por regras de aprendizado de máquina |
| **`IdentityInfo`** | Informações das identidades (grupos, funções e gestores) para enriquecimento |
| **Páginas de entidade** | Linha do tempo e comportamento por usuário, host e IP |

### Exemplo: atividades de maior prioridade de investigação

```kusto
// Atividades com prioridade de investigação elevada nos últimos 7 dias
BehaviorAnalytics
| where TimeGenerated > ago(7d)
| where InvestigationPriority >= 7
| project TimeGenerated, UserPrincipalName, ActivityType, ActionType, InvestigationPriority, SourceIPAddress
| order by InvestigationPriority desc, TimeGenerated desc
```

```kusto
// Anomalias por modelo nos últimos 7 dias
Anomalies
| where TimeGenerated > ago(7d)
| summarize Quantidade = count() by AnomalyTemplateName
| order by Quantidade desc
```

Trate o UEBA como **sinal de contexto e de priorização**, e não como prova: valide com outras evidências. Os dados de comportamento são **dados pessoais**: restrinja o acesso e use-os com finalidade definida (arquivo 2 e pasta 17).

## 5. Inteligência de ameaças no Sentinel

| Recurso | Uso |
|---|---|
| **Conectores de indicadores** | Importar indicadores de plataformas e de fontes confiáveis (STIX e TAXII) |
| **Regras de correspondência** | Correlacionar indicadores com os logs e gerar alertas |
| **Enriquecimento** | Reputação e contexto no incidente |
| **Governança** | Fonte, confiança, validade e remoção de indicadores expirados |
| **Marcação TLP** | Respeitar as regras de compartilhamento (pasta 04, arquivo 5) |

As tabelas de indicadores e os recursos de gestão da inteligência de ameaças evoluem: confirme os nomes e o modelo vigentes (pasta 19).

## 6. Exemplo prático: painel de operação do SOC

| Bloco do painel | Consulta ou fonte |
|---|---|
| Fila por severidade e idade | `SecurityIncident` (último estado por incidente) |
| Incidentes altos sem atualização | `SecurityIncident` (com `LastModifiedTime`) |
| Saúde das fontes | `Usage` e consulta de ausência de dados |
| Regras com falhas | `SentinelHealth` |
| Ruído por regra | Classificações dos incidentes fechados |
| Atividades de alto risco do UEBA | `BehaviorAnalytics` |

## 7. Casos de uso corporativos

- Conjunto padrão de workbooks para operação, saúde, cobertura e custos.
- Programa de caça com consultas, favoritos e promoção a regras.
- Governança de watchlists com revisões e alertas de itens vencidos.

## 8. Normas e frameworks relevantes

- MITRE ATT&CK; NIST SP 800-53 Rev. 5 (SI-4 e AU-6); CIS Controls v8 (controles 8 e 13)
- LGPD (dados de comportamento de pessoas); FIRST TLP 2.0

## 9. Checklist operacional: painéis, caça e UEBA

- [ ] Workbooks de operação, saúde, cobertura e custos em produção, versionados
- [ ] Programa de caça com hipóteses, favoritos e promoção a regras
- [ ] Watchlists com dono, justificativa, revisão e monitoramento de abuso
- [ ] UEBA habilitado com governança de acesso e uso como contexto
- [ ] Inteligência de ameaças com fonte, confiança e expiração
- [ ] Revisão trimestral de painéis, listas e consultas

## 10. Referências

- Microsoft. Workbooks, hunting, watchlists, UEBA e inteligência de ameaças no Microsoft Sentinel (versões vigentes).
- MITRE. ATT&CK.
- Pastas 02, 19 e 20 deste repositório.
