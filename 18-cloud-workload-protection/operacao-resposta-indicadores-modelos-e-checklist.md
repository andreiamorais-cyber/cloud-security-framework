# Operação, Resposta, Indicadores, Modelos e Checklist

> **Objetivo pedagógico:** operar a proteção de cargas no dia a dia: garantir a **cobertura e a saúde dos agentes**, calibrar a detecção, conter cargas comprometidas **sem destruir evidências** (por tipo de carga), revogar sessões de identidades de carga, integrar a resposta ao SIEM, à resposta a incidentes e à forense, definir indicadores, calcular a cobertura com DuckDB, e usar modelos (padrão de proteção por tipo, playbook de carga comprometida e relatório) e um checklist completo.

> **Segurança:** as ações de contenção abaixo **alteram configurações** e são sensíveis. Use-as em incidentes sob autorização, em laboratório para treino, e com aprovação conforme o plano de resposta (pasta 22). Os identificadores são fictícios.

## 1. Cobertura e saúde da proteção

| Item | Prática |
|---|---|
| Implantação automática de agentes | Por política, por modelos de lançamento ou por gestão de configuração (por exemplo, State Manager, políticas de extensão e OS Config), sem depender de instalação manual |
| Inventário de cargas versus cargas protegidas | Conciliação contínua entre as cargas existentes e as com agente ou serviço de detecção ativos |
| Saúde dos agentes | Alerta quando o agente para, desatualiza ou deixa de enviar dados (*heartbeat*) |
| Versões | Agentes e regras atualizados; compatibilidade com kernels e sistemas operacionais |
| Cobertura por tipo de carga | VMs, nós, contêineres, funções e serviços gerenciados, cada um com seu mecanismo (arquivos 2 a 4) |
| Desempenho | Medição do consumo de recursos; ajustes por perfil |
| Exceções | Cargas sem agente por limitação técnica têm controles compensatórios documentados |

### Cobertura com DuckDB

`cargas.csv` (fictício):

```
carga,tipo,ambiente,criticidade,agente_ativo,ultimo_heartbeat,imdsv2,imagem_endurecida
vm-api-prod-01,vm,producao,critica,sim,2026-11-27 11:50:00,sim,sim
vm-conciliacao-02,vm,producao,alta,nao,,nao,nao
pod-api-extratos,contêiner,producao,critica,sim,2026-11-27 11:58:00,n/a,sim
fn-pdf-gerador,funcao,producao,alta,n/a,,n/a,n/a
vm-batch-07,vm,producao,media,sim,2026-11-25 08:10:00,sim,nao
```

```sql
-- Cargas de produção críticas e altas sem proteção ativa, com heartbeat antigo (mais de 24 horas) ou fora do padrão de endurecimento
-- Data e hora de referência: 2026-11-27 12:00:00
SELECT carga, tipo, criticidade,
       CASE WHEN agente_ativo = 'nao' THEN 'sem agente ativo' END AS alerta_agente,
       CASE WHEN ultimo_heartbeat IS NOT NULL AND ultimo_heartbeat <> ''
                 AND date_diff('hour', CAST(ultimo_heartbeat AS TIMESTAMP), TIMESTAMP '2026-11-27 12:00:00') > 24
            THEN 'heartbeat vencido' END AS alerta_heartbeat,
       CASE WHEN imdsv2 = 'nao' THEN 'IMDSv2 nao exigido' END AS alerta_metadados,
       CASE WHEN imagem_endurecida = 'nao' THEN 'imagem fora do padrao' END AS alerta_imagem
FROM read_csv_auto('cargas.csv')
WHERE ambiente = 'producao' AND criticidade IN ('critica', 'alta')
  AND (agente_ativo = 'nao'
       OR (ultimo_heartbeat IS NOT NULL AND ultimo_heartbeat <> ''
           AND date_diff('hour', CAST(ultimo_heartbeat AS TIMESTAMP), TIMESTAMP '2026-11-27 12:00:00') > 24)
       OR imdsv2 = 'nao' OR imagem_endurecida = 'nao')
ORDER BY criticidade, carga;
```

