# Arquitetura de CSPM: Coleta, Normalização e Escopo

> **Objetivo pedagógico:** projetar a arquitetura de uma solução de gestão de postura: integrar contas por organização (AWS Organizations, grupos de gerenciamento do Azure e organização do Google Cloud), coletar configurações por APIs com acesso de **somente leitura**, combinar coleta periódica com eventos em tempo quase real, normalizar dados de múltiplos provedores (OCSF e ASFF), decidir entre ferramentas nativas e de terceiros, e **proteger a própria ferramenta de postura**, que concentra visibilidade e privilégios.

> **Segurança:** os comandos abaixo são de leitura, com identificadores fictícios. Confirme a sintaxe e as permissões na documentação vigente.

## 1. Componentes da arquitetura

```mermaid
flowchart LR
    subgraph NUVENS["Ambientes de nuvem (contas, assinaturas e projetos)"]
        A1["APIs de configuração e de inventário"]
        A2["Eventos de mudança de configuração (plano de controle)"]
    end
    subgraph COLETA["Coleta"]
        B1["Coletor por APIs (somente leitura)"]
        B2["Consumidor de eventos"]
    end
    subgraph PLAT["Plataforma de postura"]
        C1["Normalização e grafo de recursos e relações"]
        C2["Motor de políticas e de padrões"]
        C3["Contexto: exposição, identidade, dados e vulnerabilidades"]
        C4["Priorização e caminhos de ataque"]
    end
    subgraph SAIDA["Saídas"]
        D1["Painéis e relatórios"]
        D2["Tíquetes e donos"]
        D3["SIEM e resposta a incidentes"]
        D4["Remediação e pipelines"]
    end
    A1 --> B1
    A2 --> B2
    B1 --> C1
    B2 --> C1
    C1 --> C2
    C1 --> C3
    C2 --> C4
    C3 --> C4
    C4 --> D1
    C4 --> D2
    C4 --> D3
    C4 --> D4
```

| Componente | Função |
|---|---|
| Coletor por APIs | Lista recursos e configurações por conta, região e serviço, com identidade de somente leitura |
| Consumidor de eventos | Recebe eventos de mudança de configuração para detecção de deriva quase em tempo real |
| Normalização e grafo | Converte dados de provedores diferentes em um modelo comum e relaciona recursos, identidades e dados |
| Motor de políticas | Avalia as configurações contra padrões e regras próprias |
| Contexto | Enriquece com exposição de rede, privilégios, sensibilidade de dados e vulnerabilidades |
| Priorização | Combina fatores e calcula caminhos de ataque (arquivo 4) |
| Saídas | Painéis, tíquetes, integração com SIEM e com remediação |

## 2. Integração por organização

| Provedor | Estrutura de integração | Boas práticas |
|---|---|---|
| AWS | AWS Organizations; administrador delegado para serviços de segurança; integração automática de novas contas | Habilitar o serviço de postura na organização, com cobertura de todas as regiões e de contas novas |
| Azure | Grupos de gerenciamento e assinaturas; planos do Defender for Cloud aplicados por política | Atribuir políticas e planos no nível do grupo raiz de gerenciamento |
| Google Cloud | Organização, pastas e projetos; Security Command Center no nível da organização | Habilitar no nível da organização, com serviços de detecção ativados nos projetos |
| Multinuvem | Conectores por organização ou por conta | Padronizar a integração de novas contas (processo de criação de contas com o conector) |

```bash
# AWS: contas da organização, estado do Security Hub e do AWS Config (somente leitura)
aws organizations list-accounts --query "Accounts[].[Id,Name,Status]" --output table
aws securityhub describe-hub --query "[HubArn,AutoEnableControls]" --output table
aws configservice describe-configuration-recorders --query "ConfigurationRecorders[].[name,recordingGroup.allSupported]" --output table

# Azure: grupos de gerenciamento e planos do Defender for Cloud habilitados
az account management-group list --query "[].{nome:displayName, id:name}" --output table
az security pricing list --query "value[].{plano:name, nivel:pricingTier}" --output table

# Google Cloud: organização e serviço do Security Command Center habilitado no projeto
gcloud organizations list
gcloud services list --enabled --filter="name:securitycenter.googleapis.com" --project=ID-DO-PROJETO
```

