# Modelos, Métricas e Checklist

> **Objetivo pedagógico:** oferecer **modelos prontos** (solicitação de nova fonte, ficha de fonte, registro de decisão de filtragem, política de retenção e matriz de cobertura), definir as **métricas de telemetria** com consultas de exemplo e usar um **checklist** completo.

## 1. Modelo de solicitação de nova fonte de log

| Campo | Conteúdo |
|---|---|
| Solicitante e dono técnico | Nome, equipe e contato |
| Fonte e sistema | Nome, categoria e criticidade do ativo |
| Justificativa de segurança | Ameaças e técnicas que a fonte ajuda a detectar |
| Detecções previstas | Casos de uso e regras |
| Método de coleta | Conector, agente, encaminhador ou API |
| Volume estimado | GB por dia (média e pico) |
| Dados pessoais | Tipos de dados e avaliação de privacidade |
| Retenção e camada propostas | Dias e camada |
| Custo estimado | Mensal, com base nos preços do contrato |
| Prazo | Data pretendida |
| Aprovação | Gestor do SOC e encarregado (se houver dados pessoais) |

## 2. Modelo de ficha da fonte (inventário)

| Campo | Conteúdo |
|---|---|
| Identificador e nome | LOG-014, Entradas não interativas do Entra ID |
| Dono técnico e contato | Identidade, plantão |
| Categoria e criticidade | Identidade, 5 |
| Tabela de destino | `AADNonInteractiveUserSignInLogs` |
| Método de coleta | Configurações de diagnóstico do Entra ID |
| Volume médio e pico | 28 GB por dia; pico de 41 GB |
| Camada e retenção | Analítica por 90 dias; arquivo por 12 meses |
| Detecções dependentes | Reutilização de token; abuso de aplicações |
| Estado e última verificação | Ativa; verificada em 2026-12-08 |
| Filtros aplicados | Nenhum |
| Dados pessoais | Identificadores de usuário e IP |
| Revisão | Trimestral |

## 3. Modelo de registro de decisão de filtragem

| Campo | Conteúdo |
|---|---|
| Identificador e data | FIL-007, 2026-11-20 |
| Fonte e filtro | Firewall; descartar tráfego permitido para destinos internos conhecidos |
| Justificativa | Volume alto e sem uso em detecções |
| Risco avaliado | Perda de contexto de investigação para movimentação lateral interna |
| Mitigação | Fluxos de rede internos coletados por outra fonte; retenção econômica de 60 dias |
| Teste de impacto | Reexecução das regras de rede sobre 30 dias de dados: sem perda de alertas |
| Aprovação | Gestor do SOC e engenharia de detecção |
| Revisão | 90 dias |

## 4. Modelo de política de retenção

| Tipo de dado | Camada | Retenção | Base e finalidade | Acesso | Revisão |
|---|---|---|---|---|---|
| (preencher) | Analítica, econômica ou arquivo | Dias | Segurança, conformidade ou contrato | Funções autorizadas | Data |

## 5. Matriz de cobertura (por domínio)

| Domínio | Fonte | Prioridade | Estado | Cobertura (contas, hosts ou usuários) | Latência P95 | Detecções ligadas |
|---|---|---|---|---|---|---|
| (preencher) | (nome) | 1 a 3 | Ativa, degradada ou planejada | Percentual | Minutos | Número |

## 6. Métricas de telemetria

