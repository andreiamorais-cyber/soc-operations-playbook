# Cobertura ATT&CK e Lacunas de Visibilidade

> **Objetivo pedagógico:** ligar **técnicas do MITRE ATT&CK** às **fontes de dados** necessárias, medir **cobertura de visibilidade** (dados) e **cobertura de detecção** (regras), identificar **lacunas e pontos cegos**, priorizar as correções e **validar** a visibilidade.

> **Nota:** o ATT&CK evolui e o modelo de fontes de dados e de estratégias de detecção muda entre versões. **Confirme o modelo e os identificadores vigentes.**

## 1. Visibilidade versus detecção

| Conceito | Pergunta | Exemplo |
|---|---|---|
| **Visibilidade** | Temos os dados necessários para observar a técnica? | Logs de entradas não interativas para detectar uso de tokens |
| **Detecção** | Temos uma regra que usa esses dados e é eficaz? | Regra de reutilização de token por IPs distintos |
| **Validação** | A detecção dispara de fato quando a técnica é executada? | Teste com simulação (pasta 25) |

Há quatro situações: **sem dados** (ponto cego), **dados sem regra** (oportunidade imediata), **regra sem validação** (confiança incerta) e **regra validada** (cobertura real).

## 2. Matriz técnica, fonte e estado

`tecnicas_prioritarias.csv` (fictício):

```
tecnica_id,tecnica,tatica,fonte_necessaria,tabela,ingestao_ativa,regra_ativa,validada
T1078.004,Contas de nuvem validas,Acesso inicial,Entradas e auditoria do Entra ID,SigninLogs,sim,sim,sim
T1528,Roubo de token de acesso de aplicacao,Acesso a credenciais,Entradas nao interativas,AADNonInteractiveUserSignInLogs,nao,nao,nao
T1114.003,Regras de encaminhamento de e-mail,Coleta,Atividade do Microsoft 365,OfficeActivity,sim,sim,nao
T1098.001,Credenciais adicionais de nuvem,Persistencia,Auditoria de nuvem,AWSCloudTrail,parcial,nao,nao
T1562.008,Desabilitar ou modificar logs de nuvem,Evasao de defesas,Auditoria de nuvem,AzureActivity,sim,sim,sim
T1071.004,Protocolo de camada de aplicacao: DNS,Comando e controle,Consultas DNS,DnsEvents,nao,nao,nao
T1059.001,PowerShell,Execucao,Criacao de processos,DeviceProcessEvents,sim,sim,nao
T1567,Exfiltracao por servico web,Exfiltracao,Proxy e firewall,CommonSecurityLog,sim,nao,nao
```

```sql
-- Estado de cobertura por técnica
SELECT tecnica_id, tecnica, tatica, tabela,
       CASE WHEN ingestao_ativa = 'nao' THEN '1 ponto cego (sem dados)'
            WHEN ingestao_ativa = 'parcial' THEN '2 dados parciais'
            WHEN regra_ativa = 'nao' THEN '3 dados sem regra'
            WHEN validada = 'nao' THEN '4 regra sem validacao'
            ELSE '5 cobertura validada' END AS estado
FROM read_csv_auto('tecnicas_prioritarias.csv')
ORDER BY estado, tecnica_id;

-- Resumo por tática
SELECT tatica,
       count(*) AS tecnicas,
       count(*) FILTER (WHERE ingestao_ativa = 'sim') AS com_dados,
       count(*) FILTER (WHERE ingestao_ativa = 'sim' AND regra_ativa = 'sim') AS com_regra,
       count(*) FILTER (WHERE ingestao_ativa = 'sim' AND regra_ativa = 'sim' AND validada = 'sim') AS validadas
FROM read_csv_auto('tecnicas_prioritarias.csv')
GROUP BY tatica
ORDER BY tatica;
```

## 3. Priorização de técnicas

| Critério | Descrição |
|---|---|
| **Relevância para a organização** | Técnicas usadas por ameaças que visam o seu setor e a sua tecnologia |
| **Incidentes e achados anteriores** | Técnicas já observadas em incidentes, testes de intrusão e exercícios |
| **Impacto** | Técnicas que levam a danos graves (acesso a credenciais privilegiadas, destruição e exfiltração) |
| **Dependência de dados** | Técnicas cuja detecção exige fontes que já temos ou que são baratas de obter |
| **Inteligência de ameaças** | Campanhas ativas (pasta 19) |

Mantenha uma lista de **30 a 60 técnicas prioritárias**, e não "todas as técnicas": a cobertura total é impossível e o esforço deve seguir o risco.

## 4. Pontos cegos comuns

