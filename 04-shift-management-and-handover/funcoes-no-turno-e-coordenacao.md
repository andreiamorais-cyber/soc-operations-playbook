# Funções no Turno e Coordenação

> **Objetivo pedagógico:** definir as **funções rotativas** durante o turno (dono da fila, líder de incidente, apoio e tempo de melhoria), as **rotinas de início e de fim de turno**, os **sinais de saúde** da operação e a **coordenação** do líder de turno.

## 1. Funções durante o turno

Mesmo em equipes pequenas, atribua funções explícitas no início do turno. A clareza de "quem faz o quê agora" reduz atrasos e omissões.

| Função | Responsabilidade | Observações |
|---|---|---|
| **Líder de turno** | Coordenar o turno, priorizar, escalar e garantir a passagem | Pode acumular outras funções em equipes pequenas |
| **Dono da fila** | Monitorar a fila de incidentes novos, distribuir e garantir o MTTA | Função rotativa a cada 2 a 4 horas |
| **Líder de incidente** | Conduzir um incidente de alta severidade (nomeado pelo líder de turno) | Um por incidente de alta severidade |
| **Apoio de investigação** | Auxiliar na análise, consultas e coleta | Revezamento com o líder de incidente |
| **Responsável por comunicação** | Atualizações a interessados durante incidentes graves | Pode ser o líder de turno ou um analista designado |
| **Tempo de melhoria** | Caça, ajuste de regras, runbooks e treinamento | Bloco de horas protegido por turno, quando a fila permite |

### Matriz de atribuição por turno (exemplo para 3 pessoas)

| Pessoa | 08h a 10h | 10h a 12h | 13h a 15h | 15h a 17h |
|---|---|---|---|---|
| Analista A | Dono da fila | Investigação | Tempo de melhoria | Dono da fila |
| Analista B | Investigação | Dono da fila | Investigação | Tempo de melhoria |
| Líder de turno | Coordenação e comunicação | Coordenação | Coordenação e qualidade | Coordenação e passagem |

## 2. Rotina de início de turno

| Passo | Atividade |
|---|---|
| 1 | Receber a passagem (arquivo 3) e confirmar os casos em andamento |
| 2 | Verificar a **saúde da operação**: fontes de log com atraso, falhas de conectores, fila de incidentes e alertas do próprio SOC |
| 3 | Distribuir funções do turno e registrar |
| 4 | Revisar o painel de incidentes de alta severidade e de pendências de aprovação |
| 5 | Verificar mudanças planejadas (manutenção, testes de intrusão e janelas de mudança) que podem gerar alertas |
| 6 | Verificar comunicados de inteligência de ameaças do período |
| 7 | Confirmar os contatos de plantão (TI, identidade, nuvem e jurídico) |

### Verificação de saúde das fontes (KQL)

```kusto
// Tabelas de segurança sem eventos recentes (possível falha de ingestão); ajuste a lista de tabelas ao seu ambiente
union withsource=Tabela SigninLogs, AuditLogs, OfficeActivity, SecurityAlert, SecurityEvent
| where TimeGenerated > ago(24h)
| summarize UltimoEvento = max(TimeGenerated), Eventos = count() by Tabela
| extend MinutosSemEventos = datetime_diff('minute', now(), UltimoEvento)
| where MinutosSemEventos > 60
| order by MinutosSemEventos desc
```

Se uma fonte crítica está sem eventos há mais de uma hora, trate como **incidente operacional** (arquivo 4), e não apenas como observação.

## 3. Rotina de fim de turno

| Passo | Atividade |
|---|---|
| 1 | Atualizar os casos abertos (comentários, tarefas e próximo passo) |
| 2 | Resolver ou escalar casos que podem ser concluídos; evitar deixar tarefas simples para o próximo turno |
| 3 | Preencher o registro de passagem (arquivo 3) com situação, riscos, pendências e mudanças |
| 4 | Realizar a passagem verbal com o turno seguinte, com confirmação de entendimento |
| 5 | Registrar o que ficou pendente de aprovação ou de resposta de terceiros |
| 6 | Registrar sugestões de melhoria de regras e de runbooks |
| 7 | Confirmar que o líder do turno seguinte aceitou a passagem |

