# Avaliações de Provedores, SaaS e Terceiros

> **Objetivo pedagógico:** avaliar a segurança de provedores de nuvem, de SaaS e de outros terceiros de forma proporcional ao risco: classificar fornecedores por criticidade, usar questionários padronizados (CAIQ e SIG), ler corretamente os relatórios SOC 2 e os certificados ISO/IEC 27001, usar os portais de conformidade dos provedores, verificar evidências, avaliar a cadeia de subcontratados, incluir cláusulas contratuais de segurança, acompanhar o fornecedor ao longo do ciclo de vida e tratar o término do contrato.

## 1. Por que avaliar terceiros

| Fato | Consequência |
|---|---|
| Uma parte crescente do ambiente é operada por terceiros (nuvem, SaaS e serviços gerenciados) | O risco de segurança e de conformidade é **herdado** |
| O cliente permanece responsável pelos dados e perante o titular e o regulador | Não se terceiriza a responsabilidade |
| Incidentes em fornecedores afetam muitos clientes | Risco de concentração e de cadeia |
| Reguladores exigem gestão de terceiros | Exemplos: Resolução CMN 4.893/2021, Resolução BCB 85/2021 e o DORA (risco de terceiros de TIC) |
| Questionários isolados dão pouca garantia | Combine evidências, relatórios independentes e monitoramento |

## 2. Classificação por criticidade (tiering)

| Nível | Critérios | Profundidade da avaliação |
|---|---|---|
| Crítico | Trata dados restritos ou pessoais em larga escala; sustenta serviços críticos; difícil de substituir | Completa: questionário detalhado, relatórios independentes, revisão de arquitetura e de integrações, cláusulas reforçadas, reavaliação anual e plano de saída |
| Alto | Dados confidenciais ou impacto relevante | Questionário, relatórios independentes e revisão de configurações do cliente |
| Moderado | Dados internos; impacto limitado | Questionário simplificado e verificação de certificações |
| Baixo | Sem dados sensíveis; fácil de substituir | Verificações básicas e termos padrão |

| Fator de classificação | Perguntas |
|---|---|
| Dados | Que dados serão tratados? Pessoais, sensíveis, restritos? Volume? |
| Integração | Acessa sistemas internos? Tem credenciais ou conectores? |
| Criticidade operacional | Falha do fornecedor paralisa um processo crítico? |
| Substituibilidade | Existe alternativa? Quanto custa e quanto tempo leva a saída? |
| Localização | Onde os dados e o suporte estão? |
| Subcontratados | Usa outros provedores relevantes? |

## 3. Ciclo de vida do fornecedor

```mermaid
flowchart TD
    A["1. Pré-contratação: classificação por criticidade e due diligence proporcional"] --> B["2. Contratação: cláusulas de segurança, privacidade, auditoria, incidentes e saída"]
    B --> C["3. Integração: configuração segura, acessos mínimos e responsabilidades definidas"]
    C --> D["4. Monitoramento contínuo: relatórios, incidentes, avisos e mudanças"]
    D --> E["5. Reavaliação periódica: conforme a criticidade"]
    E --> F{"Mudança relevante ou incidente?"}
    F -- "Sim" --> G["Reavaliação extraordinária"]
    F -- "Não" --> D
    G --> D
    D --> H["6. Encerramento: devolução e eliminação de dados, revogação de acessos e transição"]
```

## 4. Instrumentos de avaliação

### 4.1 Questionários padronizados

| Instrumento | Descrição |
|---|---|
| CAIQ (Consensus Assessments Initiative Questionnaire, da CSA) | Questionário alinhado aos controles da CCM, com respostas de provedores publicadas no registro CSA STAR |
| CSA STAR | Programa de garantia: nível 1 (autoavaliação publicada) e nível 2 (avaliação por terceiros independentes, com atestação ou certificação) |
| SIG (Standardized Information Gathering, do Shared Assessments) | Questionário amplo de gestão de riscos de terceiros, em versões completa e simplificada |
| Questionários próprios | Específicos para seus requisitos; manter curtos e proporcionais |

### 4.2 Relatórios e certificados independentes

| Evidência | O que verificar |
|---|---|
| Relatório SOC 2 (Tipo I ou Tipo II) | **Tipo II** (período de operação dos controles) é preferível ao Tipo I (desenho em uma data); critérios de confiança cobertos (segurança, disponibilidade, confidencialidade, integridade de processamento e privacidade); **escopo** (os serviços e as localidades que você usa estão incluídos?); **período** e atualidade; **exceções e desvios** do auditor; **opinião** (sem ressalvas?); **controles complementares da entidade usuária (CUECs)**, que são **suas** responsabilidades; subcontratadas tratadas por exclusão (*carve-out*) ou inclusão (*inclusive*) |
| Certificado ISO/IEC 27001 | Escopo e **Declaração de Aplicabilidade** (os serviços usados estão no escopo?), organismo certificador acreditado, validade e resultados de auditorias de manutenção |
| ISO/IEC 27017 e 27018 | Controles específicos de nuvem e de proteção de dados pessoais em nuvem pública |
| Relatório de teste de intrusão do fornecedor (resumo) | Data, escopo, independência e correção dos achados críticos |
| Políticas e evidências | Resposta a incidentes, continuidade, gestão de vulnerabilidades e desenvolvimento seguro |
| SBOM e informações de cadeia de suprimentos | Para softwares fornecidos (pasta 15, arquivo 6) |
| Registros de conformidade regulatória | Por exemplo, adequação à LGPD e a normas setoriais |

