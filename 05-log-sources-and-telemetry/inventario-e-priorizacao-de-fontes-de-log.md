# Inventário e Priorização de Fontes de Log

> **Objetivo pedagógico:** construir o **inventário de fontes de log**, definir critérios de **valor de detecção** e de **criticidade**, priorizar a integração com um **modelo de pontuação** e acompanhar o estado das fontes com consultas em KQL e DuckDB.

> **Nota:** nomes de tabelas e de conectores do Microsoft Sentinel mudam. **Confirme na documentação vigente.**

## 1. Por que inventariar

O SOC só detecta o que consegue ver. O inventário responde: **que fontes existem, quais estão integradas, em que qualidade, a que custo e com que dono**. Sem ele, os percentuais de cobertura são inventados.

## 2. Campos do inventário

| Campo | Descrição |
|---|---|
| Fonte e categoria | Identidade, endpoint, e-mail, rede, nuvem, aplicação ou SaaS |
| Dono técnico | Equipe responsável pela fonte e contato |
| Criticidade do ativo | Importância para o negócio (por exemplo, 1 a 5) |
| Valor de detecção | Quanto a fonte contribui para detectar ameaças priorizadas (1 a 5) |
| Método de coleta | Conector nativo, agente, encaminhador, API ou arquivo |
| Tabela ou destino | Onde os dados chegam no SIEM |
| Volume | GB por dia (média e pico) |
| Retenção e camada | Dias e camada de armazenamento (arquivo 4) |
| Estado | Planejada, em integração, ativa ou com falha |
| Última coleta | Data e hora do último evento recebido |
| Detecções dependentes | Regras e casos de uso que usam a fonte |
| Dados pessoais | Presença e tratamento (LGPD) |

## 3. Critérios de valor de detecção

| Critério | Pergunta |
|---|---|
| **Cobertura de técnicas** | Quantas técnicas do ATT&CK priorizadas a fonte permite detectar? |
| **Fidelidade** | Os eventos são precisos, completos e com campos úteis (usuário, host, IP e processo)? |
| **Relevância para ameaças atuais** | A fonte cobre vetores comuns (credenciais, e-mail, nuvem e endpoint)? |
| **Capacidade de investigação** | Ajuda a responder "o que aconteceu?" depois do alerta? |
| **Unicidade** | Fornece visibilidade que outras fontes não oferecem? |
| **Facilidade de integração** | Conector nativo e esquema estável? |

## 4. Modelo de priorização

```
pontuacao = 2 x criticidade_do_ativo + 3 x valor_de_deteccao
```

Ordene as fontes por pontuação e, em empates, pelo **menor volume**. Fontes de **pontuação alta e custo baixo** entram primeiro; as de **valor baixo e volume alto** são filtradas ou enviadas a camadas econômicas (arquivo 4).

### Cálculo em DuckDB (dados sintéticos)

`fontes_candidatas.csv` (fictício):

```
fonte,categoria,criticidade_ativo,valor_deteccao,volume_gb_dia,estado
Entra ID entradas interativas,identidade,5,5,6,ativa
Entra ID entradas nao interativas,identidade,5,5,28,planejada
EDR telemetria de dispositivos,endpoint,5,5,85,ativa
CloudTrail contas de producao,nuvem,5,5,40,parcial
Gateway de e-mail,email,4,4,6,ativa
Firewall de borda trafego permitido,rede,4,2,310,ativa
DNS recursivo,rede,4,4,22,planejada
Logs de depuracao de aplicacao,aplicacao,2,1,150,ativa
```

```sql
-- Prioridade de integração e sinalização de custo-benefício
SELECT fonte, categoria, estado, volume_gb_dia,
       2 * criticidade_ativo + 3 * valor_deteccao AS pontuacao,
       round(volume_gb_dia / (2 * criticidade_ativo + 3 * valor_deteccao), 1) AS gb_por_ponto,
       CASE WHEN valor_deteccao <= 2 AND volume_gb_dia > 100 THEN 'filtrar ou camada economica'
            WHEN estado IN ('planejada', 'parcial') AND valor_deteccao >= 4 THEN 'integrar com prioridade'
            ELSE 'manter' END AS acao_sugerida
FROM read_csv_auto('fontes_candidatas.csv')
ORDER BY pontuacao DESC, volume_gb_dia ASC;
```

