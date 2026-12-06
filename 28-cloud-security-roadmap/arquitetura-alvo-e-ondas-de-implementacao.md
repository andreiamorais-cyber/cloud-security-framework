# Arquitetura-Alvo e Ondas de Implementação

> **Objetivo pedagógico:** descrever a **arquitetura-alvo** de segurança em nuvem como um conjunto de capacidades, organizar o catálogo de **iniciativas por domínio** e sequenciá-lo em **ondas de implementação**, respeitando dependências, capacidade e janelas de mudança.

## 1. Arquitetura-alvo por capacidades

```mermaid
flowchart TD
    A["Fundação: estrutura de contas, hierarquia, inventário e políticas preventivas"] --> B["Identidade: federação, acesso temporário e identidades de carga sem chaves"]
    A --> C["Visibilidade: registros centralizados e imutáveis, detecção e postura"]
    B --> D["Proteção de dados: perímetros, criptografia, chaves e backups imutáveis"]
    C --> D
    B --> E["Cargas e DevSecOps: IaC como caminho único, imagens assinadas e pipelines federados"]
    C --> F["Resposta e resiliência: playbooks, automação segura, forense e testes de recuperação"]
    D --> F
    E --> F
    G["Governança e medição: métricas como código, relatórios e auditorias"] -.-> A
    G -.-> F
```

| Capacidade | Estado-alvo (resumo) | Pastas de apoio |
|---|---|---|
| Fundação | Estrutura de contas por função, políticas preventivas herdadas, inventário completo e criação de ambientes por IaC | 05, 12 e 24 a 26 |
| Identidade | Federação com o provedor corporativo, MFA resistente a phishing, acesso temporário, sem chaves de longa duração | 06 e 07 |
| Visibilidade | Registros centralizados e imutáveis em conta ou projeto separado, detecções validadas e postura contínua | 13 e 17 |
| Dados | Acesso privado, perímetros, criptografia com chaves próprias para dados restritos, classificação e backups imutáveis | 09 e 10 |
| Cargas e DevSecOps | Linha de base de VMs, contêineres e funções, imagens assinadas, pipelines com identidade federada | 18 a 21 |
| Resposta e resiliência | Playbooks por cenário, evidências preservadas, exercícios e recuperação a partir de ambiente isolado | 22 e 23 |
| Governança e medição | Métricas como código, relatórios por público, auditorias e gestão de exceções | 27 e 29 |

## 2. Catálogo de iniciativas por domínio (exemplo)

| ID | Domínio | Iniciativa | Dependências | Onda |
|---|---|---|---|---|
| INI-01 | Identidade | MFA resistente a phishing para administradores e proteção das contas de maior privilégio | Nenhuma | 1 |
| INI-02 | Fundação | Inventário completo e reconciliação de contas, assinaturas e projetos | Nenhuma | 1 |
| INI-03 | Visibilidade | Registros de auditoria centralizados e imutáveis, em todas as regiões | INI-02 | 1 |
| INI-04 | Dados | Bloqueio de acesso público por política e correção das exposições | INI-02 | 1 |
| INI-05 | Fundação | Políticas preventivas por organização (regiões, serviços de segurança e perímetros), em modo de teste e depois impostas | INI-02 e INI-03 | 2 |
| INI-06 | Identidade | Eliminação de credenciais de longa duração e federação de identidade de carga | INI-01 e INI-02 | 2 |
| INI-07 | Visibilidade | Serviços de detecção e postura em todas as contas, com roteamento de achados aos donos | INI-03 | 2 |
| INI-08 | Dados | Chaves gerenciadas pelo cliente por classificação e acesso privado | INI-04 | 2 |
| INI-09 | DevSecOps | IaC como caminho único, com módulos seguros e verificação de políticas; pipelines federados | INI-05 e INI-06 | 3 |
| INI-10 | Resiliência | Backups imutáveis em ambiente isolado e testes de recuperação | INI-04 | 3 |
| INI-11 | Resposta | Playbooks, automação segura de contenção e preservação de evidências | INI-03 e INI-07 | 3 |
| INI-12 | Detecção | Catálogo de detecções validado por equipe roxa | INI-03 e INI-07 | 3 |
| INI-13 | Cargas | Linha de base de VMs, contêineres e funções, com assinatura e varredura contínua | INI-09 | 3 |
| INI-14 | Governança | Métricas como código e relatórios por público | INI-02 e INI-07 | 3 |
| INI-15 | Otimização | Quantificação de risco, testes contínuos de controles e proteção de cargas de IA | INI-12 e INI-14 | 4 |

## 3. Ondas de implementação (exemplo para 24 meses)

