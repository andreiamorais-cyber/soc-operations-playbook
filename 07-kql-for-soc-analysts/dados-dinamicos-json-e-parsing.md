# Dados Dinâmicos, JSON e Parsing

> **Objetivo pedagógico:** trabalhar com **campos dinâmicos** (JSON, listas e objetos) comuns nas tabelas de segurança, extrair campos com **`parse`, `extract` e expressões regulares**, **expandir listas** com `mv-expand` e `mv-apply`, e **enriquecer** consultas com funções de IP e listas de observação.

> **Nota:** os campos dinâmicos variam por tabela e por versão. **Valide a estrutura com `take 5` e `getschema` no seu workspace.**

## 1. O tipo `dynamic`

Muitos campos de logs são **dinâmicos**: objetos JSON, listas ou valores mistos. Exemplos comuns: `LocationDetails`, `DeviceDetail` e `AuthenticationDetails` em `SigninLogs`; `InitiatedBy` e `TargetResources` em `AuditLogs`; `Owner` e `AlertIds` em `SecurityIncident`.

### Explorar a estrutura

```kusto
// Ver a estrutura de uma tabela e uma amostra
SigninLogs | getschema | project ColumnName, ColumnType
```

```kusto
SigninLogs
| where TimeGenerated > ago(1h)
| take 3
| project LocationDetails, DeviceDetail, AuthenticationDetails
```

## 2. Acessar campos aninhados

| Notação | Uso |
|---|---|
| `Campo.subcampo` | Acessa uma propriedade do objeto |
| `Campo["subcampo"]` | Equivalente, útil com caracteres especiais |
| `Lista[0]` | Primeiro elemento de uma lista |
| `tostring(...)`, `toint(...)` e outros | Converter o resultado para um tipo comum |

```kusto
// País, cidade, sistema operacional e navegador de cada entrada
SigninLogs
| where TimeGenerated > ago(1d)
| extend Pais = tostring(LocationDetails.countryOrRegion),
         Cidade = tostring(LocationDetails.city),
         SistemaOperacional = tostring(DeviceDetail.operatingSystem),
         Navegador = tostring(DeviceDetail.browser)
| project TimeGenerated, UserPrincipalName, IPAddress, Pais, Cidade, SistemaOperacional, Navegador
```

```kusto
// Auditoria: quem fez a operação e qual foi o alvo
AuditLogs
| where TimeGenerated > ago(1d)
| extend Ator = coalesce(tostring(InitiatedBy.user.userPrincipalName), tostring(InitiatedBy.app.displayName)),
         Alvo = tostring(TargetResources[0].displayName),
         TipoAlvo = tostring(TargetResources[0].type)
| project TimeGenerated, OperationName, Ator, Alvo, TipoAlvo, Result
```

## 3. Texto em JSON: `parse_json` e `todynamic`

Quando um campo vem como **texto JSON**, converta-o para `dynamic`:

```kusto
// Exemplo: campo de texto contendo JSON
datatable(Registro: string)
[
    '{"usuario":"ana","acoes":["login","download"],"origem":{"ip":"203.0.113.10","pais":"BR"}}'
]
| extend Obj = parse_json(Registro)
| extend Usuario = tostring(Obj.usuario), IP = tostring(Obj.origem.ip), Pais = tostring(Obj.origem.pais), NumAcoes = array_length(Obj.acoes)
```

Em tabelas como `OfficeActivity`, o campo `Parameters` pode ser texto ou dinâmico conforme o tipo de operação: use `tostring(Parameters)` quando for buscar termos com `has` ou `has_any`.

## 4. Expandir listas: `mv-expand` e `mv-apply`

| Operador | Uso |
|---|---|
| `mv-expand` | Transforma cada elemento da lista em uma linha |
| `mv-apply` | Aplica uma subconsulta a cada elemento da lista (filtra dentro da lista) |

```kusto
// Um incidente pode ter vários alertas: expandir a lista de identificadores de alertas
SecurityIncident
| where TimeGenerated > ago(7d)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| mv-expand AlertId = AlertIds to typeof(string)
| project IncidentNumber, Title, AlertId
```

