# Diagnóstico de Maturidade e Análise de Lacunas

> **Objetivo pedagógico:** realizar o **diagnóstico** da segurança em nuvem (inventário, entrevistas, evidências técnicas e métricas), construir o **perfil atual** e o **perfil-alvo** (por exemplo, com o NIST CSF 2.0), calcular as **lacunas** por domínio, e transformar o resultado em insumo de priorização.

## 1. Etapas do diagnóstico

```mermaid
flowchart LR
    A["1. Escopo e inventário"] --> B["2. Coleta de evidências"]
    B --> C["3. Avaliação por domínio e controle"]
    C --> D["4. Perfil atual"]
    D --> E["5. Perfil-alvo"]
    E --> F["6. Lacunas e achados"]
    F --> G["7. Validação com as partes interessadas"]
```

| Etapa | Atividades | Produtos |
|---|---|---|
| Escopo e inventário | Contas, assinaturas, projetos, provedores, cargas críticas, dados e identidades; reconciliação com a estrutura da organização | Inventário e mapa de ativos críticos |
| Coleta de evidências | Exportações de postura (CSPM), consultas de inventário, revisões de políticas, entrevistas e análise de incidentes e auditorias | Pacote de evidências por domínio |
| Avaliação | Pontuação de cada controle ou prática (por exemplo, de 1 a 5) com evidência | Planilha de avaliação |
| Perfil atual | Consolidação por função e categoria do framework | Perfil atual |
| Perfil-alvo | Níveis desejados, de acordo com o risco, a regulação e a estratégia | Perfil-alvo e justificativas |
| Lacunas | Diferença entre alvo e atual, por domínio e por criticidade | Registro de lacunas |
| Validação | Revisão com donos de domínio, jurídico, risco e patrocinador | Diagnóstico aprovado |

## 2. Domínios e fontes de evidência

| Domínio | Evidências técnicas | Pastas de apoio |
|---|---|---|
| Governança e risco | Estrutura de contas, políticas preventivas, registro de exceções e de riscos | 03, 04, 12 e 24 a 26 |
| Identidade e acesso | Cobertura de MFA, privilégios permanentes, chaves de longa duração, revisões de acesso | 06, 07 e 27 |
| Proteção de dados | Exposição, criptografia, chaves, classificação e backups | 09 e 10 |
| Rede e borda | Segmentação, acesso privado, WAF e controle de saída | 08 |
| Cargas, contêineres e DevSecOps | Linha de base de VMs e clusters, assinatura de imagens e verificações no pipeline | 18 a 21 |
| Postura e vulnerabilidades | Cobertura de CSPM, SLAs e exposição | 15 e 17 |
| Detecção e resposta | Registros, detecções, playbooks, exercícios e forense | 13, 22 e 23 |
| Conformidade e terceiros | Certificações, evidências e avaliações de fornecedores | 11 e 16 |
| Medição e comunicação | Definições, qualidade dos dados e relatórios | 27 |

## 3. Escala de maturidade por controle

| Nível | Descrição | Evidência esperada |
|---|---|---|
| 0. Inexistente | Não há prática | Ausência confirmada |
| 1. Inicial | Prática informal e reativa | Relatos e exemplos isolados |
| 2. Repetível | Processo básico e responsável definidos | Procedimento e execução recorrente |
| 3. Definido | Padronizado, documentado e aplicado de forma consistente | Política, padrão e evidências de aplicação |
| 4. Gerenciado | Medido, com metas e correção de desvios | Métricas, metas e revisões |
| 5. Otimizado | Melhoria contínua, automação e testes de eficácia | Automação, testes e melhoria registrada |

Exija **evidência** para cada pontuação; relatos sem evidência devem ser tratados como nível inferior, e discrepâncias entre entrevistas e dados técnicos devem ser registradas.

## 4. Perfil atual, perfil-alvo e lacunas (NIST CSF 2.0)

| Função | Exemplos de categorias aplicáveis à nuvem | Observação |
|---|---|---|
| Govern (GV) | Contexto organizacional, estratégia de riscos, papéis, políticas e supervisão, cadeia de suprimentos | Inclui terceiros e provedores de nuvem |
| Identify (ID) | Gestão de ativos, avaliação de riscos, melhoria | Inventário completo é pré-requisito |
| Protect (PR) | Gestão de identidades e acessos, conscientização, segurança de dados, segurança de plataforma, resiliência da infraestrutura | Maior parte das iniciativas técnicas |
| Detect (DE) | Monitoramento contínuo, análise de eventos adversos | Registros e detecções |
| Respond (RS) | Gestão de incidentes, análise, comunicação, mitigação | Playbooks e forense |
| Recover (RC) | Execução do plano de recuperação, comunicação | Backups e testes |

O **perfil-alvo** não precisa ser o nível 5 em tudo: defina o alvo por **criticidade, risco e obrigação**, e justifique as escolhas. Os **níveis (tiers)** do CSF descrevem o rigor da gestão de riscos da organização.

