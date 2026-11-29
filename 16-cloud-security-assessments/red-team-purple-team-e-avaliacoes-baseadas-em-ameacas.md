# Red Team, Purple Team e Avaliações Baseadas em Ameaças

> **Objetivo pedagógico:** compreender como a emulação de adversários valida a **detecção e a resposta** em nuvem: distinguir equipe vermelha e equipe roxa, planejar exercícios a partir da modelagem de ameaças e do ATT&CK, definir regras (célula branca, *deconfliction* e interrupção), usar ferramentas de emulação em ambiente de laboratório, medir a cobertura de detecção, conhecer as avaliações baseadas em ameaças (TIBER-EU, CBEST e TLPT do DORA) e integrar os resultados à melhoria contínua.

> **Segurança:** emulações devem ocorrer apenas em ambientes **autorizados**, preferencialmente de laboratório ou de homologação, com plano de reversão. Comandos que alteram configuração estão sinalizados e destinam-se a **contas de laboratório**.

## 1. Equipe vermelha versus equipe roxa

| Aspecto | Equipe vermelha (*red team*) | Equipe roxa (*purple team*) |
|---|---|---|
| Objetivo | Atingir objetivos como um adversário real e testar detecção e resposta | Melhorar as detecções e a resposta com colaboração |
| Postura | Independente, furtiva e oculta da defesa (célula branca informada) | Colaborativa e transparente |
| Duração | Semanas a meses | Dias a semanas, em ciclos |
| Resultado | Objetivos atingidos, tempo de detecção e lacunas de resposta | Cobertura de detecção, regras ajustadas e *playbooks* validados |
| Quando usar | SOC maduro, que já tem detecções básicas validadas | SOC em estruturação ou em evolução; validação das técnicas priorizadas |
| Risco | Mais alto; exige governança e interrupção | Controlado |

**Sequência recomendada:** primeiro **equipe roxa** para construir e validar as detecções; depois **equipe vermelha** para testar a resposta de ponta a ponta em condições realistas.

## 2. Exercício de equipe roxa

```mermaid
flowchart TD
    A["Selecionar cenários: ameaças críticas do modelo (pasta 14) e técnicas do ATT&CK relevantes"] --> B["Planejar: técnica, ambiente, detecção esperada e fonte de registros"]
    B --> C["Emular a técnica em ambiente autorizado"]
    C --> D{"A detecção disparou no tempo esperado?"}
    D -- "Sim" --> E["Validar a resposta (playbook) e registrar o tempo"]
    D -- "Não" --> F["Investigar a lacuna: registro ausente, regra inexistente ou limiar"]
    F --> G["Criar ou ajustar a detecção; repetir a emulação"]
    E --> H["Registrar o resultado na matriz de cobertura"]
    G --> H
    H --> I["Próxima técnica; ao final, atualizar o mapa de cobertura e o plano de melhoria"]
```

### Exemplo de plano de cenários em nuvem (nível de objetivo)

| # | Cenário | Técnica ATT&CK | Detecção esperada | Fonte de registros | Resultado (exemplo) |
|---|---|---|---|---|---|
| 1 | Parada ou alteração da trilha de auditoria | T1562.008 | Alteração em trilhas de auditoria | Registros do plano de controle | Detectado em 2 min |
| 2 | Criação de credencial de longa duração para uma identidade existente | T1098.001 | Criação de chave de acesso fora do processo | Registros do plano de controle | Detectado em 5 min |
| 3 | Uso de credencial de carga por origem externa | T1078.004 e T1552.005 | Uso de credencial de instância fora da instância | Registros do plano de controle e de rede | Não detectado: regra criada |
| 4 | Enumeração de permissões e de recursos em volume | T1087.004 e T1580 | Volume anômalo de consultas de descoberta | Registros do plano de controle | Parcial: limiar ajustado |
| 5 | Leitura em massa de armazenamento com dados restritos | T1530 | Volume anômalo de leitura | Registros de dados e fluxos | Detectado em 18 min |
| 6 | Compartilhamento de instantâneo ou imagem com conta externa | T1537 | Compartilhamento externo de recursos | Registros do plano de controle | Não detectado: regra criada |
| 7 | Alteração de política de confiança de um papel | T1098 | Alteração de políticas de identidade | Registros do plano de controle | Detectado em 3 min |
| 8 | Implantação de contêiner em cluster com privilégios | T1610 | Criação de pod privilegiado | Registros de auditoria do cluster | Detectado em 4 min |
| 9 | Agendamento de exclusão de chave de criptografia | T1485 | Exclusão ou desativação de chave | Registros de gestão de chaves | Detectado em 1 min |
| 10 | Criação de recursos de computação em região não utilizada | T1578 e T1496 | Atividade em regiões incomuns | Registros do plano de controle e custos | Parcial |

