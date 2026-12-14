# Passagem de Turno Estruturada

> **Objetivo pedagógico:** estabelecer um **protocolo de passagem de turno** que preserve o contexto dos casos, definir o **conteúdo mínimo**, combinar passagem **verbal e escrita** com **confirmação de entendimento**, automatizar o **relatório de passagem** no Sentinel e **verificar a qualidade** das passagens com consultas.

> **Nota:** recursos do Microsoft Sentinel (comentários, tarefas e pastas de trabalho) e nomes de campos podem mudar. **Confirme na documentação vigente.**

## 1. Por que a passagem é o ponto crítico

A cada troca de turno, o conhecimento sobre casos em andamento tende a se perder: hipóteses, ações já realizadas, decisões e pendências. Falhas comuns: informação só verbal, casos tratados como "novos" pelo turno seguinte e incidentes de alta severidade sem dono claro.

## 2. Princípios

| Princípio | Descrição |
|---|---|
| **Sobreposição** | Reserve 15 a 30 minutos de sobreposição entre os turnos |
| **Verbal e escrita** | A conversa dá contexto; o registro dá rastreabilidade |
| **Dono nomeado** | Cada incidente aberto tem um responsável atual, registrado |
| **Prioridade ao que é crítico** | Comece pelos incidentes de alta severidade e pelos riscos iminentes |
| **Confirmação de entendimento** | Quem recebe repete o essencial (*read-back*) |
| **O sistema de casos é a fonte da verdade** | Informações ficam no caso, e não em mensagens soltas |
| **Nada de "já está resolvido" sem registro** | Todo encerramento tem classificação e justificativa |
| **Melhoria** | Falhas de passagem são analisadas sem atribuição de culpa |

## 3. Fluxo da passagem

```mermaid
flowchart LR
    A["Turno que sai: atualiza casos e preenche o registro"] --> B["Relatório automático de casos abertos"]
    B --> C["Sobreposição: passagem verbal, casos críticos primeiro"]
    C --> D["Turno que entra: confirma entendimento e assume os casos"]
    D --> E["Atribuição de donos e próximas ações no sistema de casos"]
    E --> F["Líder do turno que entra confirma a aceitação"]
    F --> G["Verificação de qualidade por amostragem"]
```

## 4. Conteúdo mínimo da passagem

| Bloco | Conteúdo |
|---|---|
| **1. Situação geral** | Estado da operação: volume, incidentes relevantes, mudanças e eventos externos |
| **2. Incidentes de alta severidade** | Para cada um: resumo, hipótese atual, ações realizadas, ações pendentes, dono, interlocutores e prazo da próxima atualização |
| **3. Outros casos abertos relevantes** | Casos de média severidade com pendências de terceiros, aprovações ou prazos |
| **4. Riscos e atenção** | Comportamentos observados que podem virar incidente; ativos críticos em atenção |
| **5. Pendências e aprovações** | Aprovações aguardadas, respostas de TI e de fornecedores |
| **6. Mudanças e manutenções** | Janelas previstas e exceções ativas |
| **7. Saúde das ferramentas e das fontes** | Falhas, atrasos e problemas conhecidos |
| **8. Comunicações** | Contatos feitos e a fazer com jurídico, TI e liderança |
| **9. Aprendizados e melhorias** | Falsos positivos recorrentes e sugestões |
| **10. Confirmação** | Quem passou, quem recebeu, hora e confirmação de entendimento |

## 5. Modelo de registro por incidente (formato SBAR adaptado)

| Campo | Conteúdo |
|---|---|
| **S: Situação** | O que está acontecendo agora, em uma frase |
| **B: Contexto** (*Background*) | Como o incidente foi detectado, linha do tempo resumida |
| **A: Avaliação** | O que já se sabe, o que foi descartado, hipótese atual e severidade |
| **R: Recomendação** | Próximos passos, quem faz, prazo e critérios de escalonamento |

Exemplo: "**S:** conta de executivo com regra de caixa de entrada suspeita. **B:** alerta de regra às 05:40; sessão de IP novo. **A:** sessões revogadas às 05:55; falta verificar acessos a arquivos e e-mails enviados. **R:** o turno seguinte verifica os acessos até 08:30 e comunica o gestor; escalar ao L3 se houver acesso a dados financeiros."

## 6. Uso do Sentinel para sustentar a passagem

| Recurso | Uso |
|---|---|
| **Comentários do incidente** | Registro de ações, hipóteses e decisões com horário |
| **Tarefas do incidente** | Lista de passos pendentes, com responsável |
| **Etiquetas** | Marcadores como `passagem-pendente`, `aguardando-ti` e `critico-para-negocio` |
| **Proprietário** | Dono atual; reatribuído explicitamente na passagem |
| **Pasta de trabalho de passagem** | Painel com casos abertos, idade e sem atualização |
| **Automação** | Fluxo que envia o relatório de casos abertos aos líderes nos horários de troca |

### Relatório de passagem: casos abertos (KQL)

