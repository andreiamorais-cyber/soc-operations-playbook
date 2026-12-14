# Comunicação, Canais e Registro

> **Objetivo pedagógico:** padronizar a **comunicação interna do SOC** (canais, convenções e modelos de mensagem), o **uso de canais de crise**, o **registro** de decisões e eventos, e o **uso do TLP** no compartilhamento de informações.

## 1. Canais e finalidades

| Canal | Finalidade | Regras |
|---|---|---|
| **Sistema de casos (Sentinel e plataforma de gestão)** | Fonte da verdade dos casos: ações, evidências, decisões | Toda decisão relevante é registrada aqui |
| **Canal de operação do SOC** (mensageria) | Coordenação diária, avisos e perguntas rápidas | Convenções de etiqueta de severidade; sem dados sensíveis |
| **Canal de incidentes (sala de crise)** | Coordenação de incidentes de alta severidade | Criado por incidente, com participantes definidos e registro |
| **Telefone e plantão** | Acionamento urgente de TI, identidade, nuvem, jurídico e liderança | Lista de contatos atualizada e testada |
| **E-mail** | Comunicação formal e relatórios | Classificação da informação e TLP |
| **Canal alternativo** | Continuidade quando o principal falha | Independente da infraestrutura possivelmente comprometida |
| **Painéis e relatórios** | Visibilidade para gestores | Atualização periódica |

## 2. Convenções de mensagem

| Convenção | Exemplo |
|---|---|
| **Prefixo de severidade** | `[ALTA] #48210` |
| **Tipo de mensagem** | `[ATUALIZAÇÃO]`, `[PEDIDO]`, `[DECISÃO]` e `[PASSAGEM]` |
| **Uma mensagem, um assunto** | Evitar misturar casos |
| **Fato, hipótese e ação** | Separar o que se sabe, o que se acredita e o que será feito |
| **Hora e fuso** | Horário completo; informe o fuso quando houver equipes em fusos diferentes |
| **Nomear o responsável** | "Bruno assume a revisão dos acessos até 08:30" |
| **Sem informações sensíveis em canais amplos** | Referenciar o caso em vez de colar dados pessoais ou credenciais |
| **Linguagem objetiva** | Frases curtas, sem ambiguidade |

## 3. Modelos de mensagem

### 3.1 Atualização de incidente

| Campo | Conteúdo |
|---|---|
| Incidente e severidade | #48210, alta |
| Horário e autor | 07:45, Bruno |
| Situação | Conta financeira contida; sessões revogadas |
| O que sabemos | Regra de caixa de entrada criada às 05:38 por sessão de IP novo |
| O que não sabemos | Se houve envio de mensagens a terceiros |
| Ações em andamento | Verificação de itens enviados e de acessos a arquivos |
| Próxima atualização | 08:30 |

### 3.2 Pedido a outra equipe