Os resultados são fictícios. Para cada linha, defina previamente **o que se espera ver** e **em quanto tempo**.

## 3. Ferramentas de emulação (uso em laboratório e com autorização)

| Ferramenta | Descrição | Observações |
|---|---|---|
| MITRE ATT&CK Navigator | Mapa de calor de técnicas e de cobertura de detecção | Planejamento e comunicação |
| Biblioteca de emulação de adversários (MITRE Center for Threat-Informed Defense) | Planos de emulação baseados em ameaças reais | Base de cenários |
| Atomic Red Team (Red Canary) | Testes atômicos mapeados a técnicas do ATT&CK, para validação de detecções | Mais voltado a hosts; inclui testes para nuvem |
| MITRE Caldera | Plataforma de emulação automatizada | Exige laboratório e governança |
| Stratus Red Team (Datadog) | Emulação de técnicas de ataque **específicas de nuvem** (AWS, Azure, Google Cloud e Kubernetes), com preparação e limpeza | Alvo: contas de laboratório |

### Exemplo de fluxo com a Stratus Red Team (somente laboratório)

```bash
# Listar as técnicas de emulação disponíveis para AWS (somente leitura)
stratus list --platform aws

# Preparar a infraestrutura necessária para uma técnica, executá-la e limpar (ALTERA a conta: somente em CONTA DE LABORATÓRIO autorizada)
stratus warmup aws.defense-evasion.cloudtrail-stop
stratus detonate aws.defense-evasion.cloudtrail-stop
stratus cleanup aws.defense-evasion.cloudtrail-stop
```

Antes de executar, confirme: conta de laboratório isolada, SOC informado, detecção esperada definida e plano de reversão. Verifique nomes de técnicas e opções na documentação da versão instalada.

## 4. Condução de uma equipe vermelha

| Elemento | Prática |
|---|---|
| Objetivos | Definidos de forma orientada ao negócio (por exemplo, "acessar dados de cartões" ou "alterar o pipeline de produção"), e não "obter administrador" |
| Inteligência de ameaças | Cenários baseados em adversários realistas do setor |
| Célula branca | Grupo restrito que conhece o exercício, aprova ações de risco, faz *deconfliction* e pode interromper |
| Regras de engajamento | Proibições e limites (arquivo 2), com aprovação para ações de maior risco |
| Duração e ritmo | Furtividade e ritmo realista; janelas e pontos de verificação |
| Interrupção e segurança | Palavra-código, canal de emergência e critérios de parada (por exemplo, impacto na produção ou incidente real simultâneo) |
| Registro | Diário de ações com data, hora, origem e alvo, para a análise posterior |
| Resultado | Objetivos atingidos ou não, caminhos usados, **tempo de detecção**, qualidade da resposta e decisões |
| Devolutiva | Reunião conjunta com a defesa (reconstrução da linha do tempo) e plano de melhoria |

## 5. Avaliações baseadas em ameaças

| Estrutura | Origem | Descrição resumida |
|---|---|---|
| TIBER-EU | Banco Central Europeu (2018) | Estrutura para testes de equipe vermelha **baseados em inteligência de ameaças** contra funções críticas de entidades financeiras; envolve inteligência de ameaças específica da entidade, equipe vermelha e controle por uma equipe de testes da autoridade |
| CBEST | Banco da Inglaterra e PRA | Estrutura britânica similar, para firmas financeiras críticas |
| TLPT do DORA | Regulamento (UE) 2022/2554 (art. 26) | Testes de penetração baseados em ameaças (TLPT), exigidos periodicamente de determinadas entidades financeiras, com normas técnicas complementares; inclui exigências para provedores de serviços de TIC envolvidos |
| Frameworks nacionais e setoriais | Reguladores de diversos países | Programas de testes avançados para infraestruturas críticas |

No Brasil, a Resolução CMN 4.893/2021 exige que instituições financeiras mantenham testes e cenários de incidentes; confirme exigências atuais do regulador aplicável ao seu segmento. As estruturas acima são **referências de boas práticas** mesmo para organizações fora de seu escopo regulatório.

| Característica | Descrição |
|---|---|
| Inteligência de ameaças dirigida | Cenários baseados em adversários que realmente visam o setor e a entidade |
| Funções críticas | Foco em serviços e sistemas críticos, incluindo os de provedores de nuvem e de terceiros |
| Governança | Equipe de controle, fases formais, aprovações e confidencialidade |
| Provedores terceirizados | Coordenação com os provedores (por exemplo, testes combinados ou "agrupados") |
| Relatórios e plano de correção | Entrega ao regulador, quando aplicável, e acompanhamento |