Funções sem servidor não têm agente: a coluna "n/a" não é um desvio; a cobertura dessas cargas é verificada por outros controles (arquivo 4).

## 2. Contenção de cargas comprometidas

### 2.1 Princípios

| Princípio | Descrição |
|---|---|
| Conter sem destruir evidências | Isolar a carga e preservar memória, discos e registros antes de qualquer reinicialização ou substituição (pasta 23) |
| Priorizar a contenção da identidade | Revogar sessões e credenciais da identidade da carga, pois o atacante pode usá-las fora dela |
| Registrar tudo | Quem, o quê e quando, para a linha do tempo do incidente |
| Aprovar conforme a criticidade | Cargas críticas exigem decisão do responsável do incidente |
| Substituir após coletar | Reconstruir a carga a partir da imagem confiável, e não "limpar" a comprometida |

### 2.2 Ações por tipo de carga

| Tipo | Isolar | Preservar evidências | Erradicar e recuperar |
|---|---|---|---|
| Máquina virtual | Substituir o grupo de segurança por um de **quarentena** (sem entrada e sem saída, exceto o acesso de análise); remover do balanceador | Instantâneo dos discos; captura de memória, se possível; preservar registros | Reconstruir a partir da imagem aprovada; rotacionar credenciais acessíveis |
| Contêiner e pod | Política de rede que isola o pod (rotular e negar o tráfego); retirar do serviço | Preservar o pod (não excluir) para análise; coletar registros e artefatos | Substituir por pod de imagem confiável; corrigir a imagem, se for a origem |
| Função sem servidor | Desabilitar os gatilhos ou reduzir a concorrência reservada a zero; revogar o papel ou aplicar uma política de negação | Exportar versões do código, configuração e registros | Publicar versão corrigida por pipeline; rotacionar segredos |
| Serviço gerenciado | Restringir o acesso de rede e de identidade ao serviço | Registros de auditoria e de acesso | Rotacionar credenciais e chaves; restaurar a partir de backup íntegro, se houver alteração |
| Identidade da carga | Revogar sessões ativas e credenciais | Registros de uso da identidade | Reemitir identidade com permissões mínimas |

### 2.3 Revogação de sessões ativas de um papel (AWS, ilustrativo)