| Métrica | Definição | Meta ilustrativa |
|---|---|---|
| **Cobertura das fontes críticas** | Fontes críticas ativas e saudáveis ÷ fontes críticas esperadas | 100% |
| **Cobertura por entidade** | Contas, assinaturas, projetos e hosts com telemetria ÷ total no inventário | Acima de 98% |
| **Latência de ingestão (P95)** | Percentil 95 do tempo entre o evento e a ingestão, por fonte crítica | Abaixo de 15 minutos |
| **Tempo para perceber uma falha de fonte** | Do início da falha ao alerta operacional | Abaixo de 30 minutos |
| **Fontes com dono e ficha atualizada** | Fontes com ficha revisada nos últimos 90 dias ÷ fontes | 100% |
| **Cobertura de visibilidade ATT&CK** | Técnicas prioritárias com dados ativos ÷ técnicas prioritárias | Acima de 90% |
| **Cobertura de detecção validada** | Técnicas com regra validada ÷ técnicas prioritárias | Crescente |
| **Custo por fonte e por valor** | Custo mensal e pontuação de valor de detecção | Fontes de valor baixo e custo alto: decrescente |
| **Crescimento de ingestão** | Variação mensal do volume | Dentro do orçamento |
| **Tabelas com retenção e camada definidas** | Tabelas com política ÷ tabelas ativas | 100% |
| **Eventos de saúde com falha** | Falhas de conectores por semana | Decrescente |

### Painel de telemetria em DuckDB (dados sintéticos)

`saude_das_fontes.csv` (fictício):

```
fonte,critica,saudavel,latencia_p95_min,minutos_ate_alerta_de_falha
Entra ID entradas interativas,sim,sim,4,
Entra ID entradas nao interativas,sim,sim,6,
CloudTrail organizacional,sim,sim,7,
DNS recursivo,sim,nao,0,
Gateway de e-mail,sim,sim,12,
Firewall de borda,nao,sim,22,
```

```sql
-- Cobertura das fontes críticas e latência (P95) máxima entre as saudáveis
SELECT count(*) FILTER (WHERE critica = 'sim') AS criticas,
       count(*) FILTER (WHERE critica = 'sim' AND saudavel = 'sim') AS criticas_saudaveis,
       round(100.0 * count(*) FILTER (WHERE critica = 'sim' AND saudavel = 'sim')
             / count(*) FILTER (WHERE critica = 'sim'), 1) AS cobertura_criticas_pct,
       max(latencia_p95_min) FILTER (WHERE critica = 'sim' AND saudavel = 'sim') AS maior_latencia_p95_min
FROM read_csv_auto('saude_das_fontes.csv');
```

## 7. Checklist de telemetria

**Organização:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 7.1 Inventário e prioridade

- [ ] Inventário de fontes completo, com dono, criticidade, valor, método, volume, retenção e estado
- [ ] Modelo de priorização aprovado e backlog de integração ordenado por risco e custo
- [ ] Fontes esperadas listadas e verificação diária de ausência de dados

### 7.2 Coleta e qualidade

- [ ] Conectores nativos preferidos; método de coleta documentado
- [ ] Filtros na ingestão com justificativa, teste de impacto e revisão
- [ ] Normalização (ASIM) e níveis de eventos por função do ativo
- [ ] Alertas de latência, de ausência de dados, de falhas de conectores e de agentes

### 7.3 Retenção, custos e privacidade

- [ ] Camadas e retenções por tipo de dado, com base legal
- [ ] Revisão mensal de volume, custo e crescimento
- [ ] Privacidade, minimização e acesso por função e por tabela
- [ ] Residência de dados documentada

### 7.4 Cobertura

- [ ] Lista de técnicas prioritárias com estado de visibilidade, detecção e validação
- [ ] Pontos cegos críticos com plano e dono
- [ ] Validação por testes autorizados; revisão trimestral

## 8. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem ponto cego crítico, com plano e prazos |
| Não conforme | Fontes críticas sem dados ou sem monitoramento, contas de nuvem fora do inventário, ausência de alerta de ausência de dados ou de política de retenção; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 9. Normas e frameworks relevantes

- NIST SP 800-92; NIST SP 800-53 Rev. 5 (AU e SI-4); CIS Controls v8 (controle 8); ISO/IEC 27002:2022 (8.15 e 8.16)
- MITRE ATT&CK; ISO/IEC 27004 (medição); LGPD

## 10. Referências

- NIST. SP 800-92.
- MITRE. ATT&CK.
- Pastas 02, 06, 09 e 27 deste repositório.
