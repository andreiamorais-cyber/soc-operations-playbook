# Contratação, Retenção e Bem-Estar

> **Objetivo pedagógico:** conduzir um **processo seletivo** eficaz para o SOC (perfil, avaliação prática e entrevista estruturada), compreender os **fatores de retenção**, prevenir o **esgotamento** (carga de trabalho, plantão, fadiga de alertas e pós-incidente) e acompanhar indicadores de **saúde da equipe**.

> **Nota:** jornada, adicional noturno, sobreaviso e demais direitos trabalhistas dependem da legislação e de acordos coletivos. **Confirme com RH e jurídico trabalhista.** As consultas desta página tratam de dados de pessoas: use para equilibrar carga e apoiar, e proteja o acesso (LGPD).

## 1. Processo seletivo

| Etapa | Objetivo | Boas práticas |
|---|---|---|
| **Perfil e descrição do cargo** | Definir o que se espera | Alinhar à matriz de competências; evitar requisitos excessivos (por exemplo, lista longa de certificações) |
| **Atração** | Alcançar candidatos qualificados e diversos | Divulgar em comunidades, universidades, programas de transição de carreira e aprendizes; destacar trilha de carreira |
| **Triagem inicial** | Verificar requisitos essenciais | Critérios objetivos; revisão por duas pessoas |
| **Exercício prático** | Avaliar habilidades reais | Triagem de 5 a 8 alertas fictícios, em 60 a 90 minutos, com recursos permitidos |
| **Entrevista estruturada** | Avaliar raciocínio, comunicação e valores | Mesmas perguntas e rubrica para todos os candidatos |
| **Entrevista com a equipe** | Avaliar colaboração | Cenários de trabalho em equipe |
| **Verificações** | Antecedentes e referências, conforme a lei | Respeitar a LGPD e a legislação trabalhista |
| **Oferta e integração** | Fechar e preparar o onboarding | Comunicar trilha de carreira e plano de 90 dias |

### Exercício prático (modelo)

| Elemento | Conteúdo |
|---|---|
| Cenário | Fila de 6 alertas fictícios (por exemplo, entrada de risco, execução de script, regra de caixa de entrada, varredura externa, alerta de nuvem e alerta de antivírus) |
| Tarefa | Priorizar, classificar, justificar e indicar o próximo passo em cada alerta |
| Critérios | Priorização adequada, raciocínio, registro claro e reconhecimento do que não sabe |
| Pontuação | Rubrica de 1 a 4 por critério, com exemplos |
| Cuidados | Dados sintéticos; sem tarefas gratuitas de valor para a empresa; tempo e recursos informados |

### Rubrica de entrevista (exemplo)

| Critério | 1 (insuficiente) | 2 (parcial) | 3 (adequado) | 4 (excelente) |
|---|---|---|---|---|
| Raciocínio analítico | Conclusões sem base | Parte das evidências | Hipóteses baseadas em evidências | Hipóteses, alternativas e verificação |
| Comunicação | Confusa | Clara em parte | Clara e objetiva | Clara, objetiva e adaptada ao público |
| Aprendizado | Evita erros | Reconhece erros com apoio | Aprende com erros | Busca ativamente o aprendizado |
| Integridade e confidencialidade | Dúvidas | Entende o básico | Aplica com consistência | Referência de conduta |

## 2. Perfis e fontes de talentos

| Fonte | Observações |
|---|---|
| Analistas de TI, redes e suporte | Conhecem o ambiente; podem migrar com treinamento |
| Recém-formados e estagiários | Exigem programa estruturado de formação |
| Transição de carreira (por exemplo, forense, auditoria e desenvolvimento) | Trazem perspectivas e habilidades complementares |
| Comunidades de segurança e competições | Candidatos com prática |
| Promoção interna | Retenção e conhecimento do negócio |
| Parceiros e provedores | Para cobertura de picos |

A diversidade de formações e de perspectivas melhora a análise de ameaças. Adote práticas inclusivas e adaptações razoáveis para pessoas com necessidades diversas, conforme a política e a legislação.

## 3. Fatores de retenção

| Fator | Prática |
|---|---|
| **Crescimento** | Trilha de carreira visível, rodízios e orçamento de treinamento (arquivo 3) |
| **Carga sustentável** | Ocupação-alvo, redução de ruído e automação (pasta 02) |
| **Autonomia e propósito** | Participação em melhorias, caça e engenharia de detecção |
| **Reconhecimento** | Reconhecimento público e feedback frequente |
| **Remuneração justa** | Faixas competitivas e equidade interna |
| **Flexibilidade** | Escalas previsíveis, trocas de turno e trabalho remoto quando possível |
| **Cultura** | Sem atribuição de culpa, respeito e segurança psicológica |
| **Ferramentas e processos** | Ferramentas que funcionam e runbooks claros |
| **Liderança** | Gestores que desenvolvem pessoas e removem obstáculos |

