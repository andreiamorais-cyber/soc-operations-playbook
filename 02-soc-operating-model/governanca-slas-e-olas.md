# Governança, SLAs e OLAs

> **Objetivo pedagógico:** estruturar a **governança** do SOC (fóruns, papéis e autoridade), definir **SLAs** (acordos com os clientes), **OLAs** (acordos operacionais com equipes internas) e **contratos de apoio** (com fornecedores), e estabelecer a **cadência de relatórios**.

## 1. Fóruns de governança

| Fórum | Frequência | Participantes | Pauta |
|---|---|---|---|
| **Comitê diretor do SOC** | Trimestral | Patrocinador (CISO), gestor do SOC, TI, risco, jurídico e negócio | Estratégia, orçamento, riscos aceitos e resultados |
| **Revisão de operações** | Mensal | Gestor do SOC, líderes de turno, TI e plataforma | Indicadores, incidentes relevantes, capacidade e problemas |
| **Comitê de ajuste de detecções** | Semanal | Engenharia de detecção, analistas L2 e líderes de turno | Regras ruidosas, exceções, novas detecções e mudanças |
| **Revisão pós-incidente** | Após cada incidente relevante | SOC, TI, jurídico e áreas afetadas | Linha do tempo, causas, lições e ações |
| **Comitê de mudanças de conteúdo** | Semanal ou sob demanda | Engenharia de detecção e SOC | Aprovação de regras e de automações |
| **Reunião de coordenação de turno** | A cada turno | Coordenador e analistas | Casos abertos, riscos e prioridades (pasta 04) |

## 2. Matriz de responsabilidades (RACI)

| Atividade | SOC | Eng. de detecção | TI e plataforma | Jurídico e privacidade | CISO |
|---|---|---|---|---|---|
| Monitorar e triar alertas | A e R | C | I | I | I |
| Investigar incidentes | A e R | C | C | C | I |
| Contenção em sistemas não críticos | R | I | A | I | I |
| Contenção em sistemas críticos | R | I | R | C | A |
| Criar e alterar regras de detecção | C | A e R | I | I | I |
| Comunicar autoridades e titulares | C | I | I | A e R | C |
| Aceitar riscos residuais | C | I | C | C | A |
| Aprovar acessos e privilégios do SOC | R | I | C | I | A |

(A: responsável final; R: executa; C: consultado; I: informado.)

## 3. SLA, OLA e contrato de apoio

| Tipo | Entre quem | Exemplo | Medição |
|---|---|---|---|
| **SLA** (acordo de nível de serviço) | SOC e seus clientes (unidades de negócio) | MTTA de alta severidade em 30 minutos | Relatório mensal |
| **OLA** (acordo de nível operacional) | SOC e equipes internas (TI, nuvem e identidade) | A TI atende a pedido de contenção crítico em 30 minutos | Registro dos pedidos no sistema de chamados |
| **UC** (contrato de apoio) | SOC e fornecedores | O fornecedor de EDR responde a chamados críticos em 1 hora | Contrato e relatórios do fornecedor |

### Definição precisa dos tempos

| Tempo | Início | Fim |
|---|---|---|
| **MTTA** | Alerta ou incidente criado | Primeiro tratamento humano registrado (proprietário atribuído e ação inicial) |
| **Tempo de triagem** | Primeiro tratamento | Classificação registrada |
| **MTTC** | Confirmação do incidente | Contenção efetiva |
| **MTTR** | Incidente criado | Encerramento verificado |

Registre os carimbos de tempo em **campos próprios** do sistema de casos, e use **mediana e percentil 90** por severidade (pasta 27).

## 4. Modelo de SLAs por severidade