## 4. Coordenação do líder de turno

| Atividade | Prática |
|---|---|
| **Priorização contínua** | Revisar a fila por severidade, ativo crítico e idade; redistribuir quando necessário |
| **Controle de SLAs** | Acompanhar o tempo de reconhecimento e de escalonamento; agir antes da violação |
| **Escalonamento** | Acionar o gerente de incidente, o CSIRT, a TI ou o jurídico conforme a matriz (pasta 02) |
| **Suporte ao analista** | Apoiar decisões, revisar casos e orientar |
| **Gestão de carga** | Proteger o tempo dos analistas; evitar acúmulo de tarefas em uma pessoa |
| **Comunicação** | Atualizações regulares a interessados durante incidentes relevantes |
| **Qualidade** | Revisão de casos por amostragem durante o turno |
| **Registro** | Eventos relevantes do turno e decisões tomadas |

## 5. Painel do turno (conteúdo)

| Bloco | Indicadores |
|---|---|
| Fila | Incidentes novos, em análise e atribuídos; idade da fila por severidade |
| SLAs | Casos próximos de violar o MTTA ou o MTTC |
| Alta severidade | Lista de incidentes com dono, estado e próxima ação |
| Saúde operacional | Fontes com atraso e falhas de ingestão |
| Pendências | Aprovações aguardadas e respostas de terceiros |
| Mudanças e manutenções | Janelas previstas |
| Equipe | Pessoas presentes, funções e plantonistas |

### Fila de alta severidade para o líder de turno (KQL)

```kusto
SecurityIncident
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status != "Closed" and Severity == "High"
| extend Dono = tostring(Owner.assignedTo),
         IdadeMinutos = datetime_diff('minute', now(), CreatedTime),
         MinutosSemAtualizacao = datetime_diff('minute', now(), LastModifiedTime)
| project IncidentNumber, Title, Status, Dono, IdadeMinutos, MinutosSemAtualizacao
| order by MinutosSemAtualizacao desc
```

Incidentes de alta severidade **sem dono** ou **sem atualização** há mais tempo que o limite combinado (por exemplo, 30 minutos) exigem ação imediata do líder de turno.

## 6. Exemplo prático: início de turno em um SOC médio

| Item | Prática |
|---|---|
| Horário | 07h30 a 08h00: sobreposição com o turno anterior |
| Passagem | Verbal e escrita, de 20 minutos, com confirmação |
| Saúde operacional | Consulta de fontes sem eventos; um conector de e-mail com atraso é escalado à equipe de plataforma |
| Funções | Dono da fila: analista A; investigação: analista B; tempo de melhoria: planejado após 11h |
| Alta severidade | Um incidente de identidade em andamento, com dono nomeado e próxima ação definida |

## 7. Casos de uso corporativos

- Quadro de funções por turno, preenchido no início de cada turno.
- Painel do turno padronizado, com fila, SLAs e saúde das fontes.
- Revisões semanais da qualidade da coordenação.

## 8. Normas e frameworks relevantes

- NIST SP 800-61 Rev. 3; ISO/IEC 27035; FIRST CSIRT Services Framework
- MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center

## 9. Checklist operacional: funções e coordenação

- [ ] Funções do turno atribuídas e registradas no início de cada turno
- [ ] Rotina de início de turno com verificação de saúde operacional
- [ ] Rotina de fim de turno com atualização de casos e passagem
- [ ] Painel do turno com fila, SLAs, alta severidade, pendências e mudanças
- [ ] Todo incidente de alta severidade com dono nomeado e próxima ação
- [ ] Tempo de melhoria protegido
- [ ] Revisão trimestral das rotinas

## 10. Referências

- NIST. SP 800-61 Rev. 3.
- MITRE. 11 Strategies of a World-Class Cybersecurity Operations Center.
- Pastas 02, 03 e 10 deste repositório.
