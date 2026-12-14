# Cenário Prático Resolvido: Incidente Perdido na Passagem de Turno

> **Objetivo pedagógico:** resolver, passo a passo, um caso em que um incidente de alta severidade se perdeu na **passagem de turno**: reconstruir a linha do tempo, medir a qualidade das passagens com dados, identificar as causas, aplicar soluções (protocolo, automação, regras de dono e de atualização, canais e métricas) e verificar os resultados.

> **Cenário realista, composto e fictício**, baseado em padrões comuns de operação. Organização, números e eventos foram inventados para treinamento. Recursos do Microsoft Sentinel podem mudar: confirme a documentação vigente.

## 1. O problema

A **Cooperativa Serra Azul**, cooperativa de crédito com 2.400 colaboradores, opera um SOC 24x7 com dois turnos de 12 horas (07h às 19h e 19h às 07h), Microsoft Sentinel e Defender XDR.

| Hora (BRT) | Evento |
|---|---|
| 05:38 | Um usuário do financeiro tem uma regra de caixa de entrada criada por sessão de IP novo |
| 05:40 | O Sentinel gera um incidente de severidade alta; o analista do turno da noite o assume |
| 05:55 | O analista revoga as sessões e registra um comentário curto: "sessão revogada" |
| 06:40 | O turno da noite se prepara para a troca; a passagem é verbal e rápida, sem menção ao incidente aberto |
| 07:05 | O turno do dia assume; o incidente aparece na fila como "Ativo", mas sem dono claro e sem contexto |
| 07:10 a 12:50 | O incidente permanece sem ação: o turno do dia o trata como antigo e com sessões já revogadas |
| 13:00 | Um colega do financeiro avisa que um fornecedor recebeu uma mensagem com dados bancários alterados |
| 13:20 | O incidente é retomado; descobre-se que o atacante enviou mensagens a 3 fornecedores com dados de pagamento alterados |
| Impacto | Uma transferência de R$ 480 mil foi bloqueada pelo banco; outra, de R$ 62 mil, foi concluída |

**Pergunta:** o problema é falta de atenção do turno do dia ou uma **falha estrutural da passagem**?

## 2. Passo 1: reconstruir a linha do tempo (KQL)

```kusto
// Linha do tempo de atualizações do incidente #48210 (cada linha é uma alteração registrada)
SecurityIncident
| where IncidentNumber == 48210
| project TimeGenerated, Status, Severity, Dono = tostring(Owner.assignedTo), Comentarios = array_length(Comments), LastModifiedTime
| order by TimeGenerated asc
```

**Achados (fictícios):** após 05:55, a **última modificação** foi às 05:55; nenhum comentário novo e nenhuma tarefa. O proprietário continuou sendo o analista que saiu às 07:00, e **ninguém reatribuiu** o incidente.

### 2.1 Medir se o problema é isolado: incidentes abertos na troca de turno

```kusto
// Incidentes de severidade alta ou média abertos há mais de 60 minutos sem atualização, com dono possivelmente fora do turno
SecurityIncident
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status != "Closed" and Severity in ("High", "Medium")
| extend Dono = tostring(Owner.assignedTo),
         MinutosSemAtualizacao = datetime_diff('minute', now(), LastModifiedTime),
         Comentarios = array_length(Comments)
| where MinutosSemAtualizacao > 60
| project IncidentNumber, Title, Severity, Dono, MinutosSemAtualizacao, Comentarios
| order by MinutosSemAtualizacao desc
```

### 2.2 Qualidade das passagens dos últimos 3 meses (DuckDB)

`passagens.csv` (fictício; 180 passagens):

```
data,turno_saida,incidentes_altos_abertos,com_dono_e_proxima_acao,registro_completo,tempo_retomada_min
2026-09-01,noite,1,0,nao,180
2026-09-01,dia,0,0,sim,0
2026-09-02,noite,2,1,nao,95
2026-09-02,dia,1,1,sim,20
2026-09-03,noite,1,0,nao,210
```

```sql
-- Completude do registro e cobertura de dono e próxima ação nos incidentes altos, por turno
SELECT turno_saida,
       count(*) AS passagens,
       round(100.0 * count(*) FILTER (WHERE registro_completo = 'sim') / count(*), 1) AS completude_pct,
       sum(incidentes_altos_abertos) AS incidentes_altos,
       round(100.0 * sum(com_dono_e_proxima_acao) / nullif(sum(incidentes_altos_abertos), 0), 1) AS altos_com_dono_e_acao_pct,
       round(quantile_cont(tempo_retomada_min, 0.5), 1) AS retomada_mediana_min
FROM read_csv_auto('passagens.csv')
GROUP BY turno_saida
ORDER BY turno_saida;
```

**Achados (fictícios):** a passagem da **noite para o dia** tem 38% de completude, apenas 41% dos incidentes altos abertos têm dono e próxima ação, e a retomada leva em mediana **150 minutos**. O problema é **sistêmico**.

