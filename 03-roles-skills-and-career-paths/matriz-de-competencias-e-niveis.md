# Matriz de Competências e Níveis

> **Objetivo pedagógico:** construir uma **matriz de competências** do SOC (técnicas, analíticas e comportamentais), definir **níveis de proficiência** com comportamentos observáveis, estabelecer o **nível esperado por papel**, avaliar pessoas por **evidências** e identificar **lacunas** com análise de dados.

## 1. Domínios de competência

| Domínio | Competências |
|---|---|
| **Fundamentos técnicos** | Redes e protocolos, sistemas Windows e Linux, identidade e diretório, e-mail, nuvem (Azure, AWS e GCP), conceitos de ataque |
| **Ferramentas e dados** | SIEM e linguagem de consulta (KQL), EDR e XDR, SOAR, plataforma de inteligência, scripts (PowerShell e Python) |
| **Detecção e ATT&CK** | Compreensão de técnicas, lógica de detecção, ajuste de regras, cobertura |
| **Análise e investigação** | Correlação, linha do tempo, hipóteses, análise de logs de identidade e nuvem, noções de malware e de forense |
| **Resposta e contenção** | Playbooks, decisões de contenção, coordenação, recuperação |
| **Comunicação e documentação** | Registro de casos, escalonamento, relatórios, comunicação com TI e liderança |
| **Pensamento crítico e julgamento** | Priorização sob incerteza, ceticismo, tomada de decisão, aprendizado com erros |
| **Colaboração e cultura** | Trabalho em equipe, passagem de turno, mentoria, abertura a feedback |
| **Gestão e liderança** (líderes) | Planejamento, capacidade, pessoas, governança e métricas |

## 2. Níveis de proficiência

| Nível | Descrição | Comportamento observável |
|---|---|---|
| **1. Iniciante** | Conhece conceitos; executa com supervisão | Segue o playbook com apoio; faz perguntas; erros comuns de contexto |
| **2. Competente** | Executa tarefas rotineiras de forma independente | Trabalha sozinho em casos comuns; reconhece os limites e escala adequadamente |
| **3. Proficiente** | Resolve casos complexos e orienta outros | Investiga com autonomia; propõe melhorias; apoia colegas |
| **4. Especialista** | Referência técnica; define padrões e forma pessoas | Conduz casos críticos; cria métodos e conteúdo; mentora e treina |

Os níveis descrevem **comportamentos e resultados**, e não anos de experiência.

## 3. Nível esperado por papel (exemplo)

| Competência | L1 | L2 | L3 | Eng. de detecção | Caçador | Líder de turno |
|---|---|---|---|---|---|---|
| Fundamentos técnicos | 2 | 3 | 4 | 3 | 3 | 3 |
| SIEM e KQL | 2 | 3 | 4 | 4 | 4 | 3 |
| Detecção e ATT&CK | 1 | 2 | 3 | 4 | 3 | 2 |
| Investigação | 2 | 3 | 4 | 2 | 4 | 3 |
| Resposta e contenção | 1 | 3 | 4 | 2 | 2 | 3 |
| Comunicação e documentação | 2 | 3 | 3 | 3 | 3 | 4 |
| Pensamento crítico | 2 | 3 | 4 | 3 | 4 | 3 |
| Gestão e liderança | 1 | 1 | 2 | 1 | 1 | 3 |

## 4. Como avaliar por evidências

| Método | O que avalia | Frequência |
|---|---|---|
| **Revisão de casos** (por amostragem) | Qualidade da triagem, da classificação, do registro e da contenção | Semanal ou mensal |
| **Observação em turno** | Priorização, comunicação e autonomia | Mensal |
| **Laboratórios e exercícios práticos** | Habilidades técnicas e uso de ferramentas | Trimestral |
| **Simulações** (mesa e técnicas) | Julgamento sob pressão e coordenação | Semestral |
| **Entrevista estruturada de desenvolvimento** | Aprendizado, metas e dificuldades | Trimestral |
| **Feedback de pares e de interfaces** | Colaboração e comunicação | Semestral |

Registre a avaliação de cada competência com **evidências citadas** (casos e exercícios), e não impressões gerais.

## 5. Mapeamento a frameworks

