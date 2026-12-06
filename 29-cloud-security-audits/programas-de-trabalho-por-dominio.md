# Programas de Trabalho por Domínio

> **Objetivo pedagógico:** aplicar a RCM a **programas de trabalho** por domínio de segurança em nuvem, com objetivos, procedimentos de teste de desenho e de eficácia, evidências esperadas e sinais de alerta. Os detalhes técnicos de cada provedor estão nas pastas 24 a 26.

> **Nota:** os programas são **modelos**: adapte-os ao escopo, aos critérios e ao risco de cada trabalho. Os controles de referência (CIS, CCM e benchmarks dos provedores) devem ter as versões vigentes confirmadas.

## 1. Governança e estrutura de contas

| Objetivo | Procedimentos | Evidências | Sinais de alerta |
|---|---|---|---|
| Garantir governança herdada e padrões impostos | **Desenho:** examinar a hierarquia (organização, pastas e contas), as políticas preventivas e o processo de criação de contas. **Eficácia:** comparar o inventário de contas com o faturamento; verificar a cobertura das políticas e as exceções | Exportação da estrutura, políticas atribuídas, registro de exceções, faturas | Contas fora da hierarquia; exceções sem prazo; criação de contas sem processo |
| Garantir que etiquetas e donos existam | Reexecutar a consulta de recursos sem dono e sem classificação | Inventário de recursos | Percentual alto de recursos sem dono |
| Garantir IaC como caminho único | Comparar recursos criados por pipeline com os criados manualmente nos registros de auditoria | Registros de auditoria e pipelines | Alterações manuais frequentes em produção |

## 2. Identidade e acesso

| Objetivo | Procedimentos | Evidências | Sinais de alerta |
|---|---|---|---|
| Autenticação forte | Reexecutar a cobertura de MFA (e de MFA resistente a phishing para administradores) a partir de dados brutos | Exportações do provedor de identidade | Administradores sem MFA; exclusões amplas de acesso condicional |
| Privilégio mínimo e acesso privilegiado temporário | Listar atribuições privilegiadas permanentes; testar a ativação sob demanda e a aprovação; revisar funções amplas | Atribuições, registros de ativação | Funções de proprietário e administrador permanentes em produção |
| Eliminação de credenciais de longa duração | Listar chaves e segredos de longa duração e idade; verificar federação de pipelines | Relatórios de credenciais, inventário de aplicações | Chaves privilegiadas com anos de uso; segredos em repositórios |
| Ciclo de vida de identidades | Amostrar desligamentos e verificar o prazo de revogação; identificar contas órfãs | RH, identidade e registros | Contas ativas de pessoas desligadas |
| Revisões de acesso | Testar a execução, a aprovação e a remoção (arquivo 3, item 8) | Atas e registros | Revisões sem evidência de remoção |
| Contas de emergência | Verificar proteção, alerta de uso e testes recentes | Configuração, registros e atas de teste | Contas de emergência usadas no dia a dia ou sem teste |

## 3. Proteção de dados e criptografia

| Objetivo | Procedimentos | Evidências | Sinais de alerta |
|---|---|---|---|
| Impedir exposição pública | Consultar todos os recursos de dados com acesso público ou externo; verificar políticas preventivas | Consultas de inventário e de postura | Recursos restritos expostos |
| Criptografia e gestão de chaves | Verificar criptografia em repouso e em trânsito, rotação, políticas e separação de funções de chaves | Configuração de serviços e de chaves | Chaves sem rotação; administradores com poder de uso |
| Classificação de dados | Comparar o inventário de dados com a classificação; verificar descobertas de dados sensíveis | Catálogo e ferramentas de classificação | Dados pessoais sem classificação |
| Backups e recuperação | Testar uma amostra de restaurações; verificar imutabilidade e isolamento | Registros de testes e configuração | Backups na mesma conta e sem imutabilidade; testes antigos |
| Retenção e descarte | Verificar políticas de ciclo de vida e de retenção | Configurações e políticas | Dados retidos além do necessário (LGPD) |
| Residência dos dados | Verificar regiões e replicação | Configuração | Replicação para regiões não aprovadas |

## 4. Rede e proteção de borda

| Objetivo | Procedimentos | Evidências | Sinais de alerta |
|---|---|---|---|
| Segmentação e acesso privado | Examinar a arquitetura, regras de entrada abertas à internet e acesso privado a serviços gerenciados | Configuração de rede e de firewall | Portas de administração abertas; bancos com acesso público |
| Controle de saída | Verificar regras e inspeção de saída nas cargas críticas | Políticas de firewall | Saída irrestrita para a internet |
| Proteção de aplicações | Verificar WAF, DDoS e restrição de origens | Configuração e registros | Aplicações públicas sem WAF |
| Administração segura | Verificar o acesso administrativo sem portas abertas | Configuração | Chaves SSH compartilhadas e portas abertas |
| Visibilidade | Verificar logs de fluxo, de firewall e de DNS | Configuração e retenção | Redes críticas sem logs |

## 5. Computação, contêineres e serverless

