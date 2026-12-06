# Fundamentos de Roadmap de Segurança em Nuvem

> **Objetivo pedagógico:** distinguir **estratégia**, **roadmap** e **plano de projeto**; identificar as **entradas** de um roadmap (estratégia do negócio, riscos, obrigações regulatórias e maturidade); definir **horizontes** de planejamento; e adotar princípios que tornam o roadmap realista, mensurável e revisável.

> **Nota:** frameworks e prazos regulatórios mudam. **Confirme as versões vigentes** antes de basear decisões neles.

## 1. Estratégia, roadmap e plano

| Elemento | Pergunta que responde | Horizonte | Exemplo |
|---|---|---|---|
| **Estratégia** | Onde queremos chegar e por quê? | 3 a 5 anos | Operar a nuvem com identidade federada, dados protegidos por padrão e detecção contínua |
| **Roadmap** | Que iniciativas, em que ordem e com que dependências? | 12 a 36 meses | Onda 1: fundação de identidade e registros; onda 2: postura e dados |
| **Plano de projeto** | Quem faz o quê, quando e com que recursos? | Semanas a meses | Cronograma e entregas da iniciativa "eliminar chaves de longa duração" |

O roadmap fica **entre** a estratégia e os planos: traduz objetivos em iniciativas priorizadas, sem entrar em tarefas.

## 2. Entradas do roadmap

```mermaid
flowchart TD
    A["Estratégia do negócio e da nuvem"] --> E["Roadmap de segurança em nuvem"]
    B["Riscos e apetite de risco (pasta 04)"] --> E
    C["Obrigações regulatórias e contratuais (pasta 11)"] --> E
    D["Diagnóstico de maturidade e lacunas (arquivo 2)"] --> E
    F["Incidentes, auditorias e testes de intrusão"] --> E
    G["Capacidade: pessoas, orçamento e janelas de mudança"] --> E
    E --> H["Iniciativas priorizadas em ondas, com metas e métricas"]
```

| Entrada | O que fornece |
|---|---|
| Estratégia do negócio | Quais cargas migrarão, quais provedores serão usados, crescimento e fusões |
| Riscos e apetite | Quais riscos reduzir primeiro e que nível de risco residual é aceitável |
| Obrigações regulatórias | Prazos e requisitos que não são negociáveis (LGPD, regulação setorial e contratos) |
| Diagnóstico | Onde estamos e quais lacunas existem em relação ao alvo |
| Incidentes e auditorias | Evidências reais de fragilidade e achados com prazo |
| Capacidade | Limites realistas de execução e de absorção de mudanças pelas equipes |

## 3. Horizontes de planejamento

| Horizonte | Foco | Característica |
|---|---|---|
| **0 a 90 dias** | Redução rápida de riscos críticos e fundação mínima | Ações pontuais com alto retorno (por exemplo, MFA para administradores, fechar exposições públicas e ativar registros) |
| **3 a 12 meses** | Fundação e padronização | Estrutura de contas, identidade, políticas preventivas, postura e detecção básica |
| **12 a 24 meses** | Escala e automação | IaC como caminho único, remediação segura, detecção avançada e cobertura multinuvem |
| **24 a 36 meses** | Otimização e inovação | Quantificação de risco, testes contínuos, novas arquiteturas e cargas de IA |

Os horizontes mais próximos têm **detalhe e compromisso**; os mais distantes têm **direção e hipóteses**, revisadas a cada ciclo.

## 4. Princípios do roadmap

| Princípio | Descrição |
|---|---|
| **Orientado a risco** | A ordem das iniciativas reflete a redução de risco, e não a conveniência técnica |
| **Fundação antes da sofisticação** | Inventário, identidade, registros e governança sustentam as demais iniciativas |
| **Entregas incrementais** | Valor entregue em ondas curtas, com resultados mensuráveis |
| **Dependências explícitas** | Cada iniciativa declara o que precisa estar pronto antes |
| **Capacidade realista** | O número de iniciativas simultâneas respeita as equipes e as janelas de mudança |
| **Caminho pavimentado** | O caminho seguro deve ser o mais fácil para as equipes de produto (módulos, modelos e automação) |
| **Mensurável** | Cada iniciativa tem resultados e indicadores ligados à pasta 27 |
| **Revisável** | Revisão trimestral e replanejamento quando o risco, a regulação ou o negócio mudam |
| **Neutro quanto a fornecedores, quando possível** | Preferir padrões abertos e avaliar dependência de fornecedores (arquivo 6) |