### 4.3 Portais de conformidade dos grandes provedores

| Provedor | Portal (referência) | Conteúdo típico |
|---|---|---|
| AWS | AWS Artifact | Relatórios de auditoria e acordos |
| Microsoft | Service Trust Portal | Relatórios de auditoria, guias e documentos de conformidade |
| Google Cloud | Central de recursos de conformidade (*Compliance Resource Center*) | Certificações, relatórios e mapeamentos |

Use os relatórios para entender **o que o provedor controla** e **o que continua com você** (herança de controles, pasta 11, arquivo 4).

### 4.4 Monitoramento contínuo

| Fonte | Observação |
|---|---|
| Avisos de segurança e comunicados do fornecedor e do provedor | Canal definido contratualmente |
| Serviços de classificação externa (*security ratings*) | Dados de superfície externa; úteis como alerta, **sem substituir** a avaliação, pois podem conter erros de atribuição |
| Notícias e inteligência de ameaças sobre o fornecedor | Eventos e incidentes públicos |
| Relatórios periódicos e certificações renovadas | Controle de validade |
| Mudanças de propriedade, de localização de dados e de subcontratados | Gatilho de reavaliação |

## 5. Cláusulas contratuais de segurança (checklist)

| Tema | Cláusula |
|---|---|
| Padrões de segurança | Requisitos mínimos e certificações a manter |
| Direito de auditoria e de acesso a evidências | Auditoria direta ou por relatórios independentes; acesso para reguladores |
| Notificação de incidentes | Prazo (por exemplo, até 24 a 72 horas, conforme a criticidade) e conteúdo; cooperação na resposta |
| Dados pessoais | Papéis (controlador e operador), instruções, subcontratados, transferências internacionais, medidas de segurança e apoio aos direitos dos titulares (pasta 11, arquivo 6) |
| Localização dos dados | Regiões permitidas e alterações com aviso prévio |
| Subcontratados | Lista, aprovação e repasse das obrigações |
| Continuidade e recuperação | Objetivos de recuperação e testes |
| Gestão de vulnerabilidades | Prazos de correção e comunicação |
| Testes de segurança | Autorização para testes nas suas instâncias e aceitação de resultados |
| Término e saída | Devolução ou eliminação de dados (com certificado), portabilidade em formatos abertos e assistência de transição |
| Responsabilidade e seguros | Limites e coberturas compatíveis com o risco |
| Alterações materiais | Aviso e direito de reavaliar |

## 6. Avaliação do que é responsabilidade do cliente

| Ponto | Verificação |
|---|---|
| Configuração do SaaS e do provedor | Identidade, MFA, acessos, compartilhamentos e registros (pasta 12, arquivo 6) |
| Integrações | Conectores com permissões mínimas, revisão de aplicativos de terceiros |
| Chaves e dados | Controle das chaves, criptografia e retenção (pasta 10) |
| CUECs do SOC 2 | Verificar se você cumpre os controles complementares que o relatório espera |
| Monitoramento | Registros do serviço integrados ao seu SIEM (pasta 13) |
| Plano de saída | Testado (pasta 04, arquivo 6) |

## 7. Pontuação e decisão

| Dimensão | Peso (exemplo) | Critérios |
|---|---|---|
| Governança e gestão de riscos | 15% | Políticas, responsabilidades e certificações |
| Controles técnicos de segurança | 30% | Identidade, criptografia, registros, vulnerabilidades e desenvolvimento seguro |
| Proteção de dados e privacidade | 20% | Tratamento, localização, subcontratados e direitos dos titulares |
| Resiliência e continuidade | 15% | Redundância, recuperação e testes |
| Gestão de incidentes | 10% | Capacidade, prazos e histórico |
| Contratual e regulatório | 10% | Cláusulas e conformidade |

| Resultado | Decisão |
|---|---|
| Aprovado | Contratar ou renovar, com monitoramento padrão |
| Aprovado com condições | Plano de remediação do fornecedor, controles compensatórios do cliente e prazos |
| Reprovado | Não contratar, ou contratar somente com exceção formal aprovada pela alçada adequada (pasta 04, arquivo 5) |

### Análise de validade de evidências com DuckDB

`fornecedores.csv` (fictício):

```
fornecedor,criticidade,soc2_tipo,soc2_fim_periodo,iso27001_validade,ultima_avaliacao,decisao
SaaS-RH,alto,II,2026-06-30,2027-03-15,2026-02-10,aprovado
SaaS-CRM,critico,II,2025-12-31,2026-09-01,2025-11-20,aprovado com condicoes
Plataforma-Analises,critico,I,2026-03-31,,2025-08-05,aprovado com condicoes
SaaS-Chat,moderado,,,2027-01-20,2026-05-12,aprovado
```