O resultado mostra, por exemplo, que as entradas não interativas do Entra ID (alto valor) e o DNS devem ser integrados com prioridade, enquanto os logs de depuração (valor baixo e volume alto) devem ser filtrados.

## 5. Consultas de inventário no Sentinel (KQL)

```kusto
// Tabelas que receberam dados nas últimas 24 horas, com volume e último evento
Usage
| where TimeGenerated > ago(1d)
| summarize VolumeMB = round(sum(Quantity), 1), UltimoRegistro = max(TimeGenerated) by DataType
| order by VolumeMB desc
```

```kusto
// Fontes esperadas versus recebidas: lista de tabelas esperadas contra as que enviaram dados em 24 horas
let Esperadas = datatable(Tabela: string)
[
    "SigninLogs", "AADNonInteractiveUserSignInLogs", "AuditLogs", "OfficeActivity",
    "AzureActivity", "AWSCloudTrail", "DeviceProcessEvents", "EmailEvents", "CommonSecurityLog"
];
let Recebidas = Usage
    | where TimeGenerated > ago(1d)
    | summarize by Tabela = DataType;
Esperadas
| join kind=leftanti Recebidas on Tabela
```

O resultado lista as tabelas **esperadas que não receberam dados**: cada uma é um item para a fila de correção. Ajuste a lista ao seu ambiente (por exemplo, `AWSCloudTrail` só existe se houver o conector).

## 6. Estados de uma fonte

| Estado | Descrição | Ação |
|---|---|---|
| **Planejada** | Aprovada, ainda não integrada | Cronograma e dono |
| **Em integração** | Conector em configuração ou em teste | Validação de campos e de volume |
| **Ativa e saudável** | Dados chegando dentro dos limites | Monitoramento contínuo |
| **Degradada** | Atraso, perda parcial ou campos ausentes | Incidente operacional |
| **Com falha** | Sem dados | Incidente operacional e janela cega registrada |
| **Descontinuada** | Retirada com justificativa | Atualizar cobertura e detecções dependentes |

## 7. Exemplo prático: priorização para um SOC médio

| Item | Decisão |
|---|---|
| Situação | 14 fontes candidatas e orçamento de ingestão limitado |
| Resultado | Integrar primeiro entradas não interativas do Entra ID, CloudTrail das contas restantes e DNS; filtrar depuração de aplicações; enviar tráfego permitido do firewall para camada econômica |
| Efeito esperado | Cobertura das fontes críticas de 71% para 100% com aumento de custo menor que o de duas fontes de baixo valor combinadas |

## 8. Casos de uso corporativos

- Inventário vivo, atualizado pela equipe de telemetria e revisado trimestralmente.
- Processo de solicitação de novas fontes com critérios de valor e de custo.
- Painel de saúde das fontes com alertas de ausência de dados.

## 9. Normas e frameworks relevantes

- NIST SP 800-92 (gestão de logs); NIST SP 800-53 Rev. 5 (AU-2, AU-3, AU-6, AU-12 e SI-4); CIS Controls v8 (controle 8)
- ISO/IEC 27002:2022 (8.15 e 8.16); MITRE ATT&CK (fontes de dados e estratégias de detecção)
- LGPD (minimização na coleta de dados pessoais)

## 10. Checklist operacional: inventário e priorização

- [ ] Inventário de fontes com dono, criticidade, valor, método, volume, retenção, estado e última coleta
- [ ] Critérios de valor de detecção e modelo de pontuação aprovados
- [ ] Priorização documentada, com custo-benefício e decisões de filtragem
- [ ] Consulta de fontes esperadas versus recebidas executada diariamente
- [ ] Estados das fontes definidos e tratados como incidentes operacionais quando degradadas
- [ ] Revisão trimestral do inventário

## 11. Referências

- NIST. SP 800-92; SP 800-53 Rev. 5.
- MITRE. ATT&CK.
- Pastas 01, 02, 06 e 09 deste repositório.
