# Auditoria de Conformidade e Relatórios de Terceiros

> **Objetivo pedagógico:** compreender como funcionam as **auditorias de certificação e de atestação** (ISO/IEC 27001, SOC 2, CSA STAR e PCI DSS), **ler e avaliar relatórios de provedores de nuvem e de SaaS** (escopo, período, opinião, exceções e controles complementares do usuário), tratar os **requisitos regulatórios** aplicáveis e preparar a organização para **auditorias externas**.

> **Nota:** normas, requisitos e prazos mudam. **Confirme as versões e os textos vigentes** com o jurídico, a conformidade e os organismos de certificação.

## 1. Certificações e atestações

| Esquema | O que é | Resultado |
|---|---|---|
| **ISO/IEC 27001:2022** | Norma de requisitos de sistema de gestão da segurança da informação; certificação por organismo acreditado, em ciclo de **certificação inicial** (duas etapas), **auditorias de manutenção** anuais e **recertificação** | Certificado, com escopo e Declaração de Aplicabilidade |
| **ISO/IEC 27017 e 27018** | Controles adicionais para serviços de nuvem e para a proteção de dados pessoais em nuvem pública | Frequentemente incluídos no escopo do certificado ISO/IEC 27001 |
| **SOC 2** (AICPA) | Relatório de auditor independente sobre controles de uma organização de serviços, segundo os **Critérios dos Serviços de Confiança**: segurança (obrigatório), disponibilidade, integridade de processamento, confidencialidade e privacidade | Relatório **Tipo I** (desenho em uma data) ou **Tipo II** (desenho e eficácia em um período); o **SOC 3** é uma versão resumida de uso geral |
| **CSA STAR** | Programa da Cloud Security Alliance: nível 1 (autoavaliação com CAIQ), nível 2 (auditoria de terceiros, como atestação SOC 2 com CCM ou certificação ISO/IEC 27001 com CCM) e níveis de monitoramento contínuo (confirme o estágio vigente) | Registro público no STAR |
| **PCI DSS** (v4.0.1) | Padrão de segurança para dados de cartões; avaliação por avaliador qualificado (QSA) ou autoavaliação (SAQ) | Relatório de conformidade (ROC) e atestado de conformidade (AOC) |
| **Esquemas setoriais e nacionais** | Regimes específicos (por exemplo, setor financeiro, saúde e governo) | Conforme o esquema |

Provedores de nuvem publicam relatórios e certificados em portais próprios (por exemplo, o AWS Artifact, o Service Trust Portal da Microsoft e o Compliance Reports Manager do Google Cloud), geralmente com **acordo de confidencialidade**.

## 2. Como ler um relatório SOC 2

```mermaid
flowchart TD
    A["1. Tipo e período: Tipo II cobrindo o período relevante?"] --> B["2. Escopo: serviços, regiões, sistemas e critérios incluídos?"]
    B --> C["3. Opinião do auditor: sem ressalvas, com ressalvas, adversa ou abstenção?"]
    C --> D["4. Exceções e desvios nos testes de controles"]
    D --> E["5. Controles complementares do usuário (CUECs)"]
    E --> F["6. Subservicers: método inclusivo ou carve-out?"]
    F --> G["7. Mapeamento ao uso real e conclusão: confiar, confiar com compensações ou não confiar"]
```

| Elemento | O que verificar | Decisão se houver problema |
|---|---|---|
| **Tipo e período** | Tipo II cobre o período auditado? Há lacuna entre o fim do relatório e hoje (cartas de continuidade, ou *bridge letters*)? | Solicitar carta de continuidade ou relatório atualizado |
| **Escopo** | Os produtos, as regiões e os serviços **que usamos** estão cobertos? | Compensar com outros controles ou restringir o uso |
| **Opinião** | Opinião sem ressalvas? Ressalvas afetam controles relevantes para nós? | Avaliar o impacto e o risco residual |
| **Exceções** | Quais controles falharam nos testes? Qual a resposta da gestão do provedor? | Avaliar a relevância e acompanhar |
| **CUECs** | Que controles o **cliente** deve operar para que os controles do provedor funcionem? | Mapear cada CUEC a um controle nosso e **testá-lo** |
| **Subservicers** | Os subcontratados críticos estão incluídos ou excluídos (carve-out)? | Avaliar relatórios dos subcontratados |
| **Descrição do sistema** | Corresponde à nossa forma de uso? | Registrar diferenças |
| **Auditor** | Firma e normas aplicadas | Avaliar a credibilidade |

**Importante:** um relatório favorável **não garante** a segurança do **nosso** uso: a configuração e os acessos do cliente continuam sendo responsabilidade do cliente (pasta 02). O mapeamento dos **CUECs** é o ponto em que muitas organizações falham.

## 3. Avaliação de fornecedores e de SaaS

