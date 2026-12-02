# 23 Forense Digital em Nuvem

## Objetivo

Investigar incidentes em ambientes de nuvem de forma técnica, rastreável e juridicamente defensável: compreender os princípios e os desafios da forense em nuvem, preparar a organização com prontidão forense e preservação de evidências, coletar evidências de máquinas virtuais (discos, memória e rede), do plano de controle, da identidade e de SaaS, analisar artefatos e construir linhas do tempo, tratar contêineres, Kubernetes e cargas sem servidor, e documentar tudo com cadeia de custódia, relatórios e atenção aos aspectos legais.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Fundamentos e desafios"] --> B["2. Prontidão e preservação"]
    B --> C["3. Coleta em IaaS"]
    C --> D["4. Plano de controle, identidade e SaaS"]
    D --> E["5. Análise e linha do tempo"]
    E --> F["6. Contêineres, Kubernetes e sem servidor"]
    F --> G["7. Relatórios, custódia e aspectos legais"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [fundamentos-de-forense-digital-em-nuvem.md](fundamentos-de-forense-digital-em-nuvem.md) | Princípios, normas, desafios da nuvem, responsabilidades e processo forense |
| 2 | [prontidao-forense-e-preservacao-de-evidencias.md](prontidao-forense-e-preservacao-de-evidencias.md) | Conta forense, armazenamento imutável, integridade, custódia e ambientes de análise |
| 3 | [coleta-de-evidencias-em-iaas-discos-memoria-e-rede.md](coleta-de-evidencias-em-iaas-discos-memoria-e-rede.md) | Instantâneos, memória, rede, metadados e coleta ao vivo versus pós-morte |
| 4 | [evidencias-de-plano-de-controle-identidade-e-saas.md](evidencias-de-plano-de-controle-identidade-e-saas.md) | Registros de auditoria, retenção, integridade, identidade e exportação de SaaS |
| 5 | [analise-forense-linha-do-tempo-e-artefatos.md](analise-forense-linha-do-tempo-e-artefatos.md) | Montagem somente leitura, super linha do tempo, artefatos e memória |
| 6 | [forense-de-conteineres-kubernetes-e-sem-servidor.md](forense-de-conteineres-kubernetes-e-sem-servidor.md) | Evidências efêmeras, pods, nós, funções e serviços gerenciados |
| 7 | [relatorios-cadeia-de-custodia-aspectos-legais-modelos-e-checklist.md](relatorios-cadeia-de-custodia-aspectos-legais-modelos-e-checklist.md) | Cadeia de custódia, relatório forense, requisitos legais, indicadores e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-forense-em-nuvem.md](casos-de-uso-e-erros-comuns-em-forense-em-nuvem.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- Preservar antes de analisar: nunca trabalhar sobre a evidência original
- Documentar tudo: quem, o quê, quando, onde, como e por quê, com verificação de integridade
- Em nuvem, os registros e os instantâneos são a evidência: a prontidão antes do incidente define a qualidade da investigação
- Minimizar a alteração do estado, e registrar toda alteração inevitável
- Reprodutibilidade: outra pessoa deve conseguir repetir a análise e chegar ao mesmo resultado
- Atenção à legislação, à privacidade e à localização dos dados em todas as etapas

## Relação com outras pastas

- 02: responsabilidade compartilhada (o que o provedor entrega de evidência)
- 06 e 10: identidade, chaves e criptografia (acesso a evidências criptografadas)
- 09: proteção de dados e retenção
- 11: conformidade e requisitos legais
- 13: monitoramento e registros
- 18, 19 e 20: cargas, contêineres e Kubernetes
- 22: resposta a incidentes (contenção, comunicação e playbooks)
- 24 a 26: segurança específica de Azure, AWS e Google Cloud

## Referências

- ISO/IEC 27037, 27041, 27042 e 27043
- NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response
- NIST IR 8006: NIST Cloud Computing Forensic Science Challenges
- Código de Processo Penal, arts. 158-A a 158-F (cadeia de custódia)
- Lei 12.965/2014 (Marco Civil da Internet) e Lei 13.709/2018 (LGPD)
