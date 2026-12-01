# Comunicação, Aspectos Legais e Notificações

> **Objetivo pedagógico:** conduzir a comunicação durante um incidente (interna, com a direção, com clientes, parceiros, provedores e autoridades) e tratar os aspectos legais: identificar **obrigações de notificação** (LGPD e a Resolução CD/ANPD nº 15/2024, regulações setoriais, regimes internacionais e contratos), estruturar a **avaliação de risco e de relevância** do incidente, conduzir a investigação com **assessoria jurídica**, preservar evidências e **registrar as decisões**, e usar modelos de comunicação.

> **Aviso:** este material é educacional e **não constitui assessoria jurídica**. Prazos e requisitos mudam: **confirme o texto vigente** das normas e consulte o jurídico e o encarregado (DPO) em cada incidente.

## 1. Princípios de comunicação

| Princípio | Descrição |
|---|---|
| Fatos confirmados, incertezas declaradas | Comunicar o que se sabe, o que não se sabe e quando haverá nova informação |
| Um porta-voz e um canal | Evita mensagens contraditórias |
| Cadência previsível | Atualizações em horários combinados (por exemplo, a cada 2 ou 4 horas na fase crítica) |
| Público certo, conteúdo adequado | Detalhes técnicos para a equipe; impacto e decisões para a direção; ações e orientações para clientes |
| Sem especulação e sem culpabilização | Evitar atribuir causas ou culpados antes da conclusão |
| Confidencialidade | Compartilhar informações sensíveis apenas com quem precisa; atenção a canais que possam estar comprometidos |
| Consistência com as obrigações legais | Mensagens externas revisadas pelo jurídico e pela privacidade |
| Registro | Todas as comunicações e decisões documentadas |

## 2. Públicos e conteúdo

| Público | Conteúdo | Responsável |
|---|---|---|
| Equipe de resposta | Detalhes técnicos, tarefas e decisões | Líder de incidente |
| Donos de sistemas e equipes de produto | Ações necessárias, impactos e prazos | Líder técnico |
| Direção e comitê de crise | Situação, impacto no negócio, decisões necessárias e riscos legais | Líder de incidente |
| Jurídico, privacidade e conformidade | Fatos sobre dados afetados, titulares, dados pessoais envolvidos e prazos | Líder de incidente e DPO |
| Colaboradores | Orientações práticas (por exemplo, trocar senhas, evitar determinados canais) | Comunicação interna |
| Clientes e parceiros | O que ocorreu (nível adequado), o que foi afetado, o que estão fazendo e o que os clientes devem fazer | Comunicação, jurídico e relacionamento |
| Provedores de nuvem e fornecedores | Casos de suporte, solicitação de apoio e informações | Equipe técnica |
| Autoridades e reguladores | Notificações formais conforme as obrigações | Jurídico e DPO |
| Titulares de dados | Comunicação direta quando exigido | Privacidade e jurídico |
| Seguradora | Aviso conforme a apólice | Jurídico e gestão de riscos |
| Imprensa e público | Declaração aprovada; apenas o porta-voz | Comunicação e direção |

## 3. Obrigações de notificação (visão geral)

