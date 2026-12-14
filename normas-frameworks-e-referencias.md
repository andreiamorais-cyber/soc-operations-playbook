# Normas, Frameworks e Referências

> **Objetivo pedagógico:** apresentar as **normas, frameworks e modelos** que orientam a operação de um SOC, explicar **como usá-los** (e como não usá-los) e relacioná-los às pastas deste repositório.

> **Nota:** versões, datas e requisitos mudam. **Confirme as versões vigentes** nas fontes primárias antes de citar ou de exigir conformidade.

## 1. Frameworks de gestão de segurança e de incidentes

| Referência | Contribuição para o SOC | Uso prático |
|---|---|---|
| **NIST Cybersecurity Framework 2.0** | Funções Govern, Identify, Protect, Detect, Respond e Recover; perfis e níveis | Estrutura de metas e de métricas; alinhamento com o negócio |
| **NIST SP 800-61 Rev. 3** | Recomendações de resposta a incidentes alinhadas ao CSF 2.0 | Estrutura de processos e de playbooks de incidentes |
| **NIST SP 800-53 Rev. 5** | Catálogo de controles (famílias IR, AU, SI e outras) | Mapeamento de controles do SOC e de auditoria |
| **ISO/IEC 27001:2022** | Requisitos de sistema de gestão da segurança da informação | Certificação e governança; controles de registro e de monitoramento |
| **ISO/IEC 27035** (partes 1 e 2) | Gestão de incidentes de segurança da informação | Processo de gestão de incidentes |
| **ISO/IEC 27002:2022** | Controles de segurança (por exemplo, 5.24 a 5.28, 8.15 e 8.16) | Orientação de implementação |
| **CIS Controls v8** | Salvaguardas priorizadas | Priorização por grupos de implementação; controles 8, 13 e 17 |

## 2. Referências específicas de SOC e de CSIRT

| Referência | Contribuição | Uso prático |
|---|---|---|
| **MITRE: 11 Strategies of a World-Class Cybersecurity Operations Center** | Estratégias de organização e de operação de SOCs | Guia de desenho e de maturidade |
| **FIRST CSIRT Services Framework** | Áreas de serviço e funções de equipes de resposta | Catálogo de serviços e de capacidades |
| **FIRST Traffic Light Protocol (TLP)** | Classificação de compartilhamento de informações (versão 2.0) | Comunicação de incidentes e de inteligência |
| **SOC-CMM** | Modelo de capacidade e de maturidade de SOC (domínios de negócio, pessoas, processos, tecnologia e serviços) | Autoavaliação e plano de evolução |
| **Publicações de equipes e comunidades** (por exemplo, SANS e ENISA) | Práticas e orientações | Complemento ao projeto |

## 3. Detecção e comportamento de adversários

| Referência | Contribuição | Uso prático |
|---|---|---|
| **MITRE ATT&CK** (Enterprise, Cloud, Mobile e ICS) | Base de conhecimento de táticas, técnicas e procedimentos | Mapeamento e priorização de detecções; cobertura |
| **MITRE D3FEND** | Técnicas defensivas | Relacionar controles a técnicas de ataque |
| **MITRE CAR** (Cyber Analytics Repository) | Exemplos de análises de detecção | Inspiração para casos de uso |
| **Sigma** | Formato aberto de regras de detecção | Detecções portáveis entre SIEMs |
| **Esquemas de eventos** (OCSF e Elastic Common Schema) | Padronização de campos | Detecções reutilizáveis |
| **Cyber Kill Chain** e **Diamond Model** | Modelos de análise de intrusão | Narrativa e correlação |

## 4. Regulação e conformidade (contexto brasileiro)

