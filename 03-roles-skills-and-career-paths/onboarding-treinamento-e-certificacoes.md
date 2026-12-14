# Onboarding, Treinamento e Certificações

> **Objetivo pedagógico:** estruturar o **onboarding** de novos analistas (plano de 30, 60 e 90 dias), montar um **programa de treinamento contínuo** (laboratórios, exercícios e mentoria), relacionar **certificações** aos papéis e oferecer **exercícios iniciais** de KQL com soluções.

> **Nota:** certificações, trilhas e plataformas de laboratório mudam. **Confirme a disponibilidade e os conteúdos vigentes** antes de recomendar ou orçar.

## 1. Objetivo do onboarding

Levar um novo analista de "iniciante" a **autônomo em casos comuns** o mais rápido possível, com segurança e qualidade. O indicador central é o **tempo até a autonomia** (arquivo 7).

## 2. Pipeline de formação

```mermaid
flowchart LR
    A["1. Acessos e segurança do próprio SOC"] --> B["2. Fundamentos e missão"]
    B --> C["3. Plataformas e KQL"]
    C --> D["4. ATT&CK, playbooks e fluxo de casos"]
    D --> E["5. Acompanhamento: sombra e par"]
    E --> F["6. Operação supervisionada"]
    F --> G["7. Autonomia validada"]
```

## 3. Plano de 30, 60 e 90 dias

| Período | Objetivos | Atividades | Entregas e validação |
|---|---|---|---|
| **Dias 1 a 7** | Acessos e orientação | Criação de contas com privilégio mínimo e MFA; apresentação do SOC, da carta e do modelo operacional; leitura da matriz de competências | Acessos validados; checklist de onboarding |
| **Dias 8 a 30** | Fundamentos e ferramentas | Treinamento em SIEM, KQL, EDR e fluxo de casos; laboratórios guiados; sombra de analistas em turnos | Laboratórios concluídos; 10 casos acompanhados e debriefings |
| **Dias 31 a 60** | Prática supervisionada | Triagem de alertas reais de baixa e média severidade com revisão de 100% dos casos; exercícios de playbooks | Taxa de acerto de classificação acima de 80% em casos revisados |
| **Dias 61 a 90** | Autonomia em casos comuns | Triagem independente com revisão por amostragem; participação em passagem de turno; exercício de mesa | Avaliação de autonomia; plano de desenvolvimento de 6 meses |

Ajuste o ritmo à experiência prévia, e use um **buddy** (analista experiente) para cada novo integrante.

## 4. Checklist de acessos e segurança do próprio SOC

| Item | Verificação |
|---|---|
| Contas nominais, sem compartilhamento | Sim |
| MFA resistente a phishing, quando disponível | Sim |
| Privilégio mínimo e funções do SIEM atribuídas por papel | Sim |
| Registro das ações do analista nas ferramentas | Habilitado |
| Termo de confidencialidade e política de uso aceitável | Assinados |
| Treinamento em privacidade (LGPD) e em tratamento de informações sensíveis | Realizado |
| Acesso a conteúdo sensível de colaboradores | Somente por fluxo restrito (pasta 17) |

## 5. Programa de treinamento contínuo

| Componente | Descrição | Frequência |
|---|---|---|
| **Laboratórios práticos** | Cenários em ambiente de testes (por exemplo, repetições de ataques em dados sintéticos) | Quinzenal |
| **Exercícios de KQL** | Perguntas progressivas sobre dados do SIEM | Semanal |
| **Revisão de incidentes (aprendizado)** | Estudo de casos internos e públicos, sem atribuição de culpa | Mensal |
| **Exercícios de mesa** | Decisões de resposta e comunicação | Trimestral |
| **Participação em equipe roxa** | Ver técnicas reais e o impacto nas detecções (pasta 25) | Semestral |
| **Apresentações internas** | "Detecção da semana" e "caso da semana" | Semanal ou quinzenal |
| **Mentoria** | Analistas experientes acompanham os mais novos | Contínua |
| **Cursos e certificações** | Trilhas por papel (item 6) | Conforme o plano |
| **Tempo protegido** | Horas reservadas por semana para estudo e prática | 2 a 4 horas por semana (ilustrativo) |

## 6. Certificações e trilhas por papel (referências)

| Papel | Opções de referência (confirmar vigência) | Observações |
|---|---|---|
| **Entrada (L1)** | CompTIA Security+ e CySA+; trilhas de analista de SOC de nível 1 em plataformas de laboratório | Valorizar prática e laboratórios |
| **Plataforma Microsoft (L1 a L3 e engenharia de detecção)** | Microsoft Certified: Security Operations Analyst Associate (SC-200) | Relacionada a Sentinel, Defender XDR e KQL |
| **Investigação e resposta (L2 e L3)** | GIAC GCIH, GCIA e GMON; EC-Council e outras trilhas práticas | Complementar com laboratórios |
| **Forense (DFIR)** | GIAC GCFA e GCFE | Pasta 26 |
| **Inteligência (CTI)** | Certificações e cursos de CTI (por exemplo, GIAC GCTI) | Prática com relatórios reais |
| **Gestão** | ISC2 CISSP, ISACA CISM | Para líderes e gestores |
| **Nuvem** | Certificações de segurança dos provedores | Em apoio ao SOC de nuvem |

