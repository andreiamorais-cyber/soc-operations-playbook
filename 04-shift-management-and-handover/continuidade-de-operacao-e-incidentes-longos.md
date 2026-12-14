# Continuidade de Operação e Incidentes Longos

> **Objetivo pedagógico:** organizar o **comando de incidentes** que atravessam turnos, definir **revezamento e limites de fadiga**, manter o **registro de comando** e preparar a **continuidade do próprio SOC** quando as ferramentas (SIEM, EDR e canais) falham.

## 1. Incidentes que atravessam turnos

Incidentes graves podem durar horas ou dias. O risco é a perda de contexto, o cansaço e a duplicação de esforços.

| Elemento | Prática |
|---|---|
| **Gerente de incidente (comando)** | Uma pessoa lidera a resposta; muda apenas por passagem formal registrada |
| **Equipe de incidente** | Papéis: investigação, contenção, comunicação, registro (escriba) e ligação com TI e jurídico |
| **Registro de comando** | Linha do tempo de decisões, ações, hipóteses e pessoas (pasta 12) |
| **Ciclo de atualizações** | Atualizações a intervalos definidos (por exemplo, a cada 30 minutos para críticos) |
| **Revezamento** | Troca de pessoas por tempo máximo, com passagem estruturada |
| **Apoio de reserva** | Equipe de reforço acionável (L3, CSIRT e parceiros) |

## 2. Limites de fadiga em incidentes

| Regra | Referência ilustrativa |
|---|---|
| Tempo máximo contínuo de trabalho intenso | 10 a 12 horas, com pausas |
| Descanso mínimo antes de retomar | 8 a 11 horas, conforme a legislação e a política |
| Decisões críticas após longas jornadas | Revisão por uma segunda pessoa descansada |
| Alimentação, pausas e comunicação com familiares | Garantidas pela gestão |
| Escala de incidentes longos | Dois ou três blocos de revezamento por dia |

## 3. Passagem de comando em incidentes

| Item | Conteúdo |
|---|---|
| Situação atual e severidade | Resumo |
| Linha do tempo | Principais eventos e decisões |
| Ações em andamento e pendentes | Dono e prazo |
| Hipóteses | Confirmadas, descartadas e em investigação |
| Comunicações | Realizadas e planejadas (executivos, jurídico, autoridades e clientes) |
| Riscos | Principais incertezas e decisões iminentes |
| Recursos | Pessoas, contatos e acessos |
| Aceitação | Confirmação do novo comando e hora |

## 4. Continuidade do próprio SOC: falha das ferramentas

| Cenário | Impacto | Procedimento |
|---|---|---|
| **SIEM indisponível ou sem ingestão** | Perda de detecção e de investigação | Alternar para consoles nativos (EDR, identidade, e-mail e nuvem); aumentar a verificação manual; escalar à plataforma; registrar a janela cega |
| **EDR indisponível** | Perda de visibilidade e de contenção em endpoints | Usar controles alternativos (firewall, proxy e identidade); priorizar ativos críticos |
| **Falha de automação (SOAR)** | Tarefas manuais acumuladas | Executar runbooks manuais para ações críticas |
| **Canal de comunicação principal fora do ar** | Falha de coordenação | Canal alternativo (telefone, mensageria externa e lista de contatos impressa ou offline) |
| **Sistema de casos indisponível** | Perda de rastreabilidade | Registro em documento seguro com carimbo de tempo e posterior inclusão no sistema |
| **Comprometimento do SOC (credenciais ou estações)** | Risco de manipulação ou de vazamento | Isolamento, uso de estações limpas e canais independentes, acionamento do CSIRT |
| **Indisponibilidade do local de trabalho** | Falta de acesso físico | Trabalho remoto seguro, plano de contingência de local e acessos por VPN ou conexão segura |

### Verificação de ausência de dados como detecção operacional

```kusto
// Alerta operacional: ausência de eventos de entrada nos últimos 30 minutos (exemplo; ajuste ao volume normal do ambiente)
let Limite = 30m;
SigninLogs
| where TimeGenerated > ago(1h)
| summarize Ultimo = max(TimeGenerated)
| where Ultimo < ago(Limite)
| project Ultimo, MinutosSemEventos = datetime_diff('minute', now(), Ultimo)
```

Uma consulta com resultado em ausência de dados exige **tratamento como incidente operacional**: pode indicar falha de coleta, de rede ou de serviço, e abre uma janela cega para ataques.

## 5. Runbook de falha do SIEM (modelo)

| Passo | Ação |
|---|---|
| 1 | Confirmar a falha (ingestão parada, consulta indisponível ou portal inoperante) |
| 2 | Registrar o início da **janela cega** e comunicar o líder de turno e o gestor |
| 3 | Acionar a plataforma e o fornecedor, conforme o contrato |
| 4 | Ativar o modo de monitoramento alternativo: consoles de EDR, de identidade, de e-mail e de nuvem; verificação de alertas críticos a cada 15 minutos |
| 5 | Priorizar ativos críticos e identidades privilegiadas |
| 6 | Registrar eventos manuais em documento com carimbo de tempo |
| 7 | Após a restauração, verificar se houve **perda de dados**; reexecutar as principais detecções sobre o período da janela cega |
| 8 | Revisão pós-evento e ações de melhoria |

## 6. Exercícios de continuidade

| Exercício | Frequência | Objetivo |
|---|---|---|
| Simulação de falha do SIEM | Semestral | Testar o modo alternativo |
| Teste do canal alternativo e da lista de contatos | Trimestral | Garantir o acionamento |
| Exercício de incidente longo com revezamento | Anual | Testar comando, passagem e fadiga |
| Teste de acesso remoto seguro | Semestral | Confirmar a continuidade do local de trabalho |

## 7. Exemplo prático: incidente de 36 horas

| Item | Prática |
|---|---|
| Gerente de incidente | Analista L3, com revezamento por outro L3 a cada 10 horas |
| Equipe | Investigação (2 pessoas), contenção com TI, escriba e comunicação |
| Registro | Linha do tempo no caso e no documento de comando, atualizados a cada 30 minutos |
| Revezamento | 3 blocos por dia, com descanso de 10 horas entre blocos |
| Comunicação | Atualizações aos executivos a cada 2 horas; jurídico informado; comunicação externa apenas por jurídico e comunicação |
| Encerramento | Revisão sem atribuição de culpa em 5 dias úteis e descompressão da equipe |

## 8. Casos de uso corporativos

- Plano de comando de incidentes com revezamento e limites de fadiga.
- Runbook de falha do SIEM testado semestralmente.
- Lista de contatos e canal alternativo atualizados mensalmente.

## 9. Normas e frameworks relevantes

- NIST SP 800-61 Rev. 3; ISO/IEC 27035; ISO 22301 (continuidade de negócios)
- NIST CSF 2.0 (Respond e Recover); FIRST CSIRT Services Framework

## 10. Checklist operacional: continuidade

- [ ] Gerente de incidente, equipe, registro de comando e ciclo de atualizações definidos
- [ ] Revezamento e limites de fadiga documentados
- [ ] Modelo de passagem de comando
- [ ] Runbooks de falha do SIEM, do EDR, da automação e dos canais
- [ ] Detecção de ausência de dados e tratamento como incidente operacional
- [ ] Exercícios de continuidade periódicos
- [ ] Revisão e descompressão pós-incidente

## 11. Referências

- NIST. SP 800-61 Rev. 3.
- ISO. ISO 22301.
- Pastas 02, 12 e 28 deste repositório.
