# Fontes por Domínio e Tabelas do Sentinel

> **Objetivo pedagógico:** descrever **o que coletar em cada domínio** (identidade, endpoint, e-mail, rede, nuvem, aplicações e SaaS), com as **tabelas** correspondentes no Microsoft Sentinel, o **valor de cada fonte** para a detecção e as **armadilhas** mais comuns.

> **Nota:** os nomes das tabelas e dos conectores mudam com a evolução do Sentinel e do Defender. **Confirme na documentação vigente** e valide no seu workspace de laboratório.

## 1. Identidade e acesso

| Fonte | Tabelas (referência) | Valor de detecção | Atenção |
|---|---|---|---|
| **Entra ID: entradas interativas** | `SigninLogs` | Credenciais comprometidas, risco de entrada, MFA, acesso condicional | Habilitar a categoria correta nas configurações de diagnóstico |
| **Entra ID: entradas não interativas** | `AADNonInteractiveUserSignInLogs` | Uso de tokens, **roubo e reutilização de tokens**, atividade de aplicações em nome do usuário | Volume alto; frequentemente esquecida |
| **Entra ID: entidades de serviço e identidades gerenciadas** | `AADServicePrincipalSignInLogs`, `AADManagedIdentitySignInLogs` | Abuso de aplicações e de contas de serviço | Essencial para ataques em nuvem |
| **Entra ID: auditoria** | `AuditLogs` | Alterações de funções, de MFA, de aplicações, de consentimentos e de políticas | Retenção de origem curta |
| **Riscos do Entra ID Protection** | `AADUserRiskEvents`, `AADRiskyUsers` | Sinais de risco de usuário | Depende do licenciamento |
| **Active Directory local** | `SecurityEvent`, `IdentityLogonEvents` (Defender for Identity) | Autenticação, Kerberos, movimentação lateral, DCSync | Eventos de controladores de domínio |
| **Acesso privilegiado (PAM e cofres)** | Tabelas dos conectores do fornecedor | Uso de credenciais privilegiadas | Integração específica |

## 2. Endpoints e servidores

| Fonte | Tabelas (referência) | Valor de detecção | Atenção |
|---|---|---|---|
| **EDR e XDR (Defender XDR)** | `DeviceProcessEvents`, `DeviceNetworkEvents`, `DeviceLogonEvents`, `DeviceFileEvents`, `DeviceRegistryEvents`, `DeviceEvents` | Execução, rede, arquivos e persistência | Volume alto; escolha as tabelas a enviar ao Sentinel |
| **Alertas e incidentes do Defender** | `SecurityAlert`, `SecurityIncident` | Detecções nativas | Evite incidentes duplicados com as regras do Sentinel |
| **Windows (eventos de segurança)** | `SecurityEvent`, `WindowsEvent` | Logon, criação de processos, alteração de grupos | Defina o nível (mínimo, comum ou completo) conforme o valor |
| **Linux** | `Syslog` | Autenticação, `sudo` e serviços | Configure facilidades e níveis |
| **Sysmon (quando usado)** | `Event` ou tabelas específicas | Telemetria detalhada de processos e de rede | Gerenciar configuração e volume |

## 3. E-mail e colaboração

| Fonte | Tabelas (referência) | Valor de detecção | Atenção |
|---|---|---|---|
| **Defender for Office 365** | `EmailEvents`, `EmailAttachmentInfo`, `EmailUrlInfo`, `EmailPostDeliveryEvents`, `UrlClickEvents` | Phishing, anexos, URLs e cliques | Habilitar o conector do Defender XDR |
| **Microsoft 365** | `OfficeActivity` | Regras de caixa de entrada, acesso a arquivos, compartilhamentos, SharePoint e Exchange | Cobre atividades de administração e de usuário |
| **Aplicações em nuvem (CASB)** | `CloudAppEvents` | Abuso de aplicações SaaS, consentimentos e atividades anômalas | Depende do licenciamento |
| **Outros gateways de e-mail** | `CommonSecurityLog` ou tabelas do fornecedor | Detecções do gateway | Normalização |

## 4. Rede

| Fonte | Tabelas (referência) | Valor de detecção | Atenção |
|---|---|---|---|
| **Firewalls e proxies (CEF)** | `CommonSecurityLog` | Conexões, bloqueios, categorias e URLs | Volume muito alto: filtrar tráfego permitido de baixo valor |
| **DNS** | `DnsEvents`, tabelas de DNS de provedores | Comando e controle, túneis e domínios maliciosos | Alto valor com custo moderado |
| **VPN e acesso remoto** | `CommonSecurityLog` e tabelas do fornecedor | Acessos anômalos | Correlacionar com identidade |
| **WAF** | `AzureDiagnostics` ou tabelas do fornecedor | Ataques web | Ajuste de ruído |
| **Fluxos de rede da nuvem** | Tabelas de fluxos de VPC e de redes virtuais | Movimentação lateral e exfiltração | Volume alto |
| **IDS e NDR** | Tabelas do fornecedor | Detecções de rede | Pasta 23 |

## 5. Nuvem

