# Caso 5: Incidente em Terceiro e Resposta Regulatória

> **Objetivo pedagógico:** analisar um incidente em que um **token de integração** (OAuth) de um **fornecedor de SaaS** foi comprometido, permitindo acesso indevido a dados do cliente, e discutir gestão de terceiros, controles complementares do usuário, detecção de uso anômalo de tokens, contratos e **comunicação a autoridades, clientes e parceiros**.

> **Caso fictício.** Organizações, números e eventos foram inventados para treinamento.

## 1. Resumo

A **Logística Meridiano** integrava uma plataforma de SaaS de gestão de documentos ao seu armazenamento em nuvem por meio de um **token de aplicação com amplos escopos de leitura**. O fornecedor sofreu um incidente e perdeu tokens de clientes. O atacante usou o token da Meridiano, a partir de IPs fora da lista de endereços do fornecedor, para ler contratos e documentos de clientes.

## 2. Contexto

| Item | Descrição |
|---|---|
| Fornecedor | SaaS de documentos, com relatório SOC 2 Tipo II avaliado há 18 meses |
| Integração | Token OAuth com escopo de leitura em todo o armazenamento corporativo, sem restrição de origem |
| Dados | Contratos, documentos fiscais e dados de clientes empresariais, inclusive dados pessoais de contatos |
| Contrato | Cláusula de notificação de incidentes em "prazo razoável"; sem direito de auditoria específico |

## 3. Linha do tempo

```mermaid
flowchart LR
    A["Semana 0: o fornecedor é comprometido e tokens de clientes são exfiltrados"] --> B["Semana 1: uso do token da Meridiano por IPs desconhecidos"]
    B --> C["Semana 1: leitura de 18 mil documentos"]
    C --> D["Semana 2: o fornecedor comunica o incidente de forma genérica"]
    D --> E["Dia seguinte: a Meridiano revoga o token e analisa o uso"]
    E --> F["Dias seguintes: notificações a clientes e à autoridade"]
```

| Marco | Observação |
|---|---|
| Detecção | Pelo comunicado do fornecedor, e não por controles próprios |
| Tempo entre o início do uso indevido e a revogação | Cerca de 9 dias |
| Escopo | Determinado pela análise de registros de acesso do armazenamento |

## 3.1 Mapeamento ATT&CK for Cloud

| Técnica | Aplicação |
|---|---|
| T1199 Relação de confiança | Acesso por integração confiável |
| T1528 Roubo de token de acesso de aplicação | Token exfiltrado do fornecedor |
| T1078.004 Contas de nuvem válidas | Uso do token |
| T1619 Descoberta de objetos de armazenamento | Enumeração |
| T1530 Dados de armazenamento em nuvem | Leitura de documentos |

## 4. Falhas e acertos de controle

| Controle | Estado | Pasta |
|---|---|---|
| Menor privilégio para integrações (escopos mínimos e por pasta) | **Ausente** | 06 |
| Restrição de origem do token (lista de IPs do fornecedor ou acesso por rede privada) | **Ausente** | 08 |
| Detecção de uso anômalo de tokens (origem, volume e horário) | **Ausente** | 13 |
| CUECs do relatório SOC 2 mapeados a controles próprios | **Ausente** | 29 |
| Reavaliação periódica do fornecedor e das integrações | **Ausente** (avaliação de 18 meses) | 11 e 29 |
| Registros de acesso ao armazenamento | **Funcionaram** (permitiram determinar o escopo) | 13 |
| Plano de resposta a incidentes de terceiros | **Funcionou parcialmente**: a revogação foi rápida após o aviso | 22 |
| Cláusulas contratuais de notificação e de cooperação | **Fracas** ("prazo razoável") | 11 |

## 5. Análise de dados sintéticos em DuckDB

`uso_token.csv` (fictício) e `ips_fornecedor.csv` (fictício):

```
horario,token_id,ip,volume_mb
2026-10-26 14:00:00,tok-meridiano,192.0.2.10,35
2026-10-26 14:30:00,tok-meridiano,192.0.2.10,40
2026-11-02 03:12:00,tok-meridiano,203.0.113.200,1900
2026-11-02 03:40:00,tok-meridiano,203.0.113.200,2300
```

```
ip
192.0.2.10
192.0.2.11
```

```sql
-- Uso do token por IPs que NÃO constam na lista do fornecedor (anti-junção)
SELECT u.token_id, u.ip, count(*) AS acessos, sum(u.volume_mb) AS volume_mb,
       min(u.horario) AS primeiro, max(u.horario) AS ultimo
FROM read_csv_auto('uso_token.csv') AS u
LEFT JOIN read_csv_auto('ips_fornecedor.csv') AS f ON u.ip = f.ip
WHERE f.ip IS NULL
GROUP BY u.token_id, u.ip
ORDER BY volume_mb DESC;
```

