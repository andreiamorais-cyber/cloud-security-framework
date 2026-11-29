# 17 Gestão de Postura de Segurança em Nuvem

## Objetivo

Manter, de forma contínua e automatizada, a configuração dos ambientes de nuvem alinhada à linha de base de segurança: compreender os fundamentos e a família de capacidades de postura (CSPM, CIEM, DSPM, KSPM, SSPM e CNAPP), projetar a coleta e o escopo com acesso de somente leitura, definir políticas e padrões, priorizar por contexto (exposição, privilégios, dados e caminhos de ataque), prevenir e corrigir desvios na origem, detectar deriva de configuração, e operar o programa com responsáveis, prazos e indicadores.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Fundamentos"] --> B["2. Arquitetura e escopo"]
    B --> C["3. Políticas e linha de base"]
    C --> D["4. Priorização por contexto"]
    D --> E["5. Remediação, prevenção e deriva"]
    E --> F["6. CIEM, DSPM, KSPM e SSPM"]
    F --> G["7. Operação e indicadores"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [fundamentos-de-gestao-de-postura-de-seguranca-em-nuvem.md](fundamentos-de-gestao-de-postura-de-seguranca-em-nuvem.md) | Conceitos, siglas, capacidades, oferta nativa dos provedores e ciclo de postura |
| 2 | [arquitetura-de-cspm-coleta-normalizacao-e-escopo.md](arquitetura-de-cspm-coleta-normalizacao-e-escopo.md) | Coleta por APIs, integração por organização, normalização, segurança da própria ferramenta |
| 3 | [politicas-padroes-e-linha-de-base-de-postura.md](politicas-padroes-e-linha-de-base-de-postura.md) | Padrões, políticas como código, severidades, supressões e ciclo de vida das regras |
| 4 | [priorizacao-por-contexto-caminhos-de-ataque-e-combinacoes-toxicas.md](priorizacao-por-contexto-caminhos-de-ataque-e-combinacoes-toxicas.md) | Contexto de risco, caminhos de ataque, combinações tóxicas e pontuação |
| 5 | [remediacao-prevencao-e-deriva-de-configuracao.md](remediacao-prevencao-e-deriva-de-configuracao.md) | Correção na origem, barreiras preventivas, remediação automática e detecção de deriva |
| 6 | [ciem-dspm-kspm-e-sspm-extensoes-de-postura.md](ciem-dspm-kspm-e-sspm-extensoes-de-postura.md) | Postura de identidades, de dados, de Kubernetes e de SaaS |
| 7 | [operacao-metricas-integracoes-modelos-e-checklist.md](operacao-metricas-integracoes-modelos-e-checklist.md) | Modelo operacional, indicadores, integrações, modelos e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-gestao-de-postura.md](casos-de-uso-e-erros-comuns-em-gestao-de-postura.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- A maioria dos incidentes em nuvem decorre de configuração, e não de falhas de software: a postura é um controle central
- Prevenir é melhor que detectar, e detectar é melhor que corrigir depois: barreiras preventivas e correção na origem primeiro
- Alertas sem contexto geram fadiga: priorizar por exposição, privilégios, dados e caminhos de ataque
- Automatizar a correção apenas onde é seguro, com aprovação e reversão para o restante
- Toda configuração desviada deve ter dono, prazo e verificação, e todo desvio aceito deve expirar
- A ferramenta de postura é, ela própria, um ativo privilegiado a proteger

## Relação com outras pastas

- 03: governança (contas, políticas organizacionais e etiquetas)
- 04: riscos (desvios críticos alimentam o registro)
- 06 a 10: identidade, Zero Trust, rede, dados e criptografia (o que se verifica)
- 11 e 12: conformidade e linha de base de controles (padrões e políticas)
- 13: monitoramento (alertas de alterações de configuração)
- 15 e 16: vulnerabilidades e avaliações (complementam a visão pontual)
- 18 a 21: cargas, contêineres, Kubernetes e DevSecOps (postura na construção e na execução)
- 27: métricas de segurança em nuvem

## Referências

- CIS Foundations Benchmarks (AWS, Azure e Google Cloud) e CIS Benchmarks de Kubernetes e Microsoft 365
- CSA Cloud Controls Matrix v4; NIST SP 800-53 Rev. 5 (CM-2, CM-6, CA-7)
- Microsoft Cloud Security Benchmark; AWS Foundational Security Best Practices; boas práticas do Google Cloud
- Open Cybersecurity Schema Framework (OCSF)
- CISA SCuBA (Secure Cloud Business Applications)