| Framework | Uso na matriz |
|---|---|
| **NICE** (NIST SP 800-181 Rev. 1) | Tarefas, conhecimentos e habilidades por papel de trabalho |
| **ECSF (ENISA)** | Competências e conhecimentos dos perfis de resposta a incidentes, inteligência e forense |
| **MITRE ATT&CK** | Competência de detecção: conhecimento de táticas e técnicas relevantes ao ambiente |

Use os frameworks como **fonte de vocabulário e de completude**, adaptando o nível de detalhe à sua organização.

## 6. Análise de lacunas em DuckDB (dados sintéticos)

`competencias.csv` (fictício; níveis de 1 a 4):

```
pessoa,papel,competencia,nivel_atual,nivel_alvo
Ana,L1,SIEM e KQL,2,2
Ana,L1,Investigacao,1,2
Bruno,L1,SIEM e KQL,1,2
Bruno,L1,Fundamentos de identidade e nuvem,1,2
Carla,L2,Investigacao,3,3
Carla,L2,Resposta e contencao,2,3
Diego,L2,Fundamentos de identidade e nuvem,2,3
Diego,L2,SIEM e KQL,2,3
```

```sql
-- Lacuna média por competência (prioridade de treinamento coletivo)
SELECT competencia,
       count(*) AS avaliacoes,
       round(avg(nivel_alvo - nivel_atual), 2) AS lacuna_media,
       count(*) FILTER (WHERE nivel_atual < nivel_alvo) AS pessoas_com_lacuna
FROM read_csv_auto('competencias.csv')
GROUP BY competencia
ORDER BY lacuna_media DESC;

-- Lacunas individuais, para planos de desenvolvimento
SELECT pessoa, papel, competencia, nivel_atual, nivel_alvo, (nivel_alvo - nivel_atual) AS lacuna
FROM read_csv_auto('competencias.csv')
WHERE nivel_atual < nivel_alvo
ORDER BY lacuna DESC, pessoa;
```

A primeira consulta orienta **treinamentos coletivos** (por exemplo, identidade e nuvem); a segunda alimenta os **planos individuais**.

## 7. Cuidados na avaliação

| Cuidado | Descrição |
|---|---|
| Finalidade | A avaliação serve ao desenvolvimento; evite usar como única base de punição |
| Critérios transparentes | As pessoas conhecem a matriz e como são avaliadas |
| Consistência | Calibração entre avaliadores (revisões conjuntas) |
| Viés | Cuidado com impressões e com o efeito de proximidade |
| Privacidade | Dados de desempenho são dados pessoais: acesso restrito e retenção definida (LGPD) |

## 8. Exemplo prático: matriz para um SOC médio

| Item | Decisão |
|---|---|
| Domínios | 8 domínios e 28 competências, 4 níveis |
| Avaliação | Semestral, com evidências (revisão de casos e laboratório) |
| Resultado inicial | Lacunas maiores em identidade e nuvem (média 0,9), KQL (0,7) e investigação (0,6) |
| Ações | Trilha de identidade e nuvem para todos; laboratório quinzenal de KQL; pares de investigação entre L1 e L2 |
| Reavaliação | Após 6 meses, com meta de lacuna média abaixo de 0,3 |

## 9. Casos de uso corporativos

- Matriz publicada para todas as pessoas, ligada a planos de desenvolvimento.
- Critérios de contratação e de promoção derivados da matriz.
- Planejamento de treinamento por lacunas coletivas.

## 10. Normas e frameworks relevantes

- NIST SP 800-181 Rev. 1 (NICE); ENISA ECSF; MITRE ATT&CK; SOC-CMM (pessoas)
- ISO/IEC 27001:2022 (competência); LGPD (dados de desempenho)

## 11. Checklist operacional: competências

- [ ] Domínios e competências definidos, com níveis e comportamentos observáveis
- [ ] Nível esperado por papel documentado
- [ ] Avaliação por evidências, com calibração entre avaliadores
- [ ] Análise de lacunas coletivas e individuais, com planos
- [ ] Transparência com as pessoas e proteção dos dados de desempenho
- [ ] Reavaliação semestral e revisão anual da matriz

## 12. Referências

- NIST. SP 800-181 Rev. 1.
- ENISA. European Cybersecurity Skills Framework.
- Pastas 01, 02, 27 e 28 deste repositório.