As certificações **complementam**, e não substituem, a avaliação prática (arquivo 2). Evite exigir certificações como único critério de contratação.

## 7. Exercícios iniciais de KQL com soluções

Os exercícios usam tabelas comuns do Sentinel; adapte os nomes ao seu workspace de laboratório.

**Exercício 1:** liste os 10 usuários com mais falhas de entrada nas últimas 24 horas.

```kusto
SigninLogs
| where TimeGenerated > ago(1d)
| where ResultType != 0
| summarize Falhas = count() by UserPrincipalName
| top 10 by Falhas desc
```

**Exercício 2:** para cada usuário com falhas, mostre quantos endereços IP distintos tentaram entrar (indício de pulverização de senhas).

```kusto
SigninLogs
| where TimeGenerated > ago(1d)
| where ResultType != 0
| summarize Falhas = count(), IPsDistintos = dcount(IPAddress) by UserPrincipalName
| where Falhas > 10
| order by IPsDistintos desc
```

**Exercício 3:** encontre entradas bem-sucedidas, de um mesmo usuário, a partir de mais de dois países em um dia.

```kusto
SigninLogs
| where TimeGenerated > ago(1d)
| where ResultType == 0
| extend Pais = tostring(LocationDetails.countryOrRegion)
| summarize Paises = dcount(Pais), ListaPaises = make_set(Pais) by UserPrincipalName
| where Paises > 2
```

**Exercício 4:** conte os incidentes abertos por severidade e a idade da mediana.

```kusto
SecurityIncident
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Status != "Closed"
| extend IdadeHoras = datetime_diff('hour', now(), CreatedTime)
| summarize Abertos = count(), IdadeMediana = percentile(IdadeHoras, 50) by Severity
```

A linguagem é aprofundada na pasta 07; nestes exercícios, o foco é **ler, interpretar e questionar** os resultados (por exemplo, "uma falha de entrada é um ataque?").

## 8. Avaliação de autonomia

| Critério | Evidência |
|---|---|
| Classifica corretamente casos comuns | Taxa de acerto acima de 90% em casos revisados |
| Registra com qualidade | Casos com resumo, evidências e justificativa |
| Escala adequadamente | Sem escalonamentos tardios ou desnecessários frequentes |
| Usa as ferramentas com segurança | Sem ações destrutivas sem autoridade |
| Comunica bem | Passagem de turno e escalonamentos claros |
| Busca ajuda quando necessário | Feedback do buddy e do líder |

Ao fim dos 90 dias, o líder de turno e o buddy registram a **validação de autonomia** e definem o PDI.

## 9. Exemplo prático: resultados de um programa de onboarding

| Item | Antes | Depois |
|---|---|---|
| Tempo até a autonomia | 5,5 meses | 10 semanas |
| Taxa de erro de classificação nos primeiros 90 dias | 22% | 8% |
| Satisfação do novo integrante (pesquisa de 90 dias) | 3,1 de 5 | 4,4 de 5 |
| Horas de treinamento por pessoa por ano | 12 | 60 |

## 10. Casos de uso corporativos

- Programa de onboarding padronizado, com checklist, buddy e validação de autonomia.
- Biblioteca de laboratórios e de exercícios de KQL, mantida pela equipe.
- Orçamento anual de treinamento e de certificações por trilha.

## 11. Normas e frameworks relevantes

- NIST SP 800-181 Rev. 1 (NICE); ENISA ECSF; ISO/IEC 27001:2022 (competência, conscientização e treinamento)
- LGPD (confidencialidade e tratamento de dados); MITRE ATT&CK (conteúdo de treinamento)

## 12. Checklist operacional: onboarding e treinamento

- [ ] Plano de 30, 60 e 90 dias, com buddy, entregas e validação
- [ ] Acessos com privilégio mínimo, MFA, termo de confidencialidade e treinamento em privacidade
- [ ] Laboratórios, exercícios de KQL e exercícios de mesa recorrentes
- [ ] Tempo protegido para estudo e orçamento de treinamento
- [ ] Trilhas de certificação por papel, sem substituir a avaliação prática
- [ ] Avaliação de autonomia e PDI ao final dos 90 dias
- [ ] Revisão semestral do programa

## 13. Referências

- Microsoft. Trilhas de aprendizado do Microsoft Sentinel e do Defender XDR (versões vigentes).
- NIST. SP 800-181 Rev. 1.
- Pastas 02, 07, 25 e 28 deste repositório.