```kusto
// Incidentes abertos para o relatório de passagem, com dono, idade, última atualização e número de comentários
SecurityIncident
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status != "Closed"
| extend Dono = tostring(Owner.assignedTo),
         IdadeHoras = round(datetime_diff('minute', now(), CreatedTime) / 60.0, 1),
         MinutosSemAtualizacao = datetime_diff('minute', now(), LastModifiedTime),
         Comentarios = array_length(Comments)
| project IncidentNumber, Title, Severity, Status, Dono, IdadeHoras, MinutosSemAtualizacao, Comentarios
| order by Severity asc, IdadeHoras desc
```

### Casos abertos na hora da troca, sem comentário (indício de passagem fraca)

```kusto
// Incidentes de severidade média ou alta ainda abertos, com menos de 2 comentários
SecurityIncident
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status != "Closed" and Severity in ("High", "Medium")
| extend Comentarios = array_length(Comments)
| where Comentarios < 2
| project IncidentNumber, Title, Severity, Dono = tostring(Owner.assignedTo), CreatedTime, Comentarios
```

Os campos `Comments` e `LastModifiedTime` dependem do esquema da tabela `SecurityIncident`: valide no seu workspace de laboratório.

## 7. Verificação de qualidade das passagens

| Verificação | Como |
|---|---|
| **Completude** | Percentual de passagens com todos os blocos obrigatórios preenchidos |
| **Casos críticos com dono e próxima ação** | Todos os incidentes de alta severidade abertos têm dono e comentário nas últimas 2 horas |
| **Tempo de retomada** | Tempo entre o início do turno e a primeira ação em cada incidente aberto de alta severidade |
| **Incidentes perdidos** | Casos tratados como novos ou sem ação no turno seguinte |
| **Auditoria por amostragem** | O líder de qualidade revisa 10% das passagens por semana |
| **Feedback** | Quem recebe avalia a utilidade da passagem |

### Análise em DuckDB (dados sintéticos)

`passagens.csv` (fictício):

```
data,turno_saida,incidentes_altos_abertos,com_dono_e_proxima_acao,registro_completo,tempo_retomada_min
2026-12-01,noite,1,1,sim,12
2026-12-02,noite,2,1,nao,95
2026-12-03,dia,0,0,sim,0
2026-12-04,noite,1,0,nao,140
2026-12-05,dia,1,1,sim,18
```

```sql
-- Qualidade das passagens: completude e cobertura de dono e próxima ação nos incidentes altos
SELECT turno_saida,
       count(*) AS passagens,
       round(100.0 * count(*) FILTER (WHERE registro_completo = 'sim') / count(*), 1) AS completude_pct,
       sum(incidentes_altos_abertos) AS incidentes_altos,
       sum(com_dono_e_proxima_acao) AS com_dono_e_acao,
       round(quantile_cont(tempo_retomada_min, 0.5), 1) AS retomada_mediana_min
FROM read_csv_auto('passagens.csv')
GROUP BY turno_saida
ORDER BY turno_saida;
```

## 8. Exemplo prático: passagem de um incidente de alta severidade

| Campo | Registro |
|---|---|
| Incidente | #48210, conta de usuário financeiro com regra de caixa de entrada para ocultar mensagens |
| Situação | Contida parcialmente: sessões revogadas às 05:55 |
| Contexto | Detectado às 05:40 por alerta de regra de caixa; IP novo e entrada com risco alto |
| Avaliação | Não há indícios de movimentação lateral; falta verificar mensagens enviadas e acesso a arquivos |
| Recomendação | Turno do dia verifica as mensagens enviadas até 08:30 e comunica o gestor financeiro; escalar ao L3 se houver envio a terceiros |
| Dono | Analista do turno do dia, com aceite registrado às 07:40 |
| Confirmação | Repetição do essencial pelo receptor |

## 9. Casos de uso corporativos

- Formulário único de passagem, usado em todos os turnos e auditado por amostragem.
- Relatório automático de casos abertos nos horários de troca.
- Indicadores de qualidade da passagem no relatório mensal.

## 10. Normas e frameworks relevantes

- NIST SP 800-61 Rev. 3 (comunicação e coordenação); ISO/IEC 27035; FIRST CSIRT Services Framework
- SBAR (comunicação estruturada, originada na área da saúde); MITRE: 11 Strategies

## 11. Checklist operacional: passagem de turno

- [ ] Sobreposição de 15 a 30 minutos nos horários de troca
- [ ] Conteúdo mínimo da passagem definido e padronizado
- [ ] Passagem verbal e escrita, com confirmação de entendimento
- [ ] Todo incidente aberto com dono atual e próxima ação registrados
- [ ] Relatório automático de casos abertos nos horários de troca
- [ ] Verificação de qualidade por amostragem e indicadores
- [ ] Análise, sem atribuição de culpa, de falhas de passagem

## 12. Referências

- NIST. SP 800-61 Rev. 3.
- Microsoft. Documentação do Microsoft Sentinel (incidentes, comentários e tarefas).
- Pastas 02, 10 e 28 deste repositório.