```kusto
// Entradas cujos detalhes de autenticação incluem uma etapa de MFA bem-sucedida (filtrar dentro da lista com mv-apply)
SigninLogs
| where TimeGenerated > ago(1d)
| mv-apply Detalhe = AuthenticationDetails on (
    where tostring(Detalhe.authenticationMethod) has "Microsoft Authenticator" and tostring(Detalhe.succeeded) == "true"
  )
| project TimeGenerated, UserPrincipalName, IPAddress, Metodo = tostring(Detalhe.authenticationMethod)
```

## 5. Extrair texto: `parse`, `extract` e expressões regulares

| Função | Uso | Exemplo |
|---|---|---|
| `parse` | Extrai campos de texto com um padrão simples | `parse Mensagem with "usuario=" Usuario " ip=" IP` |
| `extract(regex, grupo, texto)` | Primeiro trecho que casa com a expressão regular | `extract(@"-enc\s+([A-Za-z0-9+/=]+)", 1, ProcessCommandLine)` |
| `extract_all(regex, texto)` | Todos os trechos | URLs e endereços IP em texto |
| `split(texto, "/")` | Divide em lista | Caminhos e identificadores |
| `replace_string(texto, "a", "b")` | Substitui | Normalização |
| `base64_decode_tostring(x)` | Decodifica Base64 | Comandos codificados |
| `parse_url(url)` e `parse_path(caminho)` | Divide URL e caminho em partes | Domínio e parâmetros |

```kusto
// PowerShell com comando codificado: extrai o conteúdo em Base64 e o decodifica
DeviceProcessEvents
| where TimeGenerated > ago(7d)
| where FileName in~ ("powershell.exe", "pwsh.exe")
| where ProcessCommandLine has_any ("-enc", "-EncodedCommand")
| extend Codificado = extract(@"(?i)-e(?:nc|ncodedcommand)?\s+([A-Za-z0-9+/=]{20,})", 1, ProcessCommandLine)
| where isnotempty(Codificado)
| extend Decodificado = base64_decode_tostring(Codificado)
| project TimeGenerated, DeviceName, AccountName, Decodificado = substring(Decodificado, 0, 300)
```

O texto de PowerShell codificado costuma estar em UTF-16: a saída decodificada pode ter caracteres nulos intercalados; remova com `replace_string(Decodificado, "\0", "")` ou trate na ferramenta de análise. Regras de detecção desse tipo têm **falsos positivos** (ferramentas legítimas de gestão): ajuste com listas de exceção controladas (pasta 02, arquivo 6).

## 6. Funções de IP e de enriquecimento

| Função | Uso |
|---|---|
| `ipv4_is_private(ip)` | Verifica se o IP é privado |
| `ipv4_is_in_range(ip, "10.0.0.0/8")` | Verifica a pertinência a uma faixa |
| `parse_ipv4(ip)` | Converte em número para comparações |
| `geo_info_from_ip_address(ip)` | Devolve país, estado, cidade e coordenadas aproximadas |
| `_GetWatchlist('alias')` | Consulta uma lista de observação |
| `externaldata` | Lê dados de uma URL (pode estar desabilitada por política) |
| `datatable` | Define uma tabela pequena na própria consulta (testes e listas fixas) |

```kusto
// IPs públicos que tentaram entrar e não pertencem a faixas conhecidas da empresa (faixas fictícias)
let FaixasCorporativas = dynamic(["198.51.100.0/24", "203.0.113.0/25"]);
SigninLogs
| where TimeGenerated > ago(1d)
| where ResultType != "0"
| where not(ipv4_is_private(IPAddress))
| where not(ipv4_is_in_any_range(IPAddress, FaixasCorporativas))
| summarize Falhas = count(), Usuarios = dcount(UserPrincipalName) by IPAddress
| top 20 by Falhas desc
```

