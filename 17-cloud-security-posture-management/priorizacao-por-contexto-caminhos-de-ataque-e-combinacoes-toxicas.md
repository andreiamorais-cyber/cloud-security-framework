# Priorização por Contexto: Caminhos de Ataque e Combinações Tóxicas

> **Objetivo pedagógico:** priorizar os desvios de postura pelo **risco real**: entender por que a severidade isolada de uma regra engana, combinar fatores de contexto (exposição, privilégios, sensibilidade dos dados, vulnerabilidades, criticidade e controles compensatórios), reconhecer **combinações tóxicas** e **caminhos de ataque** no grafo de recursos, reduzir o ruído, calcular uma pontuação transparente com DuckDB e usar os resultados para decidir o que corrigir primeiro.

## 1. O problema da priorização por regra isolada

| Fato | Consequência |
|---|---|
| Ferramentas de postura geram milhares de alertas, muitos de baixa relevância prática | Fadiga de alertas e abandono |
| A severidade de uma regra não considera o contexto do recurso | Um "crítico" isolado em ambiente sem acesso pode ser menos urgente que um "médio" exposto |
| Ataques reais encadeiam várias fraquezas pequenas | Cada alerta, isolado, parece tolerável |
| Equipes têm capacidade limitada | É preciso decidir o que corrigir primeiro, de forma transparente |

## 2. Fatores de contexto

| Fator | Pergunta | Efeito na prioridade |
|---|---|---|
| Exposição | O recurso é alcançável da internet ou de redes não confiáveis? | Aumenta fortemente |
| Privilégios | A identidade associada pode acessar muitos recursos, alterar permissões ou administrar a conta? | Aumenta o impacto |
| Sensibilidade dos dados | Alcança dados restritos, pessoais ou regulados? | Aumenta o impacto |
| Vulnerabilidades | O recurso tem vulnerabilidades críticas, exploradas ou com exploração pública? (pasta 15) | Aumenta a probabilidade |
| Criticidade do negócio | O recurso sustenta serviços críticos? Produção? | Aumenta o impacto |
| Controles compensatórios | Há outra camada **verificada** (por exemplo, WAF, segmentação ou acesso privado)? | Reduz |
| Alcançabilidade | Há um caminho real de rede e de permissões até o recurso? | Define se o risco é teórico ou prático |
| Facilidade de exploração | Quantas condições o atacante precisa? | Ajusta a probabilidade |
| Detecção | Haveria alerta e resposta rápidos? | Reduz o impacto |
| Idade e recorrência | Há quanto tempo o desvio existe? É recorrente? | Indica falhas sistêmicas |

## 3. Combinações tóxicas

Uma **combinação tóxica** é um conjunto de fraquezas que, **juntas**, criam um caminho de ataque viável, mesmo que cada uma isolada seja de severidade moderada.

| Combinação | Fraquezas envolvidas | Por que é grave |
|---|---|---|
| Instância exposta, vulnerável e com papel amplo | Exposição à internet, vulnerabilidade crítica explorada e papel com permissões amplas | Do primeiro acesso aos dados em poucos passos |
| Função sem servidor com gatilho público e permissão excessiva | Entrada pública, validação deficiente e papel que acessa dados restritos | Exploração de entrada que leva a dados |
| Armazenamento com dados restritos e política permissiva | Dados sensíveis, acesso público ou entre contas e ausência de registros | Exfiltração silenciosa |
| Papel assumível entre contas sem condições e com privilégios amplos | Confiança sem identificador externo e permissões altas | Problema do agente confuso e escalonamento |
| Credencial de longa duração com privilégios altos e sem MFA | Chave antiga, permissões amplas e ausência de segundo fator | Uso indevido após vazamento |
| Cluster com API exposta e RBAC amplo | Servidor de API acessível, contas de serviço com privilégios altos | Controle do cluster |
| Pipeline com permissão de implantação ampla e revisão ausente | Identidade de implantação poderosa e ausência de aprovação | Comprometimento da produção por alteração de código |
| Registros desabilitados em conta com dados sensíveis | Ausência de visibilidade e dados críticos | Atacante sem detecção |

