# Caso 3: Vulnerabilidade de Aplicação e Credenciais de Instância

> **Objetivo pedagógico:** analisar como uma **vulnerabilidade de aplicação (SSRF)** combinada com **metadados de instância desprotegidos** e um **papel com privilégio excessivo** levou à exfiltração de dados sensíveis, e discutir a defesa em profundidade entre aplicação, plataforma, identidade e dados.

> **Caso fictício.** Organizações, números e eventos foram inventados para treinamento. A análise é defensiva.

## 1. Resumo

A **Clínica Vida Integrada** mantinha um portal de pacientes em instâncias de computação na nuvem. Uma função de importação de imagens por URL aceitava destinos internos. Um atacante usou essa função para consultar o **serviço de metadados** da instância, obteve credenciais temporárias do papel associado e listou e copiou arquivos de um bucket com documentos de saúde.

## 2. Contexto

| Item | Descrição |
|---|---|
| Nuvem | AWS, com instâncias em sub-redes privadas atrás de um balanceador com WAF em modo de detecção |
| Dados | Exames, laudos e dados cadastrais de pacientes (dados pessoais sensíveis) |
| Instâncias | Serviço de metadados com a versão antiga habilitada; papel de instância com acesso amplo ao S3 |
| Desenvolvimento | Revisão de segurança de código limitada; sem teste de intrusão no último ano |

## 3. Linha do tempo

```mermaid
flowchart LR
    A["Semana 0: atacante identifica a função de importação por URL"] --> B["Dia 1: solicitação interna ao metadados e obtenção de credenciais temporárias"]
    B --> C["Dia 1: uso das credenciais a partir de IP externo para listar buckets"]
    C --> D["Dia 1 a 2: cópia de 41 mil arquivos"]
    D --> E["Dia 4: alerta de detecção de ameaças sobre uso de credenciais de instância fora da instância"]
    E --> F["Dia 4: revogação de sessões e correção da aplicação"]
```

| Marco | Observação |
|---|---|
| MTTD | Cerca de 70 horas (alerta de detecção de ameaças) |
| Contenção | Revogação das sessões do papel em 55 minutos após o alerta |
| Escopo | Determinado pelos eventos de dados da trilha de auditoria habilitados nos buckets de documentos clínicos |

## 3.1 Mapeamento ATT&CK for Cloud

| Técnica | Aplicação |
|---|---|
| T1190 Exploração de aplicação exposta | SSRF na função de importação |
| T1552.005 API de metadados de instância na nuvem | Obtenção de credenciais temporárias |
| T1078.004 Contas de nuvem válidas | Uso das credenciais fora da instância |
| T1619 Descoberta de objetos de armazenamento | Listagem de buckets e de objetos |
| T1530 Dados de armazenamento em nuvem | Cópia de arquivos |

## 4. Falhas e acertos de controle

| Controle | Estado | Pasta |
|---|---|---|
| Validação de destinos de URL e bloqueio de endereços internos na aplicação | **Ausente** | 21 |
| Proteção do serviço de metadados (tokens de sessão obrigatórios e limite de saltos) | **Ausente** | 18 e 25 |
| Papel de instância com privilégio mínimo (acesso a prefixos específicos) | **Ausente** | 06 |
| Condições de rede nas políticas de dados (acesso apenas pela rede privada e pela VPC) | **Ausente** | 08 e 25 |
| WAF em modo de bloqueio e regras para SSRF | **Parcial** (modo de detecção) | 08 |
| Eventos de dados da trilha de auditoria nos buckets de documentos | **Funcionou** (permitiu determinar o escopo) | 13 e 25 |
| Detecção de uso de credenciais de instância fora da instância | **Funcionou** (alerta, após 70 horas) | 13 e 25 |
| Resposta: revogação de sessões e preservação | **Funcionou** | 22 e 23 |

## 5. Análise de dados sintéticos em DuckDB

`chamadas_api.csv` (fictício):

```
horario,principal,tipo_principal,ip_origem,ip_da_instancia,evento
2026-11-02 10:00:00,papel-portal,instancia,10.0.3.15,10.0.3.15,GetObject
2026-11-02 10:05:00,papel-portal,instancia,10.0.3.15,10.0.3.15,PutObject
2026-11-02 21:14:00,papel-portal,instancia,203.0.113.88,10.0.3.15,ListBuckets
2026-11-02 21:20:00,papel-portal,instancia,203.0.113.88,10.0.3.15,GetObject
2026-11-02 21:21:00,papel-portal,instancia,203.0.113.88,10.0.3.15,GetObject
```

