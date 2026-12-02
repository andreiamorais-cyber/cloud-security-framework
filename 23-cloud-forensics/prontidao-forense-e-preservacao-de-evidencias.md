# Prontidão Forense e Preservação de Evidências

> **Objetivo pedagógico:** preparar a organização para investigar **antes** de o incidente ocorrer (prontidão forense, ISO/IEC 27043): garantir **registros, retenção e sincronização de tempo**, criar uma **conta ou projeto forense isolado** com **armazenamento imutável** (WORM), definir **criptografia e controle de acesso** das evidências, padronizar **resumos de integridade e custódia**, preparar **ambientes de análise**, automatizar a **preservação** e aplicar **retenção legal**.

> **Segurança:** os comandos criam ou alteram recursos (marcados). Use contas de **laboratório** para treino e confirme a sintaxe na documentação. Os identificadores são fictícios.

## 1. Prontidão forense

| Elemento | Prática |
|---|---|
| Objetivos e cenários | Definir que tipos de investigação a organização deve poder realizar (credenciais, cargas, dados e insider) |
| Fontes de evidência mapeadas | Onde está cada tipo de evidência e por quanto tempo é retida (arquivo 1, item 7) |
| Registros habilitados, centralizados e retidos | Plano de controle, identidade, rede, dados, aplicações e Kubernetes (pasta 13) |
| Sincronização de tempo | Relógios sincronizados e registros em UTC |
| Capacidade de preservação | Instantâneos, imagens e exportações automatizados ou ágeis |
| Ambiente forense pronto | Conta isolada, armazenamento imutável e estações de análise (itens 2 a 5) |
| Papéis e autoridade | Quem pode ordenar a preservação e acessar as evidências (pasta 22, arquivo 2) |
| Procedimentos e treinamento | Procedimentos por provedor e exercícios (pasta 22, arquivo 7) |
| Aspectos legais | Políticas de monitoramento, consentimento e retenção legal definidos com o jurídico (arquivo 7) |
| Provedores e terceiros | Canais e prazos para pedidos de informações |

## 2. Conta (ou projeto) forense isolada

```mermaid
flowchart LR
    A["Contas de carga (produção, homologação e outras)"] -->|"Instantâneos e exportações compartilhados ou copiados com chaves próprias"| B["Conta FORENSE isolada"]
    B --> C["Armazenamento de evidências imutável (WORM), criptografado com chave dedicada"]
    B --> D["Ambiente de análise isolado: instâncias descartáveis, sem acesso à internet de saída ou com saída controlada"]
    E["Analistas autorizados (SSO com MFA)"] --> B
    F["Registros de acesso e de auditoria da conta forense, enviados à conta de registros"] -.-> B
```

| Característica | Justificativa |
|---|---|
| Separada das cargas | Um atacante com acesso às contas de produção não alcança as evidências |
| Acesso restrito e auditado | Apenas pessoas autorizadas; todo acesso registrado |
| Armazenamento imutável | Evidências protegidas contra alteração e exclusão durante a retenção |
| Chave de criptografia dedicada | Controle do acesso às evidências e possibilidade de destruição controlada |
| Rede restrita | Ambientes de análise sem conectividade desnecessária, para evitar contaminação cruzada e exfiltração |
| Automação por IaC | Reprodutível, revisada e testada (pasta 21) |

## 3. Armazenamento imutável (WORM)

| Provedor | Recurso |
|---|---|
| AWS | S3 Object Lock (modos governança e conformidade), com versionamento |
| Azure | Armazenamento imutável (WORM) de blobs, com políticas de retenção e retenção legal |
| Google Cloud | Bloqueio de retenção (*Bucket Lock*) e retenções de objetos |

```bash
# AWS — ALTERA o estado (cria recursos): bucket de evidências com Object Lock (confirme as opções; recomendada a execução por IaC)
aws s3api create-bucket --bucket evidencias-forenses-exemplo --region sa-east-1 \
  --create-bucket-configuration LocationConstraint=sa-east-1 --object-lock-enabled-for-bucket

# AWS — ALTERA o estado: retenção padrão em modo de conformidade (não pode ser reduzida nem removida durante o período)
aws s3api put-object-lock-configuration --bucket evidencias-forenses-exemplo \
  --object-lock-configuration '{"ObjectLockEnabled":"Enabled","Rule":{"DefaultRetention":{"Mode":"COMPLIANCE","Days":365}}}'

# AWS — somente leitura: verificar a configuração de bloqueio e o versionamento
aws s3api get-object-lock-configuration --bucket evidencias-forenses-exemplo
aws s3api get-bucket-versioning --bucket evidencias-forenses-exemplo
```

