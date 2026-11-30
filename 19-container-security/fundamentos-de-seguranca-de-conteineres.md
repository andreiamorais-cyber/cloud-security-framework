# Fundamentos de Segurança de Contêineres

> **Objetivo pedagógico:** compreender o que é um contêiner e como o isolamento é construído no Linux (namespaces, cgroups, capacidades, seccomp e módulos de segurança); distinguir contêineres de máquinas virtuais quanto ao isolamento; conhecer as áreas de risco do NIST SP 800-190 (imagens, registros, orquestradores, contêineres e sistema operacional do host); entender os padrões abertos (OCI); e aplicar o ciclo de vida construir, distribuir e executar como estrutura de controles.

## 1. O que é um contêiner

Um contêiner é um **processo (ou conjunto de processos) isolado** que executa a partir de uma **imagem** (sistema de arquivos em camadas e metadados), compartilhando o **kernel do host** com os demais contêineres. Não é uma máquina virtual: não há um sistema operacional convidado com kernel próprio.

| Elemento | Descrição |
|---|---|
| Imagem | Pacote imutável em camadas, com o sistema de arquivos e a configuração padrão |
| Contêiner | Instância em execução de uma imagem, com camada gravável efêmera |
| Registro | Repositório que armazena e distribui imagens |
| Runtime de contêineres | Software que cria e executa contêineres (por exemplo, runc, containerd e CRI-O) |
| Motor ou daemon | Serviço que gerencia imagens e contêineres (por exemplo, Docker Engine) |
| Orquestrador | Sistema que agenda e gerencia contêineres em muitos hosts (Kubernetes, pasta 20) |
| Padrões OCI | Especificações abertas de formato de imagem, de execução e de distribuição |

## 2. Como o isolamento é construído

| Primitivo do Linux | Função | Limite de segurança |
|---|---|---|
| Namespaces (PID, rede, montagem, UTS, IPC, usuário, cgroup e tempo) | Cada contêiner enxerga seus próprios processos, interfaces de rede, pontos de montagem e identificadores | Isolam a **visão**, e não o kernel |
| Cgroups | Limitam e contabilizam recursos (CPU, memória, processos e E/S) | Mitigam abuso de recursos e negação de serviço |
| Capacidades (*capabilities*) | Dividem os poderes do administrador em privilégios separados | Contêineres devem ter o mínimo; a remoção de todas as capacidades reduz muito o risco |
| Seccomp | Filtra as chamadas de sistema permitidas | O perfil padrão bloqueia dezenas de chamadas perigosas; perfis mais restritivos reduzem a superfície do kernel |
| Módulos de segurança (SELinux e AppArmor) | Controle de acesso obrigatório sobre arquivos, processos e rede | Limitam o dano mesmo com privilégios dentro do contêiner |
| Namespace de usuário | Mapeia o administrador do contêiner a um usuário sem privilégios no host | Reduz o impacto de um escape |
| Sistema de arquivos em camadas | Camadas imutáveis e uma camada gravável | A imutabilidade ajuda na integridade, mas não impede a execução de código |

```mermaid
flowchart TD
    A["Aplicação no contêiner"] --> B["Namespaces, cgroups, capacidades, seccomp e SELinux ou AppArmor"]
    B --> C["Kernel do host (compartilhado entre todos os contêineres)"]
    C --> D["Host: sistema operacional e runtime de contêineres"]
    D --> E["Hipervisor e infraestrutura do provedor"]
    F["Uma falha no kernel ou na configuração pode permitir o escape para o host e para outros contêineres"] -. "risco central" .-> C
```

## 3. Contêineres versus máquinas virtuais

| Aspecto | Contêiner | Máquina virtual |
|---|---|---|
| Kernel | Compartilhado com o host | Próprio, por VM |
| Fronteira de isolamento | Kernel do host (superfície ampla de chamadas de sistema) | Hipervisor (superfície menor e bem delimitada) |
| Inicialização | Segundos ou menos | Segundos a minutos |
| Densidade e eficiência | Alta | Menor |
| Força do isolamento | **Menor**: um escape afeta o host e os vizinhos | Maior |
| Adequação a cargas não confiáveis ou multi-inquilino | Exige reforços (runtimes isolados ou VMs leves) | Mais adequada |

Quando a carga é **não confiável** (por exemplo, código de clientes), use **isolamento reforçado**: microVMs (como as usadas em serviços gerenciados) ou runtimes de sandbox (arquivo 4).

## 4. Áreas de risco segundo o NIST SP 800-190

| Área | Riscos principais |
|---|---|
| Imagens | Vulnerabilidades, defeitos de configuração (por exemplo, execução como administrador), malware embutido, **segredos em texto claro** e uso de imagens não confiáveis |
| Registros | Conexões inseguras, imagens obsoletas e autenticação e autorização insuficientes |
| Orquestradores | Acesso administrativo irrestrito, mistura de cargas de sensibilidades diferentes e comunicação não autenticada (pasta 20) |
| Contêineres | Vulnerabilidades no runtime, acesso de rede ilimitado, configurações inseguras de execução, vulnerabilidades de aplicações e contêineres não autorizados |
| Sistema operacional do host | Grande superfície de ataque, kernel compartilhado, componentes vulneráveis, direitos de acesso inadequados e adulteração do sistema de arquivos do host |

