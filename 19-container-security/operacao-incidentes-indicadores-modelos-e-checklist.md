# Operação, Incidentes, Indicadores, Modelos e Checklist

> **Objetivo pedagógico:** operar a segurança de contêineres no dia a dia: manter o **inventário** de imagens, de registros e de hosts com donos, definir o **modelo operacional**, **responder a um contêiner comprometido** (isolar, preservar evidências, investigar e substituir), definir **indicadores**, e usar modelos (padrão de segurança de contêineres, aprovação de imagens, exceções, *playbook* e relatório) e um checklist completo.

> **Segurança:** as ações de contenção abaixo **alteram o estado** de contêineres e de redes. Use-as em incidentes autorizados, conforme o plano de resposta (pasta 22), ou em laboratório. Os identificadores são fictícios.

## 1. Modelo operacional

| Papel | Responsabilidade |
|---|---|
| Equipe de plataforma | Mantém imagens-base, registros, hosts, modelos de Dockerfile, políticas de admissão e runtimes |
| Equipes de produto | Mantêm as imagens e as configurações de suas aplicações; corrigem vulnerabilidades nos prazos |
| Segurança em nuvem | Define o padrão, as políticas e as detecções; audita e reporta |
| SOC | Monitora alertas de execução e de plano de controle; conduz a resposta inicial |
| Gestão de riscos | Integra riscos e exceções ao registro corporativo |
| Auditoria interna | Verifica a eficácia dos controles de forma independente |

| Prática | Descrição |
|---|---|
| Inventário vivo | Imagens (origem, versão, resumo, SBOM, assinatura e idade), registros, hosts, contêineres em execução e donos |
| Ciclo de vida | Reconstrução periódica, retirada de imagens antigas e descomissionamento de hosts |
| Gestão de mudanças | Alterações em bases, em políticas e em runtimes por *pull request*, com testes |
| Avisos de segurança | Monitoramento de vulnerabilidades de runtimes, do daemon, de bases e de imagens públicas usadas |
| Exceções | Registro único com justificativa, controles compensatórios, alçada e prazo (pasta 17, arquivo 3) |
| Capacitação | Orientação às equipes sobre Dockerfiles seguros, execução restritiva e segredos |

## 2. Resposta a um contêiner comprometido

```mermaid
flowchart TD
    A["Alerta ou suspeita: atividade anômala em um contêiner (pasta 18, arquivo 3)"] --> B["Triagem: confirmar com o contexto (imagem, dono, rede e identidade)"]
    B --> C{"Comprometimento provável?"}
    C -- "Não" --> D["Registrar o falso positivo e ajustar a regra"]
    C -- "Sim" --> E["Isolar: remover do tráfego e restringir a rede, sem excluir o contêiner"]
    E --> F["Preservar evidências: metadados, registros, diferenças do sistema de arquivos e, se possível, memória"]
    F --> G["Conter a identidade: revogar sessões e credenciais acessíveis ao contêiner; rotacionar segredos"]
    G --> H["Investigar: vetor de entrada, imagem de origem, movimentação lateral e dados afetados"]
    H --> I["Erradicar e recuperar: substituir por imagem confiável e corrigida; corrigir a causa"]
    I --> J["Lições: correção na origem, detecções, política e playbook"]
```

### 2.1 Princípios

| Princípio | Descrição |
|---|---|
| Isolar, não destruir | Excluir o contêiner apaga a camada gravável e o contexto da investigação; preserve antes |
| Capturar a imagem e o resumo | Identificar exatamente a imagem executada (resumo) para análise e para varredura retroativa |
| Contenção da identidade primeiro | O atacante pode usar as credenciais fora do contêiner |
| Verificar a origem | A imagem pode estar comprometida (cadeia de suprimentos): revisar outras cargas que a usam |
| Substituir, não "limpar" | Reimplantar a partir de imagem conhecida e assinada |
| Registrar tudo | Linha do tempo de ações, com responsáveis |

### 2.2 Comandos de coleta e de contenção (Docker, ilustrativos)

```bash
# Coleta de informações sem alterar o contêiner (somente leitura)
docker inspect nome-do-conteiner > inspecao.json            # configuração completa, imagem, montagens e rede
docker logs --timestamps nome-do-conteiner > registros.txt   # saída padrão e de erro
docker diff nome-do-conteiner > diferencas.txt               # arquivos alterados em relação à imagem
docker top nome-do-conteiner > processos.txt                 # processos em execução

# Contenção (ALTERA o estado: apenas em incidente autorizado ou laboratório)
docker network disconnect nome-da-rede nome-do-conteiner     # remove da rede, mantendo o contêiner vivo
docker pause nome-do-conteiner                               # congela os processos (preserva a memória do estado)

# Preservar o sistema de arquivos do contêiner para análise (cópia dos arquivos)
docker export nome-do-conteiner -o conteiner-evidencia.tar
```

