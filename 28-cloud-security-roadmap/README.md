# 28 Roadmap de Segurança em Nuvem

## Objetivo

Planejar a evolução da segurança em nuvem de forma estruturada: diagnosticar a maturidade atual e as lacunas, definir o perfil-alvo, priorizar iniciativas por risco, custo e dependências, justificar investimentos com um business case, organizar a implementação em ondas, governar o programa e as mudanças, gerir os riscos do próprio programa e acompanhar a execução com métricas.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Fundamentos do roadmap"] --> B["2. Diagnóstico e lacunas"]
    B --> C["3. Priorização e business case"]
    C --> D["4. Arquitetura-alvo e ondas"]
    D --> E["5. Governança, mudança e pessoas"]
    E --> F["6. Riscos e contingências"]
    F --> G["7. Execução e monitoramento"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [fundamentos-de-roadmap-de-seguranca-em-nuvem.md](fundamentos-de-roadmap-de-seguranca-em-nuvem.md) | Estratégia, roadmap e plano; entradas, horizontes e princípios |
| 2 | [diagnostico-de-maturidade-e-analise-de-lacunas.md](diagnostico-de-maturidade-e-analise-de-lacunas.md) | Linha de base, perfil atual e alvo, lacunas e evidências |
| 3 | [priorizacao-de-iniciativas-e-business-case.md](priorizacao-de-iniciativas-e-business-case.md) | Modelo de priorização, ganhos rápidos, custos e retorno |
| 4 | [arquitetura-alvo-e-ondas-de-implementacao.md](arquitetura-alvo-e-ondas-de-implementacao.md) | Arquitetura-alvo, catálogo de iniciativas e ondas |
| 5 | [governanca-do-programa-mudanca-e-pessoas.md](governanca-do-programa-mudanca-e-pessoas.md) | Comitês, RACI, modelo operacional, habilidades e adoção |
| 6 | [riscos-do-programa-dependencias-e-contingencias.md](riscos-do-programa-dependencias-e-contingencias.md) | Riscos do programa, dependências, critérios de parada e contingências |
| 7 | [execucao-monitoramento-modelos-e-checklist.md](execucao-monitoramento-modelos-e-checklist.md) | Cadência, OKRs, revisões, modelos e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-roadmap-de-seguranca-em-nuvem.md](casos-de-uso-e-erros-comuns-em-roadmap-de-seguranca-em-nuvem.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- O roadmap serve ao negócio: cada iniciativa reduz um risco, atende uma obrigação ou habilita uma capacidade
- Começar pelo que reduz mais risco com menos esforço, sem perder de vista a fundação
- Dependências explícitas: identidade, inventário e registros antes de automações avançadas
- Capacidade realista: pessoas, orçamento e janela de mudança limitam o ritmo
- O roadmap é revisado periodicamente e medido por indicadores (pasta 27)
- Nomes de frameworks e requisitos regulatórios mudam: confirmar sempre as versões vigentes

## Relação com outras pastas

- 03 e 04: governança e gestão de riscos
- 05 a 13: arquitetura, identidade, rede, dados, conformidade, controles e monitoramento
- 17 e 21: postura e DevSecOps
- 22 e 23: resposta a incidentes e forense
- 24 a 26: execução por provedor
- 27: métricas do programa
- 29 e 30: auditorias e estudos de caso

## Referências

- NIST Cybersecurity Framework 2.0 (perfis atual e alvo)
- CIS Controls v8 (grupos de implementação)
- CSA Cloud Controls Matrix v4
- Frameworks de adoção de nuvem dos provedores (Azure CAF, AWS CAF e Google Cloud Adoption Framework)
- ISO/IEC 27001:2022 e ISO 31000:2018
