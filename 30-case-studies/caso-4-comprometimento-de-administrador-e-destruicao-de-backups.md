# Caso 4: Comprometimento de Administrador e Destruição de Backups

> **Objetivo pedagógico:** analisar um incidente em que a conta de um **administrador** foi comprometida por *phishing* e fadiga de MFA, com **persistência** por credenciais adicionais, **evasão de defesas**, **criptografia de máquinas** e tentativa de **destruição de backups**, e discutir resiliência, privilégio, imutabilidade e recuperação.

> **Caso fictício.** Organizações, números e eventos foram inventados para treinamento. A análise é defensiva.

## 1. Resumo

A **Seguradora Atlas** sofreu o comprometimento da conta de um administrador de nuvem, que usava autenticação por notificação (aprovação com toque). O atacante provocou repetidas solicitações de MFA até a aprovação, criou uma credencial adicional em uma entidade de serviço, tentou desabilitar registros, excluiu backups da mesma assinatura e criptografou máquinas virtuais. A recuperação ocorreu a partir de um **cofre de backup imutável em uma assinatura de recuperação isolada**.

## 2. Contexto

| Item | Descrição |
|---|---|
| Nuvens | Azure (principal) e Google Cloud (analytics) |
| Identidade | Administrador com função privilegiada permanente; MFA por notificação com aprovação simples |
| Backups | Cofre na mesma assinatura (parte dos sistemas); cofre imutável em assinatura de recuperação para os sistemas críticos |
| Monitoramento | SIEM com alertas para alterações de registros e de funções; SOC terceirizado em horário comercial |

## 3. Linha do tempo

```mermaid
flowchart LR
    A["Dia 0, 23h: campanha de phishing coleta senha do administrador"] --> B["Dia 0, 23h20: 14 solicitações de MFA; usuário aprova uma"]
    B --> C["Dia 1, 00h: acesso ao portal, listagem de recursos e criação de credencial em entidade de serviço"]
    C --> D["Dia 1, 00h30: tentativa de desabilitar registros e alertas"]
    D --> E["Dia 1, 01h: exclusão de backups da assinatura e criptografia de VMs"]
    E --> F["Dia 1, 01h10: alertas de alteração de registros chegam ao SOC"]
    F --> G["Dia 1, 02h: contenção: desabilitação da conta e da credencial e isolamento"]
    G --> H["Dias 1 a 4: recuperação a partir do cofre imutável da assinatura de recuperação"]
```

| Marco | Observação |
|---|---|
| MTTD (da ação de evasão ao alerta) | 40 minutos |
| MTTA | 25 minutos (SOC de plantão acionado) |
| MTTC | 50 minutos |
| MTTR dos sistemas críticos | 3 dias |

## 3.1 Mapeamento ATT&CK for Cloud

| Técnica | Aplicação |
|---|---|
| T1566 Phishing | Captura de senha |
| T1621 Geração de solicitações de MFA (fadiga) | Aprovação por cansaço |
| T1078.004 Contas de nuvem válidas | Acesso ao portal |
| T1098.001 Credenciais adicionais de nuvem | Segredo adicionado a entidade de serviço |
| T1562.008 Desabilitar ou modificar registros | Tentativa de desabilitar configurações de diagnóstico e alertas |
| T1490 Impedir recuperação do sistema | Exclusão de backups |
| T1486 Criptografia para impacto | Criptografia das VMs |

## 4. Falhas e acertos de controle

| Controle | Estado | Pasta |
|---|---|---|
| MFA resistente a phishing (chaves de segurança) para administradores | **Ausente** | 06 e 24 |
| Acesso privilegiado sob demanda (sem função permanente) | **Ausente** | 06 e 24 |
| Proteção contra fadiga de MFA (correspondência de número e limitação de tentativas) | **Ausente** | 06 |
| Alertas de alteração de registros, de funções e de credenciais de entidades de serviço | **Funcionaram** (detectaram em 40 minutos) | 13 e 24 |
| Políticas que impedem a desabilitação de registros e serviços de segurança | **Parcial**: bloquearam parte das ações | 12 e 24 |
| Backups imutáveis em assinatura isolada | **Funcionou** nos sistemas críticos | 09 e 24 |
| Backups na mesma assinatura sem imutabilidade | **Falhou** nos sistemas não críticos (perdidos) | 09 |
| Playbook de conta administrativa comprometida e SOC de plantão | **Funcionou** | 22 |
| Preservação de evidências (exportação de registros) | **Funcionou** | 23 |

## 5. Análise de dados sintéticos em DuckDB

`eventos_admin.csv` (fictício):

```
horario,principal,evento,detalhe
2026-11-10 23:20:00,admin-nuvem-03,MFA_RequestDenied,13 recusas seguidas
2026-11-10 23:24:00,admin-nuvem-03,SignIn,aprovado de IP novo
2026-11-11 00:05:00,admin-nuvem-03,AddServicePrincipalSecret,sp-automacao
2026-11-11 00:32:00,admin-nuvem-03,DeleteDiagnosticSetting,ws-seguranca
2026-11-11 01:02:00,admin-nuvem-03,DeleteBackupItems,cofre-geral
2026-11-11 01:08:00,sp-automacao,CreateDiskEncryptionSet,
```

