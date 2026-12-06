# Caso 2: Credenciais de Pipeline e Cadeia de Suprimentos

> **Objetivo pedagógico:** analisar um incidente em que **segredos de uma ferramenta de integração contínua** foram extraídos por um componente comprometido, levando ao **abuso de recursos** e à **exfiltração**, e discutir identidade de pipelines, privilégio mínimo, detecção e resposta.

> **Caso fictício.** Organizações, números e eventos foram inventados para treinamento.

## 1. Resumo

A **Horizonte Pay**, plataforma de pagamentos, usava uma ferramenta de CI com segredos de nuvem (chaves de acesso de longa duração) armazenados como variáveis. Um componente de terceiros usado nos pipelines foi adulterado e enviou as variáveis de ambiente a um servidor externo. As chaves tinham privilégio amplo em uma conta de produção: o atacante criou instâncias de mineração em regiões não usadas e copiou dados de um bucket.

## 2. Contexto

| Item | Descrição |
|---|---|
| Nuvens | AWS (produção) e GCP (analytics) |
| Pipeline | Ferramenta de CI com segredos como variáveis; componentes de terceiros sem fixação de versão |
| Credencial | Chave de usuário IAM com política de poder administrativo em produção, de 14 meses |
| Monitoramento | Detecção de ameaças habilitada só na região principal |

## 3. Linha do tempo

```mermaid
flowchart LR
    A["Dia 0: componente adulterado executa no pipeline e exfiltra variáveis"] --> B["Dia 1: uso da chave a partir de IP externo"]
    B --> C["Dia 1 a 2: criação de instâncias em 6 regiões não usadas"]
    C --> D["Dia 2: leitura e cópia de bucket de relatórios"]
    D --> E["Dia 3: alerta de custo e de detecção de ameaças em regiões secundárias"]
    E --> F["Dia 3: desativação da chave e contenção"]
```

| Marco | Observação |
|---|---|
| MTTD (da primeira utilização da chave ao alerta) | Cerca de 52 horas |
| Detecção | Alerta de orçamento e achado de detecção de ameaças em regiões secundárias |
| Contenção | Desativação da chave em 40 minutos após o alerta |

## 3.1 Mapeamento ATT&CK for Cloud

| Técnica | Aplicação |
|---|---|
| T1195.002 Comprometimento da cadeia de suprimentos de software | Componente de pipeline adulterado |
| T1552.001 Credenciais em arquivos (variáveis de ambiente) | Segredos de CI |
| T1078.004 Contas de nuvem válidas | Uso da chave de acesso |
| T1580 Descoberta de infraestrutura de nuvem | Enumeração de recursos |
| T1496 Sequestro de recursos | Mineração em regiões não usadas |
| T1530 Dados de armazenamento em nuvem | Cópia de relatórios |

## 4. Falhas e acertos de controle

| Controle | Estado | Pasta |
|---|---|---|
| Identidade de pipeline sem segredos (federação OIDC, credenciais temporárias) | **Ausente** | 21 e 25 |
| Privilégio mínimo para a identidade de implantação | **Ausente** (poder administrativo) | 06 |
| Componentes de terceiros fixados por versão e verificados (resumo e assinatura) | **Ausente** | 21 |
| Restrição de regiões por política organizacional | **Ausente** | 25 e 26 |
| Detecção de ameaças em todas as regiões | **Parcial** | 13 e 25 |
| Alertas de criação de chaves e de uso anômalo de credenciais | **Ausentes** | 13 |
| Alerta de orçamento | **Funcionou** (detectou o abuso) | 27 |
| Resposta: desativação rápida da chave e preservação de registros | **Funcionou** | 22 e 23 |

## 5. Análise de dados sintéticos em DuckDB

`eventos_chave.csv` (fictício):

```
horario,identidade,evento,ip,regiao
2026-10-20 09:00:00,ci-deploy,CreateStack,198.51.100.20,sa-east-1
2026-10-21 02:14:00,ci-deploy,ListBuckets,203.0.113.55,us-east-1
2026-10-21 02:20:00,ci-deploy,RunInstances,203.0.113.55,ap-southeast-1
2026-10-21 02:21:00,ci-deploy,RunInstances,203.0.113.55,eu-central-1
2026-10-21 03:00:00,ci-deploy,GetObject,203.0.113.55,sa-east-1
```

