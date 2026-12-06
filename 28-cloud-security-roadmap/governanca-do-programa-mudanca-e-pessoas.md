# Governança do Programa, Mudança e Pessoas

> **Objetivo pedagógico:** estruturar a **governança do programa** (patrocínio, comitê diretor, escritório de programa, papéis e cadência), definir o **modelo operacional** de segurança em nuvem (plataforma, engenharia de segurança, SOC e GRC), desenvolver **habilidades**, conduzir a **gestão de mudança** (adoção pelas equipes de produto) e tratar **terceiros e fornecedores**.

## 1. Estrutura de governança

```mermaid
flowchart TD
    A["Conselho e comitê de riscos: apetite de risco e supervisão"] --> B["Patrocinador executivo (diretoria)"]
    B --> C["Comitê diretor do programa: prioridades, orçamento e decisões"]
    C --> D["Escritório do programa: cronograma, dependências, riscos e relatórios"]
    D --> E["Líderes de iniciativa: plataforma, identidade, dados, rede, SOC e GRC"]
    F["Comunidade de campeões de segurança nas equipes de produto"] -.-> E
```

| Papel | Responsabilidades |
|---|---|
| Patrocinador executivo | Remove obstáculos, garante o orçamento e a prioridade; responde ao conselho |
| Comitê diretor | Aprova prioridades, escopo, orçamento e riscos aceitos; reúne segurança, plataforma, produto, risco, jurídico e finanças |
| Escritório do programa (PMO) | Acompanha marcos, dependências e riscos; consolida relatórios e métricas |
| Líderes de iniciativa | Entregam resultados, reportam progresso e desvios |
| Equipes de produto e de plataforma | Adotam os padrões; participam do planejamento |
| Risco, jurídico e privacidade | Aconselham sobre riscos, obrigações e proteção de dados |
| Auditoria interna | Verifica independentemente a eficácia (pasta 29) |

### Matriz de responsabilidades (RACI), exemplo

| Atividade | Segurança | Plataforma | Produto | Risco | Jurídico | Diretoria |
|---|---|---|---|---|---|---|
| Definir padrões e políticas | A | C | C | C | C | I |
| Implementar controles na plataforma | C | A e R | I | I | I | I |
| Adotar padrões nas aplicações | C | C | A e R | I | I | I |
| Aceitar riscos residuais | R | C | C | C | C | A |
| Comunicar incidentes a autoridades | C | I | I | C | A e R | I |

(A: responsável final; R: executa; C: consultado; I: informado.)

## 2. Cadência de governança

| Fórum | Frequência | Pauta |
|---|---|---|
| Reunião de iniciativas | Semanal ou quinzenal | Progresso, bloqueios e dependências |
| Comitê diretor | Mensal | Marcos, desvios, riscos do programa, decisões e orçamento |
| Comitê de riscos e conselho | Trimestral | KRIs, riscos aceitos e resultados (pasta 27) |
| Revisão do roadmap | Trimestral | Priorização, ondas e premissas |
| Revisão anual | Anual | Diagnóstico, perfil-alvo e orçamento do ciclo seguinte |

## 3. Modelo operacional de segurança em nuvem

| Função | Responsabilidade | Modelo comum |
|---|---|---|
| **Plataforma de nuvem** | Fundação, módulos de IaC, redes e automação | Equipe de plataforma própria |
| **Engenharia de segurança em nuvem** | Políticas, padrões, ferramentas de postura e detecção, revisão de arquiteturas | Equipe central, com parceria com plataforma |
| **SOC e resposta a incidentes** | Monitoramento, triagem, resposta e forense | Interno, terceirizado ou híbrido |
| **GRC** | Políticas, riscos, conformidade, auditorias e métricas | Equipe central |
| **Campeões de segurança** | Ponte entre segurança e produto; disseminação de práticas | Rede de voluntários e reconhecidos |
| **Responsabilidade das equipes de produto** | Aplicar os padrões e corrigir achados de seus recursos | Modelo de "responsabilidade compartilhada" interna |

Escolhas importantes: **centralizado** (consistência, mas potencial gargalo), **federado** (escala, mas risco de inconsistência) ou **híbrido** (padrões centrais e execução distribuída, geralmente o mais eficaz).

## 4. Habilidades e capacitação

| Público | Tema | Formato |
|---|---|---|
| Engenharia de plataforma e produto | Segurança dos serviços do provedor, IaC segura, identidade de carga, tratamento de achados | Trilhas práticas, laboratórios e revisão por pares |
| Engenharia de segurança | Arquitetura em nuvem, detecção, automação, análise de caminhos de ataque | Certificações, laboratórios e exercícios |
| SOC | Registros e detecções por provedor, resposta e forense em nuvem | Exercícios de mesa e técnicos (pasta 22) |
| Liderança | Risco, métricas, decisões de investimento | Briefings e simulações |
| Todos | Conscientização sobre credenciais, dados e engenharia social | Programas curtos e recorrentes |