## 5. Análise de lacunas em DuckDB (exemplo)

`avaliacao.csv` (fictício):

```
dominio,controle,funcao_csf,nivel_atual,nivel_alvo,criticidade,evidencia
Identidade,MFA resistente a phishing para administradores,PR,2,4,alta,Relatorio IdP
Identidade,Eliminacao de credenciais de longa duracao,PR,1,4,alta,Inventario de chaves
Dados,Perimetro de dados e acesso privado,PR,2,4,alta,CSPM
Deteccao,Catalogo de deteccoes validado,DE,2,4,media,Repositorio de regras
Governanca,Politicas preventivas por organizacao,GV,2,4,alta,Politicas atribuidas
Resiliencia,Backups imutaveis e teste de restauracao,RC,2,4,alta,Registro de testes
Medicao,Metricas como codigo,GV,1,3,media,Repositorio de metricas
```

```sql
-- Lacuna ponderada por criticidade (alta: 3; média: 2; baixa: 1), por domínio
SELECT dominio,
       count(*) AS controles,
       round(avg(nivel_atual), 1) AS nivel_atual_medio,
       round(avg(nivel_alvo), 1) AS nivel_alvo_medio,
       sum((nivel_alvo - nivel_atual) * CASE criticidade WHEN 'alta' THEN 3 WHEN 'media' THEN 2 ELSE 1 END) AS lacuna_ponderada
FROM read_csv_auto('avaliacao.csv')
GROUP BY dominio
ORDER BY lacuna_ponderada DESC;

-- Controles de maior lacuna, para alimentar a priorização
SELECT controle, dominio, funcao_csf, nivel_atual, nivel_alvo,
       (nivel_alvo - nivel_atual) AS lacuna, criticidade
FROM read_csv_auto('avaliacao.csv')
WHERE nivel_alvo > nivel_atual
ORDER BY lacuna DESC, CASE criticidade WHEN 'alta' THEN 1 WHEN 'media' THEN 2 ELSE 3 END;
```

## 6. Do diagnóstico ao registro de lacunas

| Campo | Conteúdo |
|---|---|
| Identificador | LAC-014 |
| Domínio e controle | Identidade: eliminação de credenciais de longa duração |
| Situação atual | 143 chaves, 31 com mais de 1 ano, 12 privilegiadas |
| Alvo | Zero chaves privilegiadas de longa duração em produção; federação de identidade de carga |
| Risco associado | Vazamento de credenciais e abuso (pasta 04) |
| Obrigação ou evidência | Achado de auditoria interna e incidente em 2026 |
| Iniciativas candidatas | Federação de identidade de carga e política que impede a criação de chaves |
| Dono | Identidade e plataforma |

## 7. Exemplo prático: resultado de um diagnóstico

| Domínio | Nível atual | Nível-alvo (12 meses) | Lacuna ponderada | Leitura |
|---|---|---|---|---|
| Identidade | 2,0 | 4,0 | 21 | Maior risco e ganho rápido possível |
| Governança | 2,3 | 3,5 | 14 | Políticas preventivas e IaC |
| Dados | 2,5 | 4,0 | 15 | Exposição e backups |
| Detecção e resposta | 2,2 | 3,5 | 12 | Catálogo de detecções e exercícios |
| Medição | 1,5 | 3,0 | 7 | Métricas como código |
| Conclusão | Foco da onda 1: identidade, governança e dados, com registros e inventário como pré-requisitos | | | |

## 8. Casos de uso corporativos

- Diagnóstico anual de maturidade com reavaliação comparável.
- Diagnóstico inicial de uma nova unidade ou de uma empresa adquirida.
- Preparação para auditorias e certificações, com mapeamento de lacunas a controles.

## 9. Normas e frameworks relevantes

- NIST CSF 2.0 (perfis e níveis); CIS Controls v8; CSA CCM v4; ISO/IEC 27001:2022
- ISO/IEC 27004:2016; COBIT 2019 (níveis de capacidade); benchmarks dos provedores
- Pastas 12, 16, 27 e 29 deste repositório

## 10. Checklist operacional: diagnóstico

- [ ] Escopo e inventário reconciliados com a estrutura real (contas, assinaturas e projetos)
- [ ] Evidências técnicas coletadas (CSPM, inventário, identidade) e entrevistas realizadas
- [ ] Pontuação por controle com evidência; discrepâncias registradas
- [ ] Perfil atual e perfil-alvo definidos, com justificativas por criticidade
- [ ] Lacunas registradas, com risco, obrigação e iniciativas candidatas
- [ ] Validação com donos de domínio, risco, jurídico e patrocinador
- [ ] Reavaliação periódica agendada (anual)

## 11. Referências

- NIST. Cybersecurity Framework 2.0 (perfis).
- CSA. Cloud Controls Matrix v4.
- Pastas 12, 16, 27 e 29 deste repositório.