**Atenção ao modo de conformidade:** nem mesmo administradores conseguem encurtar ou remover a retenção durante o período. Defina o prazo com o jurídico (retenção legal e prazos prescricionais) e teste em laboratório. O modo de **governança** permite exceções por permissões especiais e é adequado para treinamento. Bloquear também o acesso público, habilitar criptografia com chave dedicada e registrar os acessos (pasta 09).

## 4. Integridade: resumos criptográficos

| Prática | Descrição |
|---|---|
| Resumo (hash) na coleta | Calcular o SHA-256 (ou superior) do artefato **no momento da coleta** e registrá-lo no registro de evidências |
| Verificação em cada transferência e antes de cada análise | Recalcular e comparar |
| Dois resumos independentes | Em casos críticos, usar dois algoritmos (por exemplo, SHA-256 e SHA-512) |
| Registro de resumos fora do alcance de alteração | Armazenar a lista de resumos em local imutável e separado |
| Assinatura e carimbo de tempo | Quando exigido, assinar o registro de evidências e usar carimbo de tempo confiável (pasta 10, arquivo 5) |

```bash
# Calcular e registrar o resumo de um arquivo de evidência (somente leitura sobre o arquivo)
sha256sum evidencia-disco-i-0abc.img | tee evidencia-disco-i-0abc.img.sha256

# Verificar a integridade antes de usar (retorna "OK" se o resumo confere)
sha256sum -c evidencia-disco-i-0abc.img.sha256
```

## 5. Criptografia e controle de acesso às evidências

| Aspecto | Prática |
|---|---|
| Chaves dedicadas | Chave de criptografia exclusiva da conta forense; política de chave restrita a poucos administradores e ao papel de forense |
| Evidências criptografadas na origem | Instantâneos de volumes criptografados com chaves das contas de carga exigem compartilhamento da chave (política) ou **recriptografia** com a chave forense, conforme o provedor |
| Acesso por papel e por caso | Permissões mínimas, concedidas por caso e por tempo limitado |
| Dupla autorização para exclusão | Procedimento formal e registro para o descarte (arquivo 7) |
| Registros de acesso | Todo acesso à evidência registrado e enviado à conta de registros |
| Segregação de funções | Quem coleta, quem armazena e quem analisa, quando possível, em papéis distintos, com registro |

## 6. Automação da preservação

A preservação automática reduz o tempo entre a detecção e a captura, e padroniza o processo.

| Automação | Descrição |
|---|---|
| Instantâneos ao detectar | Ao receber um achado de alta confiança, criar instantâneos dos volumes e marcá-los (pasta 22, arquivo 6) |
| Cópia para a conta forense | Compartilhar ou copiar os instantâneos para a conta forense, com recriptografia |
| Exportação de registros | Cópia periódica e sob demanda dos registros para o armazenamento imutável |
| Marcação e registro | Cada artefato com etiquetas (caso, origem, data e responsável) e entrada no registro de evidências |
| Retenção legal | Aplicação de retenção a artefatos de um caso |
| Verificação | Cálculo e registro dos resumos |
| Alertas | Notificação ao líder de incidente e ao analista forense |

## 7. Ambientes e ferramentas de análise

| Elemento | Prática |
|---|---|
| Imagens de estação forense | Imagens padronizadas e atualizadas, como a SIFT Workstation (SANS) para Linux e conjuntos de ferramentas equivalentes para Windows; ambientes específicos para análise de malware (por exemplo, REMnux) |
| Instâncias descartáveis | Criadas por caso, a partir de IaC, e destruídas ao final (com registro) |
| Isolamento de rede | Sem acesso à internet ou com saída controlada; sem acesso às redes de produção |
| Discos de evidência montados somente leitura | Nunca gravar nos volumes de evidência (arquivo 5) |
| Conjunto de ferramentas validado | Ferramentas testadas e versionadas, com resumos dos binários (para garantir a integridade das ferramentas) |
| Ferramentas de coleta pré-aprovadas | Binários confiáveis de coleta de memória e de artefatos, armazenados em local seguro e verificados (arquivo 3) |
| Licenças e conformidade | Ferramentas comerciais e de código aberto com licenças adequadas |

## 8. Retenção legal (*legal hold*)