## 5. Ameaças típicas e técnicas ATT&CK

| Ameaça | Descrição | Técnica (exemplo) |
|---|---|---|
| Imagem maliciosa ou comprometida | Imagem de origem não confiável com mineradores ou *backdoors* | T1525, T1195 |
| Execução em contêiner existente | Acesso por shell a um contêiner em execução | T1609 |
| Implantação de contêiner malicioso | Criação de contêiner para execução de código do atacante | T1610 |
| Escape para o host | Exploração de privilégios, de montagens ou de falhas do kernel e do runtime | T1611 |
| Credenciais em imagens e variáveis | Descoberta de segredos em camadas ou no ambiente | T1552.007 |
| Abuso do socket do daemon | Controle do host por meio do socket de gerenciamento | T1610, T1611 |
| Mineração e abuso de recursos | Consumo de CPU para criptomoedas | T1496 |
| Movimentação lateral por rede | Acesso a outros contêineres e serviços internos | T1021 |
| Descoberta e exfiltração | Enumeração de recursos e cópia de dados | T1613, T1567 |

## 6. Ciclo de vida: construir, distribuir e executar

```mermaid
flowchart LR
    A["Construir: Dockerfile seguro, imagem mínima, varredura e SBOM (arquivo 2)"] --> B["Distribuir: registro privado, imutabilidade, assinatura e atestações (arquivo 3)"]
    B --> C["Executar: privilégio mínimo, isolamento, rede e segredos (arquivos 4 e 5)"]
    C --> D["Observar: detecção em execução e registros (pastas 13 e 18)"]
    D --> E["Verificar e responder: auditoria, testes e resposta (arquivos 6 e 7)"]
    E --> A
```

| Fase | Pergunta de segurança |
|---|---|
| Construir | O que há na imagem e de onde vem? |
| Distribuir | Quem pode publicar e puxar? Como sei que é a imagem que eu construí? |
| Executar | Com que privilégios, em que rede e com que acesso ao host? |
| Observar | Como saberei se algo anormal acontecer? |
| Responder | Como conter, preservar evidências e substituir? |

## 7. Exemplo prático: avaliação inicial de um ambiente com contêineres

| Pergunta | Resposta encontrada | Risco |
|---|---|---|
| Quantas imagens distintas estão em produção e de onde vêm? | 340 imagens; 41% de imagens públicas sem verificação | Cadeia de suprimentos |
| Quantas executam como administrador? | 63% | Impacto ampliado de explorações |
| Há contêineres privilegiados ou com o socket do daemon montado? | 11 privilegiados; 4 com o socket montado | Escape e controle do host |
| Há segredos nas camadas das imagens? | 9 imagens com chaves em camadas antigas | Vazamento de credenciais |
| As imagens são assinadas e imutáveis nos registros? | Nenhuma | Adulteração e troca silenciosa |
| Há detecção em execução? | Parcial | Atividade maliciosa não detectada |
| Resultado | Plano de 6 meses: imagens mínimas e assinadas, execução restritiva por padrão, remoção de montagens perigosas, segredos em cofre e detecção em execução | |

## 8. Casos de uso corporativos

- Padrão corporativo de segurança de contêineres (construção, distribuição e execução) com controles verificáveis.
- Avaliação de maturidade da segurança de contêineres por área de risco do NIST SP 800-190.
- Política de isolamento reforçado para cargas não confiáveis.

## 9. Normas e frameworks relevantes

- NIST SP 800-190 (guia de segurança de contêineres de aplicações); NIST SP 800-53 Rev. 5 (CM-6, CM-7, SC-39 e SI-7)
- CIS Docker Benchmark e CIS Kubernetes Benchmark; PCI SSC, Guidance for Containers and Container Orchestration Tools
- Especificações OCI (imagem, execução e distribuição); MITRE ATT&CK for Containers; ISO/IEC 27002:2022 (8.9 e 8.27)

## 10. Checklist operacional: fundamentos

- [ ] Inventário de imagens, de registros, de runtimes e de hosts de contêineres, com donos
- [ ] Modelo de ameaças de contêineres documentado (áreas de risco do NIST SP 800-190)
- [ ] Padrão de isolamento por sensibilidade (inclusive isolamento reforçado para cargas não confiáveis)
- [ ] Ciclo de vida coberto: construir, distribuir, executar, observar e responder
- [ ] Responsabilidades definidas entre plataforma, equipes de produto e segurança
- [ ] Revisão anual do padrão

## 11. Referências

- Souppaya, M. et al. NIST SP 800-190: Application Container Security Guide. 2017.
- Open Container Initiative (opencontainers.org): image-spec, runtime-spec e distribution-spec.
- MITRE. ATT&CK for Containers.
- Documentação do Linux sobre namespaces, cgroups, capabilities e seccomp.
- Pastas 05, 15 e 18 deste repositório.