Planeje a **capacidade de pessoas** como parte do roadmap: contratar, treinar ou contratar serviços, com metas de redução de dependência de poucos especialistas.

## 5. Gestão de mudança e adoção

| Prática | Descrição |
|---|---|
| **Caminho pavimentado** | Tornar o caminho seguro o mais fácil: módulos de IaC, modelos de pipeline, bibliotecas e painéis prontos |
| Comunicação | Anunciar mudanças com antecedência, explicar o porquê e o que se espera de cada equipe |
| Introdução gradual | Modo de teste, ambientes de homologação e prazos realistas para controles preventivos |
| Apoio às equipes | Horários de atendimento, documentação, exemplos e suporte na migração |
| Gestão de exceções | Processo claro, com prazo e dono, para necessidades legítimas |
| Incentivos e reconhecimento | Reconhecer equipes e campeões; incluir metas de segurança em objetivos, sem criar incentivos perversos (pasta 27, arquivo 8) |
| Feedback | Coletar o atrito causado pelos controles e ajustá-los |
| Medição da adoção | Métricas de cobertura e de uso dos padrões (pasta 27) |

## 6. Terceiros, provedores e parceiros

| Tema | Prática |
|---|---|
| Provedores de nuvem | Avaliar relatórios de conformidade, responsabilidades compartilhadas e requisitos contratuais; acompanhar mudanças de serviços |
| Serviços gerenciados de segurança (MSSP e MDR) | Definir escopo, acessos de privilégio mínimo, SLAs, acesso aos dados e plano de saída |
| Fornecedores de ferramentas | Avaliar integração, custo, dependência e capacidade de exportar dados |
| Parceiros de implementação | Papéis, transferência de conhecimento e acesso temporário |
| Regulação | Requisitos de contratação de serviços de nuvem em setores regulados (por exemplo, setor financeiro): confirmar com o jurídico e a conformidade |

## 7. Exemplo prático: modelo adotado por uma plataforma de pagamentos

| Item | Decisão |
|---|---|
| Patrocínio | Diretor de tecnologia, com apresentação trimestral ao comitê de riscos |
| Modelo operacional | Híbrido: segurança define padrões, plataforma os implementa, produto os adota; SOC terceirizado com triagem interna |
| Campeões | 24 campeões em 12 equipes, com 4 horas por mês dedicadas |
| Capacitação | Trilha de 8 semanas para engenheiros de plataforma; exercícios semestrais de resposta |
| Mudança | Políticas preventivas introduzidas em modo de teste por 6 semanas; módulos de IaC prontos; exceções por tags com prazo |
| Resultado | Adoção dos padrões em 85% das equipes em 12 meses, sem interrupções relevantes |

## 8. Casos de uso corporativos

- Estabelecimento do comitê diretor e do escritório do programa de segurança em nuvem.
- Desenho do modelo operacional (plataforma, segurança, SOC e GRC) e da rede de campeões.
- Plano de capacitação e de redução de dependência de especialistas únicos.

## 9. Normas e frameworks relevantes

- ISO/IEC 27001:2022 (liderança, papéis, competência e conscientização); NIST CSF 2.0 (Govern); COBIT 2019 (governança)
- ISO 31000:2018; ISO/IEC 27036 (relações com fornecedores); NIST SP 800-161 (cadeia de suprimentos)
- LGPD; Resolução CMN 4.893/2021 e Resolução BCB 85/2021 (contratação de serviços de nuvem); pastas 03 e 21 deste repositório

## 10. Checklist operacional: governança, mudança e pessoas

- [ ] Patrocinador, comitê diretor e escritório do programa definidos, com RACI
- [ ] Cadência de governança (semanal, mensal e trimestral) e fórum de decisões de riscos aceitos
- [ ] Modelo operacional definido (plataforma, segurança, SOC e GRC) e rede de campeões
- [ ] Plano de capacitação por público e plano de redução de dependências de pessoas-chave
- [ ] Gestão de mudança: caminho pavimentado, comunicação, introdução gradual e exceções
- [ ] Terceiros e provedores avaliados, com contratos, SLAs e plano de saída
- [ ] Revisão anual do modelo de governança

## 11. Referências

- ISO. ISO/IEC 27001:2022.
- ISACA. COBIT 2019.
- Pastas 03, 21 e 27 deste repositório.