```sql
-- Linha do tempo das ações do principal comprometido e da entidade de serviço criada, em ordem
SELECT horario, principal, evento, detalhe
FROM read_csv_auto('eventos_admin.csv')
WHERE principal IN ('admin-nuvem-03', 'sp-automacao')
ORDER BY horario;

-- Quantidade de eventos de alto risco por tipo
SELECT evento, count(*) AS ocorrencias
FROM read_csv_auto('eventos_admin.csv')
WHERE evento IN ('AddServicePrincipalSecret', 'DeleteDiagnosticSetting', 'DeleteBackupItems', 'CreateDiskEncryptionSet')
GROUP BY evento
ORDER BY ocorrencias DESC;
```

## 6. Resposta e recuperação

| Etapa | Ações |
|---|---|
| Contenção | Desabilitação da conta e revogação de sessões; remoção do segredo adicionado e desabilitação da entidade de serviço; isolamento das VMs afetadas sem desligar; ativação das contas de emergência (pasta 22) |
| Preservação | Exportação dos registros de entrada, de auditoria e de atividade; instantâneos de VMs; preservação do cofre de backup (pasta 23) |
| Erradicação | Revisão de funções, aplicações, segredos, federação, políticas e acessos de convidados criados ou alterados; redefinição de credenciais correlatas |
| Recuperação | Restauração dos sistemas críticos a partir do **cofre imutável da assinatura de recuperação**, em ambiente limpo, com validação de integridade antes de reconectar |
| Comunicação | Reguladores, clientes e parceiros conforme os impactos; comunicação ao seguro cibernético; uso do plano de comunicação (pasta 22, arquivo 5) |
| Lições | Exercício de recuperação confirmado como fator decisivo |

## 7. Impacto (fictício)

| Dimensão | Valor |
|---|---|
| Sistemas críticos indisponíveis | 3 dias (RTO definido: 4 dias) |
| Sistemas não críticos | Perda de dados de 6 sistemas sem backup imutável, com reconstrução parcial |
| Custos (resposta, recuperação e consultoria) | R$ 5,9 milhões |
| Dados exfiltrados | Sem evidências de exfiltração em massa após análise |

## 8. Causas raiz

| Porquê | Resposta |
|---|---|
| Por que a conta foi comprometida? | Senha capturada e MFA por aprovação simples sujeita a fadiga |
| Por que o administrador tinha poder permanente? | Ausência de acesso privilegiado sob demanda |
| Por que backups foram perdidos? | Cofres na mesma assinatura e sem imutabilidade para sistemas não críticos |
| Por que o dano foi limitado nos sistemas críticos? | Backups imutáveis em assinatura isolada e exercícios de recuperação |
| Por que a detecção foi rápida? | Alertas para evasão de defesas e SOC de plantão |

**Causa raiz:** **identidade privilegiada com autenticação fraca e poder permanente**, e **cobertura desigual de resiliência** entre sistemas críticos e não críticos.

## 9. Ações corretivas

| Ação | Pasta | Indicador |
|---|---|---|
| MFA resistente a phishing para todos os administradores e proteção contra fadiga | 06 e 24 | IDN-002 = 100% |
| Acesso privilegiado sob demanda; eliminação de funções permanentes | 06 e 24 | IDN-003 = 0 |
| Backups imutáveis e isolados para todos os sistemas com dados relevantes | 09 | DAT-009 = 100% |
| Políticas que impedem a exclusão de registros e a redução de retenção de backups, com autorização multiusuário | 12 e 24 | Eventos de alto risco bloqueados |
| Alertas de nova credencial em entidades de serviço e de alterações de MFA | 13 | DET-003 = 100% |
| Exercícios de recuperação periódicos e de comprometimento de administrador | 22 | RSL-002 ≤ 1 |

## 10. Lições

- **Contas privilegiadas** merecem os controles mais fortes: MFA resistente a phishing e acesso sob demanda.
- **Backups imutáveis e isolados** são a última linha de defesa: aplique-os além dos sistemas "críticos" óbvios.
- Detectar **evasão de defesas** (registros, políticas e backups) em minutos é decisivo.
- **Testes de recuperação** transformam um plano em capacidade.

## 11. Perguntas para discussão

1. Que combinação de controles de identidade teria impedido o acesso inicial?
2. Como decidir quais sistemas precisam de backups imutáveis e isolados? Que critério usaria?
3. Que decisões de contenção foram corretas e que riscos elas trouxeram (por exemplo, isolar sem desligar)?
4. Como validar que o ambiente restaurado está livre de persistência do atacante?
5. Que indicadores demonstrariam a melhoria da resiliência em 12 meses?

## 12. Normas e frameworks relevantes

- MITRE ATT&CK for Cloud; NIST SP 800-61 Rev. 3; NIST CSF 2.0 (Protect, Detect, Respond e Recover); ISO 22301
- ISO/IEC 27001:2022; Resolução CMN 4.893/2021 e regulação setorial (confirmar); pastas 06, 09, 12, 13, 22, 23 e 24 deste repositório
