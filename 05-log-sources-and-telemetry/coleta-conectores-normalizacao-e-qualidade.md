# Coleta, Conectores, Normalização e Qualidade

> **Objetivo pedagógico:** compreender os **métodos de coleta** (conectores nativos, agentes, regras de coleta, encaminhadores e APIs), usar **transformações na ingestão** para reduzir ruído e custo, garantir a **qualidade dos dados** (completude, atualidade, precisão e consistência) e monitorar a **saúde da ingestão** com consultas.

> **Nota:** recursos como regras de coleta de dados, camadas de tabelas e a tabela de saúde do Sentinel evoluem. **Confirme na documentação vigente.**

## 1. Métodos de coleta

| Método | Descrição | Quando usar |
|---|---|---|
| **Conectores nativos de serviço** | Integração direta de serviços Microsoft e de parceiros (por exemplo, Entra ID, Microsoft 365, Defender XDR e atividade do Azure) | Primeira opção sempre que existir |
| **Azure Monitor Agent (AMA) e regras de coleta de dados (DCR)** | Agente em servidores e estações, com regras que definem o que coletar, filtrar e para onde enviar | Windows, Linux e eventos de segurança |
| **Encaminhador de Syslog e CEF** | Máquina intermediária com agente recebendo Syslog e CEF de firewalls e outros dispositivos | Equipamentos de rede e dispositivos legados |
| **Conectores de nuvem de terceiros (AWS e GCP)** | Leitura de logs de auditoria a partir de armazenamento e de filas | Nuvens fora do Azure |
| **API de ingestão de logs** | Envio de dados customizados por aplicações ou ETL | Aplicações próprias e fontes sem conector |
| **Event Hubs e outros barramentos** | Transporte de grandes volumes | Integração com plataformas de dados |
| **Conectores sem código e personalizados** | Conectores baseados em API para SaaS | Fontes de SaaS sem conector nativo |

Prefira **conectores nativos** e **formatos abertos**, e documente o método de cada fonte no inventário (arquivo 1).

## 2. Transformações na ingestão

As **regras de coleta de dados (DCR)** permitem aplicar **transformações em KQL** antes do armazenamento: filtrar linhas, remover colunas, enriquecer ou normalizar.

| Objetivo | Exemplo conceitual |
|---|---|
| **Reduzir ruído** | Descartar eventos de baixo valor (por exemplo, eventos de sucesso de serviços de rotina) |
| **Reduzir custo** | Remover colunas volumosas não usadas |
| **Proteger dados pessoais** | Mascarar ou remover campos sensíveis antes do armazenamento |
| **Normalizar** | Padronizar nomes de campos e valores |
| **Dividir o fluxo** | Enviar uma parte para a camada analítica e outra para camadas econômicas |

Exemplo ilustrativo de transformação (sintaxe de DCR):

```kusto
source
| where not(EventID == 5156 and Computer startswith "SRV-BACKUP")
| project-away ParameterXml
```

O primeiro filtro descarta eventos de conexão permitida de servidores de backup; o segundo remove uma coluna volumosa. **Cada filtro é uma decisão de risco**: documente a justificativa, o dono, a data de revisão e **teste o efeito sobre as detecções** antes de ativar (arquivo 5).

## 3. Eventos do Windows: escolhendo o nível

| Nível | Conteúdo | Quando usar |
|---|---|---|
| **Mínimo** | Eventos essenciais de logon, de contas e de alterações de segurança | Servidores comuns com restrições de custo |
| **Comum** | Conjunto balanceado para detecções gerais | Padrão para estações e servidores |
| **Completo** | Todos os eventos de segurança | Controladores de domínio e ativos críticos, com avaliação de custo |
| **Personalizado** | Consultas por identificador de evento | Ajuste fino por função do servidor |

Combine com **telemetria de EDR** para processos e rede, e com **Sysmon** se necessário. Defina os níveis **por função do ativo**, e não de forma única para todos.

## 4. Normalização

| Abordagem | Vantagens | Desvantagens |
|---|---|---|
| **Na ingestão** | Consultas mais rápidas e simples | Menos flexibilidade para mudanças; dados originais podem ser perdidos |
| **Na consulta (analisadores e ASIM)** | Flexibilidade; dados originais preservados | Consultas mais pesadas e dependência de funções |
| **Híbrida** | Colunas mais usadas normalizadas na ingestão; analisadores para o restante | Complexidade de manutenção |

Defina um **modelo de dados comum** (por exemplo, o ASIM) e registre as **fontes sem normalização** como dívida técnica.

## 5. Qualidade dos dados

| Dimensão | Pergunta | Verificação |
|---|---|---|
| **Completude** | Todas as contas, regiões, hosts e eventos esperados estão presentes? | Fontes esperadas versus recebidas (arquivo 1) |
| **Atualidade** | Os eventos chegam rapidamente? | Latência de ingestão |
| **Precisão** | Os campos estão corretos (usuário, IP e horário)? | Amostragem e comparação com o sistema de origem |
| **Consistência** | Os mesmos campos têm o mesmo significado entre fontes? | Normalização e testes |
| **Unicidade** | Há duplicidade de eventos? | Contagem por identificador |
| **Fuso e relógio** | Os carimbos de tempo são confiáveis? | Sincronização NTP; verificação de desvio |