```sql
-- Chamadas feitas com credenciais de um papel de instância a partir de um IP diferente do IP da instância
SELECT principal, ip_origem, ip_da_instancia, count(*) AS chamadas,
       count(*) FILTER (WHERE evento = 'GetObject') AS leituras,
       min(horario) AS primeira, max(horario) AS ultima
FROM read_csv_auto('chamadas_api.csv')
WHERE tipo_principal = 'instancia' AND ip_origem <> ip_da_instancia
GROUP BY principal, ip_origem, ip_da_instancia;
```

Esse é o padrão que as regras de detecção de **credenciais de instância usadas fora da instância** procuram (pasta 25, detecção AWS-014).

## 6. Resposta e recuperação

| Etapa | Ações |
|---|---|
| Contenção | Revogação das sessões do papel (política de negação para sessões emitidas antes do horário do incidente); correção emergencial da função de importação |
| Preservação | Exportação de registros de auditoria, de eventos de dados e de fluxos; captura de evidências da instância (pasta 23) |
| Escopo | Análise dos eventos de dados para listar os objetos lidos: 41 mil arquivos de 9.300 pacientes |
| Erradicação | Correção da vulnerabilidade, exigência de tokens de sessão no metadados, redução do papel e condições de rede |
| Recuperação | Verificação da integridade dos dados e reforço de monitoramento |
| Comunicação | Notificação à autoridade e aos titulares afetados, com orientações; comunicação a convênios e parceiros conforme os contratos |

## 7. Impacto (fictício)

| Dimensão | Valor |
|---|---|
| Titulares afetados | 9.300 (dados pessoais sensíveis) |
| Custos (resposta, comunicação, jurídico e monitoramento oferecido aos titulares) | R$ 3,4 milhões |
| Reputação e regulação | Alto: acompanhamento por autoridades e perda de convênios |
| Disponibilidade | Portal indisponível por 6 horas durante a correção |

## 8. Causas raiz

| Porquê | Resposta |
|---|---|
| Por que o atacante obteve credenciais? | A aplicação permitiu requisições a destinos internos e o metadados era acessível |
| Por que o metadados era acessível? | A configuração permitia a versão antiga e não havia limitação por política |
| Por que o impacto foi grande? | O papel tinha acesso amplo a dados clínicos e as políticas de dados não restringiam o acesso à rede privada |
| Por que a vulnerabilidade existia? | Falta de validação de entradas e de teste de segurança no ciclo de desenvolvimento |
| Por que a detecção levou 70 horas? | Faltavam alertas de alta fidelidade em tempo real e o WAF estava em modo de detecção |

**Causa raiz:** **defesa em profundidade insuficiente**: o ciclo de desenvolvimento seguro, a configuração da plataforma e o privilégio das identidades não se complementavam.

## 9. Ações corretivas

| Ação | Pasta | Indicador |
|---|---|---|
| Validação de destinos (listas de permissão), bibliotecas seguras e testes de SSRF no pipeline | 21 | DSO-001 acima de 95% |
| Metadados protegidos por política declarativa e verificação contínua | 18, 25 e 26 | Instâncias com metadados sem proteção = 0 |
| Papéis mínimos por aplicação; condições de rede e de organização nas políticas de dados | 06, 08 e 25 | IDN-012 decrescente |
| WAF em modo de bloqueio com regras gerenciadas e para SSRF | 08 | Cobertura de WAF em 100% das aplicações públicas |
| Testes de intrusão anuais e revisão de código dos fluxos de risco | 16 e 21 | Achados críticos tratados no SLA |
| Alertas de credenciais de instância usadas fora da instância, com resposta automatizada e segura | 13 e 22 | MTTD e MTTC dentro das metas |

## 10. Lições

- Vulnerabilidades de aplicação e **configurações de nuvem** se combinam: cada camada deve reduzir o impacto da falha da outra.
- **Metadados protegidos** e **privilégio mínimo** transformam um SSRF de "tomada de dados" em um incidente limitado.
- **Eventos de dados** habilitados nos buckets críticos permitem determinar o escopo com precisão.
- **WAF em modo de detecção** não protege: planeje a transição para bloqueio.

## 11. Perguntas para discussão

1. Em que pontos da cadeia (aplicação, metadados, papel e dados) a defesa teria interrompido o ataque com menor custo?
2. Como reduzir o tempo de detecção de 70 horas para minutos?
3. Que dados deveriam ficar acessíveis somente pela rede privada, e como impor isso?
4. Que critérios usar para classificar a severidade e decidir pela notificação, dado que os dados eram sensíveis?
5. Como incluir testes de SSRF no ciclo de desenvolvimento sem atrasar as entregas?

## 12. Normas e frameworks relevantes

- MITRE ATT&CK for Cloud; OWASP Top 10 e ASVS; NIST SP 800-190 (quando aplicável); NIST SP 800-61 Rev. 3
- ISO/IEC 27001:2022 e 27018:2019; LGPD (dados sensíveis, arts. 11 e 46 a 48); pastas 06, 08, 13, 16, 18, 21, 22, 23 e 25 deste repositório
