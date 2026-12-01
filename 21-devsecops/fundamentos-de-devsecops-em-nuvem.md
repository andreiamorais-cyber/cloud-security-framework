# Fundamentos de DevSecOps em Nuvem

> **Objetivo pedagógico:** compreender o que é DevSecOps e por que a nuvem o torna indispensável; relacionar as fases do ciclo de vida de entrega com as atividades de segurança (planejar, codificar, construir, testar, liberar, implantar, operar e monitorar); aplicar os conceitos de *shift-left* e *shift-right*; entender os papéis (equipes de produto, plataforma, segurança e campeões); adotar a ideia de **via pavimentada** (*paved road*); e conhecer as referências (SSDF, NIST SP 800-204C, DSOMM, SAMM e métricas DORA).

## 1. O que é DevSecOps

**DevSecOps** é a prática de integrar a segurança a todas as fases do desenvolvimento e da operação de software, **automatizando controles**, compartilhando responsabilidades e dando **feedback rápido** às equipes, sem criar gargalos de entrega.

| Antes (segurança como etapa final) | Com DevSecOps |
|---|---|
| Revisão de segurança antes do lançamento, por uma equipe central | Controles automatizados em cada alteração, com revisão humana focada nos riscos altos |
| Descoberta tardia de falhas, com correção cara | Descoberta no momento da alteração, com correção barata |
| Segurança como responsabilidade de um departamento | Responsabilidade compartilhada, com donos claros |
| Políticas em documentos | Políticas como código, verificadas automaticamente |
| Lançamentos lentos e raros | Entregas frequentes, pequenas e reversíveis |

## 2. Por que a nuvem torna o DevSecOps indispensável

| Característica da nuvem | Consequência |
|---|---|
| Infraestrutura definida por código e criada por APIs | A configuração insegura é um defeito de código: pode ser verificada no pipeline |
| Mudanças muito frequentes | Revisões manuais não escalam |
| Pipelines com acesso direto à produção | O pipeline é um alvo de alto valor (arquivo 4) |
| Muitas equipes e contas | Padronização e guardrails automatizados são necessários |
| Cadeia de suprimentos complexa (imagens, bibliotecas e ações de terceiros) | Verificação e proveniência contínuas (pastas 15 e 19) |
| Responsabilidade compartilhada com o provedor | O cliente é responsável por código, configuração e identidade (pasta 02) |

## 3. Ciclo de vida e atividades de segurança

```mermaid
flowchart LR
    A["Planejar: requisitos de segurança e modelagem de ameaças"] --> B["Codificar: padrões, revisão e ganchos no repositório"]
    B --> C["Construir: SAST, SCA, segredos, IaC e imagens"]
    C --> D["Testar: DAST, API, abuso e fuzzing"]
    D --> E["Liberar: assinatura, SBOM, proveniência e aprovação"]
    E --> F["Implantar: admissão, IaC e entrega progressiva"]
    F --> G["Operar: configuração, postura e proteção de cargas"]
    G --> H["Monitorar: detecção, resposta e feedback"]
    H --> A
    I["Shift-left: antecipar a segurança"] -.-> A
    J["Shift-right: validar e monitorar em produção"] -.-> H
```

| Fase | Atividades de segurança | Arquivo |
|---|---|---|
| Planejar | Requisitos de segurança (ASVS), modelagem de ameaças, critérios de aceitação | 2 e pasta 14 |
| Codificar | Padrões de código seguro, ganchos de pré-commit, revisão por pares, proteção de ramos, commits assinados | 2 |
| Construir | SAST, SCA, varredura de segredos, verificação de IaC, varredura e SBOM de imagens | 3 |
| Testar | DAST, testes de API, testes de abuso, fuzzing | 6 |
| Liberar | Assinatura, proveniência, aprovações e evidências | 4 e 5 |
| Implantar | IaC verificado, admissão, promoção entre ambientes e entrega progressiva | 5 e pasta 20 |
| Operar | Gestão de postura, vulnerabilidades e proteção em execução | Pastas 15, 17 e 18 |
| Monitorar | Detecção, resposta a incidentes e realimentação ao backlog | 7 e pastas 13 e 22 |