| Ponto cego | Consequência | Correção |
|---|---|---|
| **Contas de nuvem fora do inventário** | Ataques sem registro | Descoberta de contas pela organização e trilha organizacional (pasta 16) |
| **Entradas não interativas e entidades de serviço** | Roubo e reutilização de tokens e abuso de aplicações invisíveis | Habilitar as categorias nas configurações de diagnóstico |
| **Dispositivos não gerenciados** | Sem telemetria de endpoint | Inventário, agentes ou controles de rede e de identidade compensatórios |
| **Tráfego criptografado** | Perda de visibilidade de conteúdo | Metadados, DNS, SNI e inspeção quando permitida e legal |
| **SaaS sem integração** | Atividade administrativa sem registro | Conectores ou APIs de auditoria |
| **Servidores legados e OT** | Sem agentes | Coleta de rede e de Syslog; segmentação |
| **Logs desabilitados por padrão** | Acesso a dados invisível | Habilitar logs de dados (por exemplo, armazenamento, bancos e cofres de segredos) |
| **Retenção curta na origem** | Investigações sem histórico | Exportar para o SIEM e para o arquivo |
| **Ausência de dados percebida tarde** | Janela cega longa | Alertas de ausência de dados (arquivo 3) |

## 5. Como medir a cobertura

| Métrica | Fórmula |
|---|---|
| **Cobertura de visibilidade** | Técnicas prioritárias com dados ativos ÷ técnicas prioritárias |
| **Cobertura de detecção** | Técnicas com dados e regra ativa ÷ técnicas prioritárias |
| **Cobertura validada** | Técnicas com regra validada por teste ÷ técnicas prioritárias |
| **Idade da última validação** | Dias desde o último teste de cada regra crítica |
| **Pontos cegos críticos** | Técnicas críticas sem dados |

Use o **ATT&CK Navigator** (ou uma planilha) para visualizar a cobertura por tática, e publique o mapa no relatório trimestral.

## 6. Validação da visibilidade

| Método | Descrição |
|---|---|
| **Testes atômicos e simulações controladas** | Executar a técnica em ambiente autorizado e verificar se os eventos aparecem e se a regra dispara (pasta 25) |
| **Consultas de verificação de campos** | Confirmar que os campos necessários (usuário, IP, processo e linha de comando) estão presentes e corretos |
| **Revisão de incidentes reais** | Conferir se os dados necessários estavam disponíveis durante o incidente |
| **Exercícios de equipe roxa** | Medir cobertura e tempos de detecção |
| **Testes de regressão** | Após mudanças de coleta, reexecutar testes das detecções críticas |

Execute testes somente em ambientes e contas **autorizados**, com aprovação e janela definidas.

## 7. Exemplo prático: priorização de lacunas

| Lacuna | Esforço | Valor | Decisão |
|---|---|---|---|
| T1528 sem dados de entradas não interativas | Baixo (configurar diagnóstico) | Alto | Fazer agora |
| T1071.004 sem dados de DNS | Médio (coletar e normalizar) | Alto | Próximo trimestre |
| T1098.001 em AWS com 6 de 14 contas | Médio (trilha organizacional) | Alto | Fazer agora |
| T1567 sem regra, apesar de haver dados | Baixo (regra) | Médio | Próximo ciclo de engenharia de detecção |
| Dispositivos não gerenciados | Alto | Médio | Projeto com a TI |

## 8. Casos de uso corporativos

- Mapa de cobertura publicado trimestralmente (dados, regras e validação).
- Backlog de lacunas priorizado e acompanhado pelo comitê de ajuste de detecções.
- Revisão de cobertura após cada incidente relevante.

## 9. Normas e frameworks relevantes

- MITRE ATT&CK (táticas, técnicas, fontes de dados e estratégias de detecção); MITRE D3FEND; ATT&CK Navigator
- NIST SP 800-53 Rev. 5 (SI-4 e CA-8); CIS Controls v8 (controles 8 e 13)
- Pastas 08, 09 e 25 deste repositório

## 10. Checklist operacional: cobertura

- [ ] Lista de técnicas prioritárias com fonte necessária, tabela e estado
- [ ] Cobertura de visibilidade, de detecção e validada medida trimestralmente
- [ ] Pontos cegos críticos com plano de correção e dono
- [ ] Validação por testes autorizados e por revisão de incidentes
- [ ] Mapa de cobertura publicado e revisado
- [ ] Reavaliação após mudanças de coleta e de versão do ATT&CK

## 11. Referências

- MITRE. ATT&CK e ATT&CK Navigator.
- NIST. SP 800-53 Rev. 5.
- Pastas 08, 09 e 25 deste repositório.