| Regime | Obrigação (resumo) | Prazo de referência |
|---|---|---|
| LGPD (Lei 13.709/2018), art. 48 | O controlador deve comunicar à ANPD e ao titular a ocorrência de incidente de segurança que possa acarretar **risco ou dano relevante** aos titulares | A Resolução CD/ANPD nº 15/2024 (Regulamento de Comunicação de Incidente de Segurança) estabelece, como regra geral, o prazo de **3 dias úteis** para a comunicação, contado do conhecimento de que o incidente afetou dados pessoais com risco relevante; **confirme o texto vigente** |
| Regulações do setor financeiro (por exemplo, Resolução CMN 4.893/2021 e Resolução BCB 85/2021) | Comunicação ao Banco Central de incidentes relevantes e de interrupções de serviços, com planos de ação e de resposta | Conforme a regulação e os normativos complementares |
| Susep (Circular 638/2021) e outros reguladores setoriais | Comunicação de incidentes relevantes | Conforme o normativo |
| Contratos com clientes e com parceiros | Prazos contratuais de notificação (frequentemente de 24 a 72 horas) | Conforme o contrato |
| GDPR (Regulamento (UE) 2016/679), art. 33 e 34 | Notificação à autoridade de proteção de dados, **sem demora injustificada e, se possível, em até 72 horas**, e aos titulares quando houver risco elevado | 72 horas |
| NIS2 (Diretiva (UE) 2022/2555), art. 23 | Alerta inicial (em até 24 horas), notificação do incidente (em até 72 horas) e relatório final (em até um mês), para entidades abrangidas | 24 horas, 72 horas e 1 mês |
| DORA (Regulamento (UE) 2022/2554) | Notificação de incidentes graves relacionados às TIC por entidades financeiras, em fases (inicial, intermediária e final), com prazos definidos em normas técnicas | Conforme as normas técnicas vigentes |
| SEC (Estados Unidos), Formulário 8-K, Item 1.05 | Divulgação de incidentes cibernéticos materiais por companhias abertas, após a determinação de materialidade | Em até 4 dias úteis após a determinação |
| PCI DSS | Notificação às bandeiras e ao adquirente em caso de comprometimento de dados de cartões, conforme os contratos | Conforme os contratos |

**Importante:** os prazos começam em momentos diferentes (conhecimento, classificação, determinação de materialidade). Registre **quando** a organização tomou conhecimento e **quando** cada critério foi satisfeito, e envolva o jurídico **desde o início** de incidentes com dados pessoais ou de relevância regulatória.

## 4. Avaliação do incidente com dados pessoais (LGPD)

| Pergunta | Finalidade |
|---|---|
| Há dados pessoais envolvidos? Quais categorias (identificação, financeiros, saúde, crianças e adolescentes)? | Natureza e sensibilidade |
| Quantos titulares e quais grupos? | Escala e vulnerabilidade |
| Houve acesso, divulgação, alteração, perda ou indisponibilidade? Os dados estavam protegidos (por exemplo, criptografados com chaves não comprometidas)? | Probabilidade de dano |
| Qual a probabilidade e a gravidade de dano aos titulares (fraude, discriminação, constrangimento, dano financeiro)? | Risco ou dano relevante |
| Há medidas que reduzem o risco (rotação, bloqueios e recuperação dos dados)? | Mitigação |
| Quando a organização teve conhecimento? Há atraso justificável? | Contagem dos prazos |
| Quem é o controlador e quem é o operador? Há obrigações contratuais de comunicação entre eles? | Responsabilidades |

### Conteúdo da comunicação à ANPD (art. 48, § 1º, da LGPD, em resumo)

| Item | Descrição |
|---|---|
| Descrição da natureza dos dados pessoais afetados | Categorias e tipos de dados |
| Informações sobre os titulares envolvidos | Quantidade e perfis |
| Medidas técnicas e de segurança utilizadas para a proteção dos dados | Com observância dos segredos comercial e industrial |
| Riscos relacionados ao incidente | Possíveis danos |
| Motivos da demora, no caso de comunicação não imediata | Justificativa |
| Medidas que foram ou que serão adotadas para reverter ou mitigar os efeitos do prejuízo | Plano |
| Dados do controlador e do encarregado | Contato |

A comunicação ao **titular** deve usar linguagem clara e informar a natureza do incidente, os dados afetados, os riscos, as medidas adotadas e as recomendações ao titular. Use os formulários e os canais indicados pela ANPD e confirme o conteúdo vigente.

## 5. Condução jurídica da investigação