## 4. *Shift-left* e *shift-right*

| Conceito | Descrição | Exemplos |
|---|---|---|
| *Shift-left* | Antecipar a segurança para as fases iniciais, onde corrigir é mais barato | Requisitos, modelagem de ameaças, verificação no repositório e no pipeline |
| *Shift-right* | Validar e proteger em produção, onde o comportamento real aparece | Detecção em execução, testes em produção controlados, *canary tokens*, programas de divulgação de vulnerabilidades |

As duas abordagens são **complementares**: antecipar não elimina a necessidade de monitorar e responder.

## 5. Papéis e responsabilidades

| Papel | Responsabilidade |
|---|---|
| Equipes de produto (desenvolvimento e operações) | Donas da segurança do que constroem: código, dependências, configuração e correção dos achados |
| Engenharia de plataforma | Constrói e mantém a **via pavimentada**: modelos de pipeline, módulos de IaC, imagens-base, cofres de segredos e políticas |
| Segurança de aplicações e em nuvem | Define padrões e políticas, mantém ferramentas e detecções, apoia a modelagem de ameaças e atua em riscos altos |
| Campeões de segurança | Pessoas das equipes de produto, treinadas, que difundem práticas e fazem a ponte com a segurança |
| Gestão de riscos e conformidade | Integram riscos e exceções ao registro corporativo e acompanham requisitos |
| SOC | Detecta e responde, devolvendo o aprendizado às equipes |
| Direção | Patrocina e define prioridades e apetite de risco |

## 6. Via pavimentada (*paved road*)

A **via pavimentada** é o conjunto de **modelos, módulos e serviços aprovados** que tornam o caminho seguro o mais fácil.

| Componente | Exemplos |
|---|---|
| Modelos de pipeline | Fluxos de trabalho padrão com verificações de segurança embutidas, que as equipes herdam |
| Módulos de IaC seguros por padrão | Armazenamento, rede, bancos e papéis com a linha de base aplicada (pasta 17) |
| Imagens-base aprovadas | Mantidas pela plataforma, assinadas e atualizadas (pasta 19) |
| Cofre de segredos e identidade de carga | Sem chaves estáticas (pasta 18, arquivo 6) |
| Políticas de admissão e guardrails | Aplicados automaticamente (pastas 17 e 20) |
| Catálogo de serviços e *templates* | Início rápido de novos serviços com segurança embutida |
| Documentação e treinamento | Guias práticos e exemplos |

**Regra:** quem **sai** da via pavimentada assume a responsabilidade adicional de justificar e de demonstrar os controles equivalentes.

## 7. Princípios do DevSecOps

| Princípio | Descrição |
|---|---|
| Automação | Verificações repetíveis, executadas a cada alteração |
| Feedback rápido e acionável | Achados no pull request e no ambiente de desenvolvimento, com orientação de correção |
| Políticas como código | Regras versionadas, testadas e auditáveis |
| Responsabilidade compartilhada | As equipes de produto são donas da segurança do que entregam |
| Melhoria contínua | Incidentes, avaliações e métricas realimentam o processo |
| Medir resultados | Risco e tempo de correção, e não apenas número de ferramentas |
| Segurança sem atrito excessivo | Critérios proporcionais, com tempo de pipeline razoável e baixo ruído |
| Rastreabilidade | Do requisito ao código, ao artefato e à produção |

## 8. Referências e modelos

