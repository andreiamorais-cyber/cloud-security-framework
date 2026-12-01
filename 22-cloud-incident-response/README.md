# 22 Resposta a Incidentes em Nuvem

## Objetivo

Preparar e executar a resposta a incidentes de segurança em ambientes de nuvem: compreender o ciclo de vida da resposta e as particularidades da nuvem, preparar equipe, processos, acessos e ferramentas, detectar, triar e analisar incidentes com os registros de nuvem, conter, erradicar e recuperar por cenário (credenciais, cargas, dados, identidade, SaaS e pipelines), comunicar e notificar com atenção às obrigações legais, automatizar com segurança por meio de playbooks, e aprender com exercícios, métricas e revisões pós-incidente.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Fundamentos e ciclo de vida"] --> B["2. Preparação"]
    B --> C["3. Detecção, triagem e análise"]
    C --> D["4. Contenção, erradicação e recuperação"]
    D --> E["5. Comunicação e aspectos legais"]
    E --> F["6. Playbooks e automação"]
    F --> G["7. Exercícios, métricas e lições"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [fundamentos-de-resposta-a-incidentes-em-nuvem.md](fundamentos-de-resposta-a-incidentes-em-nuvem.md) | Conceitos, ciclo de vida, particularidades da nuvem, categorias, severidade e papéis |
| 2 | [preparacao-equipe-processos-acessos-e-ferramentas.md](preparacao-equipe-processos-acessos-e-ferramentas.md) | Plano, equipe, acessos de resposta, registros, contatos, ferramentas e exercícios |
| 3 | [deteccao-triagem-e-analise-de-incidentes.md](deteccao-triagem-e-analise-de-incidentes.md) | Triagem, fontes de dados, consultas de investigação, linha do tempo e escopo |
| 4 | [contencao-erradicacao-e-recuperacao-por-cenario.md](contencao-erradicacao-e-recuperacao-por-cenario.md) | Estratégias de contenção, cenários, caça a persistência e recuperação |
| 5 | [comunicacao-aspectos-legais-e-notificacoes.md](comunicacao-aspectos-legais-e-notificacoes.md) | Comunicação interna e externa, LGPD, regulações setoriais e prazos |
| 6 | [playbooks-runbooks-e-automacao-de-resposta.md](playbooks-runbooks-e-automacao-de-resposta.md) | Estrutura de playbooks, níveis de automação e exemplo de contenção automática segura |
| 7 | [exercicios-metricas-licoes-aprendidas-modelos-e-checklist.md](exercicios-metricas-licoes-aprendidas-modelos-e-checklist.md) | Exercícios de mesa e técnicos, métricas, revisão pós-incidente, modelos e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-resposta-a-incidentes-em-nuvem.md](casos-de-uso-e-erros-comuns-em-resposta-a-incidentes-em-nuvem.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- Preparar antes: sem registros, acessos e contatos prontos, a resposta começa atrasada
- Em nuvem, a identidade é o centro: conter a identidade costuma ser mais importante que conter a máquina
- Conter sem destruir evidências: isolar, preservar e só então substituir
- Decidir com informação, comunicar com clareza e registrar tudo
- Automatizar o seguro e o reversível; exigir aprovação para ações de impacto
- Todo incidente deve gerar melhoria: detecção, controle, processo ou treinamento

## Relação com outras pastas

- 02: responsabilidade compartilhada (o que o provedor faz e o que o cliente faz)
- 04: riscos (incidentes realimentam o registro)
- 06: identidade (contenção de contas e de sessões)
- 11: conformidade (notificações e obrigações)
- 13: monitoramento (registros e detecções)
- 14 e 16: modelagem de ameaças e avaliações (cenários e exercícios)
- 18, 19 e 20: cargas, contêineres e Kubernetes (contenção técnica por tipo)
- 21: DevSecOps (comprometimento de pipelines)
- 23: forense em nuvem (coleta e preservação de evidências)
- 27: métricas

## Referências

- NIST SP 800-61 (Rev. 2 e Rev. 3): Computer Security Incident Handling Guide e recomendações alinhadas ao CSF 2.0
- ISO/IEC 27035 (partes 1, 2 e 3): gestão de incidentes de segurança da informação
- AWS Security Incident Response Guide; guias de resposta a incidentes da Microsoft e do Google Cloud
- MITRE ATT&CK for Cloud
- LGPD (art. 48) e Resolução CD/ANPD nº 15/2024