```sql
-- Fornecedores críticos e altos com evidências vencidas ou fracas (data de referência: 2026-11-27)
SELECT fornecedor, criticidade, soc2_tipo, soc2_fim_periodo, iso27001_validade, ultima_avaliacao,
       CASE WHEN soc2_tipo IS NULL OR soc2_tipo <> 'II' THEN 'sem SOC 2 Tipo II' END AS alerta_soc2_tipo,
       CASE WHEN soc2_fim_periodo IS NOT NULL
                 AND date_diff('month', CAST(soc2_fim_periodo AS DATE), DATE '2026-11-27') > 12
            THEN 'SOC 2 com periodo superior a 12 meses' END AS alerta_soc2_idade,
       CASE WHEN iso27001_validade IS NULL OR CAST(iso27001_validade AS DATE) < DATE '2026-11-27'
            THEN 'ISO 27001 ausente ou vencida' END AS alerta_iso,
       CASE WHEN date_diff('month', CAST(ultima_avaliacao AS DATE), DATE '2026-11-27') > 12
            THEN 'reavaliacao vencida' END AS alerta_reavaliacao
FROM read_csv_auto('fornecedores.csv')
WHERE criticidade IN ('critico', 'alto')
ORDER BY criticidade, fornecedor;
```

Os limites de prazo são exemplos: use a sua política.

## 8. Exemplo prático: avaliação de uma plataforma de análises (SaaS crítico)

| Etapa | Resultado |
|---|---|
| Classificação | Crítico: trata dados pessoais de clientes em larga escala e integra-se aos sistemas internos |
| Documentos | Questionário CAIQ, SOC 2 Tipo II (período de 12 meses), certificado ISO/IEC 27001, resumo de teste de intrusão e política de incidentes |
| Leitura do SOC 2 | Escopo incluía o serviço usado; duas exceções em revisão de acessos já corrigidas; 6 CUECs identificados, sendo que 2 não eram cumpridos pelo cliente (revisão de acessos e MFA obrigatório) |
| Pontos de atenção | Subcontratado de hospedagem tratado por *carve-out*; dados pessoais em duas regiões; notificação de incidentes em 7 dias |
| Negociação | Notificação em até 48 horas; regiões restritas; direito de auditoria; saída com eliminação certificada; lista de subcontratados com aviso prévio |
| Decisão | Aprovado com condições: cumprir os CUECs, habilitar MFA e SSO, integrar registros ao SIEM e reavaliar em 12 meses |
| Resultado | Risco residual médio; plano de saída documentado e testado em prova de conceito | |

## 9. Casos de uso corporativos

- Programa de gestão de riscos de terceiros com classificação, instrumentos padronizados e reavaliação.
- Biblioteca de cláusulas contratuais de segurança e de privacidade.
- Registro de fornecedores críticos com evidências, validades e planos de saída.

## 10. Normas e frameworks relevantes

- ISO/IEC 27002:2022 (5.19 a 5.23, relacionamento com fornecedores e serviços em nuvem); ISO/IEC 27036 (segurança em relacionamentos com fornecedores); ISO/IEC 27017 e 27018
- NIST SP 800-161 Rev. 1 (gestão de riscos da cadeia de suprimentos); NIST SP 800-53 Rev. 5 (SR e SA-9); CSA CCM v4 (STA) e CSA STAR; Shared Assessments SIG
- Resolução CMN 4.893/2021 e Resolução BCB 85/2021 (contratação de serviços de nuvem e de terceiros); Regulamento (UE) 2022/2554 (DORA); LGPD (arts. 37 a 40 e 46)

## 11. Checklist operacional: terceiros e provedores

- [ ] Fornecedores inventariados e classificados por criticidade, com dono e dados tratados
- [ ] Profundidade da avaliação proporcional ao nível; reavaliação periódica e por gatilho
- [ ] Instrumentos padronizados (CAIQ ou SIG) e relatórios independentes (SOC 2 Tipo II e ISO/IEC 27001) revisados quanto a escopo, período, exceções e CUECs
- [ ] Portais de conformidade dos provedores usados e responsabilidades do cliente identificadas
- [ ] Cláusulas de segurança, de privacidade, de incidentes, de auditoria e de saída incluídas
- [ ] Configurações do cliente nos serviços avaliadas (identidade, compartilhamentos e integrações)
- [ ] Monitoramento contínuo (avisos, incidentes e mudanças) e validade de evidências controlada
- [ ] Decisões com condições e exceções formais; planos de saída para críticos
- [ ] Encerramento com devolução e eliminação certificada de dados e revogação de acessos

## 12. Referências

- Cloud Security Alliance. CAIQ v4 e STAR (documentação).
- AICPA. SOC 2 Reporting on an Examination of Controls at a Service Organization.
- Shared Assessments. SIG (documentação).
- Boyens, J. et al. NIST SP 800-161 Rev. 1. 2022.
- AWS Artifact; Microsoft Service Trust Portal; Google Cloud Compliance Resource Center (documentação vigente).
- Pastas 02, 04, 10, 11 e 12 deste repositório.