```mermaid
gantt
    title Roadmap de segurança em nuvem (exemplo)
    dateFormat  YYYY-MM-DD
    axisFormat  %m/%Y
    section Onda 1 Ganhos rápidos e fundação
    MFA resistente a phishing para administradores :i1, 2027-01-04, 45d
    Inventário e reconciliação de contas :i2, 2027-01-04, 60d
    Registros centralizados e imutáveis :i3, after i2, 60d
    Bloqueio de acesso público :i4, after i2, 45d
    section Onda 2 Prevenção e identidade
    Políticas preventivas por organização :i5, after i3, 90d
    Eliminação de credenciais de longa duração :i6, after i1, 120d
    Detecção e postura em todas as contas :i7, after i3, 90d
    Chaves e acesso privado a dados :i8, after i4, 120d
    section Onda 3 Automação e resiliência
    IaC como caminho único e pipelines federados :i9, after i5, 150d
    Backups imutáveis e testes de recuperação :i10, after i4, 150d
    Playbooks e automação segura de resposta :i11, after i7, 120d
    Catálogo de detecções validado :i12, after i7, 120d
    section Onda 4 Otimização
    Métricas como código e relatórios :i14, after i7, 120d
    Quantificação de risco e testes contínuos :i15, after i12, 180d
```

| Onda | Período | Foco | Entregas principais | Critérios de saída |
|---|---|---|---|---|
| 1 | 0 a 4 meses | Ganhos rápidos e fundação mínima | MFA para administradores, inventário, registros imutáveis e bloqueio de acesso público | 100% das contas inventariadas; 0 exposições públicas não aprovadas; registros em todas as contas |
| 2 | 4 a 10 meses | Prevenção, identidade e dados | Políticas preventivas, eliminação de chaves, detecção e postura, acesso privado | 0 chaves privilegiadas de longa duração; 100% das contas com detecção; políticas impostas |
| 3 | 10 a 18 meses | Automação e resiliência | IaC como caminho único, backups imutáveis, playbooks, catálogo de detecções, linha de base de cargas | 80% das implantações por IaC; recuperação testada nos sistemas críticos; MTTA dentro das metas |
| 4 | 18 a 24 meses | Otimização | Métricas como código, quantificação de risco e testes contínuos | Relatórios automáticos; testes contínuos de controles críticos |

As ondas **não são cascatas rígidas**: iniciativas sem dependência podem avançar antes, desde que respeitem a capacidade das equipes.

## 4. Gestão de capacidade e janelas de mudança

| Aspecto | Prática |
|---|---|
| Capacidade das equipes | Limitar o trabalho em andamento por equipe; negociar com o planejamento de produto |
| Janelas de mudança | Alterações de políticas preventivas e de rede fora de períodos críticos (fechamentos, campanhas e congelamentos) |
| Introdução gradual | Modo de teste, comunicação, ambientes de homologação e produção em etapas (pastas 24 a 26) |
| Dependências externas | Fornecedores, auditorias e mudanças regulatórias com folga no cronograma |
| Caminho pavimentado | Módulos, modelos e automação que tornam a conformidade o caminho mais fácil |

## 5. Exemplo prático: marcos e resultados da onda 1

| Marco | Resultado | Indicador (pasta 27) |
|---|---|---|
| Mês 1 | MFA resistente a phishing para 100% dos administradores | IDN-002 = 100% |
| Mês 2 | Inventário reconciliado: 48 contas, 120 projetos e 14 assinaturas | GOV-001 = 100% |
| Mês 3 | Registros centralizados e imutáveis em 100% das contas | DET-001 = 100% |
| Mês 4 | 31 recursos públicos corrigidos; política que impede novas exposições | DAT-001 = 0 |
| Decisão | Passagem para a onda 2, aprovada pelo comitê com base nos critérios de saída | |

## 6. Casos de uso corporativos

- Roadmap de 24 meses com ondas, marcos e critérios de saída por onda.
- Sequenciamento de iniciativas por dependência e por janela de mudança.
- Roadmap por provedor, com execução detalhada nas pastas 24 a 26.

## 7. Normas e frameworks relevantes

- NIST CSF 2.0; CIS Controls v8; CSA CCM v4; frameworks de adoção de nuvem dos provedores
- ISO/IEC 27001:2022 (planejamento e melhoria); COBIT 2019 (gestão de portfólio)
- Pastas 05, 12, 21 e 24 a 27 deste repositório

## 8. Checklist operacional: arquitetura-alvo e ondas

- [ ] Arquitetura-alvo descrita por capacidades, com estado-alvo e pastas de apoio
- [ ] Catálogo de iniciativas com dono, dependências, onda e métricas de sucesso
- [ ] Ondas com marcos e critérios de saída mensuráveis
- [ ] Capacidade das equipes e janelas de mudança consideradas
- [ ] Introdução gradual de controles preventivos (modo de teste e comunicação)
- [ ] Plano por provedor ligado às pastas 24 a 26
- [ ] Revisão trimestral do cronograma

## 9. Referências

- Frameworks de adoção de nuvem (Azure CAF, AWS CAF e Google Cloud Adoption Framework).
- NIST. Cybersecurity Framework 2.0.
- Pastas 05, 12, 24 a 27 deste repositório.