| Referência | Uso |
|---|---|
| NIST SP 800-218 (SSDF) | Práticas de desenvolvimento seguro: preparar a organização, proteger o software, produzir software bem protegido e responder a vulnerabilidades |
| NIST SP 800-204C | Implementação de DevSecOps para aplicações de microsserviços com malha de serviços |
| OWASP DSOMM (DevSecOps Maturity Model) | Modelo de maturidade com atividades por dimensão e por nível |
| OWASP SAMM | Modelo de maturidade de garantia de software |
| BSIMM | Estudo de práticas de segurança de software de organizações |
| Métricas DORA | Frequência de implantação, tempo de entrega de mudanças, taxa de falha de mudanças e tempo de recuperação: medem a **capacidade de entrega**, que a segurança não deve degradar |
| SLSA | Níveis de garantia da cadeia de suprimentos (pasta 19, arquivo 3) |
| CISA, Secure by Design | Princípios para fabricantes de software entregarem produtos seguros por padrão |

## 9. Exemplo prático: início de um programa DevSecOps

| Etapa | Ação | Resultado |
|---|---|---|
| Situação inicial | 120 repositórios; verificações de segurança manuais e tardias; pipelines diferentes em cada equipe; achados em testes de intrusão ao final do ciclo |
| Via pavimentada | Modelo de pipeline padrão com segredos, SAST, SCA, IaC e imagem; módulos de IaC seguros; imagens-base aprovadas | 78 repositórios migrados ao modelo em 4 meses |
| Responsabilidade | Cada repositório com dono; campeões de segurança em 18 equipes | Triagem de achados pelas equipes |
| Critérios | Bloqueio por segredos e por vulnerabilidades críticas novas; avisos para os demais; exceções por processo | Tempo de pipeline mantido abaixo de 12 minutos |
| Medição | Cobertura de verificações, tempo de correção e achados que chegam à produção | Achados críticos em produção reduzidos em 70% |
| Resultado | Frequência de implantação mantida (sem queda) e redução do esforço de revisão manual da segurança em 40% | |

## 10. Casos de uso corporativos

- Programa de DevSecOps com via pavimentada, campeões e métricas.
- Padronização de pipelines e de módulos de IaC seguros por padrão.
- Integração da modelagem de ameaças e dos requisitos de segurança ao fluxo de trabalho das equipes.

## 11. Normas e frameworks relevantes

- NIST SP 800-218 (SSDF); NIST SP 800-204C; NIST SP 800-53 Rev. 5 (SA-3, SA-8, SA-11 e CM-3); NIST SP 800-161 Rev. 1
- ISO/IEC 27002:2022 (8.25 a 8.31, ciclo de vida de desenvolvimento seguro, requisitos, arquitetura, codificação, testes, ambientes e gestão de mudanças); ISO/IEC 27034 (segurança de aplicações)
- OWASP SAMM e DSOMM; BSIMM; SLSA; CISA, Secure by Design

## 12. Checklist operacional: fundamentos

- [ ] Programa DevSecOps patrocinado, com responsabilidades, objetivos e métricas definidos
- [ ] Ciclo de vida mapeado às atividades de segurança por fase
- [ ] Via pavimentada (modelos de pipeline, módulos de IaC, imagens-base e cofre de segredos) disponível e documentada
- [ ] Papéis definidos: equipes de produto, plataforma, segurança e campeões
- [ ] Critérios de segurança proporcionais à criticidade, com processo de exceções
- [ ] Medição de resultados de segurança e de desempenho de entrega
- [ ] Revisão anual do programa e do modelo de maturidade

## 13. Referências

- Souppaya, M.; Scarfone, K.; Dodson, D. NIST SP 800-218: Secure Software Development Framework Version 1.1. 2022.
- Chandramouli, R.; Kautz, F.; Torres-Arias, S. NIST SP 800-204C. 2022.
- OWASP. DevSecOps Maturity Model (dsomm.owasp.org) e SAMM (owaspsamm.org).
- DORA. Research Program (dora.dev).
- Pastas 02, 12, 14 e 15 deste repositório.