## 6. Monitoramento da saúde da ingestão (KQL)

### 6.1 Latência de ingestão

```kusto
// Latência de ingestão por tabela (mediana e percentil 95) nas últimas 24 horas
union withsource=Tabela SigninLogs, AADNonInteractiveUserSignInLogs, AuditLogs, OfficeActivity, AzureActivity
| where TimeGenerated > ago(24h)
| extend AtrasoMinutos = datetime_diff('minute', ingestion_time(), TimeGenerated)
| summarize Mediana = percentile(AtrasoMinutos, 50), P95 = percentile(AtrasoMinutos, 95), Eventos = count() by Tabela
| order by P95 desc
```

Atrasos altos prejudicam as regras de janela curta e indicam gargalos de coleta.

### 6.2 Ausência de dados por fonte

```kusto
// Tabelas críticas sem eventos nos últimos 60 minutos (ajuste a lista e o limite ao volume do ambiente)
union withsource=Tabela SigninLogs, AuditLogs, OfficeActivity, AzureActivity, CommonSecurityLog
| where TimeGenerated > ago(24h)
| summarize Ultimo = max(TimeGenerated) by Tabela
| extend MinutosSemEventos = datetime_diff('minute', now(), Ultimo)
| where MinutosSemEventos > 60
```

### 6.3 Saúde de conectores e de regras (tabela de saúde do Sentinel)

```kusto
// Eventos de saúde com falha em conectores de dados e regras analíticas (requer habilitar o monitoramento de saúde)
SentinelHealth
| where TimeGenerated > ago(1d)
| where Status != "Success"
| summarize Falhas = count(), UltimaFalha = max(TimeGenerated) by SentinelResourceType, SentinelResourceName, OperationName
| order by Falhas desc
```

### 6.4 Agentes sem batimento (servidores)

```kusto
// Máquinas que pararam de enviar batimentos (agente possivelmente parado)
Heartbeat
| summarize Ultimo = max(TimeGenerated) by Computer
| where Ultimo < ago(30m)
| order by Ultimo asc
```

## 7. Processo de integração de uma nova fonte

```mermaid
flowchart LR
    A["Solicitação com valor de detecção e dono"] --> B["Avaliação de volume, custo e privacidade"]
    B --> C["Configuração do conector e da regra de coleta"]
    C --> D["Validação: campos, volume e latência"]
    D --> E["Normalização e documentação"]
    E --> F["Detecções e painéis habilitados"]
    F --> G["Monitoramento de saúde e revisão em 90 dias"]
```

| Etapa | Evidência |
|---|---|
| Solicitação | Formulário (arquivo 7) com valor, dono e detecções planejadas |
| Validação | Amostra de eventos e conferência com a origem |
| Documentação | Entrada no inventário, esquema e filtros aplicados |
| Revisão em 90 dias | A fonte entregou o valor previsto? Custo e ruído estão adequados? |

## 8. Exemplo prático: decisão de filtro em firewall

| Item | Decisão |
|---|---|
| Situação | 310 GB por dia de tráfego permitido do firewall, quase sem uso em detecções |
| Opções | (A) manter tudo; (B) descartar o tráfego permitido; (C) enviar bloqueios e categorias de risco à camada analítica e o restante à camada econômica |
| Avaliação | A: custo alto; B: perde contexto de investigação; C: mantém detecção e investigação com custo menor |
| Decisão | Opção C, com revisão em 90 dias e teste das detecções dependentes |

## 9. Casos de uso corporativos

- Catálogo de conectores e de regras de coleta com donos e revisões.
- Painel de saúde da ingestão com limites de latência e de ausência de dados.
- Registro de decisões de filtragem, com justificativas e testes.

## 10. Normas e frameworks relevantes

- NIST SP 800-92; NIST SP 800-53 Rev. 5 (AU-3, AU-8, AU-9 e AU-12); CIS Controls v8 (controle 8)
- ISO/IEC 27002:2022 (8.15 e 8.17: sincronização de relógios); ISO/IEC 27004 (qualidade de dados de medição)
- LGPD (minimização e proteção na ingestão)

## 11. Checklist operacional: coleta e qualidade

- [ ] Método de coleta definido e documentado para cada fonte
- [ ] Transformações na ingestão com justificativa, dono, teste e revisão
- [ ] Níveis de eventos do Windows definidos por função do ativo
- [ ] Estratégia de normalização e analisadores documentados
- [ ] Consultas de latência, ausência de dados, saúde de conectores e batimento de agentes em operação, com alertas
- [ ] Sincronização de relógios (NTP) verificada
- [ ] Processo de integração com validação e revisão em 90 dias

## 12. Referências

- Microsoft. Regras de coleta de dados, Azure Monitor Agent, conectores do Microsoft Sentinel e monitoramento de saúde (versões vigentes).
- NIST. SP 800-92.
- Pastas 02, 06, 07 e 09 deste repositório.
