# Casos de Uso e Erros Comuns em KQL

> **Objetivo pedagógico:** consolidar o conteúdo da pasta com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: a consulta que contava o mesmo incidente 12 vezes

| Item | Descrição |
|---|---|
| Situação | Um painel mostrava 1.800 incidentes abertos, quando a fila real tinha 150 |
| Problema | A tabela `SecurityIncident` registra **cada alteração**; o painel contava todas as linhas |
| Correções | Uso de `summarize arg_max(TimeGenerated, *) by IncidentNumber` para obter o último estado, e revisão de outros painéis com o mesmo problema |

**Lição:** conheça o modelo da tabela: algumas guardam histórico de alterações.

## 2. Caso 2: a regra que dependia de um filtro de tempo ausente

| Item | Descrição |
|---|---|
| Situação | Uma regra de caça sem filtro de tempo foi promovida a regra agendada |
| Problema | Varria toda a retenção a cada execução, excedia o tempo limite e falhava em silêncio |
| Correções | Filtro de tempo e de tabela no início, teste de desempenho antes de promover e alertas de falha de regras (pasta 06) |

**Lição:** o filtro de tempo é a primeira linha de qualquer consulta.

## 3. Caso 3: o `contains` que atrasava tudo

| Item | Descrição |
|---|---|
| Situação | Uma detecção usava `contains` em múltiplas colunas de texto e uma expressão regular antes de qualquer filtro |
| Problema | A consulta levava 4 minutos e consumia a capacidade do workspace |
| Correções | Substituição por `has_any`, filtros por tabela e por processo antes do regex, e revisão de desempenho na revisão por pares |

**Lição:** `has` e filtros baratos primeiro; regex por último.

## 4. Caso 4: o falso negativo por tipo de dado

| Item | Descrição |
|---|---|
| Situação | Uma regra comparava `ResultType` com números em um formato que não correspondia ao esquema do ambiente |
| Problema | A regra não encontrava nenhum resultado e parecia "limpa" por meses |
| Correções | Testes com casos positivos conhecidos, comparação de tipos explícita (`"0"` e `"50126"` como texto) e validação de esquema após cada mudança |

**Lição:** teste sempre com um caso que **deve** disparar; uma regra sem resultados pode estar quebrada.

## 5. Caso 5: a lista de exceção que escondeu o ataque

| Item | Descrição |
|---|---|
| Situação | Para reduzir ruído, uma consulta excluía todos os usuários de um prefixo de contas de serviço |
| Problema | O atacante comprometeu uma conta com o mesmo prefixo, e a atividade foi ignorada |
| Correções | Exceções por lista controlada com dono e revisão (não por padrões amplos), detecção específica para comportamento anômalo de contas isentas e auditoria trimestral |

**Lição:** exceções amplas viram pontos cegos.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Sem filtro de tempo no início | Lentidão, falhas e custo | Filtro de tempo como primeira linha |
| `contains` e `regex` antes de filtros baratos | Consultas lentas | `has`, `in` e filtros por tabela primeiro |
| Contar linhas de tabelas com histórico de alterações | Números inflados | `arg_max` para o estado atual |
| Comparação de tipos incorreta | Resultados vazios silenciosos | Conversões explícitas e testes positivos |
| `join` entre tabelas grandes sem redução | Lentidão e limites | Reduzir os dois lados e agregar antes |
| Esquecer o fuso horário | Interpretação errada de horários | Documentar UTC e converter na apresentação |
| `take` como amostra "aleatória" | Resultados enviesados | Usar para inspecionar, e não para concluir |
| Campos dinâmicos sem conversão | Erros e comparações incorretas | `tostring` e outras conversões |
| Exceções amplas | Pontos cegos | Listas controladas e monitoramento de abuso |
| Regras sem teste com casos positivos | Regras quebradas e "limpas" | Casos de teste positivos e negativos |
| Consultas sem documentação | Perda de conhecimento | Cabeçalho padrão e revisão |
| Não validar esquema após mudança de conector | Detecções quebradas | Testes de regressão após mudanças |

## 7. Exercícios práticos

1. Reescreva uma consulta lenta usando `has_any`, filtros anteriores e agregação antes da junção, e meça a diferença no workspace de laboratório (arquivo 4).
2. Escreva as consultas de saúde de regras, de ausência de dados e de idade da fila (pastas 05 e 06) e documente cada uma com o cabeçalho padrão (arquivo 7).
3. Reproduza o cenário do arquivo 6 em laboratório, com contas de teste e dados sintéticos, e escreva o relatório da investigação.
4. Implemente a detecção de "primeira vez" para novos países por usuário e meça o ruído em 30 dias.
5. Crie um `consultas.csv` fictício com 20 consultas e calcule em DuckDB os indicadores de qualidade (arquivo 7).
6. Escreva três consultas de pivô (por IP, por usuário e por host) e uma linha do tempo consolidada (arquivo 5).
7. Converta uma consulta SQL de análise de logs em KQL e explique as diferenças (arquivo 1).
8. Crie a regra de "sucesso por protocolo legado sem MFA" com entidades, severidade e tarefas.
9. Revise por pares uma consulta de um colega usando o modelo do arquivo 7.
10. Planeje o treinamento de KQL de 8 semanas para uma equipe de 6 analistas, com avaliação final.

Use somente workspaces de laboratório ou autorizados e dados sintéticos.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| Qual é a primeira linha de uma boa consulta de logs? | A tabela de origem e o filtro de tempo |
| Por que `has` é mais rápido que `contains`? | Usa o índice de termos, enquanto `contains` procura subsequências |
| Para que serve `arg_max(TimeGenerated, *) by Chave`? | Obter a última linha de cada chave, como o estado atual de um incidente |
| O que faz `join kind=leftanti`? | Devolve as linhas do lado esquerdo sem correspondência no direito, útil para novidades e ausências |
| Quando usar `lookup` em vez de `join`? | Quando o lado direito é uma dimensão pequena de referência |
| O que é `mv-expand`? | Expandir cada elemento de uma lista em uma linha |
| Como detectar uma anomalia em uma série temporal? | Com `make-series` e `series_decompose_anomalies`, validando com contexto |
| Por que testar uma regra com um caso positivo conhecido? | Para garantir que ela dispara e que não está quebrada |
| Que indício caracteriza a pulverização de senhas? | Muitos usuários distintos de uma origem, com poucas tentativas por usuário |
| Por que o fuso horário importa? | O KQL usa UTC; apresentar horários no fuso local evita erros de interpretação |

## 9. Casos de uso corporativos

- Treinamento de analistas, engenheiros de detecção e líderes de turno em KQL.
- Revisão crítica da biblioteca de consultas existente, com plano de otimização.
- Base para as pastas seguintes de engenharia de detecção, casos de uso e triagem.

## 10. Normas e frameworks relevantes

- MITRE ATT&CK; NIST SP 800-53 Rev. 5 (SI-4 e AU-6); NIST SP 800-61 Rev. 3
- Documentação da linguagem Kusto e do Microsoft Sentinel

## 11. Referências

- Microsoft. Referência da linguagem Kusto (versão vigente).
- MITRE. ATT&CK.
- Arquivos 1 a 7 desta pasta.
