# Coleta de Evidências e Testes de Controles

> **Objetivo pedagógico:** distinguir os **tipos e a confiabilidade das evidências**, aplicar as **técnicas de teste** (indagação, observação, inspeção e reexecução), testar o **desenho** e a **eficácia operacional** dos controles, coletar evidências de nuvem de forma **somente leitura e rastreável**, e documentar nos **papéis de trabalho**.

> **Segurança:** os comandos e scripts são de **leitura**, com identificadores fictícios, e devem ser executados com **funções de auditoria aprovadas**. Não colete segredos nem dados pessoais além do necessário; proteja o que for coletado.

## 1. Evidência suficiente e apropriada

| Atributo | Pergunta |
|---|---|
| **Suficiência** | A quantidade de evidência sustenta a conclusão, considerando o risco e a amostra? |
| **Relevância** | A evidência se relaciona com o critério e o objetivo de controle? |
| **Confiabilidade** | A fonte é independente, a evidência é gerada por sistema e é íntegra? |
| **Atualidade** | Cobre o período auditado? |
| **Rastreabilidade** | É possível reproduzir a coleta (consulta, data, executor e versão)? |

### Hierarquia de confiabilidade (da maior para a menor)

| Nível | Exemplo |
|---|---|
| Evidência obtida **diretamente** pelo auditor do sistema de origem | Consulta de leitura à API do provedor |
| Evidência gerada por sistema e entregue pela auditada com integridade verificável | Exportação de registros com hash e metadados |
| Documentos externos | Relatórios de terceiros e certificados |
| Documentos internos | Políticas e procedimentos |
| Declarações verbais | Entrevistas, que **devem ser corroboradas** |

## 2. Técnicas de teste

| Técnica | Descrição | Exemplo em nuvem |
|---|---|---|
| **Indagação** | Perguntas a responsáveis; sozinha não basta | Entrevista sobre o processo de acesso privilegiado |
| **Observação** | Ver o controle em execução | Acompanhar a aprovação de uma ativação |
| **Inspeção** | Examinar documentos, configurações e registros | Inspecionar a política organizacional e a configuração de uma conta |
| **Reexecução** | O auditor repete o controle de forma independente | Recalcular a lista de contas sem MFA a partir de dados brutos |
| **Análise de dados** | Testar populações completas | Consultar todas as chaves e todos os buckets |
| **Confirmação externa** | Obter confirmação de terceiros | Confirmação de um fornecedor sobre acessos |

## 3. Testes de desenho e de eficácia

| Teste | Pergunta | Como |
|---|---|---|
| **Desenho** | Se operado como descrito, o controle mitiga o risco? | Examinar a política, a configuração, o código de IaC e o fluxo; entrevistas e inspeção |
| **Implementação** | O controle foi realmente implantado? | Inspeção da configuração e uma ocorrência (*walkthrough*) |
| **Eficácia operacional** | O controle operou de forma consistente no período? | Amostra ou população completa, com reexecução |

Um controle pode estar **bem desenhado e ineficaz** (não opera) ou **eficaz e mal desenhado** (opera, mas não mitiga o risco); a conclusão deve considerar ambos.

## 4. Coleta somente leitura nos provedores

| Provedor | Funções de leitura e de auditoria (exemplos) | Fontes comuns |
|---|---|---|
| AWS | Política gerenciada **SecurityAudit** e **ViewOnlyAccess**; Audit Manager; AWS Artifact (relatórios do provedor) | IAM, Organizations, Config, CloudTrail, Security Hub |
| Azure | **Reader** e **Security Reader**; Service Trust Portal (relatórios do provedor) | Resource Graph, Entra ID, Activity Log, Defender for Cloud |
| Google Cloud | **Viewer**, **Security Reviewer**, **Cloud Asset Viewer**; Compliance Reports Manager | Cloud Asset Inventory, IAM, Audit Logs, Security Command Center |

As funções devem ser **atribuídas por federação, com prazo e aprovação**, e o escopo limitado ao necessário.

### Script de coleta (modelo ilustrativo, somente leitura)

```bash
#!/usr/bin/env bash
# Coleta de evidências de leitura para a auditoria AUD-2026-014 (modelo ilustrativo)
set -euo pipefail

PASTA="evidencias/AUD-2026-014/$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p "$PASTA"

{
  echo "auditoria=AUD-2026-014"
  echo "executor=$(whoami)"
  echo "inicio_utc=$(date -u +%FT%TZ)"
} > "$PASTA/metadados.txt"

# AWS (somente leitura)
aws sts get-caller-identity > "$PASTA/aws_identidade.json"
aws iam get-account-summary > "$PASTA/aws_resumo_iam.json"
aws organizations list-policies --filter SERVICE_CONTROL_POLICY > "$PASTA/aws_scps.json"
aws cloudtrail describe-trails > "$PASTA/aws_trilhas.json"

# Azure (somente leitura)
az account show > "$PASTA/azure_conta.json"
az role assignment list --all --include-inherited --output json > "$PASTA/azure_atribuicoes_rbac.json"
az security pricing list --output json > "$PASTA/azure_planos_defender.json"

# Google Cloud (somente leitura)
gcloud org-policies list --organization=123456789012 --format=json > "$PASTA/gcp_politicas_org.json"
gcloud organizations get-iam-policy 123456789012 --format=json > "$PASTA/gcp_iam_organizacao.json"

echo "fim_utc=$(date -u +%FT%TZ)" >> "$PASTA/metadados.txt"

# Manifesto de integridade das evidências
( cd "$PASTA" && sha256sum * > SHA256SUMS.txt )
echo "Evidências em $PASTA (manifesto SHA256SUMS.txt)"
```

