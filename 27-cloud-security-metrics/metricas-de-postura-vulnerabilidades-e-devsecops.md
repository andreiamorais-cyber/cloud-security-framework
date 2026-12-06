# Métricas de Postura, Vulnerabilidades e DevSecOps

> **Objetivo pedagógico:** medir a **postura de configuração** (CSPM), a **gestão de vulnerabilidades** (cobertura, priorização e SLAs), a segurança de **contêineres e Kubernetes** e a eficácia do **DevSecOps** (verificações no pipeline, segredos e cadeia de suprimentos), com fórmulas, fontes, metas e consultas de exemplo.

## 1. Métricas de postura (CSPM)

| ID | Métrica | Fórmula | Fonte | Meta típica |
|---|---|---|---|---|
| POS-001 | Cobertura de avaliação de postura | Contas, assinaturas e projetos com avaliação contínua ativa ÷ total | CSPM | 100% |
| POS-002 | Pontuação de postura | Controles aprovados ÷ avaliados (por provedor, conta e criticidade) | Security Hub, Defender for Cloud e SCC | Acima de 90% |
| POS-003 | Achados críticos e altos em aberto | Contagem, por criticidade do ativo | CSPM | Zero além do SLA |
| POS-004 | Tempo de correção por severidade | Mediana e P90 de dias entre a abertura e o fechamento verificado | CSPM e tickets | Crítica: até 7 dias; alta: até 30 |
| POS-005 | Cumprimento do SLA | Achados fechados no prazo ÷ achados fechados no período | CSPM e tickets | Acima de 90% |
| POS-006 | Reabertura | Achados reabertos ÷ achados fechados | CSPM | Abaixo de 5% |
| POS-007 | Prevenção versus detecção | Violações bloqueadas por política preventiva ÷ (bloqueadas + detectadas depois) | Políticas e CSPM | Crescente |
| POS-008 | Caminhos de ataque a ativos críticos | Contagem (arquivo 2, RSK-002) | CSPM com grafo de segurança | Zero |
| POS-009 | Achados com dono | Achados atribuídos a um dono ÷ total | CSPM e inventário | 100% |
| POS-010 | Remediações automáticas seguras | Achados corrigidos por automação com salvaguardas ÷ elegíveis | Automação | Crescente |

## 2. Métricas de vulnerabilidades

| ID | Métrica | Fórmula | Fonte | Meta típica |
|---|---|---|---|---|
| VUL-001 | Cobertura de varredura | Ativos (VMs, imagens, funções e repositórios) com varredura recente ÷ ativos do inventário | Varredores e inventário | Acima de 98% |
| VUL-002 | Exposição a vulnerabilidades exploradas | Ativos com vulnerabilidades do catálogo KEV da CISA ou com EPSS acima do limiar, **expostos à internet** | Varredores, KEV e EPSS | Zero além do SLA |
| VUL-003 | Cumprimento do SLA por prioridade | Corrigidas no prazo ÷ corrigidas, por prioridade (P0 a P4; pasta 15, arquivo 4) | Gestão de vulnerabilidades | Acima de 90% |
| VUL-004 | Tempo médio de correção (MTTR) por prioridade | Mediana e P90, em dias | Gestão de vulnerabilidades | Dentro do SLA |
| VUL-005 | Densidade de vulnerabilidades | Vulnerabilidades críticas e altas por 100 ativos | Varredores | Decrescente |
| VUL-006 | Idade das imagens e dos runtimes | Idade máxima e mediana de imagens base; cargas com runtimes sem suporte | Registros e inventário | Abaixo de 30 dias; zero sem suporte |
| VUL-007 | Exceções de vulnerabilidades | Vulnerabilidades com exceção ativa, com prazo e dono; vencidas | Registro de exceções | Vencidas: zero |
| VUL-008 | Cobertura de SBOM | Artefatos de produção com SBOM ÷ artefatos de produção | Pipeline | Acima de 90% |

**Interpretação:** priorize por **risco** (KEV, EPSS, exposição e criticidade), e não só por pontuação CVSS; use **mediana e P90** para não esconder a cauda.

## 3. Contêineres e Kubernetes

| ID | Métrica | Fórmula | Meta típica |
|---|---|---|---|
| CNT-001 | Imagens em execução assinadas e de repositórios aprovados | Imagens verificadas ÷ imagens em execução | 100% |
| CNT-002 | Cargas privilegiadas ou com configurações inseguras | Pods com privilégios elevados, host path ou usuário raiz (contagem) | Zero (exceções documentadas) |
| CNT-003 | Clusters com a linha de base | Clusters com Pod Security, políticas de rede e registros de auditoria ÷ total | 100% |
| CNT-004 | Clusters em versões suportadas | Clusters dentro do suporte ÷ total | 100% |
| CNT-005 | Cargas com identidade própria (sem chaves) | Cargas com identidade federada ÷ cargas com acesso a APIs da nuvem | 100% |

## 4. DevSecOps