## 6. Métricas de detecção e de resposta

| Métrica | Definição | Uso |
|---|---|---|
| Cobertura de detecção | Técnicas emuladas e detectadas ÷ técnicas emuladas | Maturidade da detecção |
| Cobertura do ATT&CK | Técnicas relevantes com detecção validada ÷ técnicas relevantes | Mapa de calor |
| Tempo médio de detecção (MTTD) | Da ação à geração do alerta | Qualidade da detecção |
| Tempo médio de resposta (MTTR) | Do alerta à contenção | Qualidade da resposta |
| Taxa de alertas acionáveis | Alertas com ação ÷ alertas gerados | Ruído |
| Lacunas por causa | Falta de registro, de regra, de limiar ou de resposta | Priorização |
| Resultado da equipe vermelha | Objetivos atingidos, tempo até a detecção do primeiro indício e até a contenção | Resiliência |
| Melhorias implementadas | Detecções e *playbooks* criados ou ajustados após o exercício | Eficácia do programa |

## 7. Exemplo prático: programa de equipe roxa por ciclos

| Ciclo | Escopo | Resultado |
|---|---|---|
| 1 (mês 1) | 20 técnicas de identidade e de plano de controle | 11 detectadas, 4 parciais e 5 não detectadas; 7 regras criadas ou ajustadas |
| 2 (mês 3) | 20 técnicas de dados, rede e contêineres | 15 detectadas, 3 parciais e 2 não detectadas; falta de registros de fluxo em 2 contas corrigida |
| 3 (mês 6) | Repetição das técnicas anteriores e *playbooks* | Cobertura de 85% nas técnicas priorizadas; tempo mediano de detecção de 31 para 9 minutos |
| Equipe vermelha (mês 9) | Objetivo: alcançar dados de cartões a partir de uma credencial de desenvolvedor | Objetivo não atingido; atividade inicial detectada em 22 minutos; contenção em 3 horas; duas lacunas de resposta corrigidas (acesso de emergência e rotação de segredos) |
| Resultado | Detecção e resposta melhoradas de forma mensurável; resultados integrados ao modelo de ameaças e ao registro de riscos | |

## 8. Casos de uso corporativos

- Programa recorrente de equipe roxa alinhado ao modelo de ameaças e ao ATT&CK.
- Equipe vermelha periódica para testar a resposta a incidentes de ponta a ponta.
- Exercícios regulados baseados em ameaças para instituições financeiras e infraestruturas críticas.

## 9. Normas e frameworks relevantes

- MITRE ATT&CK for Cloud e Navigator; MITRE Center for Threat-Informed Defense (biblioteca de emulação de adversários)
- TIBER-EU (Banco Central Europeu); CBEST (Banco da Inglaterra); Regulamento (UE) 2022/2554 (DORA, art. 26 e normas técnicas); NIST SP 800-53 Rev. 5 (CA-8, testes de penetração; IR-3, testes de resposta a incidentes)
- NIST SP 800-84 (testes, treinamentos e exercícios); ISO/IEC 27035 (gestão de incidentes); Resolução CMN 4.893/2021

## 10. Checklist operacional: equipes vermelha e roxa

- [ ] Cenários derivados do modelo de ameaças e do ATT&CK, com detecção esperada definida
- [ ] Ambiente autorizado (laboratório ou homologação), com plano de reversão e limpeza
- [ ] Regras de engajamento, célula branca, *deconfliction*, canal de emergência e critérios de parada
- [ ] Ferramentas de emulação restritas a contas de laboratório e à execução controlada
- [ ] Matriz de cobertura e mapa de calor do ATT&CK atualizados após cada ciclo
- [ ] Métricas de detecção e de resposta registradas e acompanhadas
- [ ] Lacunas viram ações com responsáveis e prazos; técnicas reexecutadas para validar
- [ ] Devolutiva conjunta e lições integradas ao modelo de ameaças, às detecções e aos *playbooks*
- [ ] Equipe vermelha realizada somente com detecções básicas validadas e governança adequada

## 11. Referências

- MITRE. ATT&CK for Cloud e ATT&CK Navigator; Center for Threat-Informed Defense. Adversary Emulation Library.
- Banco Central Europeu. TIBER-EU Framework; Bank of England. CBEST Implementation Guide.
- Regulamento (UE) 2022/2554 (DORA).
- Red Canary. Atomic Red Team; Datadog. Stratus Red Team (documentação).
- Grance, T. et al. NIST SP 800-84: Guide to Test, Training, and Exercise Programs. 2006.
- Pastas 13, 14 e 22 deste repositório.