## 4. Prevenção do esgotamento

| Risco | Sinais | Medidas |
|---|---|---|
| **Fadiga de alertas** | Alertas ignorados, desengajamento, aumento de erros | Reduzir o ruído, melhorar a qualidade das regras e usar automação segura (pasta 02) |
| **Plantão excessivo** | Cansaço, absenteísmo, horas extras | Escala justa (por exemplo, plantão de fim de semana a cada 5 a 6 semanas), compensação e limites |
| **Turnos noturnos** | Sono prejudicado, saúde | Rodízios previsíveis, intervalos adequados, limites de noites consecutivas e acompanhamento |
| **Incidentes longos** | Exaustão, erros | Revezamento, descanso obrigatório e apoio de reforços |
| **Pressão e culpa** | Medo de errar, ocultação de erros | Cultura sem culpa e revisões de aprendizado |
| **Isolamento** | Falta de apoio | Mentoria, reuniões de equipe e canais de apoio |
| **Trabalho monótono** | Desmotivação | Rodízio, caça e projetos de melhoria |

Em incidentes graves, planeje **descompressão** após o evento: dia de descanso, revisão sem atribuição de culpa e reconhecimento. Ofereça **apoio psicológico** pelos canais da organização, sem estigma.

## 5. Distribuição de carga entre analistas (KQL)

```kusto
// Distribuição de incidentes por analista nos últimos 30 dias (para equilibrar a fila; não usar como ranking de desempenho)
SecurityIncident
| where TimeGenerated > ago(30d)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| extend Analista = tostring(Owner.assignedTo)
| where isnotempty(Analista)
| summarize Incidentes = count(), IncidentesAltos = countif(Severity == "High") by Analista
| order by Incidentes desc
```

Use a consulta para **detectar concentração** (poucas pessoas com a maior parte dos casos complexos) e para balancear a fila. Evite criar competição por volume, que incentiva comportamentos ruins (pasta 27).

## 6. Indicadores de saúde da equipe

| Indicador | Definição | Sinal de alerta |
|---|---|---|
| **Rotatividade** | Saídas nos últimos 12 meses ÷ pessoas ativas no período | Acima de 20% ao ano (referência a calibrar) |
| **Tempo médio de permanência** | Média de tempo de casa | Em queda |
| **Horas extras por pessoa** | Horas extras mensais | Crescente |
| **Carga de plantão** | Plantões por pessoa por trimestre | Distribuição desigual |
| **Pesquisa de engajamento** | Percentual de respostas positivas | Abaixo de 70% |
| **Absenteísmo** | Dias de ausência | Em alta |
| **Promoções internas** | Promoções por ano | Zero por longos períodos |
| **Concentração de escalonamentos** | Percentual de escalonamentos recebidos pelas duas pessoas mais frequentes | Acima de 50% |

## 7. Exemplo prático: política de plantão

| Item | Política |
|---|---|
| Escala | Plantão de fim de semana a cada 6 semanas; no máximo 2 noites consecutivas por rodízio |
| Compensação | Conforme a legislação e acordos; folga compensatória após plantões acionados |
| Limites | Máximo de 10 horas de trabalho contínuo; descanso mínimo de 11 horas entre jornadas, quando possível |
| Apoio | Líder de turno e analista L3 de apoio disponíveis; escalonamento ao gestor se o plantão for superado |
| Revisão | Trimestral, com a equipe |

## 8. Casos de uso corporativos

- Processo seletivo padronizado, com exercício prático e rubrica.
- Painel de saúde da equipe revisado mensalmente pelo gestor.
- Política de plantão e de descompressão pós-incidente.

## 9. Normas e frameworks relevantes

- SOC-CMM (pessoas); MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center (retenção e carreira); ISO 45003 (saúde e segurança psicológica no trabalho, como referência)
- ISO/IEC 27001:2022 (recursos humanos: antes, durante e após o emprego); LGPD (dados de pessoas)
- Legislação trabalhista e acordos coletivos aplicáveis (confirmar)

## 10. Checklist operacional: contratação e retenção

- [ ] Perfis de cargo ligados à matriz de competências, sem exigências excessivas
- [ ] Processo seletivo com exercício prático, rubrica e entrevista estruturada
- [ ] Fontes de talentos diversificadas e práticas inclusivas
- [ ] Plano de retenção: carreira, carga sustentável, reconhecimento e cultura sem culpa
- [ ] Política de plantão e de turnos, conforme a legislação
- [ ] Descompressão e apoio após incidentes graves
- [ ] Indicadores de saúde da equipe revisados mensalmente

## 11. Referências

- MITRE. 11 Strategies of a World-Class Cybersecurity Operations Center.
- SOC-CMM. Modelo de maturidade de SOC.
- Pastas 02, 04 e 27 deste repositório.