| ID | Métrica | Fórmula | Fonte | Meta típica |
|---|---|---|---|---|
| DSO-001 | Cobertura de verificações no pipeline | Repositórios com SAST, SCA, segredos e IaC no pipeline ÷ repositórios ativos | Plataforma de CI | Acima de 95% |
| DSO-002 | Segredos detectados e tempo de revogação | Contagem; mediana de horas até a revogação | Varredura de segredos | Revogação em horas |
| DSO-003 | Achados bloqueantes no pipeline | Falhas por política ÷ execuções, e tempo para corrigir | CI | Estável, com baixo atrito |
| DSO-004 | IaC com política verificada antes da implantação | Implantações com verificação ÷ implantações | Pipelines | 100% |
| DSO-005 | Pipelines com identidade federada | Pipelines sem segredos estáticos ÷ pipelines com acesso à nuvem | CI e IAM | 100% |
| DSO-006 | Frequência e estabilidade de entrega (métricas DORA) | Frequência de implantação, tempo de entrega, taxa de falha de mudanças e tempo de restauração | CI e CD | Equilíbrio entre velocidade e segurança |
| DSO-007 | Vulnerabilidades encontradas em produção que passaram pelo pipeline | Contagem por trimestre | Gestão de vulnerabilidades | Decrescente |

## 5. Análise em DuckDB (exemplo)

`vulnerabilidades.csv` (fictício):

```
ativo,provedor,prioridade,kev,exposto_internet,aberta_em,corrigida_em,dono
api-pagamentos,aws,P0,sim,sim,2026-11-10,2026-11-12,Pagamentos
vm-legada-07,azure,P1,nao,sim,2026-10-01,,Sistemas
img-batch,gcp,P2,nao,nao,2026-09-15,2026-10-25,Dados
fn-relatorios,aws,P1,nao,sim,2026-10-20,2026-11-18,Dados
```

```sql
-- Cumprimento do SLA por prioridade (P0: 3 dias; P1: 15; P2: 45) entre as corrigidas
SELECT prioridade,
       count(*) AS corrigidas,
       round(100.0 * count(*) FILTER (
         WHERE date_diff('day', CAST(aberta_em AS DATE), CAST(corrigida_em AS DATE)) <=
               CASE prioridade WHEN 'P0' THEN 3 WHEN 'P1' THEN 15 WHEN 'P2' THEN 45 ELSE 90 END) / count(*), 1) AS dentro_do_sla_pct
FROM read_csv_auto('vulnerabilidades.csv')
WHERE corrigida_em IS NOT NULL
GROUP BY prioridade
ORDER BY prioridade;

-- Vulnerabilidades abertas expostas à internet, com a idade (prioridade para a fila)
SELECT ativo, provedor, prioridade, kev, dono,
       date_diff('day', CAST(aberta_em AS DATE), DATE '2026-11-30') AS dias_abertos
FROM read_csv_auto('vulnerabilidades.csv')
WHERE corrigida_em IS NULL AND exposto_internet = 'sim'
ORDER BY CASE prioridade WHEN 'P0' THEN 0 WHEN 'P1' THEN 1 ELSE 2 END, dias_abertos DESC;
```

## 6. Exemplo prático: leitura dos indicadores

| Indicador | Valor | Leitura |
|---|---|---|
| POS-001 | 100% | Cobertura completa de avaliação de postura |
| POS-004 (críticos) | Mediana de 4 dias; P90 de 29 dias | Média boa, cauda ruim: investigar os itens antigos (exceções e dono) |
| VUL-001 | 87% | A cobertura abaixo da meta torna VUL-003 pouco confiável: ampliar a varredura |
| VUL-002 | 3 ativos expostos com KEV | Prioridade imediata do SOC e da engenharia |
| DSO-005 | 72% | 28% dos pipelines ainda com segredos estáticos: plano de migração |
| Decisão | Ampliar a cobertura de varredura, tratar os 3 ativos em 72 horas e migrar os pipelines restantes em 60 dias | |

## 7. Casos de uso corporativos

- Painel de postura e de vulnerabilidades por provedor, criticidade e dono, com SLAs.
- Relatório mensal de cumprimento de SLA e de exceções.
- Métricas de pipeline para engenharia, com equilíbrio entre velocidade e segurança.

## 8. Normas e frameworks relevantes

- CIS Controls v8 (controles 4, 7, 16 e 18); NIST CSF 2.0 (ID.RA, PR.PS); NIST SP 800-40 Rev. 4; NIST SSDF (SP 800-218)
- CISA KEV; FIRST EPSS; SSVC; OWASP SAMM; SLSA
- ISO/IEC 27002:2022 (8.8, 8.9 e 8.25 a 8.29); pastas 15, 17, 19 a 21 deste repositório

## 9. Checklist operacional: postura, vulnerabilidades e DevSecOps

- [ ] Cobertura de postura e de varredura medida antes dos percentuais de conformidade
- [ ] SLAs por severidade e prioridade; mediana, P90 e envelhecimento reportados
- [ ] Exposição a vulnerabilidades exploradas (KEV e EPSS) com prazo curto
- [ ] Exceções com dono, prazo e revisão; vencidas tratadas
- [ ] Contêineres e clusters com linha de base, assinatura e versões suportadas
- [ ] Cobertura de verificações no pipeline e identidade federada
- [ ] Revisão trimestral dos SLAs e das metas

## 10. Referências

- CIS. CIS Controls v8.
- NIST. SP 800-40 Rev. 4; SP 800-218 (SSDF).
- CISA. Known Exploited Vulnerabilities Catalog; FIRST. EPSS.
- Pastas 15, 17 e 21 deste repositório.