## 3. Passo 2: causas raiz

| Porquê | Resposta |
|---|---|
| Por que o incidente ficou parado por 6 horas? | O turno do dia não sabia que exigia ação e o proprietário já tinha saído |
| Por que não sabia? | A passagem foi verbal, curta e sem lista de incidentes abertos |
| Por que foi curta? | Não havia sobreposição nem protocolo; o turno da noite saía na hora |
| Por que o proprietário não foi reatribuído? | Não existia regra de reatribuição na troca nem alerta para incidentes altos sem atualização |
| Por que o registro era fraco? | O comentário "sessão revogada" não incluía o que faltava fazer; não havia modelo de registro |
| Por que ninguém percebeu antes? | Nenhuma métrica monitorava a qualidade das passagens |

**Causa raiz:** **ausência de um protocolo de passagem verificável** e de **controles automáticos** para incidentes altos sem dono ou sem atualização.

## 4. Passo 3: soluções

| Solução | Ações | Arquivo |
|---|---|---|
| **1. Sobreposição de 30 minutos** | Turnos de 06h30 a 19h00 e de 18h30 a 07h00 com passagem de 30 minutos | 1 e 3 |
| **2. Protocolo de passagem** | Formulário com os 10 blocos; incidentes de alta severidade primeiro; formato SBAR por incidente; confirmação de entendimento | 3 |
| **3. Reatribuição obrigatória** | No fim do turno, todo incidente aberto é reatribuído a um nome do turno seguinte, com comentário de aceite | 3 |
| **4. Relatório automático** | Fluxo que envia ao líder de turno, às 06h20 e às 18h20, a lista de incidentes abertos (consulta do arquivo 3) | 3 |
| **5. Alerta de incidente sem atualização** | Alerta operacional: incidente alto aberto sem atualização por mais de 30 minutos; média por mais de 2 horas | 2 |
| **6. Tarefas no incidente** | Playbook de BEC com tarefas obrigatórias: revogar sessões, remover regras, verificar itens enviados, verificar acessos e comunicar o financeiro | Pasta 13 |
| **7. Detecção melhorada** | Severidade alta e correlação para regras de caixa de entrada com encaminhamento ou ocultação, mais a alteração de dados bancários em e-mails | Pastas 08 e 13 |
| **8. Métricas de passagem** | Completude, dono e ação em incidentes altos e tempo de retomada | 7 |
| **9. Cultura** | Revisão sem atribuição de culpa; reconhecimento de boas passagens | 3 |

### 4.1 Alerta operacional de incidente alto sem atualização (KQL)

```kusto
// Incidentes de severidade alta, abertos, sem atualização há mais de 30 minutos (alerta operacional)
SecurityIncident
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status != "Closed" and Severity == "High"
| extend Dono = tostring(Owner.assignedTo),
         MinutosSemAtualizacao = datetime_diff('minute', now(), LastModifiedTime)
| where MinutosSemAtualizacao > 30 or isempty(Dono)
| project IncidentNumber, Title, Dono, MinutosSemAtualizacao
```

A consulta pode alimentar uma **regra analítica operacional** ou um **fluxo de automação** que notifica o líder de turno; evite fechar ou reatribuir incidentes automaticamente sem critérios.

### 4.2 Detecção reforçada para o caso (KQL)

```kusto
// Regras de caixa de entrada que apagam, movem ou encaminham mensagens, seguidas de envio de mensagens com termos de pagamento (indício de fraude por e-mail)
let Regras = OfficeActivity
    | where TimeGenerated > ago(1d)
    | where Operation in ("New-InboxRule", "Set-InboxRule", "UpdateInboxRules")
    | where Parameters has_any ("DeleteMessage", "MoveToFolder", "ForwardTo", "RedirectTo")
    | project UserId, HoraRegra = TimeGenerated, ClientIP;
Regras
| join kind=inner (
    OfficeActivity
    | where TimeGenerated > ago(1d)
    | where Operation == "Send"
    | project UserId, HoraEnvio = TimeGenerated
) on UserId
| where HoraEnvio between (HoraRegra .. (HoraRegra + 12h))
| summarize Envios = count(), PrimeiroEnvio = min(HoraEnvio) by UserId, HoraRegra, ClientIP
```

Ajuste os termos e a janela ao ambiente, e **valide a consulta em laboratório** antes de transformá-la em regra.

### 4.3 Playbook de resposta (resumo para o caso de comprometimento de conta de e-mail)

