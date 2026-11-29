# Proteção em Tempo de Execução: Detecção e Resposta

> **Objetivo pedagógico:** detectar e conter ameaças em cargas de trabalho **em execução**: entender por que a prevenção na construção não basta, comparar as técnicas de coleta (agentes tradicionais, eBPF e serviços gerenciados dos provedores), definir o que monitorar (processos, arquivos, rede e chamadas de sistema), escrever e testar regras de detecção (Falco), usar os serviços de detecção dos provedores, calibrar para reduzir ruído e planejar ações de resposta automáticas e manuais.

> **Segurança:** as regras e os comandos são defensivos. Teste as detecções em **ambientes de laboratório autorizados**. Ações de resposta que alteram cargas devem ser aprovadas e testadas.

## 1. Por que proteger em tempo de execução

| Limite da prevenção | Efeito |
|---|---|
| Vulnerabilidades desconhecidas (*zero-day*) | Nenhuma varredura as vê antes da divulgação |
| Credenciais legítimas roubadas | O atacante usa acesso permitido |
| Configurações corretas, mas abusadas | Funcionalidades legítimas usadas para fins maliciosos |
| Comprometimento da cadeia de suprimentos | Código malicioso em componentes aparentemente confiáveis |
| Ameaças internas | Acesso legítimo usado indevidamente |

A detecção em execução é a **última camada**: observa o comportamento real das cargas e identifica o que a prevenção não impediu.

## 2. O que monitorar

| Sinal | Exemplos de comportamento suspeito |
|---|---|
| Processos | Shell interativo em contêiner de produção; execução de ferramentas de rede ou de compilação em carga que não deveria tê-las; processo filho incomum de um servidor web |
| Arquivos | Escrita em diretórios de binários; alteração de arquivos de configuração e de chaves; criação de arquivos executáveis em diretórios temporários |
| Rede | Conexões a endereços incomuns, a *pools* de mineração ou a servidores de comando e controle; tentativas de acesso ao serviço de metadados; varredura interna |
| Chamadas de sistema e privilégios | Escalonamento de privilégios; montagem de sistemas de arquivos do host; carregamento de módulos do kernel |
| Identidade | Uso das credenciais da carga fora do contexto esperado (pasta 13, arquivo 4) |
| Recursos | Picos de CPU de mineração; consumo anômalo de rede |
| Agentes | Desabilitação ou parada do agente de detecção |

## 3. Técnicas de coleta

| Técnica | Descrição | Vantagens | Limitações |
|---|---|---|---|
| Agente tradicional no host | Software instalado no sistema operacional | Visibilidade profunda e capacidade de resposta | Gestão do agente; consumo de recursos; risco de adulteração |
| eBPF (Berkeley Packet Filter estendido) | Programas no kernel que observam chamadas de sistema, processos e rede, com baixo custo | Eficiência, visibilidade em contêineres sem alterar as imagens | Dependência de versões do kernel; conhecimento especializado |
| Sidecar ou *init container* | Componente adicional ao lado da carga | Isolamento por carga | Sobrecarga e complexidade |
| Serviços gerenciados dos provedores | Detecção integrada à plataforma (com agentes gerenciados ou sem agentes) | Simplicidade, cobertura e integração | Funcionalidades e profundidade variam; custo |
| Análise sem agentes (instantâneos) | Leitura de discos para detectar malware e vulnerabilidades | Sem impacto na carga | Não vê o comportamento em tempo real |
| Telemetria da plataforma | Registros do plano de controle, de fluxos de rede e do serviço (pasta 13) | Já disponível | Visibilidade limitada ao interior da carga |

Em cargas **sem servidor**, não há host acessível: a detecção depende dos registros, do rastreamento e dos serviços do provedor (arquivo 4).

## 4. Ferramentas e serviços

| Categoria | Exemplos |
|---|---|
| Detecção em tempo de execução de código aberto | **Falco** (regras sobre chamadas de sistema, projeto da CNCF), **Tetragon** (observabilidade e imposição de segurança com eBPF) e **Tracee** |
| Plataformas comerciais de proteção de cargas e de resposta em servidores | EDR e XDR com cobertura de servidores, de contêineres e de funções |
| Serviços dos provedores | Amazon GuardDuty (incluindo o monitoramento de tempo de execução para EC2, ECS e EKS e a proteção contra malware); Microsoft Defender for Servers e Defender for Containers; Security Command Center com a detecção de ameaças em máquinas virtuais e em contêineres |
| Auditoria e integridade | auditd, osquery e Wazuh |

### Exemplo de regra do Falco (ilustrativo)

