# Arquitetura de Referência de Tecnologia

> **Objetivo pedagógico:** apresentar as **camadas de tecnologia** de um SOC (fontes de dados, coleta, SIEM, detecção, orquestração, gestão de casos e inteligência), os **princípios de integração** e uma **verificação de cobertura de fontes** com consultas de exemplo.

> **Nota:** categorias de produtos e nomes comerciais mudam com frequência. A arquitetura descreve **capacidades**, e não produtos específicos.

## 1. Camadas da arquitetura

```mermaid
flowchart TD
    A["Fontes: endpoints, servidores, identidade, e-mail, rede, nuvem, aplicações e SaaS"] --> B["Coleta e normalização: agentes, coletores, APIs e fluxos de eventos"]
    B --> C["Armazenamento e análise: SIEM, data lake e consultas"]
    C --> D["Detecção: regras, análises de comportamento, inteligência e caça"]
    D --> E["Orquestração e automação: SOAR"]
    E --> F["Gestão de casos: triagem, investigação, evidências e comunicação"]
    F --> G["Resposta: EDR, firewall, identidade, nuvem e e-mail"]
    H["Inteligência de ameaças e contexto: inventário, vulnerabilidades e identidade"] --> D
    H --> E
    F --> I["Métricas e relatórios"]
```

## 2. Componentes e funções

| Componente | Função | Observações |
|---|---|---|
| **Fontes de telemetria** | Fornecem eventos de segurança | Prioridade por valor de detecção e criticidade (pasta 05) |
| **Coleta e normalização** | Transporte e padronização de eventos | Esquemas comuns (por exemplo, ECS ou OCSF) facilitam detecções portáveis |
| **SIEM** | Armazenamento, busca, correlação e alertas | Escala, retenção e custo por volume (pasta 06) |
| **Data lake de segurança** | Retenção longa e análise em larga escala | Complementa o SIEM em custos e em caça |
| **EDR e XDR** | Telemetria e resposta em endpoints e entre domínios | Fonte e ferramenta de resposta (pasta 21) |
| **NDR e análise de rede** | Detecção em tráfego de rede | Pasta 22 |
| **Plataformas de nuvem** | Registros de auditoria, de rede e de serviços; detecção nativa | Integração das ferramentas nativas ao SIEM |
| **SOAR** | Automação de enriquecimento e de resposta | Pasta 20 |
| **Gestão de casos e de incidentes** | Registro, fluxo de trabalho e evidências | Base de métricas e de auditoria |
| **Plataforma de inteligência de ameaças (TIP)** | Gestão e distribuição de indicadores | Pasta 18 |
| **Contexto (CMDB, identidade e vulnerabilidades)** | Enriquecimento de alertas | Sem contexto, a priorização é pobre |
| **Ferramentas de comunicação** | Canais de plantão, de crise e de notificação | Pasta 11 |

## 3. Princípios de integração

| Princípio | Descrição |
|---|---|
| **Arquitetura aberta e APIs** | Preferir produtos com APIs e formatos abertos, reduzindo dependências |
| **Normalização** | Esquemas comuns para facilitar regras e análises entre fontes |
| **Qualidade antes de volume** | Poucas fontes de alto valor, bem integradas, superam muitas fontes ruidosas |
| **Registro de tempo confiável** | Sincronização de relógios (NTP) e fusos documentados |
| **Alta disponibilidade e monitoramento da saúde** | Alertar quando as fontes ou o SIEM param de funcionar |
| **Segurança do próprio SOC** | Controle de acesso, MFA, segregação de funções e registro das ações dos analistas |
| **Retenção em camadas** | Dados quentes para detecção e frios para investigação e conformidade |
| **Privacidade** | Minimizar dados pessoais e controlar o acesso (LGPD) |
| **Custo previsível** | Governar o volume de ingestão por valor de detecção |

## 4. Prioridade de fontes por valor de detecção

| Prioridade | Fontes (exemplos) | Detecções habilitadas |
|---|---|---|
| **1 (essenciais)** | Identidade (autenticação e diretório), endpoints (EDR), registros de auditoria de nuvem, e-mail, firewall e DNS | Contas comprometidas, malware, abuso de nuvem e phishing |
| **2** | Servidores e aplicações críticas, proxies, VPN, WAF, bancos de dados e SaaS corporativos | Exploração, exfiltração e abuso de aplicações |
| **3** | Tráfego de rede completo, dispositivos de rede, IoT e OT, sistemas legados | Detecções avançadas e de movimentação lateral |

