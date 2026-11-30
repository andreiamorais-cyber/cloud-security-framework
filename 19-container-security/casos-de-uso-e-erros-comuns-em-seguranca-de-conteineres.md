# Casos de Uso e Erros Comuns em Segurança de Contêineres

> **Objetivo pedagógico:** consolidar o aprendizado de segurança de contêineres com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: segredo apagado, mas preservado nas camadas

| Item | Descrição |
|---|---|
| Situação | Um desenvolvedor copiou um arquivo de credenciais para a imagem durante a construção e o removeu em um passo seguinte, acreditando que a imagem estava limpa |
| Problema | A imagem foi publicada em um registro com acesso amplo; a credencial permaneceu em uma camada anterior e foi recuperada por quem extraiu as camadas, sendo usada para acessar um repositório interno |
| Causas | Segredo gravado em camada; varredura de segredos ausente; registro com permissões amplas de leitura; sem rotação |
| Resposta | Rotação imediata da credencial, remoção das imagens afetadas, revisão dos acessos ao repositório e identificação de outras imagens com o mesmo problema |
| Correções | Segredos do BuildKit; varredura de segredos no pipeline; registros com privilégio mínimo; modelo de Dockerfile aprovado |

**Lição:** **apagar em um passo posterior não remove o segredo das camadas**; tratar qualquer segredo gravado em imagem como comprometido.

## 2. Caso 2: o socket do daemon montado

| Item | Descrição |
|---|---|
| Situação | Uma ferramenta de monitoramento executava em contêiner com o socket do daemon montado para listar contêineres |
| Incidente | Uma vulnerabilidade na ferramenta foi explorada; o atacante usou o socket para criar um contêiner privilegiado com acesso ao sistema de arquivos do host e obteve controle do servidor |
| Causas | Montagem do socket sem avaliar que equivale a acesso de administrador no host; ausência de política que proibisse a montagem; sem detecção de criação de contêineres privilegiados |
| Resposta | Isolamento do host, preservação de evidências, rotação de credenciais acessíveis e reconstrução |
| Correções | Proibição técnica de montagem do socket; alternativas com permissões limitadas; detecção de contêineres privilegiados; revisão de todas as ferramentas |

**Lição:** o socket do daemon **é a chave do host**; nunca o monte em contêineres.

## 3. Caso 3: a etiqueta que mudou de conteúdo

| Item | Descrição |
|---|---|
| Situação | Uma aplicação usava a imagem de um terceiro com a etiqueta `latest` |
| Problema | O mantenedor publicou uma nova versão com um minerador de criptomoedas (conta comprometida); os servidores baixaram a nova imagem em uma reimplantação automática e passaram a consumir CPU e a enviar recursos ao exterior |
| Causas | Uso de etiqueta mutável de origem externa; ausência de espelhamento, fixação por resumo, assinatura e varredura; ausência de controle de saída |
| Resposta | Contenção dos nós, substituição por imagem anterior verificada, análise do alcance e revisão de credenciais |
| Correções | Catálogo de bases aprovadas, espelhadas e fixadas por resumo; verificação de assinaturas; política de admissão; controle de saída e detecção de mineração |

**Lição:** etiquetas mutáveis de origem externa **transferem o controle da sua produção a terceiros**; fixe por resumo, espelhe e verifique.

## 4. Caso 4: o pipeline assinado que bloqueou uma imagem substituta

| Item | Descrição |
|---|---|
| Situação | Em um teste de intrusão, o avaliador, com acesso a uma credencial de desenvolvedor, tentou implantar em produção uma imagem construída fora do pipeline |
| Resultado | A política de admissão exigiu assinatura do pipeline de produção, verificou a identidade e o emissor e **negou** a implantação; a tentativa gerou um alerta em 40 segundos |
| Fatores de sucesso | Assinatura sem chaves pelo pipeline; verificação de identidade; registro privado com publicação restrita ao pipeline; detecção de violações de admissão |
| Aprendizado | A cadeia de suprimentos assinada eliminou um caminho de ataque relevante, mesmo com credenciais de desenvolvedor comprometidas |