| Etapa | Atividades |
|---|---|
| Classificação do fornecedor | Criticidade e tipo de dados tratados (dados pessoais e restritos) |
| Coleta de evidências | Certificados, relatórios SOC 2 e ISO, CAIQ (nível 1 do STAR), testes de intrusão resumidos, política de segurança e plano de continuidade |
| Análise | Escopo, período, exceções, CUECs, subcontratados, localização de dados e incidentes recentes |
| Contrato | Cláusulas de segurança, notificação de incidentes, auditoria, localização, subcontratação, devolução e eliminação dos dados, e saída |
| Monitoramento | Revisão periódica, alertas de incidentes e mudanças de escopo |
| Decisão | Aprovar, aprovar com condições ou rejeitar, com registro dos riscos aceitos |

## 4. Requisitos regulatórios (exemplos do contexto brasileiro)

| Tema | Pontos de auditoria | Observação |
|---|---|---|
| **LGPD** (Lei 13.709/2018) | Medidas de segurança (art. 46), comunicação de incidentes (art. 48), relatório de impacto, base legal e transferência internacional | Confirmar a regulamentação da ANPD vigente |
| **Resolução CMN 4.893/2021 e Resolução BCB 85/2021** (instituições reguladas) | Política de segurança cibernética, contratação de serviços de nuvem (comunicação prévia, cláusulas contratuais, acesso do supervisor e plano de continuidade), relatórios anuais e comunicação de incidentes relevantes | Confirmar os textos e os prazos vigentes com a conformidade e o jurídico |
| **Susep 638/2021** | Requisitos de segurança cibernética para o setor de seguros | Confirmar o texto vigente |
| **Marco Civil da Internet** e normas setoriais | Guarda de registros e dados | Conforme o caso |
| **PCI DSS** | Matriz de responsabilidade compartilhada com o provedor; escopo e segmentação do ambiente de dados de cartão | Confirmar a versão vigente |

A auditoria deve verificar **se há evidência** do cumprimento (contratos, comunicações, relatórios e registros), e não apenas a existência de políticas.

## 5. Preparação para auditorias externas e regulatórias

| Atividade | Descrição |
|---|---|
| Pré-auditoria (autoavaliação) | Executar os programas de trabalho (arquivo 4) com antecedência |
| Mapeamento de controles | Ligar controles a requisitos de várias normas, para reduzir duplicação de evidências (por exemplo, com o CCM) |
| Repositório de evidências | Centralizar evidências por controle e por período, com responsáveis |
| Preparação das equipes | Treinar entrevistados; alinhar mensagens com fatos e evidências |
| Gestão de solicitações | Registro de pedidos do auditor, prazos e responsáveis |
| Tratamento de achados | Respostas e planos de ação com datas e donos, e acompanhamento |
| Lições aprendidas | Atualizar controles e o roadmap (pasta 28) |

## 6. Exemplo prático: avaliação de um provedor de SaaS crítico

| Item | Resultado |
|---|---|
| Fornecedor | SaaS de gestão de documentos com dados restritos |
| Relatório | SOC 2 Tipo II de 12 meses, com opinião sem ressalvas; cobre 2 dos 3 módulos que usamos |
| Exceções | 2, em gestão de acessos de ex-funcionários, já corrigidas segundo a gestão |
| CUECs | 9 identificados; 7 já cobertos; 2 sem controle (revisão de acessos de usuários e restrição de compartilhamento externo) |
| Lacuna de escopo | Módulo de assinatura eletrônica fora do relatório |
| Decisão | Aprovar com condições: implantar os 2 controles CUEC em 60 dias, solicitar relatório do módulo fora do escopo e incluir cláusulas de notificação e de saída |
| Acompanhamento | Revisão em 6 meses e alerta de nova emissão do relatório |

## 7. Casos de uso corporativos

- Processo padrão de avaliação de fornecedores e de leitura de relatórios, com mapeamento de CUECs.
- Matriz de controles única mapeada a ISO/IEC 27001, SOC 2, PCI DSS e CCM.
- Programa de preparação para auditorias externas e regulatórias.

## 8. Normas e frameworks relevantes

- ISO/IEC 27001:2022, 27006 (organismos de certificação), 27017:2015 e 27018:2019; AICPA SOC 2; CSA CCM v4 e STAR; PCI DSS v4.0.1
- ISO/IEC 27036 (relações com fornecedores); NIST SP 800-161
- LGPD; Resolução CMN 4.893/2021; Resolução BCB 85/2021; Susep 638/2021; pastas 11 e 16 deste repositório

## 9. Checklist operacional: conformidade e terceiros

- [ ] Esquemas de certificação e atestação aplicáveis mapeados, com escopo e ciclo
- [ ] Relatórios de provedores lidos com a lista de verificação (tipo, período, escopo, opinião, exceções, CUECs e subcontratados)
- [ ] CUECs mapeados a controles do cliente e testados
- [ ] Fornecedores críticos com avaliação válida, contrato com cláusulas essenciais e monitoramento
- [ ] Requisitos regulatórios mapeados a evidências; textos vigentes confirmados
- [ ] Pré-auditorias, repositório de evidências e gestão de solicitações para auditorias externas
- [ ] Achados externos com planos de ação acompanhados

## 10. Referências

- AICPA. Trust Services Criteria (SOC 2).
- CSA. Cloud Controls Matrix v4 e programa STAR.
- ISO. ISO/IEC 27001:2022; ISO/IEC 27017:2015; ISO/IEC 27018:2019.
- Pastas 02, 11 e 16 deste repositório.