| Passo | Ação | Autoridade |
|---|---|---|
| 1 | Revogar sessões e exigir nova autenticação | Autônoma |
| 2 | Remover regras de caixa de entrada criadas pelo atacante | Autônoma (registro) |
| 3 | Verificar mensagens enviadas e destinatários externos | Autônoma |
| 4 | Redefinir credenciais e métodos de autenticação | Autônoma para usuário comum |
| 5 | Notificar o gestor e o financeiro se houver risco de fraude | Obrigatório |
| 6 | Acionar o banco, se houver transferência suspeita | Jurídico e financeiro |
| 7 | Verificar outros usuários com o mesmo padrão | Obrigatório |

## 5. Passo 4: verificar os resultados

### 5.1 Resultados após 90 dias (fictícios)

| Indicador | Antes | Depois |
|---|---|---|
| Completude do registro de passagem (noite para dia) | 38% | 96% |
| Incidentes altos com dono e próxima ação na passagem | 41% | 99% |
| Tempo de retomada na troca (mediana) | 150 minutos | 12 minutos |
| Incidentes altos sem atualização por mais de 60 minutos | 17 por mês | 1 por mês |
| Tempo até a primeira ação de contenção em incidentes de BEC | 8 horas | 20 minutos |
| Perdas financeiras por fraude via e-mail | R$ 62 mil | R$ 0 |
| Satisfação da equipe com a passagem | 2,6 de 5 | 4,3 de 5 |

### 5.2 Acompanhamento semanal (DuckDB)

```sql
-- Evolução semanal da completude das passagens e do tempo de retomada
SELECT date_trunc('week', CAST(data AS DATE)) AS semana,
       count(*) AS passagens,
       round(100.0 * count(*) FILTER (WHERE registro_completo = 'sim') / count(*), 1) AS completude_pct,
       round(quantile_cont(tempo_retomada_min, 0.5), 1) AS retomada_mediana_min
FROM read_csv_auto('passagens.csv')
GROUP BY semana
ORDER BY semana;
```

### 5.3 Testes de regressão e de resiliência

| Verificação | Como |
|---|---|
| A passagem funciona com incidentes complexos | Exercício trimestral: incidente simulado atravessa a troca de turno e é avaliado |
| O alerta de incidente sem atualização funciona | Teste com incidente fictício de severidade alta |
| O relatório automático chega | Verificação semanal de envio e de contatos |
| A cultura se mantém | Pesquisa trimestral e revisão de falhas sem atribuição de culpa |

## 6. Armadilhas da solução

| Armadilha | Consequência | Prevenção |
|---|---|---|
| Formulário longo demais | Preenchimento superficial | Conteúdo mínimo e foco em incidentes críticos |
| Automação que reatribui sem critério | Incidentes com donos que não sabem de nada | Reatribuição explícita com aceite registrado |
| Alertas operacionais em excesso | Fadiga | Limites calibrados e revisão mensal |
| Medir a passagem para punir | Registro maquiado | Uso para melhoria e reconhecimento |
| Sobreposição sem pauta | Conversa sem foco | Roteiro: críticos primeiro, depois pendências |
| Ignorar o turno da noite | Lacunas de cobertura | Medir por turno e por horário |

## 7. Lições do cenário

- A passagem de turno é uma **interface crítica**: precisa de protocolo, registro, donos nomeados e verificação.
- **Dono e próxima ação** são mais importantes que muito texto.
- **Alertas operacionais** sobre o próprio SOC (incidentes sem atualização) fecham brechas silenciosas.
- Um **playbook com tarefas** padroniza a resposta e reduz a dependência da memória do analista.
- **Medir o que importa** (retomada, dono e completude) permite melhorar de forma contínua.

## 8. Perguntas para discussão

1. Que mudanças na escala (sobreposição, horários e turnos) teriam evitado o problema?
2. Como equilibrar a passagem completa com a pressão de tempo no fim do turno?
3. Que critérios definiriam um incidente que **não pode** cruzar o turno sem aceite explícito?
4. Que outras detecções complementariam a regra de caixa de entrada para fraude por e-mail?
5. Como medir a qualidade da passagem sem incentivar o preenchimento superficial?

## 9. Exercícios

1. Crie um `passagens.csv` fictício com 90 linhas e reproduza a análise do item 2.2; escreva três conclusões.
2. Escreva o formulário de passagem para o seu SOC fictício com 10 blocos e um exemplo preenchido de um incidente alto.
3. Redija a regra de operação "incidente alto sem atualização" (item 4.1), com limiares, destino do alerta e plano de resposta.
4. Escreva o playbook de BEC com as 7 tarefas do item 4.3 como tarefas de incidente, indicando a autoridade de cada passo.
5. Proponha um exercício trimestral de passagem de turno, com cenário, papéis e critérios de avaliação.

## 10. Normas e frameworks relevantes

- MITRE ATT&CK (T1114.003 regras de encaminhamento de e-mail, T1078 contas válidas, T1566 phishing); NIST SP 800-61 Rev. 3
- ISO/IEC 27035; SBAR; MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center
- Documentação do Microsoft Sentinel (incidentes, comentários e tarefas) e do Microsoft Defender XDR
