# Padrões de Detecção e de Investigação

> **Objetivo pedagógico:** oferecer uma **biblioteca de consultas** de detecção e de investigação, com hipótese, técnica ATT&CK, fontes, falsos positivos prováveis e resposta sugerida, e ensinar a preparar a consulta para uma **regra analítica** (colunas e entidades).

> **Nota:** as consultas são **pontos de partida**. Ajuste ao seu ambiente, **teste no laboratório**, meça o ruído e documente exceções (pastas 08 e 09). Códigos de resultado e campos podem mudar.

## 1. Como preparar uma consulta para uma regra

| Requisito | Prática |
|---|---|
| **Saída com colunas úteis** | `TimeGenerated`, entidades (conta, IP e host), contexto e o que disparou |
| **Entidades mapeáveis** | Conta (`UserPrincipalName`), IP (`IPAddress`), host (`DeviceName`) |
| **Janela e frequência** | Janela com sobreposição; limiar conforme a linha de base |
| **Filtros de exceção** | Listas controladas (pasta 02, arquivo 6) |
| **Desempenho** | Filtros cedo, `has` e agregações antes de junções |
| **Documentação** | Hipótese, técnica, falsos positivos e resposta |

## 2. Biblioteca de detecções de identidade

### 2.1 Pulverização de senhas (T1110.003)

```kusto
// Um IP tentando muitos usuários com poucas tentativas por usuário
SigninLogs
| where TimeGenerated > ago(1h)
| where ResultType in ("50126", "50053", "50057")
| summarize UsuariosAlvo = dcount(UserPrincipalName), Tentativas = count(), Amostra = make_set(UserPrincipalName, 5)
    by IPAddress, AppDisplayName
| where UsuariosAlvo >= 15 and Tentativas <= UsuariosAlvo * 5
| project IPAddress, AppDisplayName, UsuariosAlvo, Tentativas, Amostra
```

Falsos positivos: serviços de proxy corporativos e aplicações com credenciais antigas. Resposta: bloquear o IP, verificar sucessos subsequentes e redefinir credenciais das contas atingidas (pasta 15).

### 2.2 Força bruta bem-sucedida (T1110)

Veja o padrão no arquivo 4 (falhas seguidas de sucesso, em 30 minutos).

### 2.3 Entradas de países incomuns para o usuário (T1078)

Veja o padrão de "primeira vez" no arquivo 2, seção 6.

### 2.4 Viagem impossível (T1078, indício)

```kusto
// Entradas consecutivas do mesmo usuário que exigiriam velocidade superior a 900 km/h (heurística)
SigninLogs
| where TimeGenerated > ago(1d)
| where ResultType == "0"
| extend Lat = todouble(LocationDetails.geoCoordinates.latitude), Lon = todouble(LocationDetails.geoCoordinates.longitude)
| where isnotnull(Lat) and isnotnull(Lon)
| project TimeGenerated, UserPrincipalName, IPAddress, Lat, Lon
| sort by UserPrincipalName asc, TimeGenerated asc
| extend ProxUsuario = next(UserPrincipalName), ProxHora = next(TimeGenerated), ProxLat = next(Lat), ProxLon = next(Lon), ProxIP = next(IPAddress)
| where UserPrincipalName == ProxUsuario
| extend Km = geo_distance_2points(Lon, Lat, ProxLon, ProxLat) / 1000.0,
         Horas = datetime_diff('minute', ProxHora, TimeGenerated) / 60.0
| where Horas > 0 and Km > 500 and (Km / Horas) > 900
| project UserPrincipalName, DeAte = strcat(IPAddress, " -> ", ProxIP), Km = round(Km, 0), Horas = round(Horas, 2)
```

Falsos positivos: VPNs, redes móveis e proxies. Use como **sinal de contexto**, correlacionado com risco de entrada e com o dispositivo.

### 2.5 Autenticação legada (T1078, T1110)

```kusto
// Entradas bem-sucedidas por protocolos legados (que não suportam MFA)
SigninLogs
| where TimeGenerated > ago(1d)
| where ResultType == "0"
| where ClientAppUsed in~ ("IMAP4", "POP3", "SMTP", "Exchange ActiveSync", "Other clients")
| summarize Entradas = count(), IPs = make_set(IPAddress, 5) by UserPrincipalName, ClientAppUsed
| order by Entradas desc
```

Resposta estratégica: bloquear a autenticação legada por acesso condicional; use a consulta para medir o impacto antes.