**Ponto crítico:** contas criadas **fora** do processo padrão (ou fora da organização) não são cobertas. Monitore a criação de contas e compare com a lista de contas esperadas (arquivo 7).

## 3. Acesso de coleta: somente leitura e privilégio mínimo

| Prática | Descrição |
|---|---|
| Identidade de somente leitura | Papéis com permissões de auditoria e de leitura de metadados de configuração; **sem acesso ao conteúdo dos dados** quando possível |
| Relação de confiança com condição | Quando uma ferramenta de terceiros assume um papel na sua conta, use **identificador externo** (para evitar o problema do agente confuso, pasta 14, arquivo 4) e restrinja a conta de origem |
| Credenciais temporárias | Evitar chaves de longa duração; usar federação e papéis |
| Escopo por organização | Um papel por conta, implantado por infraestrutura como código |
| Registros de uso | Monitorar as ações da identidade da ferramenta |
| Revisão periódica | Permissões atualizadas conforme as novas funcionalidades da ferramenta |

### Exemplo de política de confiança de um papel de coleta com identificador externo (AWS)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::111122223333:root" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": { "sts:ExternalId": "ID-EXTERNO-UNICO-DO-CLIENTE" }
      }
    }
  ]
}
```

O número de conta e o identificador são **fictícios**. A conta principal é a do fornecedor da ferramenta (ou a conta central de segurança da sua organização). As permissões anexadas ao papel devem ser as de **somente leitura** documentadas pelo fornecedor.

## 4. Coleta periódica e coleta por eventos

| Modo | Descrição | Vantagens | Limitações |
|---|---|---|---|
| Periódica (varredura por APIs) | Lista configurações em intervalos regulares (por exemplo, a cada 1 a 24 horas) | Visão completa e simples | Atraso na detecção; limites de taxa das APIs; custo |
| Por eventos | Reage a eventos de mudança de configuração do plano de controle (por exemplo, por barramentos e grades de eventos dos provedores) | Detecção em minutos; baixa carga | Depende da qualidade e da cobertura dos eventos; pode perder alterações |
| Híbrida | Eventos para reação rápida e varredura periódica para conciliação | **Recomendada** | Maior complexidade |

Considere os **limites de taxa das APIs** e os custos de registros e de armazenamento nas contas monitoradas.

## 5. Normalização e modelo de dados

| Aspecto | Descrição |
|---|---|
| Esquemas comuns | OCSF (Open Cybersecurity Schema Framework) e ASFF (AWS Security Finding Format) padronizam achados |
| Grafo de recursos | Nós (recursos, identidades, dados e redes) e arestas (relações como "pode assumir", "acessa" e "está exposto a") |
| Identificadores estáveis | Mapear recursos entre provedores e ferramentas com identificadores canônicos (por exemplo, ARNs e IDs de recurso) |
| Atributos de contexto | Dono, ambiente, criticidade, classificação de dados e etiquetas, vindos do inventário (pasta 15, arquivo 2) |
| Retenção histórica | Manter histórico de postura para tendências e evidências de auditoria |
| Consistência multinuvem | Mapear controles equivalentes entre provedores (por exemplo, "armazenamento sem acesso público") a um controle único da linha de base |

## 6. Nativo versus terceiros versus código aberto

| Critério | Nativo do provedor | Plataforma de terceiros (CNAPP) | Código aberto |
|---|---|---|---|
| Cobertura multinuvem | Limitada ao próprio provedor | Ampla | Variável |
| Profundidade de integração | Alta no próprio provedor | Média a alta | Média |
| Contexto e caminhos de ataque | Cresce nos níveis superiores | Frequentemente forte | Limitado |
| Custo | Por recurso ou por uso | Licenciamento por escopo | Custo operacional (manutenção) |
| Operação | Gerenciada pelo provedor | Gerenciada pelo fornecedor, com configuração | Gerenciada por você |
| Risco de dependência | Dependência do provedor | Dependência do fornecedor e privilégios concedidos | Menor dependência comercial |
| Adequação | Organizações majoritariamente em um provedor | Multinuvem e necessidade de contexto unificado | Equipes técnicas com capacidade de manutenção |

Estratégia comum: **ferramentas nativas como base** (cobertura e aderência) e uma plataforma multinuvem **quando a diversidade de provedores justifica**, com ferramentas de código aberto para verificações específicas e de laboratório.

## 7. Segurança da própria ferramenta de postura

| Risco | Controle |
|---|---|
| Ferramenta com visibilidade e privilégios amplos é um alvo de alto valor | Privilégios de somente leitura, MFA e acesso restrito aos administradores da ferramenta |
| Papel de coleta assumível por terceiros | Identificador externo e restrição de origem |
| Vazamento do mapa de riscos (os achados são um roteiro de ataque) | Controle de acesso por escopo, criptografia, registros de acesso e retenção definida |
| Funções de remediação com permissões de escrita | Privilégios segregados, aprovação e registro; escopo mínimo por ação |
| Dependência do fornecedor | Avaliação de terceiros (pasta 16, arquivo 6), certificações, residência de dados e plano de saída |
| Credenciais da ferramenta expostas | Federação, rotação e cofre de segredos |
| Integridade das regras | Revisão e versionamento das políticas (arquivo 3) |
| Disponibilidade | Monitorar a coleta; alertas de falhas de integração e de contas sem dados |

## 8. Exemplo prático: arquitetura para uma organização multinuvem

| Elemento | Decisão |
|---|---|
| Escopo | 48 contas (AWS), 12 assinaturas (Azure) e 9 projetos (Google Cloud) |
| Base | Serviços nativos habilitados na organização, com administrador delegado e integração automática de contas novas |
| Plataforma unificada | Uma plataforma de postura multinuvem, com papéis de somente leitura e identificador externo |
| Coleta | Eventos para alterações críticas (políticas de identidade, regras de rede e acesso público) e varredura a cada 4 horas |
| Normalização | Controles da linha de base (BSL-01 a BSL-30) mapeados aos controles dos três provedores |
| Segurança da ferramenta | Acesso por SSO com MFA, administradores limitados, registros de acesso enviados ao SIEM |
| Monitoramento da cobertura | Conciliação diária entre a lista de contas esperadas (do processo de criação) e as contas com dados recebidos |
| Resultado | Cobertura de 100% das contas em 6 semanas; tempo de detecção de alterações críticas de 24 horas para 6 minutos | |

## 9. Casos de uso corporativos

- Arquitetura de postura multinuvem integrada à criação de contas.
- Conciliação de contas esperadas versus monitoradas.
- Avaliação e seleção de plataformas de postura com critérios de segurança do próprio fornecedor.

## 10. Normas e frameworks relevantes

- NIST SP 800-137 (monitoramento contínuo); NIST SP 800-53 Rev. 5 (CM-8, inventário de componentes; AC-6, privilégio mínimo; CA-7)
- ISO/IEC 27002:2022 (8.9, gestão de configuração; 5.21 e 5.23, cadeia de suprimentos e serviços em nuvem); CSA CCM v4 (IVS e LOG)
- OCSF (Open Cybersecurity Schema Framework); documentação de organizações e de serviços de segurança dos provedores

## 11. Checklist operacional: arquitetura de postura

- [ ] Integração por organização (AWS Organizations, grupos de gerenciamento e organização do Google Cloud), com contas novas incluídas automaticamente
- [ ] Papéis de coleta de somente leitura, com identificador externo e restrição de origem quando houver terceiros
- [ ] Coleta híbrida: eventos para mudanças críticas e varredura periódica para conciliação
- [ ] Modelo de dados normalizado (OCSF ou equivalente) e grafo com contexto (dono, criticidade, exposição e dados)
- [ ] Mapeamento de controles equivalentes entre provedores à linha de base única
- [ ] Conciliação diária de contas esperadas versus monitoradas, com alerta de contas fora da organização
- [ ] Proteção da ferramenta: acesso restrito, MFA, registros, criptografia e retenção dos achados
- [ ] Funções de remediação com privilégios segregados, aprovação e registro
- [ ] Avaliação de segurança do fornecedor da ferramenta e plano de saída
- [ ] Monitoramento de falhas de coleta

## 12. Referências

- Dempsey, K. et al. NIST SP 800-137. 2011.
- Open Cybersecurity Schema Framework (schema.ocsf.io).
- Documentação de AWS Organizations e Security Hub CSPM; Microsoft Defender for Cloud (integração por grupos de gerenciamento); Google Cloud Security Command Center (organização).
- Pastas 03, 12, 14 e 16 deste repositório.
