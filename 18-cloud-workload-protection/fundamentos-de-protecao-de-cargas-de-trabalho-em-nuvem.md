# Fundamentos de Proteção de Cargas de Trabalho em Nuvem

> **Objetivo pedagógico:** compreender o que é uma carga de trabalho em nuvem e o que significa protegê-la (CWPP); distinguir os tipos de carga (máquinas virtuais, contêineres, funções sem servidor e serviços gerenciados); conhecer as ameaças mais frequentes; aplicar as três fases de proteção (construção, implantação e execução); entender a responsabilidade compartilhada por tipo de carga; e montar um plano de proteção proporcional à criticidade.

## 1. O que é uma carga de trabalho

Uma **carga de trabalho** (*workload*) é o software que executa uma função de negócio e os recursos de computação que o sustentam. A **proteção de cargas de trabalho em nuvem** (*Cloud Workload Protection*, CWPP, termo popularizado pela Gartner) reúne os controles que mantêm essas cargas íntegras, confidenciais e disponíveis, **desde a construção até a execução**.

| Tipo de carga | Exemplos | Característica |
|---|---|---|
| Máquinas virtuais | Instâncias de computação em IaaS | Controle total do sistema operacional; longa duração; maior superfície de ataque |
| Contêineres | Contêineres em clusters Kubernetes, ECS, AKS e GKE | Efêmeros, densos e compartilham o kernel do nó |
| Contêineres sem servidor | Fargate, Container Apps e Cloud Run | Sem gestão do nó; o cliente gere a imagem e a configuração |
| Funções sem servidor | Lambda, Azure Functions e Cloud Functions | Código orientado a eventos; ambiente de execução gerido pelo provedor |
| Plataformas de aplicações (PaaS) | App Service, Elastic Beanstalk e App Engine | O cliente gere o código e a configuração da aplicação |
| Serviços gerenciados | Bancos, filas e serviços de análise | O provedor gere a plataforma; o cliente gere acesso, rede, dados e versões |

## 2. Ameaças típicas às cargas de trabalho

| Ameaça | Descrição | Técnica ATT&CK (exemplo) |
|---|---|---|
| Exploração de vulnerabilidades expostas | Ataque a aplicações e a componentes vulneráveis | T1190 |
| Roubo de credenciais da carga | Obtenção de credenciais temporárias do serviço de metadados após uma falha de aplicação (SSRF) | T1552.005 |
| Execução de código malicioso | Instalação de web shells, de mineradores e de ferramentas de acesso remoto | T1505.003, T1496 |
| Escape de contêiner e abuso de privilégios | Acesso ao nó a partir de um contêiner privilegiado ou mal isolado | T1611 |
| Movimentação lateral | Uso de redes planas e de credenciais para alcançar outras cargas | T1021 |
| Persistência | Criação de usuários, tarefas agendadas e chaves SSH | T1136, T1053 |
| Evasão de defesas | Desabilitação de agentes e de registros | T1562 |
| Ransomware e destruição de dados | Criptografia e exclusão de dados e de backups | T1486, T1485 |
| Exfiltração | Cópia de dados para fora do ambiente | T1537, T1567 |
| Cadeia de suprimentos | Imagens e dependências comprometidas | T1195, T1525 |

## 3. As três fases de proteção

```mermaid
flowchart TD
    A["Construção: código, dependências, imagens e infraestrutura como código verificados"] --> B["Implantação: apenas artefatos assinados e conformes são admitidos"]
    B --> C["Execução: detecção por comportamento, integridade, rede e identidade monitoradas"]
    C --> D["Resposta: contenção, evidências, erradicação e recuperação"]
    D --> E["Aprendizado: correção na origem e atualização das detecções"]
    E --> A
```

| Fase | Controles principais | Pasta |
|---|---|---|
| Construção | SAST, SCA, varredura de segredos, imagens mínimas, SBOM, assinatura | 15 e 21 |
| Implantação | Políticas de admissão, verificação de assinaturas, modelos de lançamento seguros | 19, 20 e 21 |
| Execução | Endurecimento, detecção em tempo de execução, controle de aplicações, integridade, rede e identidade | Esta pasta |
| Resposta | Contenção, forense e recuperação | 22 e 23 |

## 4. Responsabilidade compartilhada por tipo de carga

| Camada | Máquina virtual | Contêiner em cluster gerenciado | Contêiner sem servidor | Função sem servidor | PaaS |
|---|---|---|---|---|---|
| Hardware e hipervisor | Provedor | Provedor | Provedor | Provedor | Provedor |
| Sistema operacional do host e patches | **Cliente** | **Cliente** (nós) ou provedor (nós gerenciados) | Provedor | Provedor | Provedor |
| Ambiente de execução e versão da linguagem | Cliente | Cliente (imagem) | Cliente (imagem) | Provedor (cliente escolhe a versão e migra) | Provedor (cliente escolhe a versão) |
| Imagem e dependências | Cliente | **Cliente** | **Cliente** | **Cliente** | **Cliente** |
| Código da aplicação | Cliente | Cliente | Cliente | Cliente | Cliente |
| Configuração e identidade da carga | Cliente | Cliente | Cliente | Cliente | Cliente |
| Rede e exposição | Cliente | Cliente | Cliente | Cliente | Cliente |
| Detecção em tempo de execução | Cliente (agentes ou serviços do provedor) | Cliente | Limitada (serviços do provedor) | Limitada (registros e serviços do provedor) | Limitada |