| Prática | Descrição |
|---|---|
| Envolvimento do jurídico desde o início | Orienta obrigações, prazos e comunicação |
| Privilégio e confidencialidade | Em alguns ordenamentos, a investigação conduzida sob a orientação de advogados pode proteger certos documentos; defina com o jurídico **como** estruturar a contratação de apoio externo e o fluxo de informações (os efeitos variam por país) |
| Retenção legal (*legal hold*) | Preservar registros, comunicações e evidências relevantes; suspender rotinas de exclusão |
| Cadeia de custódia | Documentar a coleta e o manuseio das evidências (pasta 23) |
| Contratos com terceiros | Verificar cláusulas de notificação, de cooperação e de responsabilidade |
| Seguro cibernético | Cumprir o aviso e a seleção de fornecedores exigidos pela apólice |
| Autoridades policiais | Decidir, com o jurídico, quando e como acionar autoridades especializadas em crimes cibernéticos e centros de resposta (por exemplo, o CERT.br e o CTIR Gov, para o setor público) |
| Resgate em ransomware | Decisão da direção, com assessoria jurídica, avaliando riscos legais (incluindo restrições e sanções) e eficácia; não é um plano de recuperação |
| Registro de decisões | Quem decidiu o quê, quando e com base em que informações |

## 6. Comunicação com provedores e terceiros

| Prática | Descrição |
|---|---|
| Abrir casos de suporte com a severidade adequada | Descrever o incidente com precisão, com identificadores de contas, de recursos e de horários |
| Solicitar apoio da equipe de resposta do provedor, quando contratado | Por exemplo, para análise de comprometimento de contas ou de falhas na plataforma |
| Solicitar informações e registros | Dados que só o provedor possui (por exemplo, registros internos), conforme os termos e os prazos |
| Notificar fornecedores afetados | Se o incidente afeta dados ou acessos de terceiros |
| Cooperação com clientes | Quando a organização é operadora de dados de outro controlador, comunicar conforme o contrato |

## 7. Modelos de comunicação

### 7.1 Atualização executiva (estrutura)

| Seção | Conteúdo |
|---|---|
| Resumo | Em duas frases: o que aconteceu e estado atual |
| Impacto | Sistemas, dados, clientes e operações afetados |
| Ações realizadas | Contenção e investigação até o momento |
| O que sabemos e o que não sabemos | Fatos confirmados e pontos em investigação |
| Decisões necessárias | Itens que exigem a direção |
| Aspectos legais e regulatórios | Obrigações de notificação identificadas e prazos |
| Próximos passos e próxima atualização | Horário da próxima comunicação |

### 7.2 Comunicação a clientes (estrutura)

| Seção | Conteúdo |
|---|---|
| O que aconteceu | Descrição clara, sem jargão e sem especulação |
| Que informações foram afetadas | Tipos de dados e período |
| O que estamos fazendo | Medidas de contenção e de proteção |
| O que você pode fazer | Recomendações práticas (trocar senhas, atenção a mensagens suspeitas e monitoramento de contas) |
| Como obter ajuda | Canais de atendimento e do encarregado |
| Compromisso de atualização | Quando haverá novas informações |

### 7.3 Declaração padrão para a imprensa (estrutura)

| Seção | Conteúdo |
|---|---|
| Reconhecimento | A organização identificou um incidente de segurança e atua para investigá-lo e contê-lo |
| Medidas | Resposta ativa, apoio de especialistas e comunicação às autoridades conforme a lei |
| Compromisso | Informará os afetados e atualizará quando houver informações confirmadas |
| Contato | Canal de imprensa |

## 8. Registro de decisões

| Campo | Preenchimento |
|---|---|
| Data e hora (UTC) | |
| Decisão | |
| Decisor e participantes | |
| Informações disponíveis na ocasião | |
| Alternativas consideradas | |
| Justificativa | |
| Responsável pela execução e prazo | |