## 4. Caminhos de ataque

O **grafo de segurança** relaciona recursos, identidades, rede e dados, permitindo calcular caminhos do ponto de entrada (por exemplo, a internet) até ativos valiosos.

```mermaid
flowchart LR
    A["Internet"] --> B["Balanceador público"]
    B --> C["Instância de aplicação com vulnerabilidade crítica explorada (KEV)"]
    C --> D["Papel da instância com permissões amplas de leitura"]
    D --> E["Armazenamento com dados pessoais de clientes (restritos)"]
    D --> F["Chaves de acesso ao pipeline em um cofre de segredos sem restrição"]
    F --> G["Implantação em produção"]
    H["Pontos de ruptura: corrigir a vulnerabilidade, restringir o papel, proteger o cofre e detectar acessos"] -. "interrompem" .-> C
    H -. "reduzem o impacto" .-> D
    H -. "reduzem o impacto" .-> F
```

| Uso dos caminhos | Descrição |
|---|---|
| Priorização | Corrigir primeiro os pontos que **interrompem vários caminhos** (pontos de estrangulamento) |
| Comunicação | Mostrar à liderança e às equipes, de forma visual, por que um conjunto de fraquezas importa |
| Validação | Confirmar caminhos críticos por testes (pasta 16) |
| Medição | Número de caminhos até ativos críticos e tempo de exposição |
| Mudança | Avaliar o efeito de mudanças planejadas na superfície de ataque |

## 5. Redução de ruído

| Técnica | Descrição |
|---|---|
| Agrupar por causa raiz | Um módulo de IaC defeituoso explica dezenas de alertas |
| Suprimir o que não é alcançável ou é aceito | Por exemplo, recursos sem rota de rede e sem permissões, com justificativa |
| Elevar apenas o que tem contexto de risco | Exposição, privilégios, dados e exploração |
| Priorizar por ativo e por dono | Entregar a cada equipe uma lista curta e acionável |
| Calibrar as regras | Corrigir regras que geram falsos positivos recorrentes |
| Revisar periodicamente | O contexto muda; a prioridade também |

## 6. Pontuação transparente com DuckDB

`desvios.csv` (fictício):

```
ativo,achado,severidade_base,exposto,privilegio_alto,dados_sensiveis,vulneravel_explorado,controle_verificado
vm-api-prod-01,Porta de administracao aberta,alta,sim,sim,sim,sim,nao
bucket-relatorios,Sem bloqueio de acesso publico,alta,nao,nao,sim,nao,sim
fn-pdf-gerador,Papel com permissoes amplas,media,sim,sim,sim,nao,nao
vm-teste-09,Regra de firewall ampla,critica,nao,nao,nao,nao,nao
cluster-prod,API do cluster exposta,alta,sim,sim,nao,nao,nao
```

```sql
-- Pontuação de contexto = severidade da regra + fatores de risco - redução por controle verificado
-- Pesos de exemplo; ajuste-os à sua política e valide com a equipe de risco
SELECT ativo, achado,
       (CASE severidade_base WHEN 'critica' THEN 4 WHEN 'alta' THEN 3 WHEN 'media' THEN 2 ELSE 1 END)
       + (CASE WHEN exposto = 'sim' THEN 3 ELSE 0 END)
       + (CASE WHEN privilegio_alto = 'sim' THEN 2 ELSE 0 END)
       + (CASE WHEN dados_sensiveis = 'sim' THEN 2 ELSE 0 END)
       + (CASE WHEN vulneravel_explorado = 'sim' THEN 3 ELSE 0 END)
       - (CASE WHEN controle_verificado = 'sim' THEN 2 ELSE 0 END) AS pontuacao,
       CASE WHEN exposto = 'sim' AND privilegio_alto = 'sim' AND dados_sensiveis = 'sim' AND vulneravel_explorado = 'sim'
            THEN 'COMBINACAO TOXICA' END AS alerta
FROM read_csv_auto('desvios.csv')
ORDER BY pontuacao DESC, ativo;
```