**Lição:** assinatura e verificação **de identidade** na admissão tornam a implantação de artefatos não autorizados muito mais difícil.

## 5. Caso 5: investigação que dependia de um contêiner que já não existia

| Item | Descrição |
|---|---|
| Situação | Um alerta de mineração foi recebido; a equipe de operações removeu o contêiner e o redeployou imediatamente |
| Problema | Sem registros, diferenças de arquivos nem identificação da imagem exata preservados, não foi possível determinar a origem; o mesmo comprometimento reapareceu |
| Causas | Playbook inexistente; foco na restauração; registros locais perdidos com o contêiner; sem resumo da imagem registrado |
| Resposta | Novo incidente com isolamento, preservação (inspeção, registros, diferenças e exportação), investigação e correção da causa (uma biblioteca vulnerável na imagem) |
| Correções | Playbook de contêiner comprometido; registros centralizados; inventário com resumos; exercícios |

**Lição:** **isolar, preservar e só então substituir**; registros centralizados garantem evidências mesmo quando o contêiner desaparece.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Executar como administrador | Impacto ampliado de explorações | `USER` numérico sem privilégios e política de admissão |
| Usar `latest` e imagens públicas sem verificação | Troca silenciosa e imagens maliciosas | Resumo, espelho, catálogo aprovado e assinatura |
| Segredos em `ENV`, `ARG`, arquivos copiados ou camadas | Vazamento e uso indevido | Segredos do BuildKit, cofre e rotação |
| Contêineres privilegiados | Escape trivial para o host | Proibir por política; capacidades específicas |
| Montar o socket do daemon ou caminhos sensíveis do host | Controle do host | Nunca montar; alternativas seguras |
| Expor o daemon por TCP sem TLS | Controle remoto do host | Escuta local; TLS mútuo quando indispensável |
| Imagens grandes e com ferramentas de depuração | Superfície ampliada | Imagens mínimas e múltiplos estágios |
| Não reconstruir imagens | Vulnerabilidades acumuladas | Reconstrução periódica automática |
| Registros públicos ou com permissões amplas | Vazamento de imagens e publicação indevida | Registros privados, identidade federada e privilégio mínimo |
| Etiquetas mutáveis nos registros | Troca silenciosa | Imutabilidade e referência por resumo |
| Assinar sem verificar a identidade na admissão | Falsa sensação de segurança | Verificar identidade e emissor esperados |
| Rede padrão compartilhada e portas publicadas em excesso | Movimentação lateral e exposição | Redes por aplicação e portas mínimas |
| Cargas não confiáveis em contêineres comuns | Escape afeta outros inquilinos | Runtimes de sandbox ou microVMs |
| Runtime e kernel desatualizados | Escapes por falhas conhecidas | Atualização e monitoramento de avisos |
| Sem detecção em execução nem registros centralizados | Atividade maliciosa e evidências perdidas | Pasta 18 e centralização de registros |
| Excluir o contêiner comprometido antes de preservar | Perda de evidências e recorrência | Playbook: isolar, preservar, conter a identidade e substituir |
| Confiar apenas em varreduras de vulnerabilidades | Falhas de configuração e de execução ignoradas | Benchmarks, política como código e execução restritiva |

## 7. Exercícios práticos

