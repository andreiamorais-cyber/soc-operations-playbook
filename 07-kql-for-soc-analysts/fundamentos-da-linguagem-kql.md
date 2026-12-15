# Fundamentos da Linguagem KQL

> **Objetivo pedagógico:** compreender a **estrutura de uma consulta KQL**, os operadores essenciais (`where`, `project`, `extend`, `summarize`, `sort`, `top`, `distinct`), os **tipos de dados**, os **operadores de texto** (e o impacto no desempenho) e a correspondência com o **SQL**, com exercícios e respostas.

> **Nota:** os exemplos usam tabelas comuns do Microsoft Sentinel (`SigninLogs`, `AuditLogs`, `SecurityIncident`). Esquemas mudam: **valide no seu workspace de laboratório**.

## 1. Estrutura de uma consulta

Uma consulta KQL é uma **sequência de operadores ligados por pipe (`|`)**: cada operador recebe uma tabela e devolve outra.

```kusto
// Comentário: entradas com falha nas últimas 24 horas, por usuário
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != "0"
| summarize Falhas = count() by UserPrincipalName
| top 10 by Falhas desc
```

Leitura: pegue a tabela `SigninLogs`, filtre o tempo, filtre as falhas, conte por usuário e mostre os 10 maiores.

| Elemento | Descrição |
|---|---|
| **Tabela de origem** | Primeira linha (por exemplo, `SigninLogs`) |
| **Operadores tabulares** | Cada linha com `|` transforma a tabela |
| **Comentários** | `//` até o fim da linha |
| **Instruções `let`** | Definem variáveis, funções e tabelas temporárias; terminam com `;` |
| **Maiúsculas e minúsculas** | Nomes de tabelas, colunas e funções **diferenciam** maiúsculas de minúsculas |
| **Ordem** | Filtros de tempo e de tabela primeiro, para reduzir os dados cedo |

## 2. Operadores essenciais

| Operador | Função | Exemplo |
|---|---|---|
| `where` | Filtra linhas | `| where AppDisplayName == "Azure Portal"` |
| `project` | Escolhe e renomeia colunas | `| project TimeGenerated, Usuario = UserPrincipalName, IPAddress` |
| `project-away` | Remove colunas | `| project-away TenantId, Type` |
| `extend` | Cria colunas calculadas | `| extend Hora = hourofday(TimeGenerated)` |
| `summarize` | Agrega | `| summarize Eventos = count() by IPAddress` |
| `sort by` ou `order by` | Ordena | `| sort by TimeGenerated desc` |
| `top N by` | Os N maiores | `| top 10 by Eventos desc` |
| `take N` ou `limit N` | Amostra de N linhas (sem ordem garantida) | `| take 20` |
| `distinct` | Valores distintos | `| distinct UserPrincipalName` |
| `count` | Conta as linhas | `| count` |
| `union` | Une tabelas | `union SigninLogs, AADNonInteractiveUserSignInLogs` |
| `join` | Junta tabelas por chave | Arquivo 4 |
| `mv-expand` | Expande listas em linhas | Arquivo 3 |
| `render` | Gera gráficos no portal de consultas | `| render timechart` |

## 3. Tipos de dados

| Tipo | Exemplo | Observações |
|---|---|---|
| `string` | `"administrador"` | Texto; aspas duplas ou simples |
| `int` e `long` | `42` | Inteiros |
| `real` | `3.14` | Números decimais |
| `bool` | `true` | Verdadeiro ou falso |
| `datetime` | `datetime(2026-12-01)` | Datas e horas em UTC |
| `timespan` | `30m`, `2h`, `7d` | Duração |
| `dynamic` | `{"a":1,"b":[1,2]}` | JSON, listas e objetos (arquivo 3) |
| `guid` | `guid(74be27de-...)` | Identificadores |

Atenção: em tabelas como `SigninLogs`, o campo **`ResultType` é texto** (por exemplo, `"0"` e `"50126"`). Prefira compará-lo com texto (`ResultType == "0"`) para evitar ambiguidades.

## 4. Operadores de texto e desempenho

| Operador | Comportamento | Desempenho |
|---|---|---|
| `==` | Igualdade, sensível a maiúsculas | Rápido |
| `=~` | Igualdade, insensível a maiúsculas | Rápido |
| `has` | Contém um **termo inteiro** (palavra), insensível a maiúsculas | **Rápido** (usa índice de termos) |
| `contains` | Contém uma **subsequência** de texto, insensível a maiúsculas | Mais lento |
| `startswith` e `endswith` | Início e fim | Razoável |
| `in` e `in~` | Pertence a uma lista (sensível e insensível a maiúsculas) | Rápido para listas curtas |
| `has_any` e `has_all` | Contém qualquer ou todos os termos de uma lista | Rápido |
| `matches regex` | Expressão regular | **Lento**: usar por último |
| `!has`, `!contains`, `!in` | Negações | Considere o custo |

Regra prática: use **`has`** para palavras e **`contains`** apenas quando precisar de pedaços de palavras. Aplique `regex` depois de reduzir os dados com outros filtros.

```kusto
// Mais eficiente: termos inteiros
DeviceProcessEvents
| where TimeGenerated > ago(1d)
| where FileName in~ ("powershell.exe", "pwsh.exe")
| where ProcessCommandLine has_any ("EncodedCommand", "FromBase64String")
| project TimeGenerated, DeviceName, AccountName, ProcessCommandLine
```

## 5. Expressões condicionais e utilitárias