**Regra:** quanto mais gerenciada a carga, menos controles técnicos de host o cliente pode instalar, mas **mais importam a identidade, a configuração, a rede e o código**.

## 5. Camadas de controle por carga

| Controle | VM | Contêiner | Função sem servidor |
|---|---|---|---|
| Imagem ou pacote mínimo e atualizado | Imagem endurecida | Imagem mínima | Dependências mínimas |
| Gestão de vulnerabilidades e patches | Patches e reconstrução | Reconstrução da imagem | Atualização de dependências e de runtime |
| Detecção em tempo de execução | Agente ou serviço do provedor | eBPF e serviços do provedor | Registros, rastreamento e serviços do provedor |
| Controle de aplicações e integridade | Lista de permissão e monitoramento de arquivos | Sistema de arquivos somente leitura e políticas de execução | Assinatura de código |
| Identidade e segredos | Papel da instância; cofre de segredos | Identidade por carga; cofre | Papel por função; cofre |
| Rede | Segmentação e controle de saída | Políticas de rede | Restrições de entrada, saída e VPC |
| Registros | Agente de registros; auditoria | Registros do contêiner e do cluster | Registros da função e do gateway |
| Resposta | Isolar e capturar evidências | Isolar o pod e substituir | Desabilitar gatilho e revogar permissões |

## 6. Plano de proteção proporcional

| Criticidade | Proteção mínima recomendada |
|---|---|
| Crítica | Todas as camadas: imagem endurecida e assinada, detecção em tempo de execução, controle de aplicações, segmentação, identidade mínima, registros centralizados e exercícios de resposta |
| Alta | Imagem padrão atualizada, detecção em tempo de execução, rede restrita, identidade mínima e registros centralizados |
| Média | Imagem padrão, gestão de patches, registros e política de rede básica |
| Baixa | Linha de base mínima automatizada por módulos de IaC |

## 7. Exemplo prático: plano de proteção para uma plataforma de pagamentos

| Carga | Criticidade | Proteções |
|---|---|---|
| API pública (contêineres em cluster gerenciado) | Crítica | Imagens mínimas assinadas; admissão por política; detecção em tempo de execução; políticas de rede; identidade por carga; WAF na borda |
| Serviço de extratos (contêineres sem servidor) | Alta | Imagem mínima; identidade mínima; entrada somente pela API; registros centralizados |
| Função de geração de PDF | Alta | Papel por função limitado a um prefixo; validação de entrada; dependências fixadas; saída restrita |
| Servidores legados de conciliação (VMs) | Alta | Imagem endurecida; acesso por sessão gerenciada; agente de detecção; controle de aplicações; patches em janelas |
| Banco de dados gerenciado | Crítica | Acesso privado; chaves do cliente; versões suportadas; auditoria de consultas |
| Resultado | Cobertura de detecção em execução de 100% das cargas críticas e altas; tempo de contenção de 6 horas para 40 minutos em exercício | |

## 8. Casos de uso corporativos

- Padrão de proteção por tipo de carga e por criticidade, com linha de base verificável.
- Plataforma de proteção em tempo de execução integrada ao SOC.
- Evidências de proteção de cargas para auditorias, clientes e reguladores.

## 9. Normas e frameworks relevantes

- NIST SP 800-190 (contêineres); NIST SP 800-123 (servidores); NIST SP 800-53 Rev. 5 (SI-3 proteção contra código malicioso; SI-4 monitoramento; SI-7 integridade; CM-7 funcionalidade mínima; SC-39 isolamento de processos)
- ISO/IEC 27002:2022 (8.7 proteção contra malware; 8.9 gestão de configuração; 8.16 atividades de monitoramento; 8.19 instalação de software em sistemas operacionais)
- CIS Controls v8.1 (controles 4, 10 e 13); CSA CCM v4 (IVS e TVM); MITRE ATT&CK for Cloud e para contêineres

## 10. Checklist operacional: base de proteção de cargas

- [ ] Inventário de cargas por tipo, criticidade e dono
- [ ] Responsabilidade por tipo de carga definida (provedor, cliente e terceiros)
- [ ] Padrão de proteção por tipo e por criticidade documentado
- [ ] Três fases cobertas: construção, implantação e execução
- [ ] Cobertura de detecção em tempo de execução medida
- [ ] Resposta a incidentes para cargas planejada e testada (pastas 22 e 23)
- [ ] Revisão anual do padrão

## 11. Referências

- Souppaya, M. et al. NIST SP 800-190. 2017.
- Scarfone, K. et al. NIST SP 800-123: Guide to General Server Security. 2008.
- MITRE. ATT&CK for Cloud e ATT&CK for Containers.
- Pastas 02, 15, 17 e 21 deste repositório.