| Fonte | Tabelas (referência) | Valor de detecção | Atenção |
|---|---|---|---|
| **Azure: registro de atividades** | `AzureActivity` | Alterações em recursos, funções e políticas | Exportar de todas as assinaturas |
| **Azure: registros de recursos (Key Vault, armazenamento e outros)** | `AzureDiagnostics`, `StorageBlobLogs` e tabelas específicas | Acesso a dados e segredos | Habilitar nas configurações de diagnóstico |
| **Defender for Cloud** | `SecurityAlert` e recomendações | Alertas de postura e de proteção | Pasta 16 |
| **AWS** | `AWSCloudTrail`, `AWSGuardDuty`, `AWSVPCFlow` | Chamadas de API, ameaças, rede | **Todas as contas e regiões**, preferencialmente por trilha organizacional |
| **Google Cloud** | `GCPAuditLogs` e tabelas do SCC | Atividade administrativa e de dados | Habilitar logs de acesso a dados onde necessário |
| **Kubernetes e contêineres** | Tabelas do Defender for Containers e dos clusters | Execução de contêineres e auditoria do plano de controle | Habilitar os logs de auditoria |

## 6. Aplicações, bancos e SaaS

| Fonte | Valor de detecção | Atenção |
|---|---|---|
| **Aplicações críticas** | Autenticação, autorização, erros e transações sensíveis | Padronizar o formato e os campos de usuário e de IP |
| **Bancos de dados** | Auditoria de acessos privilegiados e de consultas sensíveis | Volume e privacidade |
| **SaaS corporativos** | Atividade administrativa e acesso a dados | APIs e conectores próprios |
| **Pipelines e repositórios** | Alterações de código, segredos e implantações | Pasta 21 do repositório de DevSecOps |
| **Inteligência de ameaças** | Indicadores para correlação (tabelas de indicadores de ameaça) | Governança e expiração (pasta 19) |

## 7. Normalização com ASIM

O **Advanced Security Information Model (ASIM)** do Sentinel padroniza esquemas (por exemplo, autenticação, DNS, sessões de rede, criação de processos, eventos de arquivo e de auditoria) para que as detecções funcionem **independentemente da fonte**.

| Aspecto | Prática |
|---|---|
| Analisadores de unificação | Funções que unem várias fontes em um esquema comum (como `imAuthentication`, `imDns` e `imNetworkSession`, ou as variantes com prefixo `_Im_`, conforme a implantação) |
| Benefício | Uma regra de DNS cobre vários produtos |
| Custo | Consultas ligeiramente mais pesadas; teste o desempenho |
| Governança | Documentar quais fontes têm analisadores e mantê-los atualizados |

Valide os nomes dos analisadores na documentação vigente do ASIM e no seu workspace.

## 8. Consulta de amostra por fonte (KQL)

```kusto
// Volume diário por tabela de identidade e de e-mail nos últimos 7 dias (GB)
Usage
| where TimeGenerated > ago(7d)
| where DataType in ("SigninLogs", "AADNonInteractiveUserSignInLogs", "AuditLogs", "OfficeActivity", "EmailEvents")
| summarize VolumeGB = round(sum(Quantity) / 1024, 2) by DataType, Dia = bin(TimeGenerated, 1d)
| order by Dia asc, DataType asc
```

## 9. Exemplo prático: fontes essenciais de um SOC de nuvem híbrida

| Domínio | Fontes de prioridade 1 |
|---|---|
| Identidade | Entradas interativas e não interativas, auditoria do Entra ID, entidades de serviço, eventos de controladores de domínio |
| Endpoint | EDR (processos, rede, logon e arquivos) |
| E-mail | Eventos de e-mail e de cliques; atividade do Microsoft 365 |
| Rede | DNS, firewall (bloqueios e categorias de risco) e VPN |
| Nuvem | Atividade do Azure, CloudTrail de todas as contas AWS e auditoria do Google Cloud |
| Aplicações | Autenticação e transações sensíveis das aplicações críticas |

## 10. Casos de uso corporativos

- Matriz de fontes por domínio e por prioridade, usada no roteiro de integração.
- Padrão de nomes e de campos para novas aplicações (requisitos de log para desenvolvimento).
- Revisão semestral do mapa de tabelas e de analisadores ASIM.

## 11. Normas e frameworks relevantes

- NIST SP 800-92; NIST SP 800-53 Rev. 5 (AU); CIS Controls v8 (controle 8); ISO/IEC 27002:2022 (8.15)
- MITRE ATT&CK (fontes de dados); Microsoft ASIM
- LGPD (dados pessoais em logs)

## 12. Checklist operacional: fontes por domínio

- [ ] Fontes de prioridade 1 definidas por domínio, com tabelas e donos
- [ ] Entradas não interativas, entidades de serviço e auditoria do Entra ID coletadas
- [ ] EDR, e-mail e atividade do Microsoft 365 integrados
- [ ] DNS e firewall integrados, com filtragem de volume de baixo valor
- [ ] Nuvens: todas as contas, assinaturas e projetos, com logs de auditoria e de dados sensíveis
- [ ] Requisitos de log para aplicações críticas
- [ ] ASIM adotado onde há várias fontes do mesmo tipo
- [ ] Revisão semestral

## 13. Referências

- Microsoft. Referência de tabelas do Microsoft Sentinel e do Microsoft Defender XDR; Advanced Security Information Model (versões vigentes).
- NIST. SP 800-92.
- Pastas 01, 06, 07 e 16 deste repositório.