### 2.6 Novas credenciais em aplicações e entidades de serviço (T1098.001)

```kusto
AuditLogs
| where TimeGenerated > ago(1d)
| where OperationName has_any ("Add service principal credentials", "Certificates and secrets management")
| extend Ator = coalesce(tostring(InitiatedBy.user.userPrincipalName), tostring(InitiatedBy.app.displayName)),
         Alvo = tostring(TargetResources[0].displayName)
| project TimeGenerated, OperationName, Ator, Alvo, Result
```

### 2.7 Alterações de MFA e de métodos de autenticação (T1556)

```kusto
AuditLogs
| where TimeGenerated > ago(1d)
| where OperationName has_any ("User registered security info", "User deleted security info", "Admin registered security info")
| extend Alvo = tostring(TargetResources[0].userPrincipalName), Ator = tostring(InitiatedBy.user.userPrincipalName)
| project TimeGenerated, OperationName, Ator, Alvo, Result
```

Correlacione com entradas de risco da mesma conta nas horas anteriores.

## 3. Biblioteca de detecções de e-mail e colaboração

### 3.1 Regras de caixa de entrada suspeitas (T1114.003)

```kusto
OfficeActivity
| where TimeGenerated > ago(1d)
| where Operation in ("New-InboxRule", "Set-InboxRule", "UpdateInboxRules")
| where tostring(Parameters) has_any ("DeleteMessage", "MoveToFolder", "ForwardTo", "RedirectTo", "ForwardAsAttachmentTo")
| project TimeGenerated, UserId, ClientIP, Operation, Parametros = tostring(Parameters)
```

### 3.2 Download em massa (T1530, T1567)

```kusto
OfficeActivity
| where TimeGenerated > ago(1d)
| where Operation in ("FileDownloaded", "FileSyncDownloadedFull")
| summarize Arquivos = count(), Sites = dcount(SiteUrl) by UserId, Hora = bin(TimeGenerated, 1h)
| where Arquivos > 200
| order by Arquivos desc
```

Ajuste o limiar por perfil (equipes que sincronizam bibliotecas inteiras geram ruído).

### 3.3 Cliques em URLs maliciosas (T1566.002)

```kusto
UrlClickEvents
| where TimeGenerated > ago(1d)
| where ActionType in ("ClickAllowed", "ClickedThrough")
| where ThreatTypes != ""
| project TimeGenerated, AccountUpn, Url, ThreatTypes, IPAddress
```

## 4. Biblioteca de detecções de endpoint

### 4.1 PowerShell com comando codificado (T1059.001, T1027)

Veja o padrão no arquivo 3, seção 5.

### 4.2 Execução por processos pai incomuns (T1059, T1204)

```kusto
// Aplicativos de escritório iniciando interpretadores de comando ou de scripts
DeviceProcessEvents
| where TimeGenerated > ago(1d)
| where InitiatingProcessFileName in~ ("winword.exe", "excel.exe", "outlook.exe", "powerpnt.exe")
| where FileName in~ ("cmd.exe", "powershell.exe", "wscript.exe", "cscript.exe", "mshta.exe")
| project TimeGenerated, DeviceName, AccountName, InitiatingProcessFileName, FileName, ProcessCommandLine
```

### 4.3 Uso de ferramentas nativas para download (T1105, T1218)

```kusto
DeviceProcessEvents
| where TimeGenerated > ago(1d)
| where (FileName =~ "certutil.exe" and ProcessCommandLine has_any ("-urlcache", "-split"))
   or (FileName =~ "bitsadmin.exe" and ProcessCommandLine has "/transfer")
| project TimeGenerated, DeviceName, AccountName, FileName, ProcessCommandLine
```

### 4.4 Criação de contas locais e alteração de grupos privilegiados (T1136, T1098)

```kusto
SecurityEvent
| where TimeGenerated > ago(1d)
| where EventID in (4720, 4728, 4732, 4756)
| project TimeGenerated, Computer, EventID, SubjectUserName = tostring(SubjectUserName), TargetUserName = tostring(TargetUserName)
```

(IDs: 4720 criação de conta; 4728, 4732 e 4756 adição a grupos de segurança.)

## 5. Biblioteca de detecções de nuvem

### 5.1 Atribuições de funções com privilégio no Azure (T1098)

```kusto
AzureActivity
| where TimeGenerated > ago(1d)
| where OperationNameValue =~ "MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/WRITE"
| where ActivityStatusValue =~ "Success"
| project TimeGenerated, Caller, CallerIpAddress, ResourceGroup, Propriedades = tostring(Properties)
```