1. Em laboratório, construa uma imagem com um segredo copiado e removido em um passo posterior; inspecione as camadas (`docker history` e ferramentas de análise de camadas) para ver o que permanece; depois refaça com os segredos do BuildKit e compare (arquivo 2).
2. Escreva um Dockerfile em múltiplos estágios com usuário sem privilégios para uma aplicação simples, execute Hadolint, Dockle e Trivy e corrija os achados.
3. Escreva políticas Rego para o Conftest que neguem `latest`, ausência de `USER` e segredos em `ENV`; teste com Dockerfiles positivos e negativos (arquivo 6).
4. Em um registro de laboratório, habilite etiquetas imutáveis e simule uma tentativa de sobrescrever uma etiqueta; documente o comportamento (arquivo 3).
5. Assine uma imagem de laboratório com o cosign (sem chaves ou com chaves de teste), verifique com identidade e emissor e simule uma verificação com identidade errada (arquivo 3).
6. Execute um contêiner em modo restritivo (`--read-only`, `--cap-drop=ALL`, `--user` e `no-new-privileges`) e tente operações proibidas; registre o que foi bloqueado (arquivo 4).
7. Com os dados sintéticos do arquivo 6, execute a consulta sobre o inventário de imagens e escreva as ações para cada imagem fora do padrão.
8. Execute o Docker Bench for Security em um host de laboratório, selecione cinco avisos e proponha as correções e as exceções justificadas (arquivo 6).
9. Elabore o *playbook* de contêiner comprometido para um ambiente com Docker em VMs e para um com orquestrador, incluindo os comandos de coleta e de contenção (arquivo 7).
10. Planeje um exercício de mesa para o cenário "imagem pública com minerador após uma troca de etiqueta": linha do tempo, decisões, comunicação e lições (pasta 22).

Use somente ambientes de laboratório, ativos próprios ou autorizados e dados sintéticos nos exercícios técnicos.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| O que diferencia um contêiner de uma máquina virtual quanto ao isolamento? | Contêineres compartilham o kernel do host; VMs têm kernel próprio e isolamento por hipervisor, em geral mais forte |
| Quais primitivos do Linux constroem o isolamento de contêineres? | Namespaces, cgroups, capacidades, seccomp e módulos de segurança (SELinux e AppArmor) |
| Por que o socket do daemon nunca deve ser montado em contêineres? | Permite criar contêineres privilegiados e controlar o host: equivale a acesso de administrador |
| Por que um segredo apagado em um passo posterior continua exposto? | As camadas da imagem preservam o histórico; o conteúdo do passo anterior permanece recuperável |
| Como incluir segredos de construção com segurança? | Com os segredos do BuildKit, que não são gravados na camada, ou com credenciais de curta duração |
| Por que fixar a imagem por resumo? | Etiquetas são mutáveis; o resumo identifica exatamente o conteúdo |
| O que prova uma assinatura de imagem? | A origem (quem assinou) e a integridade (o conteúdo não mudou), desde que a identidade seja verificada |
| Quando usar runtimes de sandbox ou microVMs? | Para cargas não confiáveis ou multi-inquilino, que exigem isolamento mais forte que o kernel compartilhado |
| Qual a ordem de resposta a um contêiner comprometido? | Isolar, preservar evidências, conter a identidade, investigar, substituir por imagem confiável e aprender |
| Que indicadores mostram eficácia? | Imagens assinadas, idade mediana, contêineres fora do padrão, conformidade dos hosts, violações de admissão, cobertura de detecção, tempo de contenção |

## 9. Casos de uso corporativos

- Treinamento de equipes de plataforma, de desenvolvimento e de segurança sobre contêineres seguros.
- Diagnóstico da segurança de contêineres por área de risco do NIST SP 800-190 e plano de evolução.
- Base para as pastas de Kubernetes, de DevSecOps, de resposta a incidentes e de forense (20 a 23).

## 10. Normas e frameworks relevantes

- NIST SP 800-190; CIS Docker Benchmark; PCI SSC, Guidance for Containers and Container Orchestration Tools; NIST SP 800-53 Rev. 5 (CM-6, CM-7, SC-39 e SI-7)
- MITRE ATT&CK for Containers; SLSA; Sigstore; OWASP Docker Security Cheat Sheet
- ISO/IEC 27002:2022 (8.9, 8.19, 8.25 e 8.28)

## 11. Referências

- Souppaya, M. et al. NIST SP 800-190. 2017.
- CIS. CIS Docker Benchmark.
- OWASP. Docker Security Cheat Sheet.
- Arquivos 1 a 7 desta pasta.
