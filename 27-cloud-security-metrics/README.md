# 27 Métricas de Segurança em Nuvem

## Objetivo

Definir, calcular, interpretar e comunicar métricas e indicadores de segurança em nuvem: distinguir indicadores de desempenho, de risco e de controle, derivar métricas de objetivos (método GQM), medir governança, identidade, dados, postura, vulnerabilidades, detecção, resposta e resiliência, automatizar a coleta com métricas como código, construir painéis e relatórios por público e avaliar a maturidade do programa.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Fundamentos de medição"] --> B["2. Governança, risco e conformidade"]
    B --> C["3. Identidade e dados"]
    C --> D["4. Postura, vulnerabilidades e DevSecOps"]
    D --> E["5. Detecção, resposta e resiliência"]
    E --> F["6. Coleta e métricas como código"]
    F --> G["7. Painéis, maturidade e checklist"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [fundamentos-de-metricas-e-indicadores-de-seguranca-em-nuvem.md](fundamentos-de-metricas-e-indicadores-de-seguranca-em-nuvem.md) | Tipos de indicadores, GQM, qualidade, ficha de métrica e armadilhas |
| 2 | [metricas-de-governanca-risco-e-conformidade.md](metricas-de-governanca-risco-e-conformidade.md) | Cobertura de governança, exceções, KRIs, achados de auditoria e conformidade |
| 3 | [metricas-de-identidade-e-protecao-de-dados.md](metricas-de-identidade-e-protecao-de-dados.md) | MFA, privilégios, credenciais, exposição, criptografia e backups |
| 4 | [metricas-de-postura-vulnerabilidades-e-devsecops.md](metricas-de-postura-vulnerabilidades-e-devsecops.md) | Postura, vulnerabilidades, SLAs, contêineres e pipelines |
| 5 | [metricas-de-deteccao-resposta-e-resiliencia.md](metricas-de-deteccao-resposta-e-resiliencia.md) | MTTD, MTTA, MTTR, cobertura de detecção, exercícios e RPO e RTO |
| 6 | [coleta-automacao-e-metricas-como-codigo.md](coleta-automacao-e-metricas-como-codigo.md) | Arquitetura de dados, definições em YAML, DuckDB e validação |
| 7 | [paineis-relatorios-maturidade-modelos-e-checklist.md](paineis-relatorios-maturidade-modelos-e-checklist.md) | Painéis por público, relatórios, maturidade, modelos e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-metricas-de-seguranca-em-nuvem.md](casos-de-uso-e-erros-comuns-em-metricas-de-seguranca-em-nuvem.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- Medir para decidir: toda métrica responde a uma pergunta e a uma decisão
- Poucas métricas, bem definidas, com dono, fonte, fórmula, meta e limiares
- Cobertura antes de eficácia: sem inventário completo, os percentuais enganam
- Automatizar a coleta e versionar as definições; evidências reproduzíveis
- Contar a história do risco, e não apenas números: tendência, contexto e ação
- Nomes e prazos regulatórios mudam: confirmar sempre o texto vigente

## Relação com outras pastas

- 03, 04 e 11: governança, risco e conformidade
- 12, 13 e 17: controles, monitoramento e postura
- 15, 21 e 22: vulnerabilidades, DevSecOps e resposta
- 24 a 26: indicadores específicos por provedor
- 28 e 29: roadmap e auditorias (uso das métricas)

## Referências

- ISO/IEC 27004:2016 (monitoramento, medição, análise e avaliação)
- NIST SP 800-55 (medição de desempenho de segurança da informação)
- NIST Cybersecurity Framework 2.0
- CIS Controls v8
- Open FAIR (quantificação de risco)