| Campo | Conteúdo |
|---|---|
| Pedido | Desabilitar a conta `usuario.exemplo` e revogar tokens |
| Motivo | Comprometimento confirmado (#48210) |
| Prazo | Em até 30 minutos, conforme o OLA |
| Aprovação | Gestor de plantão (registrada) |
| Contato do SOC | Líder de turno, ramal de plantão |
| Confirmação esperada | Resposta com horário de execução |

### 3.3 Comunicação à liderança (incidente grave)

| Campo | Conteúdo |
|---|---|
| Resumo em uma frase | Conta de executivo financeiro comprometida, contida em 15 minutos |
| Impacto | Sem indício de transferência financeira; verificação em andamento |
| Ações | Contenção, revisão de acessos, bloqueio de indicadores |
| Decisões necessárias | Autorizar a comunicação a clientes, se aplicável |
| Próxima atualização | Em 2 horas |

## 4. Registro e evidências

| Tema | Prática |
|---|---|
| **Registro no momento da ação** | Comentários curtos, com hora, autor e resultado |
| **Linha do tempo do incidente** | Eventos relevantes em ordem, com fontes |
| **Decisões e justificativas** | Quem decidiu, com que informação e por quê |
| **Evidências** | Referências a registros e consultas; preservação conforme a pasta 26 |
| **Dados pessoais** | Minimizar; referenciar identificadores em vez de colar conteúdo |
| **Retenção** | Conforme a política e a legislação |
| **Acesso** | Restrito a quem precisa; trilha de auditoria |

## 5. Uso do Traffic Light Protocol (TLP)

O **TLP** (versão 2.0, do FIRST) define como uma informação pode ser compartilhada.

| Marcação | Significado resumido |
|---|---|
| **TLP:RED** | Apenas os destinatários nomeados, sem compartilhamento adicional |
| **TLP:AMBER+STRICT** | Somente dentro da organização do destinatário |
| **TLP:AMBER** | Organização do destinatário e clientes, conforme a necessidade de conhecer |
| **TLP:GREEN** | Comunidade (pares e parceiros), não publicamente |
| **TLP:CLEAR** | Sem restrição de divulgação |

Marque **relatórios de incidentes e de inteligência** com o TLP adequado, e respeite as marcações recebidas (pasta 19). Confirme a versão vigente do protocolo.

## 6. Comunicação com interessados

| Público | O que comunicar | Responsável |
|---|---|---|
| **Equipe do SOC** | Situação, funções e prioridades | Líder de turno |
| **TI e plataformas** | Pedidos de ação e contexto técnico | Líder de incidente |
| **Gestores das áreas afetadas** | Impacto e ações; sem detalhes técnicos excessivos | Líder de incidente ou gestor do SOC |
| **Executivos** | Resumo, impacto e decisões | Gerente de incidente e CISO |
| **Jurídico e privacidade** | Fatos, evidências e prazos | Líder de incidente |
| **Autoridades, clientes e imprensa** | Apenas por canais autorizados | Jurídico e comunicação |

Ações de comunicação externa nunca são tomadas pelo SOC sem a aprovação do jurídico e da comunicação (matriz de autoridade, pasta 02).

## 7. Exemplo prático: sala de crise de um incidente alto

| Item | Prática |
|---|---|
| Criação | O líder de incidente cria o canal `inc-48210` e convida SOC, identidade e financeiro |
| Fixação | Mensagem fixada com resumo, linha do tempo, donos e próxima atualização |
| Cadência | Atualizações a cada 30 minutos; decisões marcadas com `[DECISÃO]` |
| Registro | Resumo copiado para o caso do Sentinel a cada atualização relevante |
| Encerramento | Canal arquivado após a revisão; links e lições anexados ao caso |

## 8. Casos de uso corporativos

- Guia de comunicação do SOC, com convenções e modelos.
- Lista de contatos e canal alternativo testados trimestralmente.
- Treinamento sobre TLP e sobre comunicação em incidentes.

## 9. Normas e frameworks relevantes

- FIRST: Traffic Light Protocol 2.0 e CSIRT Services Framework; NIST SP 800-61 Rev. 3
- ISO/IEC 27035; ISO/IEC 27002:2022 (5.26, 5.27 e 5.28)
- LGPD (minimização e comunicação de incidentes)

## 10. Checklist operacional: comunicação e registro

- [ ] Canais definidos para cada finalidade, com canal alternativo
- [ ] Convenções e modelos de mensagem padronizados
- [ ] Registro das decisões e da linha do tempo no sistema de casos
- [ ] Uso do TLP em relatórios e em compartilhamentos
- [ ] Matriz de comunicação com interessados e limites de comunicação externa
- [ ] Lista de contatos testada
- [ ] Treinamento periódico

## 11. Referências

- FIRST. Traffic Light Protocol; CSIRT Services Framework.
- NIST. SP 800-61 Rev. 3.
- Pastas 02, 12 e 19 deste repositório.
