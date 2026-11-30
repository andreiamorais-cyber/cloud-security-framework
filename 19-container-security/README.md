# 19 Segurança de Contêineres

## Objetivo

Proteger contêineres em todo o seu ciclo de vida (construir, distribuir e executar): compreender como o isolamento funciona e onde ele falha, construir imagens mínimas e seguras, proteger registros e a cadeia de suprimentos com assinatura e atestações, configurar a execução com privilégio mínimo e isolamento reforçado, endurecer hosts, redes e segredos, testar e auditar contra benchmarks, e operar com indicadores, resposta a incidentes e preservação de evidências.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Fundamentos e isolamento"] --> B["2. Construção de imagens"]
    B --> C["3. Registros, assinatura e cadeia"]
    C --> D["4. Execução e isolamento"]
    D --> E["5. Hosts, redes e segredos"]
    E --> F["6. Testes, auditoria e conformidade"]
    F --> G["7. Operação e incidentes"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [fundamentos-de-seguranca-de-conteineres.md](fundamentos-de-seguranca-de-conteineres.md) | Primitivos de isolamento, modelo de ameaças e áreas de risco do NIST SP 800-190 |
| 2 | [construcao-segura-de-imagens-e-dockerfiles.md](construcao-segura-de-imagens-e-dockerfiles.md) | Dockerfiles seguros, imagens mínimas, segredos de construção e verificação |
| 3 | [registros-assinatura-e-cadeia-de-suprimentos-de-imagens.md](registros-assinatura-e-cadeia-de-suprimentos-de-imagens.md) | Registros privados, imutabilidade, cosign, atestações, SBOM e SLSA |
| 4 | [configuracao-segura-de-execucao-e-isolamento.md](configuracao-segura-de-execucao-e-isolamento.md) | Privilégios, capacidades, seccomp, modo sem raiz, vias de escape e runtimes isolados |
| 5 | [hosts-redes-e-segredos-de-conteineres.md](hosts-redes-e-segredos-de-conteineres.md) | Sistemas operacionais otimizados, socket do daemon, redes, segredos, volumes e registros |
| 6 | [testes-auditoria-e-conformidade-de-conteineres.md](testes-auditoria-e-conformidade-de-conteineres.md) | CIS Docker Benchmark, política como código para Dockerfiles, auditoria e evidências |
| 7 | [operacao-incidentes-indicadores-modelos-e-checklist.md](operacao-incidentes-indicadores-modelos-e-checklist.md) | Inventário, resposta a contêiner comprometido, indicadores, modelos e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-seguranca-de-conteineres.md](casos-de-uso-e-erros-comuns-em-seguranca-de-conteineres.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- Contêineres compartilham o kernel do host: o isolamento é de processos, e não de máquinas
- Imagens são a unidade de risco: mínimas, assinadas, atualizadas e rastreáveis
- Executar com o mínimo: sem privilégios, sem raiz, sistema de arquivos somente leitura e sem acesso ao host
- Nunca expor o socket do daemon nem montar caminhos sensíveis do host
- Segredos nunca em imagens, em variáveis expostas nem em camadas de construção
- Contêineres são descartáveis: investigar preservando evidências e substituir por imagem confiável

## Relação com outras pastas

- 05 e 08: arquitetura e rede
- 06 e 10: identidade, criptografia, assinatura e segredos
- 13: monitoramento e registros
- 15: vulnerabilidades e cadeia de suprimentos (varredura, SBOM e VEX)
- 17: postura de configuração
- 18: proteção de cargas (detecção em tempo de execução)
- 20: Kubernetes (orquestração, RBAC, admissão e políticas de rede)
- 21: DevSecOps (pipelines)
- 22 e 23: resposta a incidentes e forense

## Referências

- NIST SP 800-190: Application Container Security Guide
- CIS Docker Benchmark e CIS Kubernetes Benchmark
- Open Container Initiative (OCI): especificações de imagem, de execução e de distribuição
- PCI SSC: Information Supplement, Guidance for Containers and Container Orchestration Tools
- SLSA (Supply-chain Levels for Software Artifacts); Sigstore
- MITRE ATT&CK for Containers