Ao revogar as sessões ativas de um papel na AWS, o console aplica uma política de negação baseada no horário de emissão dos tokens: credenciais emitidas **antes** do momento indicado deixam de valer, e a carga legítima, ao renovar suas credenciais, volta a funcionar.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "DateLessThan": {
          "aws:TokenIssueTime": "2026-11-27T12:00:00Z"
        }
      }
    }
  ]
}
```

O exemplo altera permissões: use apenas em **incidentes autorizados**, após avaliar o impacto na carga legítima, ou em **laboratório**. Se o atacante renovar as credenciais por ainda ter acesso à carga, a revogação é insuficiente: **isole a carga primeiro** e corrija a causa (por exemplo, a vulnerabilidade de entrada).

## 3. Integração com SIEM, resposta e forense

| Integração | Descrição |
|---|---|
| SIEM e SOAR (pasta 13) | Alertas de execução com contexto da carga (dono, imagem, criticidade e exposição); ações automáticas seguras |
| Resposta a incidentes (pasta 22) | Playbook de carga comprometida, com papéis, decisões e comunicação |
| Forense (pasta 23) | Procedimentos de captura de discos, de memória e de registros, com cadeia de custódia |
| Gestão de vulnerabilidades (pasta 15) | A causa raiz (por exemplo, vulnerabilidade explorada) entra no fluxo de correção prioritária |
| Postura (pasta 17) | Desvios que facilitaram o ataque são corrigidos na origem |
| Modelagem de ameaças (pasta 14) | O incidente atualiza as hipóteses e as detecções |
| Comunicação | Notificações a clientes e a reguladores, quando houver dados afetados (pasta 11, arquivo 6) |

## 4. Indicadores

| Família | Indicador | Definição | Meta típica |
|---|---|---|---|
| Cobertura | Cobertura de proteção em execução | Cargas críticas e altas com detecção ativa ÷ cargas críticas e altas | 100% |
| Cobertura | Saúde dos agentes | Agentes com *heartbeat* nas últimas 24 horas ÷ agentes esperados | Acima de 98% |
| Prevenção | Cargas com imagem endurecida e aprovada | Cargas com imagem do catálogo ÷ total de VMs | Acima de 95% |
| Prevenção | Instâncias com metadados protegidos | Instâncias com sessão obrigatória ÷ total | Acima de 99% |
| Prevenção | Cargas sem credenciais estáticas | Cargas com identidade temporária ÷ total | 100% em produção |
| Detecção | Tempo médio de detecção (MTTD) | Da atividade maliciosa ao alerta | Minutos |
| Detecção | Cobertura de técnicas validadas | Técnicas de cargas emuladas e detectadas ÷ emuladas | Crescente |
| Detecção | Taxa de alertas acionáveis | Alertas com ação ÷ total | Acima de 60% |
| Resposta | Tempo médio de contenção | Do alerta confirmado ao isolamento | Dentro do objetivo (por exemplo, abaixo de 1 hora) |
| Resposta | Exercícios de contenção realizados | Exercícios por semestre | Pelo menos um por tipo de carga crítica |
| Resultado | Incidentes por cargas comprometidas | Contagem e impacto | Em redução |
| Resultado | Reincidência | Cargas comprometidas pela mesma causa raiz | Zero |

## 5. Modelos

### 5.1 Padrão de proteção por tipo de carga (matriz)

| Controle | VM | Contêiner | Função sem servidor | PaaS e gerenciados |
|---|---|---|---|---|
| Imagem ou pacote aprovado | Obrigatório | Obrigatório | Dependências fixadas | Versão suportada |
| Detecção em execução | Agente ou serviço | eBPF ou serviço | Registros e serviço do provedor | Registros e auditoria |
| Identidade temporária e mínima | Obrigatório | Obrigatório | Obrigatório | Obrigatório |
| Segredos em cofre | Obrigatório | Obrigatório | Obrigatório | Obrigatório |
| Rede restrita e saída controlada | Obrigatório | Obrigatório | Quando aplicável | Acesso privado |
| Integridade e controle de aplicações | Críticas | Sistema de arquivos somente leitura | Assinatura de código | Não se aplica |
| Registros centralizados | Obrigatório | Obrigatório | Obrigatório | Obrigatório |
| Contenção documentada | Obrigatório | Obrigatório | Obrigatório | Obrigatório |

### 5.2 Playbook: carga comprometida (resumo)

| Etapa | Ação | Responsável |
|---|---|---|
| 1. Triagem | Confirmar o alerta com o contexto da carga; classificar a gravidade | SOC |
| 2. Decisão | Para cargas críticas, aprovação do responsável do incidente para a contenção | Líder de incidente |
| 3. Isolamento | Isolar a carga por rede (grupo de quarentena ou política de rede) e retirar do tráfego | SOC e plataforma |
| 4. Preservação | Instantâneo de discos, memória (se possível) e registros; cadeia de custódia | Forense |
| 5. Contenção da identidade | Revogar sessões e credenciais da identidade da carga; rotacionar segredos acessíveis | Segurança e plataforma |
| 6. Investigação | Linha do tempo, vetor de entrada, movimentação lateral e dados afetados | SOC e forense |
| 7. Erradicação e recuperação | Substituir a carga pela imagem confiável; corrigir a causa; verificar | Plataforma e produto |
| 8. Comunicação | Partes internas, clientes e reguladores, conforme a avaliação | Líder de incidente e jurídico |
| 9. Lições | Correção na origem, novas detecções e atualização do padrão | Todos |

### 5.3 Relatório trimestral de proteção de cargas (1 página)

| Seção | Conteúdo |
|---|---|
| Cobertura | Detecção em execução, saúde dos agentes e cargas fora do padrão |
| Prevenção | Imagens aprovadas, metadados protegidos e credenciais estáticas eliminadas |
| Detecção e resposta | MTTD, tempo de contenção, exercícios e técnicas validadas |
| Incidentes | Cargas comprometidas, causas e lições |
| Decisões solicitadas | Recursos, prioridades e aceitações |
| Próximos passos | Plano do trimestre |

## 6. Checklist de proteção de cargas de trabalho em nuvem

**Escopo:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 6.1 Estrutura

- [ ] Inventário de cargas por tipo, criticidade e dono; padrão de proteção por tipo documentado
- [ ] Imagens aprovadas e endurecidas; lançamento restrito ao catálogo
- [ ] Identidade temporária e mínima por carga; segredos em cofre; sem chaves de longa duração

### 6.2 Operação

- [ ] Detecção em execução em todas as cargas críticas e altas; saúde dos agentes monitorada
- [ ] Rede restrita, controle de saída e proteção do serviço de metadados
- [ ] Controle de aplicações, integridade e proteção contra malware onde aplicável
- [ ] Funções sem servidor e serviços gerenciados com permissões mínimas, validação de entradas e runtimes suportados
- [ ] Detecções validadas por equipe roxa e por arquivos de teste inofensivos

### 6.3 Resposta e governança

- [ ] Playbook de carga comprometida por tipo, com decisão, isolamento, preservação e revogação de identidade
- [ ] Exercícios de contenção periódicos; integração com SIEM, resposta a incidentes e forense
- [ ] Indicadores reportados trimestralmente; programa revisado anualmente

## 7. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem cargas críticas desprotegidas, com plano e prazos |
| Não conforme | Cargas críticas sem detecção em execução, credenciais estáticas em produção, serviço de metadados desprotegido, ausência de playbook de contenção ou de preservação de evidências; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 8. Exemplo prático: resultado de um ano de programa

| Indicador | Início | Após 12 meses |
|---|---|---|
| Cobertura de detecção em execução (críticas e altas) | 52% | 100% |
| Saúde dos agentes | 89% | 99% |
| VMs com imagem aprovada | 41% | 97% |
| Instâncias com IMDSv2 obrigatório | 42% | 99% |
| Cargas com credenciais estáticas | 38 | 0 |
| Tempo médio de detecção | 9 horas | 11 minutos |
| Tempo médio de contenção em exercício | 6 horas | 40 minutos |
| Cargas comprometidas por ano | 3 | 1 (contida em 25 minutos) |
| Reincidência pela mesma causa | 2 | 0 |

## 9. Casos de uso corporativos

- Painel de cobertura de proteção de cargas, com conciliação contínua entre inventário e agentes.
- Playbooks de cargas comprometidas por tipo, com exercícios periódicos.
- Relatórios trimestrais a comitês de riscos e evidências para auditorias.

## 10. Normas e frameworks relevantes

- NIST SP 800-61 Rev. 2 (tratamento de incidentes); NIST SP 800-86 (forense); NIST SP 800-53 Rev. 5 (IR-4, IR-5, SI-4 e AU-6); NIST SP 800-55 Rev. 1 (medição)
- ISO/IEC 27035 (gestão de incidentes); ISO/IEC 27037 (identificação, coleta e preservação de evidências digitais); ISO/IEC 27002:2022 (5.24 a 5.28, 8.15 e 8.16)
- CIS Controls v8.1 (controles 8, 10, 13 e 17); CSA CCM v4 (SEF e LOG)

## 11. Referências

- Cichonski, P. et al. NIST SP 800-61 Rev. 2. 2012.
- Kent, K. et al. NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response. 2006.
- Documentação do DuckDB.
- Documentação de IAM (revogação de sessões de papéis), de grupos de segurança e de políticas de rede (versões vigentes).
- Pastas 13, 14, 15, 17, 22 e 23 deste repositório.
