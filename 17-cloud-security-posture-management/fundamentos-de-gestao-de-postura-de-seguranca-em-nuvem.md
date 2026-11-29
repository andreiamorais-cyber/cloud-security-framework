# Fundamentos de Gestão de Postura de Segurança em Nuvem

> **Objetivo pedagógico:** compreender o que é a gestão de postura de segurança em nuvem (CSPM) e por que ela é necessária; distinguir postura, vulnerabilidades, avaliações e proteção de cargas; conhecer a família de capacidades (CIEM, DSPM, KSPM, SSPM, verificação de IaC e CNAPP); identificar as categorias de má configuração mais frequentes; conhecer a oferta nativa dos provedores; e aplicar o ciclo da gestão de postura (inventariar, avaliar, priorizar, corrigir, prevenir e monitorar).

## 1. O que é postura de segurança em nuvem

**Postura de segurança** é o estado da configuração de um ambiente em relação ao estado desejado: a linha de base de segurança, os padrões do setor e os requisitos regulatórios. A **gestão de postura de segurança em nuvem** (*Cloud Security Posture Management*, CSPM, termo popularizado pela Gartner) é a prática, normalmente apoiada por ferramentas, de **avaliar continuamente** as configurações de recursos de nuvem, **identificar desvios**, **priorizar** e **corrigir ou prevenir** esses desvios.

| Elemento | Descrição |
|---|---|
| Estado desejado | Linha de base de controles (pasta 12) e padrões adotados (CIS, CSA CCM, NIST e normas setoriais) |
| Estado real | Configuração observada nos recursos, por APIs dos provedores |
| Desvio | Diferença entre o real e o desejado |
| Deriva (*drift*) | Desvio que surge ao longo do tempo por alterações manuais ou por mudanças fora do processo |
| Postura | Resultado agregado: conformidade, risco e tendência |

## 2. Por que a postura importa em nuvem

| Fato | Consequência |
|---|---|
| Recursos são criados por APIs, em segundos, por muitas equipes | Milhares de configurações mudam sem revisão central |
| Um único parâmetro pode expor dados ou permissões (acesso público, regra de rede, política de identidade) | Pequenos erros têm grande impacto |
| Muitos incidentes de nuvem decorrem de má configuração e de credenciais, e não de vulnerabilidades de software | A postura é um dos controles mais eficazes |
| O ambiente muda mais rápido que auditorias periódicas | Avaliações pontuais ficam desatualizadas |
| Multinuvem e múltiplas contas ampliam a inconsistência | Padronização e visibilidade centralizada são necessárias |
| A responsabilidade pela configuração é do cliente | O provedor oferece os controles; o cliente os configura (pasta 02) |

## 3. Postura, vulnerabilidades, avaliações e proteção de cargas

| Disciplina | Foco | Natureza | Pasta |
|---|---|---|---|
| Gestão de postura (CSPM) | **Configuração** de recursos, identidades e serviços | Contínua e automatizada | Esta pasta |
| Gestão de vulnerabilidades | **Falhas de software** (CVEs) em ativos | Contínua | 15 |
| Avaliações de segurança | Verificação **pontual e aprofundada** por especialistas | Periódica | 16 |
| Proteção de cargas de trabalho (CWPP) | Proteção **em tempo de execução** de máquinas, contêineres e funções | Contínua | 18 |
| Monitoramento e detecção | Atividade **suspeita** e eventos | Contínua | 13 |

Na prática, as plataformas comerciais combinam essas capacidades. Ainda assim, mantenha **donos, processos e indicadores claros** para cada uma, a fim de evitar lacunas e duplicações.

## 4. A família de siglas