| Objetivo | Procedimentos | Evidências | Sinais de alerta |
|---|---|---|---|
| Linha de base de imagens e instâncias | Verificar imagens aprovadas, inicialização segura, metadados protegidos e patches | Inventário e configuração | Instâncias com metadados sem proteção; imagens antigas |
| Gestão de vulnerabilidades | Reexecutar o cumprimento de SLAs e a exposição a vulnerabilidades exploradas (pasta 27, arquivo 4) | Varreduras e tickets | Vulnerabilidades exploradas expostas fora do prazo |
| Contêineres e Kubernetes | Verificar assinatura, políticas de admissão, acesso ao cluster e identidade das cargas | Configuração e registros | Clusters com `cluster-admin` amplo; pods privilegiados |
| Serverless | Verificar papéis por função, invocação autenticada e segredos | Configuração | Funções invocáveis publicamente sem necessidade |
| Cadeia de suprimentos | Verificar SBOM, assinatura e pipelines com identidade federada | Pipeline e registros | Segredos estáticos em pipelines |

## 6. Registros, detecção e resposta a incidentes

| Objetivo | Procedimentos | Evidências | Sinais de alerta |
|---|---|---|---|
| Registros completos, imutáveis e centralizados | Verificar cobertura de contas e regiões, retenção e imutabilidade | Configuração de registros | Registros apagáveis ou parciais |
| Detecção eficaz | Verificar o catálogo de detecções e testar uma amostra por simulação | Regras, testes de equipe roxa | Detecções não testadas; cobertura de ATT&CK baixa |
| Resposta a incidentes | Testar uma amostra de incidentes: tempos, evidências, comunicação e lições; verificar playbooks e exercícios | Registros de incidentes e exercícios | Evidências perdidas; atrasos na comunicação regulatória |
| Forense e preservação | Verificar prontidão e retenções (pasta 23) | Procedimentos e registros | Retenções curtas sem exportação |

## 7. Continuidade e resiliência

| Objetivo | Procedimentos | Evidências | Sinais de alerta |
|---|---|---|---|
| Planos de continuidade e recuperação | Verificar planos, RPO e RTO e testes recentes | Planos e relatórios de testes | RTO real acima do definido; planos sem teste |
| Recuperação a partir de ambiente isolado | Verificar a existência e o teste de recuperação sem a conta de origem | Configuração e testes | Backups acessíveis às mesmas credenciais da produção |
| Dependência de provedor e de região | Verificar a análise de concentração e as alternativas | Análises de risco | Cargas críticas em uma única região sem plano |

## 8. Terceiros e provedores

| Objetivo | Procedimentos | Evidências | Sinais de alerta |
|---|---|---|---|
| Avaliação e monitoramento de fornecedores | Verificar a avaliação inicial, relatórios (SOC 2 e ISO), CUECs e revisões periódicas | Dossiês de fornecedores | Fornecedores críticos sem avaliação válida |
| Contratos e requisitos regulatórios | Verificar cláusulas (segurança, incidentes, auditoria, localização e saída) | Contratos | Ausência de cláusulas de notificação de incidentes ou de saída |
| Acessos de terceiros | Verificar contas, escopo e prazo de acessos de fornecedores | Identidade e registros | Acessos permanentes e amplos |

## 9. Exemplo prático: do programa ao achado

| Etapa | Descrição |
|---|---|
| Domínio | Identidade e acesso (credenciais de longa duração) |
| Teste | Reexecução da lista de chaves e de segredos de longa duração em produção, por provedor |
| Resultado | 17 credenciais; 5 privilegiadas, a mais antiga com 2,5 anos; os pipelines usavam segredos estáticos |
| Critério | Política de credenciais, CIS (IAM) e MCSB; incidente de 2026 |
| Achado | Credenciais privilegiadas de longa duração sem rotação (severidade alta) |
| Recomendação | Federação de identidade de carga, política que impede a criação de chaves e plano de migração por equipe (pasta 28, INI-06) |

## 10. Casos de uso corporativos

- Biblioteca de programas de trabalho por domínio, reutilizados e atualizados a cada ciclo.
- Auditorias combinadas (por exemplo, identidade e dados) com programas integrados.
- Preparação de equipes para auditorias externas por meio de pré-auditorias com os mesmos programas.

## 11. Normas e frameworks relevantes

- CIS Benchmarks e Controls v8; CSA CCM v4 (AIS, IAM, DSP, IVS, LOG, SEF, BCR e STA); MCSB, FSBP e CIS por provedor
- ISO/IEC 27001:2022 (Anexo A) e 27017:2015; NIST SP 800-53 Rev. 5; NIST SP 800-53A (procedimentos de avaliação)
- LGPD; pastas 06 a 13, 15 a 23 e 24 a 26 deste repositório

## 12. Checklist operacional: programas de trabalho

- [ ] Programa de trabalho por domínio, derivado da RCM, com testes de desenho e de eficácia
- [ ] Evidências esperadas e fontes definidas, com coleta somente leitura
- [ ] Controles de referência com versões vigentes confirmadas
- [ ] Sinais de alerta usados para ampliar testes quando necessário
- [ ] Resultados documentados nos papéis de trabalho, com conclusão e revisão
- [ ] Achados ligados a critérios e a recomendações acionáveis
- [ ] Revisão anual dos programas

## 13. Referências

- CSA. Cloud Controls Matrix v4.
- NIST. SP 800-53A.
- Pastas 06 a 13, 15 a 23 e 24 a 26 deste repositório.