O volume incomum (de dezenas de MB para milhares) a partir de IP novo é o tipo de padrão que um **alerta de uso anômalo de token** detectaria em minutos.

## 6. Resposta e comunicação

| Etapa | Ações |
|---|---|
| Contenção | Revogação do token e de todos os tokens e segredos de integrações do fornecedor; reemissão com escopo mínimo e restrição de origem |
| Escopo | Análise dos registros de acesso do armazenamento: 18 mil documentos lidos, incluindo contratos de 140 clientes |
| Avaliação jurídica | Existência de dados pessoais (contatos), segredos comerciais e obrigações contratuais de confidencialidade |
| Comunicação a clientes | Notificação aos clientes afetados, com descrição, medidas e contatos, dentro dos prazos contratuais |
| Comunicação à autoridade | Avaliação da necessidade e do prazo para dados pessoais (confirmar o regramento vigente) e comunicação a reguladores setoriais, se aplicável |
| Comunicação ao fornecedor | Solicitação formal de relatório do incidente, evidências, linha do tempo e plano de correção |
| Seguros e parceiros | Notificação ao seguro cibernético e a parceiros conforme os contratos |

## 7. Impacto (fictício)

| Dimensão | Valor |
|---|---|
| Documentos lidos | 18.000 |
| Clientes empresariais afetados | 140 |
| Custos (análise, comunicação, jurídico e reforço de controles) | R$ 1,2 milhão |
| Relacionamento | Renegociação de contratos e auditorias de clientes |

## 8. Causas raiz

| Porquê | Resposta |
|---|---|
| Por que o token era útil ao atacante? | Escopo amplo e sem restrição de origem |
| Por que o escopo era amplo? | A integração foi configurada para "funcionar", sem revisão de privilégios |
| Por que a empresa não detectou o uso? | Ausência de monitoramento de tokens e de integrações |
| Por que a avaliação do fornecedor não evitou o incidente? | Era pontual e não mapeou os CUECs nem as integrações |
| Por que a notificação foi lenta? | O contrato não definia prazos nem cooperação específicos |

**Causa raiz:** **governança deficiente de terceiros e de integrações**: privilégios amplos, falta de monitoramento e contratos fracos.

## 9. Ações corretivas

| Ação | Pasta | Indicador |
|---|---|---|
| Inventário de integrações e tokens, com escopo mínimo, dono, validade e restrição de origem | 06 e 08 | Integrações com escopo mínimo = 100% |
| Detecção de uso anômalo de tokens e de integrações (origem, volume e horário) | 13 | DET-003 = 100% |
| Reavaliação de fornecedores críticos, com mapeamento e teste dos CUECs | 11 e 29 | CNF-008 = 100% |
| Cláusulas de notificação (prazo definido), cooperação, direito de auditoria, localização e saída | 11 | Contratos críticos revisados |
| Playbook de incidente em terceiro (revogar, escopo, comunicar e exigir evidências) e exercício | 22 | MTTC dentro da meta |
| Acompanhamento periódico de alertas de incidentes de fornecedores | 11 | Alertas tratados no prazo |

## 10. Lições

- **Integrações** são identidades: aplique privilégio mínimo, restrição de origem, validade curta e monitoramento.
- A confiança em **relatórios de terceiros** exige o mapeamento e o teste dos **CUECs**, e reavaliações periódicas.
- **Contratos** devem definir prazos de notificação, cooperação e evidências.
- A **detecção própria** reduz a dependência do aviso do fornecedor.

## 11. Perguntas para discussão

1. Que escopos e restrições teriam limitado o dano do token roubado?
2. Como a empresa poderia ter detectado o uso anômalo sem aviso do fornecedor?
3. Que cláusulas contratuais você exigiria de fornecedores críticos de SaaS?
4. Como decidir o que comunicar, a quem e quando, com informações incompletas do fornecedor?
5. Como organizar a reavaliação contínua de fornecedores e de integrações?

## 12. Normas e frameworks relevantes

- MITRE ATT&CK for Cloud; ISO/IEC 27036 (relações com fornecedores); NIST SP 800-161; NIST SP 800-61 Rev. 3
- AICPA SOC 2 (CUECs); CSA CCM v4 (STA); LGPD (arts. 46 a 48); Resolução CMN 4.893/2021 (quando aplicável); pastas 06, 08, 11, 13, 22 e 29 deste repositório