```yaml
# Regra ilustrativa: detecta um shell interativo iniciado dentro de um contêiner
# Requer as macros padrão (spawned_process e container) do conjunto de regras do Falco; confirme os campos na versão instalada
- rule: Shell interativo em contêiner
  desc: Detecta a execução de um shell com terminal interativo dentro de um contêiner
  condition: >
    spawned_process and container and proc.name in (bash, sh, zsh) and proc.tty != 0
  output: >
    Shell interativo em contêiner (usuario=%user.name comando=%proc.cmdline
    contêiner=%container.name imagem=%container.image.repository)
  priority: WARNING
  tags: [container, shell, mitre_execution]
```

Regras reais devem ser **ajustadas ao ambiente**: em cargas legítimas que usam shells (depuração controlada), crie exceções por contêiner ou por espaço de nomes, **documentadas e revisadas**.

### Validação da detecção (laboratório)

| Passo | Ação |
|---|---|
| 1 | Em um ambiente de laboratório com o agente de detecção, execute a atividade de teste controlada (por exemplo, abrir um shell interativo em um contêiner de teste) |
| 2 | Verifique se o alerta foi gerado, com contexto (carga, usuário, imagem e comando) |
| 3 | Verifique o roteamento ao SIEM e ao SOC e o tempo até o alerta (pasta 13) |
| 4 | Registre o resultado na matriz de cobertura e ajuste a regra, se necessário |

## 5. Catálogo de detecções de execução (exemplos)

| ID | Detecção | Cargas | ATT&CK | Resposta sugerida |
|---|---|---|---|---|
| EXE-001 | Shell interativo em contêiner de produção | Contêineres | T1609 | Investigar o acesso; isolar se não autorizado |
| EXE-002 | Execução de binário gravado recentemente em diretório temporário | VMs e contêineres | T1204, T1059 | Isolar e coletar evidências |
| EXE-003 | Processo filho incomum de servidor web (possível web shell) | VMs e contêineres | T1505.003 | Isolar; investigar o componente |
| EXE-004 | Conexão a *pool* de mineração ou uso anômalo de CPU | Todas | T1496 | Isolar; revisar credenciais e vulnerabilidade de entrada |
| EXE-005 | Leitura de credenciais do serviço de metadados por processo inesperado | VMs e contêineres | T1552.005 | Investigar; revogar sessões da identidade |
| EXE-006 | Parada ou remoção do agente de detecção | VMs | T1562.001 | Tratar como incidente; isolar |
| EXE-007 | Montagem do sistema de arquivos do host em contêiner ou contêiner privilegiado | Contêineres | T1611 | Isolar o nó; investigar |
| EXE-008 | Modificação de arquivos críticos (contas, sudoers e configurações de SSH) | VMs | T1098, T1136 | Reverter; investigar |
| EXE-009 | Execução de ferramentas de varredura de rede em carga de produção | Todas | T1046 | Investigar; isolar |
| EXE-010 | Criptografia ou renomeação em massa de arquivos | VMs | T1486 | Isolar imediatamente; preservar evidências |

## 6. Calibração e redução de ruído

| Prática | Descrição |
|---|---|
| Linha de base de comportamento | Conhecer o que cada carga faz normalmente (processos, arquivos e rede) |
| Regras por carga e por perfil | Regras mais restritivas para cargas imutáveis e críticas |
| Exceções documentadas | Com dono, justificativa e revisão |
| Teste em modo de observação | Novas regras primeiro em modo de alerta, depois de resposta |
| Enriquecimento | Alertas com contexto (carga, dono, imagem, criticidade e exposição) |
| Medição | Taxa de alertas acionáveis, falsos positivos e tempo de triagem |
| Ajuste contínuo | Revisão mensal das regras de maior volume |

## 7. Resposta: automática e manual

```mermaid
flowchart TD
    A["Alerta de execução"] --> B{"Severidade e confiança altas, ação segura e reversível?"}
    B -- "Sim" --> C["Resposta automática: isolar a carga (grupo de quarentena), preservar evidências e notificar"]
    B -- "Não" --> D["Triagem pelo SOC com o contexto da carga"]
    D --> E{"Atividade maliciosa confirmada?"}
    E -- "Sim" --> F["Contenção, coleta de evidências, erradicação e recuperação (pasta 22)"]
    E -- "Não" --> G["Registrar o falso positivo e ajustar a regra"]
    C --> D
    F --> H["Lições: correção na origem, detecção e imagem"]
    G --> H
```

