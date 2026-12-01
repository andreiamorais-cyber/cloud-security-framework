# 21 DevSecOps

## Objetivo

Integrar a segurança ao ciclo de desenvolvimento e de entrega, de forma automatizada, contínua e compartilhada entre as equipes: compreender os fundamentos e a cultura do DevSecOps, definir requisitos e práticas de código seguro com controles no repositório, construir um pipeline de integração contínua com verificações automatizadas e critérios de bloqueio, proteger o próprio pipeline e a cadeia de entrega, entregar infraestrutura e aplicações com mudanças controladas, validar com testes de segurança contínuos, e operar com métricas, maturidade e melhoria contínua.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Fundamentos e cultura"] --> B["2. Requisitos, código e repositório"]
    B --> C["3. Pipeline de CI seguro"]
    C --> D["4. Segurança do pipeline"]
    D --> E["5. Entrega contínua e IaC"]
    E --> F["6. Testes contínuos"]
    F --> G["7. Operação, métricas e maturidade"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [fundamentos-de-devsecops-em-nuvem.md](fundamentos-de-devsecops-em-nuvem.md) | Conceitos, ciclo de vida, papéis, vias pavimentadas e referências |
| 2 | [requisitos-codigo-seguro-e-controles-no-repositorio.md](requisitos-codigo-seguro-e-controles-no-repositorio.md) | ASVS, padrões de código, ganchos de pré-commit, revisão de código e proteção de ramos |
| 3 | [pipeline-de-ci-seguro-verificacoes-automatizadas.md](pipeline-de-ci-seguro-verificacoes-automatizadas.md) | Etapas, critérios de bloqueio, SARIF, exemplos de fluxos e gestão de ruído |
| 4 | [seguranca-do-proprio-pipeline-e-da-cadeia-de-entrega.md](seguranca-do-proprio-pipeline-e-da-cadeia-de-entrega.md) | OWASP Top 10 CI/CD, federação OIDC, executores, injeção em fluxos e integridade |
| 5 | [entrega-continua-iac-ambientes-e-gestao-de-mudancas.md](entrega-continua-iac-ambientes-e-gestao-de-mudancas.md) | IaC seguro, estado, promoção entre ambientes, aprovações e entrega progressiva |
| 6 | [testes-de-seguranca-continuos-e-validacao.md](testes-de-seguranca-continuos-e-validacao.md) | DAST, testes de API, fuzzing, testes de abuso e validação de detecções |
| 7 | [operacao-metricas-maturidade-modelos-e-checklist.md](operacao-metricas-maturidade-modelos-e-checklist.md) | Campeões, métricas, DSOMM e SAMM, modelos e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-devsecops.md](casos-de-uso-e-erros-comuns-em-devsecops.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- Segurança é responsabilidade compartilhada: as equipes de produto são donas da segurança do que constroem, com a plataforma e a segurança como habilitadoras
- Automatizar o que é repetível, para que a revisão humana se concentre no que exige julgamento
- Feedback rápido e acionável: achados no momento e no local em que o desenvolvedor trabalha
- Via pavimentada: o caminho seguro deve ser o mais fácil
- O pipeline é infraestrutura crítica: quem o controla controla a produção
- Medir resultados (risco e tempo de correção), e não apenas atividade

## Relação com outras pastas

- 03: governança e políticas
- 04: riscos (apetite e exceções)
- 06 e 10: identidade, segredos, assinatura e chaves
- 12: controles (desenvolvimento seguro e gestão de mudanças)
- 14: modelagem de ameaças
- 15: vulnerabilidades, SBOM e VEX
- 16: avaliações e testes de intrusão
- 17: postura e IaC
- 19 e 20: contêineres e Kubernetes (imagens, assinatura e GitOps)
- 22 e 23: resposta a incidentes e forense (comprometimento de pipelines)
- 27: métricas

## Referências

- NIST SP 800-218: Secure Software Development Framework (SSDF)
- NIST SP 800-204C: DevSecOps para aplicações de microsserviços com malha de serviços
- OWASP: Top 10 CI/CD Security Risks; ASVS; SAMM; DSOMM
- SLSA (Supply-chain Levels for Software Artifacts); OpenSSF Scorecard
- CISA: Secure by Design