| Referência | Relação com o SOC | Observação |
|---|---|---|
| **LGPD (Lei 13.709/2018)** | Segurança, comunicação de incidentes e minimização de dados | Confirmar a regulamentação da ANPD vigente (por exemplo, prazos de comunicação) |
| **Resolução CMN 4.893/2021 e Resolução BCB 85/2021** | Política de segurança cibernética, monitoramento e comunicação de incidentes relevantes em instituições reguladas | Confirmar os textos vigentes |
| **Susep 638/2021** | Segurança cibernética no setor de seguros | Confirmar o texto vigente |
| **Marco Civil da Internet** | Guarda de registros | Aplicar conforme o caso |
| **PCI DSS v4.0.1** | Monitoramento, registros e resposta a incidentes em ambientes de cartão | Confirmar a versão vigente |

## 5. Como usar (e como não usar) as referências

| Boas práticas | Armadilhas |
|---|---|
| Usar as referências para **estruturar e justificar** decisões | Tratar frameworks como lista de verificação cega |
| Mapear controles e processos às referências **depois** de definir o que o negócio precisa | Adotar um framework sem considerar o contexto |
| Combinar referências complementares (por exemplo, NIST para processos e ATT&CK para detecções) | Duplicar esforços por usar muitos frameworks sem integrá-los |
| Atualizar o mapeamento quando as versões mudarem | Citar versões desatualizadas |
| Documentar exceções e decisões de aplicabilidade | Declarar conformidade sem evidências |

## 6. Mapa: referências e pastas do repositório

| Tema | Referências principais | Pastas |
|---|---|---|
| Modelo operacional e serviços | FIRST CSIRT Services Framework; 11 Strategies; SOC-CMM | 01 a 04 |
| Telemetria e SIEM | NIST SP 800-92; CIS Controls (8); ISO/IEC 27002 (8.15) | 05 e 06 |
| Detecção | MITRE ATT&CK e D3FEND; Sigma; MITRE CAR | 07 e 08 |
| Triagem e resposta | NIST SP 800-61 Rev. 3; ISO/IEC 27035; TLP | 09 a 17 |
| Inteligência e caça | ATT&CK; TLP; STIX e TAXII | 18 e 19 |
| Automação | NIST SP 800-61 Rev. 3; boas práticas de SOAR | 20 |
| Métricas e melhoria | NIST CSF 2.0; ISO/IEC 27004; SOC-CMM | 26 e 27 |

## 7. Exemplo prático: usando duas referências em conjunto

| Necessidade | Uso |
|---|---|
| Planejar o programa de detecção | Definir as **ameaças prioritárias** (cenários de negócio) e mapear **técnicas do ATT&CK** relevantes; verificar a cobertura por regra |
| Estruturar a resposta | Usar o **NIST SP 800-61 Rev. 3** como estrutura dos playbooks e o **TLP** para comunicação |
| Avaliar a maturidade | Aplicar o **SOC-CMM** como autoavaliação anual e reportar as lacunas ao comitê |

## 8. Casos de uso corporativos

- Matriz de mapeamento entre políticas do SOC e controles de normas (para auditorias e certificações).
- Revisão anual do conjunto de referências e das versões adotadas.
- Material de treinamento com as referências essenciais para novos analistas.

## 9. Checklist operacional: referências

- [ ] Conjunto de referências escolhido e justificado, com versões registradas
- [ ] Mapeamento entre processos do SOC e controles ou requisitos aplicáveis
- [ ] Referências regulatórias confirmadas com o jurídico e a conformidade
- [ ] Responsável por acompanhar mudanças de versões e de requisitos
- [ ] Uso do ATT&CK e de formatos abertos (Sigma e esquemas) nas detecções
- [ ] Revisão anual do mapeamento

## 10. Referências

- NIST. Cybersecurity Framework 2.0; SP 800-61 Rev. 3; SP 800-53 Rev. 5; SP 800-92.
- MITRE. ATT&CK, D3FEND e CAR; 11 Strategies of a World-Class Cybersecurity Operations Center.
- FIRST. CSIRT Services Framework; Traffic Light Protocol.
- ISO/IEC. ISO/IEC 27001:2022; 27002:2022; 27035.
- SOC-CMM.