| Sigla | Nome | Foco |
|---|---|---|
| CSPM | Gestão de postura de segurança em nuvem | Configuração de recursos de IaaS, PaaS e serviços |
| CIEM | Gestão de direitos de infraestrutura em nuvem | Permissões efetivas, excessivas e não usadas; caminhos de escalonamento |
| DSPM | Gestão de postura de segurança de dados | Descoberta e classificação de dados, exposição e acessos |
| KSPM | Gestão de postura de segurança de Kubernetes | Configuração de clusters, RBAC e cargas |
| SSPM | Gestão de postura de segurança de SaaS | Configuração e integrações de aplicações SaaS |
| Verificação de IaC | Análise de infraestrutura como código | Prevenção antes da implantação |
| CWPP | Proteção de cargas de trabalho em nuvem | Proteção em tempo de execução (pasta 18) |
| CNAPP | Plataforma de proteção de aplicações nativas de nuvem | Convergência de CSPM, CWPP, CIEM, IaC e outros, com contexto compartilhado |
| ASPM | Gestão de postura de segurança de aplicações | Visão consolidada de riscos de código e de pipelines (pasta 21) |
| AI-SPM | Postura de segurança de IA | Inventário e configuração de modelos, de endpoints e de acessos a dados de IA |

## 5. Capacidades essenciais de um programa de postura

| Capacidade | Descrição |
|---|---|
| Inventário contínuo | Todos os recursos, contas, regiões e serviços, com relações |
| Avaliação contra padrões | Verificação das configurações contra benchmarks e políticas próprias |
| Priorização por contexto | Exposição, privilégios, dados e caminhos de ataque (arquivo 4) |
| Detecção de deriva | Alterações fora do processo, em tempo quase real |
| Correção e prevenção | Correção na origem, barreiras preventivas e remediação automática segura (arquivo 5) |
| Gestão de exceções | Supressões com justificativa, alçada e expiração |
| Evidências de conformidade | Relatórios por padrão e por escopo |
| Integrações | Tíquetes, SIEM, repositórios, pipelines e registro de riscos |
| Indicadores | Postura por conta, por equipe e por tendência |

## 6. Oferta nativa dos provedores (categorias)

| Capacidade | AWS | Azure | Google Cloud |
|---|---|---|---|
| Avaliação de configuração e padrões | Security Hub CSPM (padrões como AWS Foundational Security Best Practices e CIS); AWS Config (regras e pacotes de conformidade) | Defender for Cloud, com recomendações e o Microsoft Cloud Security Benchmark | Security Command Center, com o Security Health Analytics |
| Prevenção por política | Políticas de controle de serviços (SCPs) e políticas de declaração de recursos | Azure Policy (efeitos como Audit, Deny e DeployIfNotExists) | Políticas organizacionais (restrições) |
| Contexto e caminhos de ataque | Capacidades de exposição e de correlação do AWS Security Hub | Análise de caminhos de ataque e grafo de segurança do Defender CSPM | Pontuação e caminhos de exposição de ataque no SCC, conforme o nível contratado |
| Permissões e acesso externo | IAM Access Analyzer (acesso externo e acesso não usado) | Gestão de permissões no Entra e recomendações de funções | Recomendador de IAM |
| Dados sensíveis | Amazon Macie | Microsoft Purview e Defender CSPM | Sensitive Data Protection |

Os nomes, os níveis de licenciamento e as capacidades mudam com frequência: **confirme na documentação vigente** antes de decidir.

## 7. Categorias de má configuração mais frequentes

| Categoria | Exemplos | Pasta de referência |
|---|---|---|
| Exposição de dados | Armazenamento público, instantâneos compartilhados, bancos acessíveis da internet | 09 |
| Identidade e acesso | Contas sem MFA, permissões excessivas, chaves antigas, relações de confiança amplas | 06 |
| Rede | Portas de administração abertas, regras amplas, ausência de segmentação e de controle de saída | 08 |
| Criptografia e chaves | Dados sem criptografia, chaves sem rotação ou sem proteção contra exclusão | 10 |
| Registros e monitoramento | Trilhas desabilitadas, registros sem retenção ou sem integridade, detectores desativados | 13 |
| Computação | Metadados sem sessão obrigatória, imagens antigas, agentes ausentes | 15 e 18 |
| Contêineres e Kubernetes | API exposta, privilégios excessivos, ausência de políticas de admissão | 19 e 20 |
| Governança | Contas fora da organização, regiões não aprovadas, ausência de etiquetas e de políticas organizacionais | 03 |
| Resiliência | Backups ausentes, sem isolamento ou não testados | 09 |
| SaaS | Compartilhamentos públicos, consentimentos amplos, MFA não obrigatório | 12, arquivo 6 |