Gere somas de verificação (hash) dos arquivos de evidência, armazene-os com acesso restrito e registre a cadeia de custódia (pasta 23). Em **orquestradores**, a contenção equivalente isola o pod por política de rede e por rótulos, **sem excluí-lo** (pasta 20), e preserva os registros e os artefatos do nó.

### 2.3 Contenção por tipo de serviço

| Ambiente | Isolar | Preservar | Substituir |
|---|---|---|---|
| Docker em VMs | Desconectar das redes e restringir o grupo de segurança da VM, se necessário | Inspeção, registros, diferenças, exportação e instantâneo do disco | Nova instância ou contêiner a partir da imagem confiável |
| Kubernetes | Política de rede e rótulos para isolar o pod; retirar do serviço | Registros, eventos, artefatos e instantâneo do nó, quando necessário | Novo pod por implantação, após corrigir a causa |
| ECS, Fargate, ACI e Cloud Run | Restringir a rede e a identidade da tarefa ou do serviço; reduzir o tráfego | Registros do serviço e da plataforma; exportar configuração | Nova revisão ou tarefa com a imagem corrigida |
| Identidade | Revogar sessões e credenciais da identidade da carga | Registros de uso | Reemitir com permissões mínimas |

## 3. Indicadores

| Família | Indicador | Definição | Meta típica |
|---|---|---|---|
| Imagens | Imagens de produção assinadas | Assinadas ÷ total | 100% |
| Imagens | Imagens com SBOM | Com SBOM ÷ total | 100% para novas |
| Imagens | Idade mediana das imagens em produção | Dias desde a construção | Abaixo do limite (por exemplo, 30 dias) |
| Imagens | Imagens com vulnerabilidades críticas corrigíveis | Contagem | Zero em produção |
| Imagens | Imagens com segredos | Contagem | Zero |
| Execução | Contêineres como administrador, privilegiados ou com socket montado | Contagem | Zero (exceções documentadas) |
| Execução | Cargas com execução restritiva | Conformes ÷ total | Acima de 95% |
| Hosts | Hosts conformes ao CIS Docker Benchmark | Aprovados ÷ verificados | Acima de 90% |
| Hosts | Daemons expostos por TCP sem proteção | Contagem | Zero |
| Cadeia | Imagens admitidas de origem aprovada e assinada | Admitidas conformes ÷ admitidas | 100% |
| Cadeia | Violações da política de admissão | Contagem por mês | Em redução |
| Detecção | Cobertura de detecção em execução | Cargas cobertas ÷ cargas críticas e altas | 100% |
| Resposta | Tempo médio de contenção | Do alerta confirmado ao isolamento | Abaixo de 1 hora |
| Resposta | Exercícios de contenção | Por semestre | Ao menos um |
| Resultado | Incidentes por contêineres comprometidos | Contagem e impacto | Em redução |

## 4. Modelos

### 4.1 Padrão de segurança de contêineres (resumo)

| Área | Requisito mínimo |
|---|---|
| Imagem | Base aprovada e mínima; fixada por resumo; múltiplos estágios; sem segredos; usuário sem privilégios; SBOM e proveniência |
| Registro | Privado, com identidade federada, acesso privado, etiquetas imutáveis, varredura contínua e retenção |
| Cadeia | Assinada por pipeline confiável; verificada na admissão |
| Execução | Sem privilégios, raiz somente leitura, sem capacidades, `no-new-privileges`, seccomp e limites de recursos |
| Host | Sistema otimizado e imutável; sem SSH; atualizado por substituição; daemon sem TCP desprotegido |
| Rede | Redes por aplicação; portas mínimas; saída controlada; metadados bloqueados |
| Segredos | Cofre e identidade da carga; nunca em imagens ou variáveis |
| Registros e detecção | Centralizados; detecção em execução ativa |
| Resposta | Playbook testado: isolar, preservar, conter a identidade e substituir |

### 4.2 Lista de aprovação de uma imagem para produção

| Item | Verificação |
|---|---|
| Base do catálogo aprovado e fixada por resumo | |
| Dockerfile aprovado pelas políticas (usuário, sem `latest` e sem segredos) | |
| Varredura sem vulnerabilidades críticas corrigíveis; segredos verificados | |
| SBOM e proveniência geradas e anexadas | |
| Imagem assinada pelo pipeline de produção | |
| Dono e criticidade registrados; data de reconstrução prevista | |
| Configuração de execução restritiva definida (usuário, raiz somente leitura, capacidades e limites) | |
| Segredos e identidade da carga configurados via cofre | |