| Resposta | Carga | Observação |
|---|---|---|
| Isolamento de rede | VM e contêiner | Trocar o grupo de segurança por um de quarentena, ou aplicar política de rede; mantém a carga viva para análise |
| Captura de evidências | VM | Instantâneo de disco e, se possível, memória, antes de qualquer reinicialização (pasta 23) |
| Substituição | Contêiner e função | Remover e substituir pela imagem conhecida; preservar o pod e os registros para análise |
| Encerramento de processo | VM e contêiner | Apenas quando necessário, com registro; preserva evidências antes |
| Revogação de sessões e de credenciais | Identidade da carga | Evita uso das credenciais após a contenção (arquivo 7) |

**Cuidado:** respostas automáticas em produção exigem critérios de segurança e testes (pasta 17, arquivo 5), para não interromper serviços legítimos.

## 8. Considerações de desempenho e de segurança do agente

| Tema | Orientação |
|---|---|
| Sobrecarga | Medir o consumo de CPU e de memória; testar em homologação antes da produção |
| Compatibilidade | Versões do kernel e de sistemas operacionais suportadas; atualização do agente |
| Proteção do agente | Impedir a remoção por usuários da carga; alerta de parada |
| Privilégios do agente | Os agentes têm acesso amplo ao host: avaliar o fornecedor e as permissões (pasta 16, arquivo 6) |
| Privacidade | Dados coletados podem conter informações pessoais: minimizar e proteger (LGPD) |
| Disponibilidade | Falhas do agente não devem derrubar a carga |

## 9. Exemplo prático: detecção em execução em um cluster de pagamentos

| Item | Descrição |
|---|---|
| Situação | Contêineres da API de pagamentos executavam sem detecção em execução; a única visão era a de registros de aplicação |
| Implantação | Agente baseado em eBPF em todos os nós, com regras para shell interativo, execução a partir de diretórios temporários, acesso ao serviço de metadados e mineração, integrado ao SIEM |
| Calibração | Primeira semana: 380 alertas, 91% falsos positivos (processos legítimos de verificação de saúde); exceções por contêiner e perfis por carga reduziram para 14 alertas por semana, 71% acionáveis |
| Validação | Exercício roxo: shell interativo detectado em 20 segundos; acesso ao serviço de metadados detectado em 35 segundos; mineração simulada em laboratório detectada em 2 minutos |
| Resposta | Playbook de isolamento por política de rede, com captura de evidências e substituição do pod |
| Resultado | Tempo de contenção de 6 horas para 40 minutos em exercício; cobertura de detecção de 100% das cargas críticas | |

## 10. Casos de uso corporativos

- Detecção em tempo de execução integrada ao SOC, com regras por tipo de carga e matriz de cobertura do ATT&CK.
- Resposta automática segura (isolamento) e playbooks para cargas comprometidas.
- Exercícios de equipe roxa para validar detecções de cargas (pasta 16, arquivo 5).

## 11. Normas e frameworks relevantes

- NIST SP 800-53 Rev. 5 (SI-3, SI-4, SI-7, IR-4 e AU-12); NIST SP 800-190 (monitoramento em tempo de execução de contêineres); NIST SP 800-61 Rev. 2
- ISO/IEC 27002:2022 (8.7, 8.15 e 8.16); CIS Controls v8.1 (controles 8, 10 e 13); MITRE ATT&CK for Cloud e para contêineres
- Documentação de Falco, Tetragon, Tracee e dos serviços de detecção dos provedores

## 12. Checklist operacional: tempo de execução

- [ ] Detecção em execução implantada em todas as cargas críticas e altas, com cobertura medida
- [ ] Técnica de coleta adequada por tipo de carga (agente, eBPF, serviço do provedor e telemetria da plataforma)
- [ ] Catálogo de detecções de execução mapeado ao ATT&CK e a ameaças modeladas (pasta 14)
- [ ] Regras calibradas por carga, com exceções documentadas e revisadas
- [ ] Detecções validadas em laboratório e por equipe roxa
- [ ] Alertas integrados ao SIEM e ao SOC, com contexto da carga
- [ ] Playbooks de resposta (isolar, preservar evidências, substituir e revogar sessões) testados
- [ ] Impacto de desempenho e segurança do agente avaliados; alerta de parada do agente
- [ ] Revisão mensal de ruído e de cobertura

## 13. Referências

- Falco (falco.org), Tetragon (tetragon.io) e Tracee (aquasecurity.github.io/tracee) (documentação).
- Souppaya, M. et al. NIST SP 800-190. 2017.
- MITRE. ATT&CK for Containers e ATT&CK for Cloud.
- Documentação de Amazon GuardDuty (Runtime Monitoring e Malware Protection), Microsoft Defender for Cloud e Google Security Command Center (versões vigentes).
- Pastas 13, 14, 16 e 22 deste repositório.