O resultado ordena `vm-api-prod-01` no topo e o marca como combinação tóxica, enquanto o `vm-teste-09` (severidade "crítica" da regra, mas sem exposição, privilégios nem dados) aparece mais abaixo. O modelo é **ilustrativo**: o essencial é ser **explícito, auditável e revisado**, e registrar o **motivo** da prioridade em cada achado.

## 7. Modelo de decisão de prioridade (exemplo)

| Prioridade | Critérios | Resposta |
|---|---|---|
| P0 | Combinação tóxica ou desvio exposto com dados restritos e exploração conhecida | Mitigação imediata e correção em até 72 horas |
| P1 | Exposição e privilégios ou dados sensíveis, sem exploração conhecida | Até 7 dias |
| P2 | Desvio de severidade alta ou crítica sem exposição, ou exposição com baixo impacto | Até 30 dias |
| P3 | Severidade média em ambientes de produção internos | Até 90 dias |
| P4 | Baixa, informativa ou aceita com justificativa | Próximo ciclo |

Alinhe os prazos aos SLAs da pasta 15 e aos resultados das avaliações (pasta 16).

## 8. Exemplo prático: de 9.800 desvios a 160 prioritários

| Etapa | Resultado |
|---|---|
| Desvios brutos | 9.800 em 14.300 recursos |
| Agrupamento por causa raiz | 11 causas explicavam 62% dos desvios |
| Contexto aplicado (exposição, privilégios, dados e vulnerabilidades) | 4.100 sem rota ou sem impacto relevante: rebaixados |
| Combinações tóxicas identificadas | 23 caminhos até dados restritos, com 9 pontos de estrangulamento comuns |
| Prioridades | 6 em P0, 38 em P1, 116 em P2 e o restante em P3 e P4 |
| Ação | As 9 correções de pontos de estrangulamento (por exemplo, restringir um papel amplo, proteger um cofre e corrigir uma vulnerabilidade explorada) eliminaram 17 dos 23 caminhos em 12 dias |
| Resultado | Redução de 70% nos caminhos de ataque a dados restritos, com 160 desvios em fila de trabalho em vez de milhares | |

## 9. Casos de uso corporativos

- Painel de caminhos de ataque até ativos críticos, com pontos de estrangulamento e donos.
- Fila de trabalho curta por equipe, com prioridade e motivo registrados.
- Indicador de combinações tóxicas abertas e de tempo de exposição.

## 10. Normas e frameworks relevantes

- NIST SP 800-30 Rev. 1 (avaliação de riscos); ISO/IEC 27005:2022; NIST SP 800-53 Rev. 5 (RA-3 e RA-5; CA-7)
- MITRE ATT&CK for Cloud (caminhos e técnicas); FIRST EPSS e CISA KEV (pasta 15, arquivo 4)
- CSA Top Threats to Cloud Computing (edições vigentes); modelagem de ameaças (pasta 14)

## 11. Checklist operacional: priorização por contexto

- [ ] Fatores de contexto definidos e alimentados por inventário, identidade, rede, dados e vulnerabilidades
- [ ] Combinações tóxicas e caminhos de ataque calculados e revisados periodicamente
- [ ] Modelo de prioridade documentado, com pesos, limiares e prazos aprovados
- [ ] Prioridade e motivo registrados em cada achado
- [ ] Agrupamento por causa raiz e foco em pontos de estrangulamento
- [ ] Desvios sem alcançabilidade rebaixados com justificativa, e revisão periódica dessas decisões
- [ ] Caminhos críticos validados por testes (pasta 16) e acompanhados por indicador
- [ ] Revisão semestral do modelo com dados de incidentes e de avaliações

## 12. Referências

- Ross, R. et al. NIST SP 800-30 Rev. 1: Guide for Conducting Risk Assessments. 2012.
- MITRE. ATT&CK for Cloud (documentação).
- Documentação de análise de caminhos de ataque do Microsoft Defender for Cloud, do Security Command Center e de plataformas de postura (versões vigentes).
- Pastas 14, 15 e 16 deste repositório.
