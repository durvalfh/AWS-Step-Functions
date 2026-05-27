# 🔄 AWS Step Functions — Orquestração de Workflows na Nuvem

> **Desafio DIO** — Laboratório prático de automação com AWS Step Functions  
> Documentação de estudos, insights e implementações práticas

---

## 📋 Índice

- [O que é AWS Step Functions?](#-o-que-é-aws-step-functions)
- [Conceitos Fundamentais](#-conceitos-fundamentais)
- [Tipos de Workflow](#-tipos-de-workflow)
- [Estados (States)](#-estados-states)
- [Integrações com Serviços AWS](#-integrações-com-serviços-aws)
- [Casos de Uso Práticos](#-casos-de-uso-práticos)
- [Hands-on: Workflows Criados](#-hands-on-workflows-criados)
- [Boas Práticas](#-boas-práticas)
- [Monitoramento e Observabilidade](#-monitoramento-e-observabilidade)
- [Pricing](#-pricing)
- [Recursos e Referências](#-recursos-e-referências)

---

## 🧠 O que é AWS Step Functions?

O **AWS Step Functions** é um serviço de orquestração de workflows serverless que permite coordenar múltiplos serviços AWS e funções de forma visual, resiliente e escalável.

Em vez de escrever código complexo para gerenciar estados, retentativas, erros e paralelismo, o Step Functions cuida disso por você — usando uma linguagem declarativa chamada **Amazon States Language (ASL)**, baseada em JSON.

```
Serviço A ──┐
Serviço B ──┼──► Step Functions (Orquestrador) ──► Resultado Final
Serviço C ──┘
```

### Por que usar Step Functions?

| Problema sem Step Functions | Solução com Step Functions |
|---|---|
| Código de orquestração acoplado à lógica de negócio | Separação clara entre fluxo e lógica |
| Difícil tratar falhas e retentativas | Retry e Catch nativos por estado |
| Sem visibilidade do progresso | Console visual em tempo real |
| Loops de polling manuais (ex: aguardar S3) | Integração otimizada com `.waitForTaskToken` |
| Difícil testar e depurar fluxos | Execuções rastreáveis com histórico completo |

---

## 📚 Conceitos Fundamentais

### State Machine (Máquina de Estados)
É o workflow em si — a definição de todos os passos, transições e regras do fluxo. Representada em JSON usando a **Amazon States Language (ASL)**.

```json
{
  "Comment": "Minha primeira State Machine",
  "StartAt": "PrimeiroEstado",
  "States": {
    "PrimeiroEstado": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789:function:MinhaFuncao",
      "End": true
    }
  }
}
```

### Execution (Execução)
Cada vez que uma State Machine é acionada, cria-se uma **Execution** — uma instância única do workflow com seu próprio input, histórico e output. Cada execução é rastreável individualmente.

### Amazon States Language (ASL)
Linguagem JSON declarativa que define:
- Quais estados existem
- Como os estados se conectam
- O que acontece em cada estado
- Como tratar erros e retentativas

---

## 🔀 Tipos de Workflow

### Standard Workflows
- ✅ Execuções de **até 1 ano** de duração
- ✅ Histórico completo de cada etapa
- ✅ Ideal para processos de negócio de longa duração
- ✅ Exatamente uma execução por estado (at-most-once para Tasks externas)
- 💰 Cobrado por transição de estado

**Casos de uso:** Aprovações humanas, processamento de pedidos, ETL de longa duração

### Express Workflows
- ✅ Execuções de **até 5 minutos**
- ✅ Alta frequência (até 100.000 execuções/segundo)
- ✅ Ideal para automações de alta velocidade
- ✅ At-least-once execution
- 💰 Cobrado por número de execuções e duração

**Casos de uso:** Processamento de eventos IoT, transformação de dados em tempo real, APIs de alta throughput

| Característica | Standard | Express |
|---|---|---|
| Duração máxima | 1 ano | 5 minutos |
| Taxa de execução | 2.000/s | 100.000/s |
| Histórico de execução | Console + API | CloudWatch Logs |
| Semântica de execução | Exactly-once | At-least-once |
| Preço base | Por transição de estado | Por execução + duração |

---

## 🧩 Estados (States)

O Step Functions oferece **8 tipos de estados**:

### 1. `Task` — Executar uma Tarefa
Estado mais comum. Delega trabalho a um serviço AWS (Lambda, ECS, SNS, SQS, etc.).

```json
"ProcessarPedido": {
  "Type": "Task",
  "Resource": "arn:aws:lambda:us-east-1:123456789:function:ProcessarPedido",
  "TimeoutSeconds": 30,
  "Retry": [
    {
      "ErrorEquals": ["Lambda.ServiceException"],
      "IntervalSeconds": 2,
      "MaxAttempts": 3,
      "BackoffRate": 2
    }
  ],
  "Catch": [
    {
      "ErrorEquals": ["States.ALL"],
      "Next": "EstadoDeErro"
    }
  ],
  "Next": "EnviarNotificacao"
}
```

### 2. `Choice` — Ramificação Condicional
Direciona o fluxo com base em condições, como um `if/else` ou `switch`.

```json
"VerificarStatus": {
  "Type": "Choice",
  "Choices": [
    {
      "Variable": "$.status",
      "StringEquals": "APROVADO",
      "Next": "ProcessarAprovacao"
    },
    {
      "Variable": "$.valor",
      "NumericGreaterThan": 1000,
      "Next": "RequerAprovacaoManual"
    }
  ],
  "Default": "ProcessamentoDefault"
}
```

### 3. `Parallel` — Execução em Paralelo
Executa múltiplos fluxos simultâneos e aguarda todos concluírem.

```json
"ProcessamentoParalelo": {
  "Type": "Parallel",
  "Branches": [
    {
      "StartAt": "ValidarDocumento",
      "States": {
        "ValidarDocumento": {
          "Type": "Task",
          "Resource": "arn:aws:lambda:...:function:ValidarDoc",
          "End": true
        }
      }
    },
    {
      "StartAt": "AnalisarRisco",
      "States": {
        "AnalisarRisco": {
          "Type": "Task",
          "Resource": "arn:aws:lambda:...:function:AnalisarRisco",
          "End": true
        }
      }
    }
  ],
  "Next": "ConsolidarResultados"
}
```

### 4. `Map` — Iterar sobre uma Lista
Aplica um fluxo de trabalho para cada item de um array.

```json
"ProcessarItensPedido": {
  "Type": "Map",
  "ItemsPath": "$.itens",
  "MaxConcurrency": 5,
  "Iterator": {
    "StartAt": "ProcessarItem",
    "States": {
      "ProcessarItem": {
        "Type": "Task",
        "Resource": "arn:aws:lambda:...:function:ProcessarItem",
        "End": true
      }
    }
  },
  "Next": "FinalizarPedido"
}
```

### 5. `Wait` — Aguardar
Pausa a execução por um tempo fixo ou até uma data/hora específica.

```json
"AguardarConfirmacao": {
  "Type": "Wait",
  "Seconds": 30,
  "Next": "VerificarConfirmacao"
}
```

### 6. `Pass` — Transformar/Passar Dados
Passa dados de entrada para saída, podendo transformá-los. Útil para testes e prototipagem.

```json
"InjetarMetadados": {
  "Type": "Pass",
  "Result": {
    "ambiente": "producao",
    "versao": "1.0"
  },
  "ResultPath": "$.metadados",
  "Next": "ProximoEstado"
}
```

### 7. `Succeed` — Encerrar com Sucesso
Termina a execução com status de sucesso.

```json
"FluxoConcluido": {
  "Type": "Succeed"
}
```

### 8. `Fail` — Encerrar com Falha
Termina a execução com status de falha e uma mensagem de erro.

```json
"ErroNegocio": {
  "Type": "Fail",
  "Error": "PEDIDO_INVALIDO",
  "Cause": "O pedido não atende aos critérios mínimos de validação."
}
```

---

## 🔌 Integrações com Serviços AWS

O Step Functions suporta **duas formas** de integração:

### SDK Integrations (mais de 200 serviços)
Chama qualquer API da AWS diretamente, sem precisar de Lambda intermediário.

```json
"SalvarNoDynamoDB": {
  "Type": "Task",
  "Resource": "arn:aws:states:::dynamodb:putItem",
  "Parameters": {
    "TableName": "Pedidos",
    "Item": {
      "PedidoId": { "S.$": "$.pedidoId" },
      "Status": { "S": "PROCESSANDO" },
      "Timestamp": { "S.$": "$$.Execution.StartTime" }
    }
  },
  "Next": "ProximoEstado"
}
```

### Padrões de Integração

| Padrão | Sufixo | Comportamento |
|---|---|---|
| Request-Response | (padrão) | Chama e segue para o próximo estado imediatamente |
| Sync | `.sync:2` | Aguarda o serviço concluir (ex: ECS Task, Glue Job) |
| Wait for Task Token | `.waitForTaskToken` | Pausa até receber um token de retorno |

### Exemplo: Aguardar Aprovação Humana (Task Token)

```json
"AguardarAprovacao": {
  "Type": "Task",
  "Resource": "arn:aws:states:::sqs:sendMessage.waitForTaskToken",
  "Parameters": {
    "QueueUrl": "https://sqs.us-east-1.amazonaws.com/123456789/AprovacaoFila",
    "MessageBody": {
      "taskToken.$": "$$.Task.Token",
      "pedidoId.$": "$.pedidoId",
      "aprovador": "gerente@empresa.com"
    }
  },
  "HeartbeatSeconds": 86400,
  "Next": "ProcessarResposta"
}
```

### Serviços Comuns Integrados

| Serviço | Uso Típico |
|---|---|
| **Lambda** | Lógica de negócio customizada |
| **DynamoDB** | Leitura/escrita de estado e dados |
| **S3** | Armazenamento de arquivos e resultados |
| **SNS** | Notificações por email/SMS/push |
| **SQS** | Filas de mensagens e desacoplamento |
| **EventBridge** | Publicação de eventos |
| **ECS/Fargate** | Workloads containerizadas |
| **Glue** | Jobs de ETL |
| **Bedrock** | Modelos de IA generativa |
| **API Gateway** | Chamadas HTTP externas |

---

## 💡 Casos de Uso Práticos

### 1. Pipeline de Validação de Arquivos

```
Upload S3 ──► Detectar Tipo ──► Validar Estrutura ──┬──► Processar (válido)
                                                      └──► Rejeitar (inválido) ──► Notificar SNS
```

**Fluxo:** Um arquivo é carregado no S3, dispara uma State Machine que valida o tipo, estrutura e conteúdo. Se válido, processa; se inválido, rejeita e notifica via SNS.

### 2. Orquestração de Aprovação de Pedido

```
Pedido Recebido ──► Validar Dados ──► Análise de Risco ──► [Valor > R$5.000?]
                                                              ├── Sim: Aprovação Manual ──► Processar
                                                              └── Não: Aprovação Automática ──► Processar
                                                                                    └──► Notificar Cliente
```

### 3. ETL Serverless com Processamento Paralelo

```
Ler S3 ──► Map (processar cada linha) ──► Parallel:
                                            ├── Salvar DynamoDB
                                            ├── Publicar SNS
                                            └── Indexar ElasticSearch
                                          ──► Consolidar ──► Relatório Final
```

### 4. Workflow de Machine Learning

```
Dados Brutos S3 ──► Pré-processar (Lambda) ──► Treinar Modelo (SageMaker)
                                              ──► Avaliar Métricas
                                              ──► [Acurácia > 90%?]
                                                   ├── Sim: Deploy Endpoint
                                                   └── Não: Ajustar Hiperparâmetros ──► Retreinar
```

---

## 🛠 Hands-on: Workflows Criados

### Workflow 1: Validação e Processamento de Arquivo

**Objetivo:** Orquestrar a validação de um arquivo CSV carregado no S3, processar seus dados e notificar o resultado.

**Serviços utilizados:** S3 → Step Functions → Lambda → DynamoDB → SNS

**Arquivo:** [`workflows/validacao-arquivo.json`](./workflows/validacao-arquivo.json)

**Fluxo:**
1. Recebe o evento com localização do arquivo no S3
2. Função Lambda valida o formato e estrutura
3. Se válido: processa e salva no DynamoDB
4. Se inválido: registra erro e notifica via SNS
5. Em qualquer caso: registra o resultado final

**Diagrama:**

```
[Início]
    │
    ▼
[ValidarArquivo] ──ERRO──► [NotificarErro] ──► [Falha]
    │
  VÁLIDO
    │
    ▼
[ProcessarDados]
    │
    ▼
[SalvarDynamoDB]
    │
    ▼
[NotificarSucesso]
    │
    ▼
[Sucesso]
```

---

### Workflow 2: Pedido com Aprovação Condicional

**Objetivo:** Processar pedidos com lógica de aprovação automática ou manual baseada em valor.

**Serviços utilizados:** Step Functions → Lambda → SQS → DynamoDB → SNS

**Arquivo:** [`workflows/aprovacao-pedido.json`](./workflows/aprovacao-pedido.json)

**Fluxo:**
1. Valida os dados do pedido
2. Analisa risco (crédito, histórico)
3. Se valor > R$5.000: envia para fila SQS (aprovação humana via task token)
4. Se valor ≤ R$5.000: aprovação automática
5. Processa pagamento e notifica cliente

---

### Workflow 3: Processamento Paralelo de Dados

**Objetivo:** Demonstrar execução paralela com estado `Parallel` e iteração com `Map`.

**Arquivo:** [`workflows/processamento-paralelo.json`](./workflows/processamento-paralelo.json)

**Fluxo:**
1. Carrega lista de registros
2. Usa `Map` para processar cada registro em paralelo (MaxConcurrency: 10)
3. Cada iteração: valida → transforma → persiste
4. Consolida todos os resultados
5. Gera relatório final

---

## ✅ Boas Práticas

### 🔐 Segurança
- **Princípio do menor privilégio**: Crie IAM Roles específicas para cada State Machine
- **Nunca exponha dados sensíveis** no histórico — use Parameter Store ou Secrets Manager
- **Criptografia**: Habilite KMS para execuções que lidam com dados sensíveis

```json
// ✅ BOM: Referência a parâmetro seguro
{
  "Type": "Task",
  "Parameters": {
    "SecretId": "arn:aws:secretsmanager:us-east-1:123456789:secret:MinhaChave"
  }
}
```

### 🔁 Resiliência e Retentativas
- **Sempre configure Retry** em estados Task com erros transientes
- **Use Catch** para erros não recuperáveis e dirija para estados de compensação
- **Configure Timeouts** para evitar execuções presas indefinidamente

```json
// ✅ Padrão recomendado de Retry + Catch
"Retry": [
  {
    "ErrorEquals": ["Lambda.ServiceException", "Lambda.TooManyRequestsException"],
    "IntervalSeconds": 1,
    "MaxAttempts": 3,
    "BackoffRate": 2,
    "JitterStrategy": "FULL"
  }
],
"Catch": [
  {
    "ErrorEquals": ["States.ALL"],
    "ResultPath": "$.erro",
    "Next": "TratarErro"
  }
]
```

### 📦 Design de Payload
- **Limite de 256 KB** para o payload de cada estado — use S3 para dados maiores
- Passe apenas o necessário entre estados (filtre com `InputPath`, `OutputPath`, `ResultPath`)
- Use `Parameters` para construir payloads limpos

```json
// ✅ Filtrando apenas o necessário
"ResultPath": "$.resultadoValidacao",
"OutputPath": "$.resultadoValidacao"
```

### 🏗 Arquitetura
- **Prefira SDK Integrations** a Lambda desnecessário para chamadas simples a serviços AWS
- **Use Express Workflows** para eventos de alta frequência e baixa latência
- **Modularize** com fluxos aninhados para complexidade gerenciável
- **Nomeie estados claramente** — o nome aparece no console e nos logs

### 💰 Otimização de Custos
- Minimize transições de estado desnecessárias
- Use `Pass` para transformações simples em vez de chamar Lambda
- Prefira Express Workflow para execuções curtas e frequentes
- Configure `MaxConcurrency` no `Map` para evitar throttling de serviços downstream

---

## 📊 Monitoramento e Observabilidade

### CloudWatch Metrics (métricas automáticas)
| Métrica | Descrição |
|---|---|
| `ExecutionsStarted` | Execuções iniciadas |
| `ExecutionsSucceeded` | Execuções concluídas com sucesso |
| `ExecutionsFailed` | Execuções que falharam |
| `ExecutionThrottled` | Execuções limitadas por rate limit |
| `ExecutionTime` | Duração das execuções |

### CloudWatch Logs
Habilite logging para capturar:
- `ALL` — Todas as transições (debug)
- `ERROR` — Apenas erros (produção recomendado)
- `FATAL` — Apenas falhas fatais

```json
// Configuração de logging na State Machine
{
  "loggingConfiguration": {
    "level": "ERROR",
    "includeExecutionData": true,
    "destinations": [
      {
        "cloudWatchLogsLogGroup": {
          "logGroupArn": "arn:aws:logs:us-east-1:123456789:log-group:/aws/states/MeuWorkflow"
        }
      }
    ]
  }
}
```

### X-Ray Tracing
Habilite o AWS X-Ray para rastreamento distribuído end-to-end:
- Visualize a jornada completa de uma execução
- Identifique gargalos e latências
- Correlacione com traces de Lambda e outros serviços

### Alarmes Recomendados
```
ExecutionsFailed > 0 → Alerta imediato
ExecutionTime > P99 esperado → Alerta de latência
ExecutionThrottled > 0 → Revisar limites de concorrência
```

---

## 💵 Pricing

### Standard Workflows
- **$0,025** por 1.000 transições de estado
- Primeiras **4.000 transições/mês** gratuitas

### Express Workflows
- **$1,00** por 1 milhão de execuções
- **$0,00001** por GB-segundo de duração
- Primeiras **300 segundos de execução** gratuitos por mês

> 💡 **Dica:** Para a maioria dos casos de uso de automação moderada, o custo do Step Functions é negligenciável comparado ao valor entregue em confiabilidade e manutenibilidade.

---

## 📎 Recursos e Referências

| Recurso | Link |
|---|---|
| Documentação oficial | [docs.aws.amazon.com/step-functions](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) |
| Amazon States Language | [ASL Reference](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-amazon-states-language.html) |
| Exemplos de State Machines | [AWS Step Functions Samples](https://docs.aws.amazon.com/step-functions/latest/dg/create-sample-projects.html) |
| Workshop prático | [Step Functions Workshop](https://catalog.workshops.aws/stepfunctions) |
| Workflow Studio | [Visual Editor](https://docs.aws.amazon.com/step-functions/latest/dg/workflow-studio.html) |
| Serverless Land — Patterns | [serverlessland.com/patterns](https://serverlessland.com/patterns?services=step-functions) |
| AWS re:Post — Step Functions | [community.aws](https://community.aws/content-library/step-functions) |

---

## 🗂 Estrutura do Repositório

```
dio-step-functions/
├── README.md                          # Esta documentação
├── workflows/
│   ├── validacao-arquivo.json         # Workflow 1: Validação de arquivo S3
│   ├── aprovacao-pedido.json          # Workflow 2: Aprovação condicional
│   └── processamento-paralelo.json    # Workflow 3: Execução paralela
├── docs/
│   ├── conceitos-asl.md               # Deep dive na Amazon States Language
│   └── integracao-servicos.md         # Guia de integração com serviços AWS
└── images/
    ├── workflow-studio-overview.png   # Visão geral do Workflow Studio
    ├── execucao-sucesso.png           # Exemplo de execução bem-sucedida
    └── monitoramento-cloudwatch.png   # Dashboard de monitoramento
```

---

## 💬 Insights e Aprendizados

### O que mais me surpreendeu
1. **SDK Integrations eliminam Lambda desnecessário**: Antes, eu criaria uma Lambda só para fazer um `PutItem` no DynamoDB. Com SDK integrations, isso acontece diretamente no Step Functions, reduzindo latência e custo.

2. **O Workflow Studio é genuinamente útil**: A interface visual não é apenas para demonstração — ela valida o JSON em tempo real, mostra o fluxo de dados entre estados e permite testar inputs instantaneamente.

3. **Task Tokens resolvem um problema clássico**: Coordenar aprovações humanas ou processos externos sem polling é elegante. O fluxo pausa, o sistema externo recebe o token, e quando conclui, o workflow continua — sem nenhum loop de espera.

4. **Tratamento de erros é cidadão de primeira classe**: A combinação de `Retry` com jitter exponencial e `Catch` com estados de compensação permite construir sistemas resilientes sem escrever código de tratamento de erro complexo.

### Quando NÃO usar Step Functions
- Fluxos muito simples que uma única Lambda resolve
- Necessidade de latência sub-segundo (considere EventBridge Pipes)
- Workflows que excedem 256 KB de payload por estado (reestruture para usar S3 como intermediário)

---

*Documentação criada como parte do laboratório de AWS Step Functions — DIO*  
*Última atualização: 2025*