| Prática | Descrição |
|---|---|
| Gatilho | O jurídico determina a retenção ao identificar litígio, investigação ou obrigação regulatória razoavelmente previsíveis |
| Escopo | Registros, instantâneos, comunicações e documentos relevantes |
| Suspensão de rotinas de exclusão | Políticas de ciclo de vida, rotação de registros e limpeza automática suspensas para o escopo |
| Comunicação | Notificação aos responsáveis pelos sistemas e pelos dados |
| Registro e revisão | Retenções legais listadas, revisadas e liberadas formalmente |
| Provedores e terceiros | Solicitar a preservação de dados que estão com eles |

## 9. Cadeia de custódia desde a origem

A cadeia de custódia começa na **primeira ação de preservação**. O registro deve permitir responder: **o que é a evidência, de onde veio, quem a coletou, quando, como, com que resumo, onde está guardada e quem a acessou** (modelo no arquivo 7).

| Campo mínimo do registro | Exemplo |
|---|---|
| ID da evidência e do caso | EV-2026-117-003 / INC-2026-117 |
| Descrição e origem | Instantâneo do volume vol-0abc da instância i-0123, conta de produção |
| Método de coleta e ferramenta | `create-snapshot`, via CLI, versão x |
| Data e hora (UTC) e responsável | 2026-11-25T02:40:12Z, analista A |
| Resumo criptográfico | SHA-256 do artefato (quando se aplica) |
| Local de armazenamento | Bucket de evidências, chave e versão do objeto |
| Acessos posteriores | Quem, quando e para quê |

## 10. Exemplo prático: implantação da prontidão forense

| Item | Antes | Depois |
|---|---|---|
| Conta forense | Inexistente; evidências copiadas para a máquina do analista | Conta isolada, com armazenamento imutável, chave dedicada e acesso por papel com MFA |
| Registros | Trilhas em 70% das contas; retenção de 30 dias | 100% das contas, centralizados e imutáveis; retenção de 13 meses |
| Preservação | Manual, 3 horas até o primeiro instantâneo | Automática para achados de alta confiança: 6 minutos até o instantâneo |
| Integridade | Sem registro de resumos | Resumo em cada coleta e verificação antes da análise |
| Ambientes de análise | Estações pessoais com ferramentas variadas | Imagens padronizadas, instâncias descartáveis e ferramentas validadas |
| Retenção legal | Sem procedimento | Procedimento com o jurídico e suspensão de rotinas de exclusão |
| Treinamento | Nenhum | Exercício técnico semestral de coleta em laboratório |
| Resultado | Em um incidente real, as evidências de 11 instâncias foram preservadas e analisadas sem perda de integridade; o relatório foi aceito pelo jurídico e pela seguradora | |

## 11. Casos de uso corporativos

- Conta forense padronizada por IaC, com armazenamento imutável e acesso auditado.
- Automação de preservação integrada aos playbooks de resposta.
- Procedimento de retenção legal integrado ao jurídico e às rotinas de retenção.

## 12. Normas e frameworks relevantes

- ISO/IEC 27043 (prontidão forense); ISO/IEC 27037; NIST SP 800-86; NIST SP 800-53 Rev. 5 (AU-9 proteção das informações de auditoria; AU-11 retenção; IR-4)
- ISO/IEC 27002:2022 (5.28 coleta de evidências; 8.13 backup; 8.15 registros); CIS Controls v8.1 (controles 8 e 11)
- Documentação de S3 Object Lock, de armazenamento imutável do Azure e de Bucket Lock do Google Cloud

## 13. Checklist operacional: prontidão e preservação

- [ ] Fontes de evidência mapeadas, com retenção suficiente e registros centralizados em UTC
- [ ] Conta ou projeto forense isolado, com armazenamento imutável, chave dedicada e acesso por papel, com MFA e auditoria
- [ ] Resumos criptográficos na coleta e verificação antes de cada uso; lista de resumos protegida
- [ ] Preservação automatizada para achados de alta confiança e para exportação de registros
- [ ] Ambientes e ferramentas de análise padronizados, isolados e validados
- [ ] Procedimento de retenção legal com o jurídico; suspensão de rotinas de exclusão
- [ ] Registro de evidências e cadeia de custódia desde a primeira ação
- [ ] Prontidão testada em exercícios técnicos periódicos
- [ ] Revisão semestral da prontidão forense

## 14. Referências

- ISO/IEC 27043:2015: Incident investigation principles and processes.
- Documentação de AWS S3 Object Lock, Azure Immutable Storage e Google Cloud Bucket Lock (versões vigentes).
- SANS. SIFT Workstation; REMnux (documentação).
- Pastas 09, 10, 13 e 22 deste repositório.