## 5. Frameworks de apoio

| Framework | Uso no roadmap |
|---|---|
| **NIST CSF 2.0** | Estrutura (Govern, Identify, Protect, Detect, Respond e Recover), **perfil atual** e **perfil-alvo** e níveis (*tiers*) |
| **CIS Controls v8** | Priorização por grupos de implementação (IG1 a IG3) |
| **CSA Cloud Controls Matrix v4** | Controles específicos de nuvem e mapeamento regulatório |
| **Frameworks de adoção de nuvem** (Azure CAF, AWS CAF e Google Cloud Adoption Framework) | Perspectivas de negócio, pessoas, governança, plataforma, segurança e operações |
| **ISO/IEC 27001:2022** e **ISO 31000:2018** | Sistema de gestão e gestão de riscos |
| **Benchmarks dos provedores** (MCSB, FSBP e CIS) | Linha de base técnica por provedor (pastas 24 a 26) |

## 6. Produtos do roadmap

| Produto | Conteúdo |
|---|---|
| Diagnóstico e perfil atual e alvo | Maturidade por domínio e lacunas (arquivo 2) |
| Catálogo de iniciativas priorizado | Iniciativas com resultado, dono, esforço, custo e dependências (arquivos 3 e 4) |
| Ondas de implementação | Sequência no tempo, com marcos (arquivo 4) |
| Business case | Custos, benefícios e retorno (arquivo 3) |
| Modelo de governança do programa | Comitês, papéis e cadência (arquivo 5) |
| Registro de riscos do programa | Riscos, dependências e contingências (arquivo 6) |
| Painel de acompanhamento | Indicadores, marcos e benefícios (arquivo 7) |

## 7. Exemplo prático: do contexto ao roadmap em linhas gerais

| Item | Situação |
|---|---|
| Contexto | Plataforma de pagamentos em Azure, AWS e Google Cloud, com 48 contas e 120 projetos, regulada |
| Riscos principais | Credenciais de longa duração, exposição de dados, visibilidade parcial e dependência de poucos especialistas |
| Obrigações | LGPD, resoluções do setor financeiro, certificações contratuais |
| Capacidade | Equipe de plataforma de 9 pessoas, 3 engenheiros de segurança e um SOC terceirizado |
| Resultado esperado do roadmap | 24 meses, 4 ondas, 28 iniciativas, com 6 ganhos rápidos nos primeiros 90 dias |

## 8. Casos de uso corporativos

- Construção do roadmap anual de segurança em nuvem, alinhado ao planejamento estratégico.
- Roadmap de adoção de um novo provedor, com segurança desde a fundação.
- Replanejamento após um incidente relevante ou uma mudança regulatória.

## 9. Normas e frameworks relevantes

- NIST CSF 2.0; CIS Controls v8; CSA CCM v4; ISO/IEC 27001:2022; ISO 31000:2018
- COBIT 2019 (alinhamento entre TI e negócio); frameworks de adoção de nuvem dos provedores
- LGPD; Resolução CMN 4.893/2021; Resolução BCB 85/2021; pastas 03, 04 e 11 deste repositório

## 10. Checklist operacional: fundamentos

- [ ] Estratégia de nuvem e apetite de risco conhecidos e documentados
- [ ] Entradas do roadmap reunidas (riscos, obrigações, diagnóstico, incidentes e capacidade)
- [ ] Horizontes definidos, com detalhe nos mais próximos e hipóteses nos mais distantes
- [ ] Princípios aprovados pelo patrocinador (risco primeiro, fundação, dependências e capacidade)
- [ ] Frameworks de apoio escolhidos e mapeados
- [ ] Produtos do roadmap e responsáveis definidos
- [ ] Revisão trimestral agendada

## 11. Referências

- NIST. Cybersecurity Framework 2.0.
- CSA. Cloud Controls Matrix v4.
- Pastas 03, 04 e 27 deste repositório.
