# 18 Proteção de Cargas de Trabalho em Nuvem

## Objetivo

Proteger as cargas de trabalho que executam o negócio em nuvem (máquinas virtuais, contêineres, funções sem servidor e serviços gerenciados) em todas as fases: construção, implantação e execução. Compreender as camadas de proteção, endurecer máquinas virtuais, detectar e responder a ameaças em tempo de execução, proteger funções sem servidor e serviços gerenciados, controlar aplicações e a integridade, proteger contra malware, garantir identidade, segredos e rede por carga, e operar o programa com indicadores e resposta a incidentes.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Fundamentos e camadas"] --> B["2. Máquinas virtuais"]
    B --> C["3. Tempo de execução: detecção e resposta"]
    C --> D["4. Funções sem servidor e serviços gerenciados"]
    D --> E["5. Aplicações, integridade e malware"]
    E --> F["6. Identidade, segredos e rede"]
    F --> G["7. Operação, resposta e indicadores"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [fundamentos-de-protecao-de-cargas-de-trabalho-em-nuvem.md](fundamentos-de-protecao-de-cargas-de-trabalho-em-nuvem.md) | Tipos de carga, ameaças, camadas de proteção e responsabilidade compartilhada |
| 2 | [endurecimento-e-protecao-de-maquinas-virtuais.md](endurecimento-e-protecao-de-maquinas-virtuais.md) | Imagens endurecidas, acesso seguro, metadados, inicialização confiável e auditoria |
| 3 | [protecao-em-tempo-de-execucao-deteccao-e-resposta.md](protecao-em-tempo-de-execucao-deteccao-e-resposta.md) | Detecção por comportamento, eBPF, regras e serviços gerenciados de detecção |
| 4 | [funcoes-sem-servidor-e-servicos-gerenciados.md](funcoes-sem-servidor-e-servicos-gerenciados.md) | Segurança de funções, contêineres sem servidor e serviços gerenciados |
| 5 | [controle-de-aplicacoes-integridade-e-protecao-contra-malware.md](controle-de-aplicacoes-integridade-e-protecao-contra-malware.md) | Lista de permissão, integridade de arquivos, malware e execução restritiva |
| 6 | [identidade-segredos-e-rede-das-cargas-de-trabalho.md](identidade-segredos-e-rede-das-cargas-de-trabalho.md) | Identidade de carga, segredos, microssegmentação e proteção do serviço de metadados |
| 7 | [operacao-resposta-indicadores-modelos-e-checklist.md](operacao-resposta-indicadores-modelos-e-checklist.md) | Cobertura de agentes, contenção, forense, indicadores, modelos e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-protecao-de-cargas-de-trabalho.md](casos-de-uso-e-erros-comuns-em-protecao-de-cargas-de-trabalho.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- Proteger em três fases: construir seguro, implantar apenas o que é confiável e vigiar a execução
- Cargas devem ser mínimas, imutáveis e substituíveis: corrigir reconstruindo, e não editando em produção
- A identidade da carga é o novo perímetro: privilégio mínimo, credenciais temporárias e sem chaves fixas
- Visibilidade em execução é indispensável: o que não é observado não pode ser detectado nem contido
- Contenção planejada e testada: isolar sem destruir evidências
- Proteção proporcional ao tipo de carga e à criticidade, com cobertura medida

## Relação com outras pastas

- 02: responsabilidade compartilhada (o que é do provedor e do cliente em cada tipo de carga)
- 06 a 08: identidade, Zero Trust e rede
- 10: criptografia, chaves e segredos
- 13: monitoramento e detecção (registros e alertas das cargas)
- 14: modelagem de ameaças (ameaças a cargas)
- 15: vulnerabilidades e patches
- 17: postura de configuração
- 19 e 20: contêineres e Kubernetes (aprofundamento)
- 21: DevSecOps (construção segura)
- 22 e 23: resposta a incidentes e forense em nuvem

## Referências

- NIST SP 800-190: Application Container Security Guide
- NIST SP 800-123: Guide to General Server Security
- NIST SP 800-53 Rev. 5 (SI-3, SI-4, SI-7, CM-7 e SC-39)
- CIS Benchmarks de sistemas operacionais e de contêineres; DISA STIGs
- MITRE ATT&CK for Cloud e para contêineres