Adapte aos escopos, **revise com a auditada** antes de executar e armazene a pasta em local protegido. O manifesto de **hash** permite demonstrar a integridade posterior. Os comandos de coleta por provedor estão detalhados nas pastas 24 a 26.

## 5. Papéis de trabalho

| Elemento | Conteúdo |
|---|---|
| Referência | Identificador do controle e do teste (por exemplo, IDN-T03) |
| Objetivo e procedimento | O que foi testado e como |
| Fonte e período | Sistema, consulta e data da extração |
| População e amostra | Tamanho, método e semente |
| Resultados | Itens testados, exceções e causa |
| Conclusão | Eficaz, eficaz com exceções ou ineficaz, com justificativa |
| Evidências anexas | Arquivos, hashes e referências |
| Preparado por e revisado por | Nomes e datas |

**Revisão independente** dos papéis de trabalho (por um segundo auditor) é parte do controle de qualidade da auditoria.

## 6. Reexecução de um teste em DuckDB (exemplo)

`credenciais.csv` (fictício, exportado):

```
identidade,provedor,privilegiada,mfa,criada_em,ultimo_uso
admin-01,aws,sim,sim,2025-01-10,2026-11-20
admin-02,azure,sim,nao,2024-06-01,2026-11-18
ci-deploy,aws,sim,nao,2024-03-01,2026-11-25
leitor-07,gcp,nao,sim,2026-02-15,2026-11-01
```

```sql
-- Reexecução: contas privilegiadas sem MFA (por provedor), a partir dos dados brutos
SELECT provedor, count(*) AS privilegiadas, count(*) FILTER (WHERE mfa = 'nao') AS sem_mfa
FROM read_csv_auto('credenciais.csv')
WHERE privilegiada = 'sim'
GROUP BY provedor
ORDER BY sem_mfa DESC;

-- Itens para o papel de trabalho: contas privilegiadas sem MFA
SELECT identidade, provedor, criada_em, ultimo_uso
FROM read_csv_auto('credenciais.csv')
WHERE privilegiada = 'sim' AND mfa = 'nao';
```

Compare o resultado da reexecução com o **relatório de gestão** da auditada; divergências são achados potenciais (ou indícios de problemas de qualidade dos dados, pasta 27, arquivo 6).

## 7. Proteção das evidências e dos dados

| Tema | Prática |
|---|---|
| Confidencialidade | Armazenar em repositório com acesso restrito; criptografia em repouso |
| Minimização | Não coletar segredos e dados pessoais que não sejam necessários; mascarar quando possível (LGPD) |
| Integridade | Hash dos arquivos e registro de coleta (manifesto) |
| Retenção | Conforme a política de auditoria e a legislação; descarte seguro |
| Compartilhamento | Apenas com quem precisa; registros de acesso |
| Cadeia de custódia | Em evidências para casos disciplinares ou legais, seguir o rigor forense (pasta 23) |

## 8. Exemplo prático: teste de eficácia da revisão de acessos

| Etapa | Atividade |
|---|---|
| Controle | Revisão trimestral de acessos privilegiados, com aprovação do gestor |
| População | 4 trimestres, 6 conjuntos de revisão por trimestre: 24 itens |
| Amostra | População completa (24), por ser pequena |
| Teste | Para cada item: existência da revisão, aprovador correto, prazo e remoção de acessos indicados |
| Resultado | 20 sem exceções; 3 revisões fora do prazo; 1 sem evidência de remoção do acesso |
| Conclusão | Eficácia parcial; achado com causa (ausência de lembretes e de verificação) e recomendação |

## 9. Casos de uso corporativos

- Repositório padronizado de evidências e de papéis de trabalho, com hashes e retenção.
- Scripts de coleta somente leitura, versionados e revisados.
- Revisão independente de papéis de trabalho como controle de qualidade.

## 10. Normas e frameworks relevantes

- ISO 19011:2018 (coleta e verificação de informações); ISO/IEC TS 27008:2019 (avaliação técnica de controles)
- ISACA ITAF (evidências); IIA (Normas Globais, evidências e documentação); ISO/IEC 27001:2022
- LGPD (minimização e segurança); pastas 16, 23 e 24 a 27 deste repositório

## 11. Checklist operacional: evidências e testes

- [ ] Evidências suficientes, relevantes, confiáveis, atuais e rastreáveis; entrevistas corroboradas
- [ ] Testes de desenho, de implementação e de eficácia para cada controle da RCM
- [ ] Coleta somente leitura, por funções de auditoria aprovadas, com registro de execução
- [ ] Hash e manifesto das evidências; armazenamento seguro e retenção definida
- [ ] Minimização de segredos e de dados pessoais
- [ ] Papéis de trabalho completos, com conclusão e revisão independente
- [ ] Divergências entre dados brutos e relatórios de gestão investigadas

## 12. Referências

- ISO. ISO/IEC TS 27008:2019.
- ISACA. ITAF.
- Pastas 16, 23 e 24 a 27 deste repositório.