### 4.3 Formulário de exceção de contêiner

| Campo | Preenchimento |
|---|---|
| Imagem ou carga, dono e ambiente | |
| Requisito do padrão que não pode ser cumprido (por exemplo, capacidade adicional ou usuário administrador) | |
| Justificativa técnica e de negócio | |
| Risco e controles compensatórios verificados (por exemplo, isolamento por sandbox e rede restrita) | |
| Alçada e aprovação | |
| Prazo e plano de adequação | |

### 4.4 Relatório mensal (1 página)

| Seção | Conteúdo |
|---|---|
| Panorama | Imagens em produção, assinadas, com SBOM e idade mediana |
| Risco | Contêineres fora do padrão (privilegiados, administrador e socket montado); vulnerabilidades críticas corrigíveis |
| Hosts | Conformidade com o CIS Docker Benchmark; desvios críticos |
| Cadeia | Violações de admissão e imagens de origem não aprovada |
| Detecção e resposta | Alertas relevantes, tempo de contenção e exercícios |
| Exceções | Novas, ativas e vencidas |
| Decisões solicitadas | Recursos e aceitações |
| Próximos passos | Prioridades do mês |

## 5. Checklist de segurança de contêineres

**Escopo:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 5.1 Construção e distribuição

- [ ] Imagens mínimas, fixadas por resumo, sem segredos, com usuário sem privilégios, SBOM e proveniência
- [ ] Registros privados, com identidade federada, etiquetas imutáveis, varredura contínua e retenção
- [ ] Assinatura obrigatória e verificação na admissão

### 5.2 Execução

- [ ] Execução restritiva (sem privilégios, raiz somente leitura, capacidades removidas e seccomp)
- [ ] Nenhum contêiner privilegiado, com socket do daemon montado ou com namespaces do host
- [ ] Hosts otimizados, imutáveis e atualizados; daemon protegido
- [ ] Redes segmentadas, saída controlada e segredos em cofre

### 5.3 Verificação e resposta

- [ ] CIS Docker Benchmark e política como código executados periodicamente
- [ ] Detecção em execução e registros centralizados
- [ ] Playbook de contêiner comprometido testado; evidências preservadas
- [ ] Indicadores reportados mensalmente; programa revisado anualmente

## 6. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem contêineres críticos fora do padrão, com plano e prazos |
| Não conforme | Contêineres privilegiados ou com socket montado em produção, imagens sem assinatura ou com segredos, daemon exposto, ausência de detecção em execução ou de playbook de contenção; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 7. Exemplo prático: resultado de um ano de programa

| Indicador | Início | Após 12 meses |
|---|---|---|
| Imagens de produção assinadas | 0% | 100% |
| Idade mediana das imagens | 97 dias | 12 dias |
| Contêineres como administrador | 63% | 0% |
| Contêineres privilegiados ou com socket montado | 15 | 0 |
| Hosts conformes ao CIS Docker Benchmark | 64% | 93% |
| Imagens com segredos | 9 | 0 |
| Admissão restrita a imagens assinadas | Não | Sim, em 100% dos clusters de produção |
| Cobertura de detecção em execução | 52% | 100% |
| Tempo médio de contenção em exercício | 6 horas | 40 minutos |
| Incidentes por contêineres comprometidos | 3 | 0 |

## 8. Casos de uso corporativos

- Painel de segurança de contêineres com inventário, conformidade e tendência.
- Playbook e exercícios de resposta a contêineres comprometidos.
- Relatórios mensais ao comitê de riscos e evidências para auditorias.

## 9. Normas e frameworks relevantes

- NIST SP 800-190; NIST SP 800-61 Rev. 2 e NIST SP 800-86 (resposta e forense); NIST SP 800-53 Rev. 5 (IR-4, IR-5, SI-4 e AU-6)
- ISO/IEC 27035; ISO/IEC 27037 (evidências digitais); ISO/IEC 27002:2022 (5.24 a 5.28, 8.15 e 8.16)
- CIS Controls v8.1 (controles 7, 8 e 17); CIS Docker Benchmark; NIST SP 800-55 Rev. 1 (medição)

## 10. Referências

- Souppaya, M. et al. NIST SP 800-190. 2017.
- Cichonski, P. et al. NIST SP 800-61 Rev. 2. 2012.
- Kent, K. et al. NIST SP 800-86. 2006.
- Documentação do Docker (inspect, logs, diff, export, pause e network).
- Pastas 13, 17, 18, 20, 22 e 23 deste repositório.