```kusto
// Enriquecer endereços IP com a geolocalização aproximada
SigninLogs
| where TimeGenerated > ago(1h)
| where ResultType == "0"
| distinct IPAddress
| extend Geo = geo_info_from_ip_address(IPAddress)
| project IPAddress, Pais = tostring(Geo.country), Cidade = tostring(Geo.city)
```

A geolocalização por IP é **aproximada** e falha com VPNs e redes móveis: use como contexto, e não como prova.

## 7. Funções salvas e analisadores

| Recurso | Uso |
|---|---|
| **Funções salvas** | Consultas reutilizáveis com nome e parâmetros, no workspace |
| **Analisadores (parsers)** | Funções que normalizam fontes diferentes (por exemplo, o ASIM) |
| **Documentação** | Cada função com descrição, parâmetros e exemplo |

```kusto
// Exemplo de função definida na consulta (para testes); no workspace, salve como função com o mesmo corpo
let EntradasComFalha = (janela: timespan, limiar: int) {
    SigninLogs
    | where TimeGenerated > ago(janela)
    | where ResultType != "0"
    | summarize Falhas = count() by UserPrincipalName, IPAddress
    | where Falhas >= limiar
};
EntradasComFalha(1h, 10)
```

## 8. Exercícios com respostas

**Exercício 1:** extraia o país e a cidade e conte as entradas bem-sucedidas por país nas últimas 24 horas.

```kusto
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType == "0"
| extend Pais = tostring(LocationDetails.countryOrRegion)
| summarize Entradas = count(), Usuarios = dcount(UserPrincipalName) by Pais
| order by Entradas desc
```

**Exercício 2:** liste os usuários que receberam uma função administrativa nas últimas 24 horas, informando quem a concedeu.

```kusto
AuditLogs
| where TimeGenerated > ago(24h)
| where OperationName has "Add member to role"
| extend Concedente = coalesce(tostring(InitiatedBy.user.userPrincipalName), tostring(InitiatedBy.app.displayName)),
         Beneficiario = tostring(TargetResources[0].userPrincipalName),
         Funcao = tostring(TargetResources[0].modifiedProperties[1].newValue)
| project TimeGenerated, OperationName, Concedente, Beneficiario, Funcao, Result
```

(A posição dos itens em `modifiedProperties` pode variar: confirme a estrutura com `take 3` e ajuste.)

**Exercício 3:** extraia todos os domínios de uma coluna de texto com URLs.

```kusto
datatable(Texto: string)
[
    "acesse https://exemplo-malicioso.example/login e http://outro.example/x",
    "sem urls aqui"
]
| extend Urls = extract_all(@"https?://([^/\s]+)", Texto)
| mv-expand Dominio = Urls to typeof(string)
| project Dominio
```

## 9. Casos de uso corporativos

- Biblioteca de funções salvas e de analisadores para campos aninhados comuns.
- Padrões de extração de comandos codificados e de URLs em detecções.
- Verificação da estrutura de campos após atualizações de conectores.

## 10. Normas e frameworks relevantes

- MITRE ATT&CK (T1059.001 PowerShell, T1027 ofuscação de arquivos ou de informações); NIST SP 800-53 Rev. 5 (AU-6)
- Documentação da linguagem Kusto (tipos dinâmicos, `parse` e `extract`) e do ASIM

## 11. Checklist operacional: dados dinâmicos e parsing

- [ ] Estrutura dos campos verificada com `getschema` e `take` antes de escrever regras
- [ ] Campos dinâmicos convertidos com `tostring` e outras funções de tipo
- [ ] `mv-expand` e `mv-apply` usados com cuidado quanto ao volume
- [ ] Expressões regulares aplicadas depois de filtros eficientes
- [ ] Enriquecimento por IP e por listas de observação documentado, com limitações
- [ ] Funções salvas documentadas e versionadas

## 12. Referências

- Microsoft. Referência da linguagem Kusto: tipos dinâmicos, `parse`, `extract`, `mv-expand` e `mv-apply`.
- MITRE. ATT&CK.
- Pastas 05, 06 e 08 deste repositório.