| Severidade | MTTA | Escalonamento | Contenção (MTTC) | Atualizações |
|---|---|---|---|---|
| **Crítica** | 15 minutos | Imediato ao coordenador e ao CSIRT | 1 hora | A cada 30 minutos |
| **Alta** | 30 minutos | Em até 30 minutos após a confirmação | 4 horas | A cada 2 horas |
| **Média** | 4 horas | No mesmo dia útil | 1 dia útil | Diária |
| **Baixa** | 1 dia útil | Conforme necessário | 3 dias úteis | Semanal |

Os valores são **ilustrativos**: calibre-os conforme o risco, a capacidade e o contrato, e **não prometa** tempos que a equipe não pode sustentar (arquivo 4).

## 5. Exemplo de OLA com a TI

| Item | Conteúdo |
|---|---|
| Objetivo | Garantir resposta rápida a pedidos de contenção do SOC |
| Escopo | Isolamento de máquinas, bloqueio de contas e alterações emergenciais de regras |
| Metas | Crítica: reconhecer em 15 minutos e agir em 30; alta: reconhecer em 30 minutos e agir em 2 horas |
| Canais | Telefone de plantão e fila prioritária no sistema de chamados; lista de contatos atualizada mensalmente |
| Autoridade | Ações previamente aprovadas na matriz de autoridade (arquivo 5) |
| Medição | Tempo de atendimento por pedido; relatório mensal |
| Revisão | Trimestral; violações geram análise de causa |

## 6. Relatórios de governança

| Relatório | Público | Frequência | Conteúdo |
|---|---|---|---|
| Painel operacional | Equipe do SOC | Diário ou semanal | Fila, tempos, alertas e falhas de fontes |
| Relatório mensal | Gestão de TI e segurança | Mensal | Indicadores, incidentes relevantes, desempenho de SLAs e OLAs |
| Relatório trimestral | Comitê de riscos e diretoria | Trimestral | Tendências, riscos, maturidade, investimentos e decisões |
| Relatório de incidente | Partes afetadas | Por incidente | Linha do tempo, impacto, ações e lições |

## 7. Exemplo prático: governança de um SOC de banco digital

| Item | Decisão |
|---|---|
| Fóruns | Comitê de ajuste de detecções às terças; revisão de operações no primeiro dia útil do mês; comitê diretor trimestral |
| SLAs | MTTA de alta severidade em 30 minutos e de crítica em 15; reportados mensalmente |
| OLAs | Com TI (contenção), identidade (bloqueio de contas) e jurídico (comunicação de incidentes) |
| Relatórios | Painel semanal; relatório mensal; relatório trimestral ao comitê de riscos com KRIs |
| Escalonamento de conflitos | Divergências entre SOC e TI vão ao gestor de segurança e ao diretor de tecnologia em 24 horas |

## 8. Casos de uso corporativos

- Publicação dos SLAs e OLAs no portal interno, com revisão trimestral.
- Comitê semanal de ajuste de detecções com decisões registradas.
- Relatório trimestral ao comitê de riscos com tendências e decisões necessárias.

## 9. Normas e frameworks relevantes

- ITIL e ISO/IEC 20000-1 (gestão de níveis de serviço, como referência); NIST CSF 2.0 (Govern)
- ISO/IEC 27001:2022 (liderança, papéis e avaliação de desempenho); ISO/IEC 27035
- Pasta 27 deste repositório (definições de métricas)

## 10. Checklist operacional: governança

- [ ] Fóruns com pauta, participantes, frequência e atas
- [ ] RACI aprovada e conhecida pelas equipes
- [ ] SLAs, OLAs e contratos de apoio definidos, com tempos precisos e medição
- [ ] Metas calibradas pela capacidade real do SOC
- [ ] Relatórios por público, com cadência definida
- [ ] Caminho de escalonamento de conflitos documentado
- [ ] Revisão trimestral de SLAs e OLAs

## 11. Referências

- AXELOS. ITIL (gestão de níveis de serviço).
- ISO/IEC. ISO/IEC 20000-1; ISO/IEC 27001:2022.
- Pastas 01, 04 e 27 deste repositório.