## 8. Ciclo da gestão de postura

```mermaid
flowchart TD
    A["1. Inventariar: contas, recursos e relações, com dono e criticidade"] --> B["2. Avaliar: verificar as configurações contra padrões e políticas"]
    B --> C["3. Priorizar: exposição, privilégios, dados e caminhos de ataque"]
    C --> D["4. Corrigir: na origem (IaC e módulos) e, quando seguro, por remediação automática"]
    D --> E["5. Prevenir: barreiras preventivas e verificação no pipeline"]
    E --> F["6. Monitorar: deriva, novos desvios e tendência"]
    F --> G["7. Reportar e melhorar: indicadores, exceções e causas sistêmicas"]
    G --> A
```

## 9. Exemplo prático: do descobrimento ao ganho de postura

| Etapa | Resultado |
|---|---|
| Situação inicial | 48 contas em 3 provedores; verificações manuais trimestrais; sem visão unificada |
| Inventário | 14.300 recursos; 7 contas fora da organização; 31% dos recursos sem dono |
| Avaliação | 9.800 desvios em relação à linha de base |
| Priorização por contexto | 160 com risco crítico ou alto (expostos, com dados sensíveis ou com privilégios amplos) |
| Correção | 11 causas raiz tratadas por módulos de IaC e por políticas preventivas; 62% dos desvios eliminados em 60 dias |
| Prevenção | Políticas organizacionais impedem acesso público e regiões não aprovadas; verificação de IaC no pipeline |
| Resultado | Conformidade com a linha de base de 61% para 94% em 4 meses; deriva monitorada em tempo quase real |

## 10. Casos de uso corporativos

- Programa de postura contínua com dono, indicadores e relatório mensal ao comitê.
- Evidências contínuas de conformidade para auditorias e clientes.
- Detecção de deriva e de contas fora da organização.

## 11. Normas e frameworks relevantes

- NIST SP 800-53 Rev. 5 (CM-2, linha de base de configuração; CM-6, definições de configuração; CA-7, monitoramento contínuo; RA-5)
- ISO/IEC 27002:2022 (8.9, gestão de configuração; 5.23, segurança da informação para uso de serviços em nuvem); ISO/IEC 27017:2015; CIS Controls v8.1 (controle 4, configuração segura)
- CIS Foundations Benchmarks; CSA CCM v4 (CCC e IVS); Microsoft Cloud Security Benchmark; AWS Foundational Security Best Practices

## 12. Checklist operacional: base da gestão de postura

- [ ] Programa de postura com escopo, dono, política e indicadores aprovados
- [ ] Linha de base e padrões definidos (pasta 12) e mapeados às políticas da ferramenta
- [ ] Inventário contínuo de contas, recursos e relações, com dono e criticidade
- [ ] Papéis e responsabilidades entre plataforma, segurança e equipes de produto definidos
- [ ] Diferença e integração entre postura, vulnerabilidades, avaliações e proteção de cargas documentadas
- [ ] Capacidades complementares (CIEM, DSPM, KSPM e SSPM) avaliadas conforme o risco
- [ ] Revisão anual do programa

## 13. Referências

- CIS. CIS Foundations Benchmarks para AWS, Azure e Google Cloud.
- Cloud Security Alliance. Cloud Controls Matrix v4.
- Dempsey, K. et al. NIST SP 800-137: Information Security Continuous Monitoring. 2011.
- Documentação de AWS Security Hub CSPM, Microsoft Defender for Cloud e Google Security Command Center (versões vigentes).
- Pastas 02, 12, 15 e 16 deste repositório.
