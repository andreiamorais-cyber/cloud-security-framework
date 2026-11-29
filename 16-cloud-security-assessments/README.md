# 16 Avaliações de Segurança em Nuvem

## Objetivo

Verificar, de forma independente e baseada em evidências, se os controles de segurança em nuvem funcionam como se espera: distinguir os tipos de avaliação (revisão de configuração, revisão de arquitetura, avaliação de vulnerabilidades, teste de intrusão, equipe vermelha, equipe roxa, avaliações baseadas em ameaças e avaliações de terceiros), planejar com escopo, regras de engajamento e autorização, executar avaliações de configuração e de arquitetura, conduzir testes de intrusão com limites seguros, validar a detecção e a resposta, avaliar provedores e fornecedores, e transformar achados em correções verificadas.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Fundamentos e tipos"] --> B["2. Planejamento e autorização"]
    B --> C["3. Configuração e arquitetura"]
    C --> D["4. Testes de intrusão"]
    D --> E["5. Red team, purple team e baseadas em ameaças"]
    E --> F["6. Provedores, SaaS e terceiros"]
    F --> G["7. Relatórios, acompanhamento e programa"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [fundamentos-de-avaliacoes-de-seguranca-em-nuvem.md](fundamentos-de-avaliacoes-de-seguranca-em-nuvem.md) | Tipos de avaliação, objetivos, independência, ciclo e padrões |
| 2 | [planejamento-escopo-regras-de-engajamento-e-autorizacao.md](planejamento-escopo-regras-de-engajamento-e-autorizacao.md) | Escopo, regras de engajamento, autorização, políticas dos provedores e contexto legal |
| 3 | [avaliacao-de-configuracao-e-revisao-de-arquitetura-em-nuvem.md](avaliacao-de-configuracao-e-revisao-de-arquitetura-em-nuvem.md) | Benchmarks, ferramentas de leitura, revisão de identidade, rede, dados e registros |
| 4 | [testes-de-intrusao-em-nuvem-metodologia-e-limites.md](testes-de-intrusao-em-nuvem-metodologia-e-limites.md) | Metodologia, cenários, limites seguros e validação da detecção |
| 5 | [red-team-purple-team-e-avaliacoes-baseadas-em-ameacas.md](red-team-purple-team-e-avaliacoes-baseadas-em-ameacas.md) | Emulação de adversários, exercícios roxos, TIBER-EU e TLPT |
| 6 | [avaliacoes-de-provedores-saas-e-terceiros.md](avaliacoes-de-provedores-saas-e-terceiros.md) | Questionários, relatórios SOC 2 e ISO, evidências e ciclo de vida do fornecedor |
| 7 | [relatorios-acompanhamento-de-achados-programa-anual-modelos-e-checklist.md](relatorios-acompanhamento-de-achados-programa-anual-modelos-e-checklist.md) | Relatórios, severidade, reteste, programa anual, modelos e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-avaliacoes-de-seguranca-em-nuvem.md](casos-de-uso-e-erros-comuns-em-avaliacoes-de-seguranca-em-nuvem.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- Avaliar sem autorização escrita não é avaliação: escopo, regras e responsáveis vêm antes de qualquer teste
- Cada tipo de avaliação responde a uma pergunta diferente: escolher o tipo certo para a pergunta certa
- Evidência acima de opinião: todo achado deve ser reproduzível e rastreável
- Testar a detecção e a resposta, e não apenas a prevenção
- O valor da avaliação está na correção verificada, e não no relatório
- Independência e proporcionalidade: quanto mais crítico o ambiente, maior a independência exigida

## Relação com outras pastas

- 04: riscos (achados alimentam o registro de riscos)
- 11 e 12: conformidade e controles (o que se avalia)
- 13: monitoramento (validação de detecções)
- 14: modelagem de ameaças (cenários das avaliações)
- 15: vulnerabilidades (varreduras contínuas versus avaliações pontuais)
- 17: gestão de postura (avaliação contínua de configuração)
- 22: resposta a incidentes (exercícios e achados de comprometimento)
- 29: auditorias de segurança em nuvem (avaliação independente formal)

## Referências

- NIST SP 800-115: Technical Guide to Information Security Testing and Assessment
- NIST SP 800-53A Rev. 5: Assessing Security and Privacy Controls
- ISO/IEC 27007:2020 e ISO/IEC 27008:2019; ISO 19011:2018
- PTES; OWASP Web Security Testing Guide; OSSTMM
- CIS Foundations Benchmarks (AWS, Azure e Google Cloud); MITRE ATT&CK for Cloud
- TIBER-EU; CBEST; Regulamento (UE) 2022/2554 (DORA)