A cobertura é priorizada pela matriz de **ameaças relevantes** (por exemplo, com o MITRE ATT&CK) e pela **criticidade dos ativos**.

## 5. Verificação de cobertura com DuckDB (dados sintéticos)

`fontes_de_log.csv` (fictício):

```
fonte,categoria,criticidade,ingestao_ativa,ultima_coleta,volume_gb_dia
idp-corporativo,identidade,critica,sim,2026-12-05 09:55:00,12
edr-endpoints,endpoint,critica,sim,2026-12-05 09:58:00,85
auditoria-nuvem-prod,nuvem,critica,sim,2026-12-05 09:50:00,40
gateway-email,email,alta,sim,2026-12-04 22:10:00,6
waf-portal,aplicacao,alta,nao,2026-11-20 03:00:00,0
firewall-borda,rede,critica,sim,2026-12-05 09:59:00,120
```

```sql
-- Cobertura das fontes críticas e altas: ativas e atualizadas (coleta nas últimas 2 horas em relação a 2026-12-05 10:00)
SELECT criticidade,
       count(*) AS fontes,
       count(*) FILTER (WHERE ingestao_ativa = 'sim'
                        AND CAST(ultima_coleta AS TIMESTAMP) >= TIMESTAMP '2026-12-05 08:00:00') AS saudaveis,
       round(100.0 * count(*) FILTER (WHERE ingestao_ativa = 'sim'
                        AND CAST(ultima_coleta AS TIMESTAMP) >= TIMESTAMP '2026-12-05 08:00:00') / count(*), 1) AS cobertura_pct
FROM read_csv_auto('fontes_de_log.csv')
WHERE criticidade IN ('critica', 'alta')
GROUP BY criticidade
ORDER BY criticidade;

-- Fontes críticas ou altas sem coleta recente (para a fila de correção)
SELECT fonte, categoria, criticidade, ultima_coleta
FROM read_csv_auto('fontes_de_log.csv')
WHERE criticidade IN ('critica', 'alta')
  AND (ingestao_ativa = 'nao' OR CAST(ultima_coleta AS TIMESTAMP) < TIMESTAMP '2026-12-05 08:00:00')
ORDER BY criticidade, ultima_coleta;
```

## 6. Exemplo prático: arquitetura de um SOC em ambiente híbrido

| Camada | Escolhas |
|---|---|
| Fontes | Identidade corporativa, EDR em 4.800 endpoints, auditoria de duas nuvens, e-mail, firewall, DNS e WAF |
| Coleta | Coletores regionais e conectores nativos de nuvem; esquema comum de eventos |
| SIEM e data lake | SIEM com 90 dias de dados quentes e data lake com 13 meses |
| Detecção | Regras versionadas em repositório, mapeadas ao ATT&CK; detecções nativas das nuvens integradas |
| SOAR | Enriquecimento automático de indicadores e coleta de contexto; ações de contenção apenas com aprovação |
| Casos | Plataforma de gestão de casos integrada ao SIEM e ao SOAR |
| Métricas | Painéis automáticos de MTTA, MTTC e cobertura de fontes |

## 7. Casos de uso corporativos

- Desenho da arquitetura-alvo do SOC e roteiro de integração de fontes.
- Painel de saúde das fontes, com alertas de falhas de ingestão.
- Avaliação de ferramentas por requisitos de capacidade, e não por nomes comerciais.

## 8. Normas e frameworks relevantes

- NIST SP 800-92 (gestão de logs; confirmar a revisão vigente); NIST SP 800-53 Rev. 5 (AU, SI-4 e IR)
- CIS Controls v8 (controles 8, 13 e 17); MITRE ATT&CK e D3FEND; OCSF e Elastic Common Schema (esquemas de eventos)
- ISO/IEC 27001:2022 (8.15 e 8.16); LGPD (minimização e segurança)

## 9. Checklist operacional: arquitetura de tecnologia

- [ ] Camadas e componentes definidos por capacidade, com donos
- [ ] Fontes priorizadas por valor de detecção e criticidade, com inventário e painel de cobertura
- [ ] Normalização, sincronização de tempo e monitoramento da saúde das fontes
- [ ] Segurança do SOC: acessos, MFA, segregação e registro das ações
- [ ] Retenção em camadas e política de privacidade
- [ ] Integrações por APIs, com plano de contingência e de substituição
- [ ] Revisão semestral da arquitetura e do custo de ingestão

## 10. Referências

- NIST. SP 800-92; SP 800-53 Rev. 5.
- MITRE. ATT&CK e D3FEND.
- Pastas 05, 06, 20 a 22 deste repositório.
