# 29 Auditorias de Segurança em Nuvem

## Objetivo

Planejar, executar e reportar auditorias de segurança em nuvem com rigor e independência: compreender os tipos de auditoria e as normas aplicáveis, definir o escopo por risco, coletar e avaliar evidências, testar o desenho e a eficácia dos controles por domínio, apoiar-se em relatórios de terceiros, redigir achados e relatórios, acompanhar a correção e evoluir para a auditoria contínua.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Fundamentos"] --> B["2. Planejamento e escopo"]
    B --> C["3. Evidências e testes"]
    C --> D["4. Programas por domínio"]
    D --> E["5. Conformidade e terceiros"]
    E --> F["6. Achados e relatório"]
    F --> G["7. Acompanhamento e auditoria contínua"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [fundamentos-de-auditoria-de-seguranca-em-nuvem.md](fundamentos-de-auditoria-de-seguranca-em-nuvem.md) | Tipos de auditoria, normas, modelo de três linhas e ciclo de auditoria |
| 2 | [planejamento-escopo-e-abordagem-baseada-em-risco.md](planejamento-escopo-e-abordagem-baseada-em-risco.md) | Universo de auditoria, critérios, matriz de riscos e controles, amostragem e acessos |
| 3 | [coleta-de-evidencias-e-testes-de-controles.md](coleta-de-evidencias-e-testes-de-controles.md) | Tipos e confiabilidade de evidências, testes de desenho e de eficácia, coleta somente leitura |
| 4 | [programas-de-trabalho-por-dominio.md](programas-de-trabalho-por-dominio.md) | Procedimentos de teste por domínio de segurança em nuvem |
| 5 | [auditoria-de-conformidade-e-relatorios-de-terceiros.md](auditoria-de-conformidade-e-relatorios-de-terceiros.md) | SOC 2, ISO/IEC 27001, CSA STAR, PCI DSS, regulação e leitura de relatórios |
| 6 | [achados-classificacao-e-relatorio-de-auditoria.md](achados-classificacao-e-relatorio-de-auditoria.md) | Estrutura de achados, severidade, resposta da gestão e relatório |
| 7 | [acompanhamento-auditoria-continua-modelos-e-checklist.md](acompanhamento-auditoria-continua-modelos-e-checklist.md) | Verificação de correção, auditoria contínua, modelos e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-auditoria-de-seguranca-em-nuvem.md](casos-de-uso-e-erros-comuns-em-auditoria-de-seguranca-em-nuvem.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- Independência, objetividade e competência: a auditoria avalia, e não executa nem decide pela gestão
- Abordagem baseada em risco: o esforço se concentra onde o risco e a incerteza são maiores
- Evidência suficiente e apropriada: toda conclusão é rastreável a evidências confiáveis
- Responsabilidade compartilhada: auditar o que é do cliente e confiar, com critério, no que é do provedor
- Coleta com privilégio mínimo e somente leitura, com proteção dos dados auditados
- Normas e prazos regulatórios mudam: confirmar sempre as versões vigentes

## Relação com outras pastas

- 02, 03 e 11: responsabilidade compartilhada, governança e conformidade
- 12 e 16: controles e avaliações de segurança
- 17 e 27: postura e métricas como fonte de evidência
- 22 e 23: resposta a incidentes e forense
- 24 a 26: comandos e controles por provedor
- 28: roadmap, que recebe os achados como insumo
- 30: estudos de caso

## Referências

- ISO 19011:2018; ISO/IEC 27007:2020; ISO/IEC TS 27008:2019
- IIA: Modelo de Três Linhas e Normas Globais de Auditoria Interna
- ISACA: ITAF e COBIT 2019
- AICPA: Critérios dos Serviços de Confiança (SOC 2)
- CSA: Cloud Controls Matrix v4 e programa STAR