```sql
-- Origens (IP) e regiões usadas pela identidade de pipeline; as regiões permitidas são sa-east-1 e us-east-1
SELECT ip, regiao, count(*) AS eventos, min(horario) AS primeira, max(horario) AS ultima
FROM read_csv_auto('eventos_chave.csv')
WHERE identidade = 'ci-deploy'
GROUP BY ip, regiao
ORDER BY primeira;

-- Eventos de criação de instâncias em regiões não aprovadas
SELECT horario, identidade, ip, regiao
FROM read_csv_auto('eventos_chave.csv')
WHERE evento = 'RunInstances' AND regiao NOT IN ('sa-east-1', 'us-east-1');
```

## 6. Resposta e recuperação

| Etapa | Ações |
|---|---|
| Contenção | Desativação da chave e negação de todas as ações para a identidade; exame de outras credenciais do pipeline |
| Preservação | Exportação dos registros de auditoria de todas as regiões antes de qualquer limpeza (pasta 23) |
| Erradicação | Encerramento das instâncias, remoção de recursos criados, revisão de usuários, chaves, funções e políticas criados pelo atacante |
| Recuperação | Rotação de todos os segredos do pipeline e de credenciais correlatas; reconstrução do ambiente de CI |
| Comunicação | Avaliação de dados copiados (relatórios), notificação a clientes afetados e à autoridade, conforme a análise |
| Lições | Revisão com a equipe, sem atribuição de culpa |

## 7. Impacto (fictício)

| Dimensão | Valor |
|---|---|
| Custo de nuvem do abuso | R$ 210 mil |
| Dados copiados | Relatórios operacionais com dados de 12 mil clientes empresariais |
| Tempo de resposta total | 3 dias |
| Interrupção de serviços | Nenhuma em produção; pipelines indisponíveis por 2 dias |

## 8. Causas raiz

| Porquê | Resposta |
|---|---|
| Por que o atacante acessou a nuvem? | As chaves de longa duração estavam em variáveis de CI e foram exfiltradas |
| Por que usar chaves? | Não havia federação de identidade de carga para pipelines |
| Por que o impacto foi grande? | A chave tinha poder administrativo e não havia limites de região |
| Por que o componente comprometido foi executado? | As dependências não eram fixadas nem verificadas |
| Por que a detecção demorou? | Cobertura parcial de regiões e ausência de alertas de uso anômalo |

**Causa raiz:** pipelines com **segredos estáticos e privilégio excessivo**, sem **governança da cadeia de suprimentos** e com **visibilidade parcial**.

## 9. Ações corretivas

| Ação | Pasta | Indicador |
|---|---|---|
| Federação OIDC com papéis mínimos por ambiente e por ramo | 21, 24 a 26 | DSO-005 = 100% e IDN-005 = 0 |
| Política organizacional que impede chaves de longa duração e limita regiões | 24 a 26 | GOV-002 = 100% |
| Fixação de dependências e componentes por resumo, com verificação e SBOM | 15 e 21 | VUL-008 acima de 90% |
| Detecção de ameaças em todas as regiões e alertas de criação de chaves e de uso anômalo | 13 e 25 | DET-001 e DET-003 = 100% |
| Playbook de "credencial de pipeline comprometida" e exercício | 22 | MTTC dentro da meta |

## 10. Lições

- **Chaves estáticas em pipelines** são um alvo recorrente: use identidades federadas e credenciais temporárias.
- A **cadeia de suprimentos** do pipeline faz parte da superfície de ataque.
- Serviços de detecção devem cobrir **todas as regiões**; regiões não usadas devem ser **bloqueadas** por política.
- Alertas de **custo** são uma defesa útil e barata, mas não substituem a detecção por comportamento.

## 11. Perguntas para discussão

1. Que mudanças no pipeline eliminariam a necessidade de segredos de nuvem?
2. Como equilibrar a agilidade dos desenvolvedores com a fixação e a verificação de dependências?
3. Que alertas teriam detectado o uso da chave em minutos, e não em horas?
4. Como verificar que nenhuma outra credencial foi exposta pelo mesmo componente?
5. Que decisões de notificação seriam necessárias diante da cópia dos relatórios?

## 12. Normas e frameworks relevantes

- MITRE ATT&CK for Cloud; NIST SSDF (SP 800-218); SLSA; OWASP CI/CD Top 10; NIST SP 800-61 Rev. 3
- ISO/IEC 27001:2022; LGPD; pastas 06, 13, 15, 21, 22, 23 e 24 a 26 deste repositório