### 5.2 Chaves de acesso criadas na AWS (T1098.001)

```kusto
AWSCloudTrail
| where TimeGenerated > ago(1d)
| where EventName in ("CreateAccessKey", "CreateLoginProfile")
| project TimeGenerated, UserIdentityArn, SourceIpAddress, EventName, RecipientAccountId, AwsRegion
```

### 5.3 Desabilitação de registros e de serviços de segurança (T1562.008)

```kusto
AWSCloudTrail
| where TimeGenerated > ago(1d)
| where EventName in ("StopLogging", "DeleteTrail", "UpdateTrail", "DeleteDetector")
| project TimeGenerated, UserIdentityArn, SourceIpAddress, EventName, RecipientAccountId, AwsRegion
```

## 6. Padrões de investigação

| Pergunta | Consulta ou abordagem |
|---|---|
| **O que essa conta fez nas últimas 48 horas?** | Linha do tempo com `union` (arquivo 4, seção 5.2) |
| **De onde veio e onde mais esse IP apareceu?** | Pivô por IP em entradas, e-mails e rede |
| **Quais outros usuários foram atingidos?** | `summarize` por IP, aplicativo e período |
| **A conta criou persistência?** | Auditoria: novas credenciais, regras de caixa de entrada e métodos de MFA |
| **Houve acesso a dados?** | Atividade do Microsoft 365, de armazenamento e de nuvem |
| **Quando começou?** | `min(TimeGenerated)` da atividade suspeita por entidade |
| **O ativo executou algo estranho?** | Processos, rede e arquivos no EDR |

### Pivô por IP em várias fontes

```kusto
let IPSuspeito = "203.0.113.50";
union
    (SigninLogs | where IPAddress == IPSuspeito | project TimeGenerated, Fonte = "Entrada", Entidade = UserPrincipalName, Detalhe = AppDisplayName),
    (OfficeActivity | where ClientIP == IPSuspeito | project TimeGenerated, Fonte = "Microsoft 365", Entidade = UserId, Detalhe = Operation),
    (AzureActivity | where CallerIpAddress == IPSuspeito | project TimeGenerated, Fonte = "Azure", Entidade = Caller, Detalhe = OperationNameValue)
| where TimeGenerated > ago(7d)
| sort by TimeGenerated asc
```

## 7. Exemplo prático: do hipótese à regra

| Etapa | Descrição |
|---|---|
| Hipótese | "Um atacante com credenciais roubadas cria uma regra na caixa de entrada para ocultar mensagens" |
| Consulta | 3.1 (regras de caixa de entrada) |
| Teste | Executar em 30 dias de dados; revisar os 24 resultados; 21 eram regras legítimas de movimentação |
| Ajuste | Priorizar parâmetros de exclusão e de encaminhamento externo; correlacionar com entrada de IP novo nas 6 horas anteriores |
| Regra | Severidade alta, entidades de conta e IP, tarefas do playbook (pasta 15) |
| Validação | Simulação autorizada em conta de teste (pasta 25) |

## 8. Casos de uso corporativos

- Biblioteca versionada de consultas, com hipótese, técnica, falsos positivos e resposta.
- Trilha de treinamento: cada analista escreve e testa cinco detecções por trimestre.
- Uso da biblioteca em caças e em revisões pós-incidente.

## 9. Normas e frameworks relevantes

- MITRE ATT&CK (T1110, T1078, T1098, T1114.003, T1530, T1059.001, T1562.008); NIST SP 800-61 Rev. 3
- NIST SP 800-53 Rev. 5 (SI-4 e AU-6); documentação do Microsoft Sentinel e do Defender XDR

## 10. Checklist operacional: detecção e investigação

- [ ] Cada consulta documentada com hipótese, técnica, fontes, falsos positivos e resposta
- [ ] Saída com entidades mapeáveis e contexto
- [ ] Teste com dados históricos e medição de ruído antes da regra
- [ ] Exceções por listas controladas, com dono e revisão
- [ ] Padrões de investigação ensinados e usados nos casos
- [ ] Validação por simulações autorizadas
- [ ] Revisão trimestral da biblioteca

## 11. Referências

- MITRE. ATT&CK.
- Microsoft. Consultas de caça e regras analíticas do Microsoft Sentinel (versões vigentes).
- Pastas 08, 09, 15 e 20 deste repositório.