```mermaid
flowchart TD
    A["Incidente confirmado ou provável"] --> B["Registrar o momento do conhecimento e acionar jurídico e privacidade"]
    B --> C{"Dados pessoais ou obrigações regulatórias envolvidos?"}
    C -- "Sim" --> D["Avaliar risco e relevância; determinar prazos e autoridades; preparar notificações"]
    C -- "Não" --> E["Avaliar obrigações contratuais e comunicação a clientes e parceiros"]
    D --> F["Comunicar às autoridades e aos titulares nos prazos, com conteúdo revisado pelo jurídico"]
    E --> G["Comunicar partes afetadas conforme os contratos"]
    F --> H["Atualizações periódicas e relatório final"]
    G --> H
    H --> I["Arquivar o registro de decisões e as comunicações"]
```

## 9. Exemplo prático: avaliação de notificação do incidente da chave exposta

| Pergunta | Resposta |
|---|---|
| Dados pessoais envolvidos? | Sim: relatórios com nome, CPF, e-mail e valores de transações de 8.400 clientes |
| Protegidos por criptografia? | Os arquivos estavam criptografados em repouso com chave gerenciada, mas a identidade comprometida tinha permissão de decifrar: o acesso foi efetivo |
| Houve acesso confirmado? | Sim: registros mostram a leitura de 12 objetos pela origem do atacante |
| Risco de dano relevante? | Sim, pelo tipo de dado (identificação e financeiro) e pelo risco de fraude |
| Momento do conhecimento | 25/11, 02:14 (alerta) e 25/11, 05:30 (confirmação de leitura de dados pessoais) |
| Ações | Jurídico e DPO acionados em T+30 min; comunicação à ANPD preparada dentro do prazo regulamentar; comunicação aos titulares afetados com orientações; avisos a clientes corporativos conforme contratos; seguradora avisada |
| Resultado | Comunicações dentro do prazo; registro de decisões completo; melhoria: eliminação das chaves estáticas e varredura de segredos com rotação em 24 horas |

## 10. Casos de uso corporativos

- Matriz de obrigações de notificação por regime, por país e por contrato, mantida pelo jurídico e pela privacidade.
- Modelos de comunicação aprovados previamente (executiva, clientes, imprensa, ANPD e titulares).
- Procedimento de registro de decisões e de legal hold.

## 11. Normas e frameworks relevantes

- LGPD (Lei 13.709/2018, arts. 46 a 48) e Resolução CD/ANPD nº 15/2024; Resolução CMN 4.893/2021; Resolução BCB 85/2021; Circular Susep 638/2021
- GDPR (arts. 33 e 34); NIS2 (art. 23); DORA; SEC (Item 1.05 do Formulário 8-K); PCI DSS
- NIST SP 800-61 (coordenação e compartilhamento de informações); ISO/IEC 27035-2; ISO/IEC 27002:2022 (5.5, 5.6, 5.26 e 5.34)

## 12. Checklist operacional: comunicação e aspectos legais

- [ ] Plano de comunicação com públicos, porta-voz, canais, cadência e modelos aprovados
- [ ] Jurídico e DPO acionados no início de incidentes com dados pessoais ou relevância regulatória
- [ ] Matriz de obrigações de notificação (LGPD, setoriais, contratuais e internacionais) com prazos e responsáveis
- [ ] Momento do conhecimento e das classificações registrado para a contagem dos prazos
- [ ] Avaliação de risco e de relevância do incidente com dados pessoais, documentada
- [ ] Retenção legal aplicada e cadeia de custódia mantida
- [ ] Comunicação a provedores, fornecedores, clientes, seguradora e autoridades conforme o caso
- [ ] Registro de decisões completo; mensagens externas revisadas pelo jurídico
- [ ] Revisão anual da matriz e dos modelos

## 13. Referências

- Brasil. Lei 13.709/2018 (LGPD) e Resolução CD/ANPD nº 15/2024 (Regulamento de Comunicação de Incidente de Segurança).
- Regulamento (UE) 2016/679 (GDPR); Diretiva (UE) 2022/2555 (NIS2); Regulamento (UE) 2022/2554 (DORA).
- U.S. SEC. Cybersecurity Risk Management, Strategy, Governance, and Incident Disclosure (2023).
- Pastas 11, 16 e 23 deste repositório.
