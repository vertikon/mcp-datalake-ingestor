# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-datalake-ingestor.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-datalake-ingestor.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-datalake-ingestor.state.mcp.create` - Criação de novo MCP
- `mcp-datalake-ingestor.state.mcp.update` - Atualização de MCP existente
- `mcp-datalake-ingestor.state.mcp.delete` - Exclusão de MCP
- `mcp-datalake-ingestor.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-datalake-ingestor.state.events.>` - Todos os eventos de estado
- `mcp-datalake-ingestor.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-datalake-ingestor.state.events.template` - Eventos relacionados a templates
- `mcp-datalake-ingestor.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-datalake-ingestor.state.cache.invalidate` - Invalidação de cache
- `mcp-datalake-ingestor.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-datalake-ingestor.mcp.generate` - Geração de projeto MCP
- `mcp-datalake-ingestor.mcp.validate` - Validação de projeto MCP
- `mcp-datalake-ingestor.mcp.deploy` - Deploy de projeto MCP
- `mcp-datalake-ingestor.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-datalake-ingestor.mcp.handlers.>` - Todos os handlers MCP
- `mcp-datalake-ingestor.mcp.handlers.tools` - Handlers de tools
- `mcp-datalake-ingestor.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-datalake-ingestor.ai.chat` - Requisições de chat
- `mcp-datalake-ingestor.ai.rag` - Operações de RAG
- `mcp-datalake-ingestor.ai.memory` - Operações de memória
- `mcp-datalake-ingestor.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-datalake-ingestor.ai.models.>` - Operações com modelos
- `mcp-datalake-ingestor.ai.models.load` - Carregamento de modelo
- `mcp-datalake-ingestor.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-datalake-ingestor.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-datalake-ingestor.infrastructure.storage.>` - Operações de storage
- `mcp-datalake-ingestor.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-datalake-ingestor.services.orchestration.>` - Operações de orquestração
- `mcp-datalake-ingestor.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-datalake-ingestor.monitoring.metrics.>` - Publicação de métricas
- `mcp-datalake-ingestor.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-datalake-ingestor.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-datalake-ingestor.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-datalake-ingestor.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-datalake-ingestor.<componente>.<evento>` ou `mcp-datalake-ingestor.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-datalake-ingestor-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-datalake-ingestor.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-datalake-ingestor.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-datalake-ingestor.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-datalake-ingestor.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