| Função | Uso | Exemplo |
|---|---|---|
| `iff(cond, a, b)` | Condição simples | `extend Falhou = iff(ResultType != "0", 1, 0)` |
| `case(c1, v1, c2, v2, padrão)` | Várias condições | `extend Nivel = case(Falhas > 100, "alto", Falhas > 20, "médio", "baixo")` |
| `coalesce(a, b, c)` | Primeiro valor não vazio | `coalesce(tostring(InitiatedBy.user.userPrincipalName), tostring(InitiatedBy.app.displayName))` |
| `isempty(x)` e `isnotempty(x)` | Texto vazio | `where isnotempty(IPAddress)` |
| `isnull(x)` e `isnotnull(x)` | Nulo | `where isnotnull(Lat)` |
| `strcat(a, b)` | Concatenar | `strcat(UserPrincipalName, " | ", IPAddress)` |
| `tolower`, `toupper`, `trim`, `substring` | Texto | `tolower(UserPrincipalName)` |
| `tostring`, `toint`, `tolong`, `todouble`, `todatetime` | Conversões | `toint(ResultType)` |

## 6. KQL e SQL: correspondência

| KQL | SQL | Observação |
|---|---|---|
| `where` | `WHERE` | Filtro |
| `project` | `SELECT colunas` | Seleção |
| `extend` | `SELECT *, expressão AS nome` | Coluna calculada |
| `summarize ... by` | `GROUP BY` | Agregação |
| `sort by` | `ORDER BY` | Ordenação |
| `top 10 by x desc` | `ORDER BY x DESC LIMIT 10` | Os maiores |
| `distinct` | `SELECT DISTINCT` | Distintos |
| `join` | `JOIN` | Junção |
| `union` | `UNION ALL` | União |
| `countif(cond)` | `COUNT(*) FILTER (WHERE cond)` | Contagem condicional |
| `let x = ...;` | `WITH x AS (...)` | Expressões nomeadas |

Quem conhece SQL aprende KQL rapidamente: a lógica é a mesma, a **ordem é de cima para baixo** (do dado para o resultado).

## 7. Exercícios com respostas

**Exercício 1:** liste, para as últimas 24 horas, os 5 aplicativos (`AppDisplayName`) com mais entradas bem-sucedidas.

```kusto
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType == "0"
| summarize Entradas = count() by AppDisplayName
| top 5 by Entradas desc
```

**Exercício 2:** mostre os 10 endereços IP com mais falhas de entrada, indicando quantos usuários distintos cada um tentou.

```kusto
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != "0"
| summarize Falhas = count(), Usuarios = dcount(UserPrincipalName) by IPAddress
| top 10 by Falhas desc
```

**Exercício 3:** das entradas bem-sucedidas de hoje, crie uma coluna `Categoria` com "legado" se `ClientAppUsed` for IMAP4, POP3, SMTP ou "Exchange ActiveSync", e "moderno" nos demais casos; conte por categoria.

```kusto
SigninLogs
| where TimeGenerated > startofday(now())
| where ResultType == "0"
| extend Categoria = iff(ClientAppUsed in~ ("IMAP4", "POP3", "SMTP", "Exchange ActiveSync"), "legado", "moderno")
| summarize Entradas = count() by Categoria
```

**Exercício 4:** reescreva, com `has_any`, uma consulta que procura comandos com "mimikatz" ou "sekurlsa" nas linhas de comando de processos.

```kusto
DeviceProcessEvents
| where TimeGenerated > ago(7d)
| where ProcessCommandLine has_any ("mimikatz", "sekurlsa")
| project TimeGenerated, DeviceName, AccountName, FileName, ProcessCommandLine
```

## 8. Exemplo prático: ler uma consulta desconhecida

Ao receber uma consulta de outra pessoa, siga este roteiro:

| Passo | Pergunta |
|---|---|
| 1 | Qual é a tabela de origem e qual o período? |
| 2 | Que filtros reduzem os dados? Estão antes das operações pesadas? |
| 3 | O que cada `extend` calcula? |
| 4 | Como os dados são agregados? Qual é a chave? |
| 5 | O que a consulta devolve e como isso se relaciona com a hipótese? |
| 6 | Quais são os falsos positivos prováveis? |
| 7 | Quanto custa (tempo, dados lidos)? |

## 9. Casos de uso corporativos

- Trilha de aprendizado de KQL para novos analistas, com exercícios e respostas.
- Biblioteca de consultas revisadas e documentadas (arquivo 7).
- Revisão de consultas por pares antes de virarem regras (pasta 08).

## 10. Normas e frameworks relevantes

- Documentação da linguagem Kusto e do Azure Monitor Logs; MITRE ATT&CK (hipóteses de detecção)
- NIST SP 800-92 e NIST SP 800-53 Rev. 5 (AU-6: revisão e análise de logs)

## 11. Checklist operacional: fundamentos

- [ ] Consultas começam com tabela e filtro de tempo
- [ ] Operadores `has`, `in` e `has_any` preferidos a `contains` e a expressões regulares
- [ ] Tipos de dados e conversões conhecidos; `ResultType` tratado como texto
- [ ] Consultas comentadas e legíveis
- [ ] Resultados interpretados com hipótese e falsos positivos
- [ ] Exercícios da trilha concluídos

## 12. Referências

- Microsoft. Referência da linguagem de consulta Kusto (versão vigente).
- MITRE. ATT&CK.
- Pastas 05, 06 e 08 deste repositório.
