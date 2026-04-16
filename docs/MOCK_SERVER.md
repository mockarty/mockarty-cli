<p align="center"><img src="https://raw.githubusercontent.com/mockarty/mockarty-cli/main/logo.svg" width="200" alt="Mockarty CLI"></p>

# Mock Server

The `mockarty-cli serve` command starts a local mock server that supports HTTP, gRPC, SOAP, and MCP protocols. It reads mock definitions from JSON files, HAR recordings, or directories, and responds dynamically using a built-in template engine with faker functions, jsonpath expressions, conditions, and store systems.

---

## Table of Contents

- [Quick Start](#quick-start)
- [Starting the Server](#starting-the-server)
- [Mock Format](#mock-format)
- [HTTP Mocking](#http-mocking)
- [gRPC Mocking](#grpc-mocking)
- [SOAP Mocking](#soap-mocking)
- [MCP Mocking](#mcp-mocking)
- [Template Engine](#template-engine)
- [Conditions](#conditions)
- [OneOf Responses](#oneof-responses)
- [Delay Simulation](#delay-simulation)
- [Proxy Mode](#proxy-mode)
- [Store Systems](#store-systems)
- [Hot-Reload](#hot-reload)
- [SDK-Compatible API](#sdk-compatible-api)
- [Port Configuration](#port-configuration)
- [Common Use Cases](#common-use-cases)

---

## Quick Start

```bash
# Create a simple mock
cat > mock.json << 'EOF'
{
  "id": "hello",
  "http": {
    "route": "/hello/:name",
    "httpMethod": "GET"
  },
  "response": {
    "statusCode": 200,
    "payload": {
      "message": "Hello, $.pathParam.name!",
      "uuid": "$.fake.UUID"
    }
  }
}
EOF

# Start the server
mockarty-cli serve -f mock.json --port 8080

# Call it
curl http://localhost:8080/hello/World
# {"message":"Hello, World!","uuid":"a1b2c3d4-..."}
```

---

## Starting the Server

### From a Single File

```bash
mockarty-cli serve -f mock.json
```

### From a Directory

```bash
mockarty-cli serve -f mocks/
```

All `.json` files in the directory are loaded as mock definitions.

### From a HAR Recording

```bash
mockarty-cli serve --har traffic.har
```

Converts HAR entries into mock definitions and serves them.

### From Multiple Sources

```bash
mockarty-cli serve -f mocks/ -f extra-mock.json --har api-traffic.har
```

### With gRPC

```bash
mockarty-cli serve -f mocks/ --proto protos/ --grpc-port 50051
```

### With Hot-Reload

```bash
mockarty-cli serve -f mocks/ --watch
```

File changes are detected automatically and mocks are reloaded without restarting the server.

---

## Mock Format

Each mock is a JSON object with the following structure:

```json
{
  "id": "unique-mock-id",
  "http": { ... },
  "grpc": { ... },
  "soap": { ... },
  "mcp": { ... },
  "response": {
    "statusCode": 200,
    "delay": 0,
    "headers": { "Content-Type": "application/json" },
    "payload": { ... }
  },
  "oneOfResponses": [ ... ],
  "priority": 0,
  "ttl": 0,
  "usageLimit": 0,
  "namespace": "default",
  "extractors": [ ... ]
}
```

### Top-Level Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier for the mock (required) |
| `http` | object | HTTP matching criteria |
| `grpc` | object | gRPC matching criteria |
| `soap` | object | SOAP matching criteria |
| `mcp` | object | MCP matching criteria |
| `response` | object | Response to return when matched |
| `oneOfResponses` | array | Multiple responses (ordered or random) |
| `priority` | integer | Higher priority mocks are evaluated first (default: 0) |
| `ttl` | integer | Time-to-live in seconds (0 = forever) |
| `usageLimit` | integer | Max times this mock can be used (0 = unlimited) |
| `namespace` | string | Namespace scope (default: "default") |
| `extractors` | array | Extract data from requests into stores |

---

## HTTP Mocking

### Basic Route Matching

```json
{
  "id": "get-users",
  "http": {
    "route": "/api/users",
    "httpMethod": "GET"
  },
  "response": {
    "statusCode": 200,
    "payload": [
      { "id": 1, "name": "Alice" },
      { "id": 2, "name": "Bob" }
    ]
  }
}
```

### Route Parameters

```json
{
  "id": "get-user-by-id",
  "http": {
    "route": "/api/users/:id",
    "httpMethod": "GET"
  },
  "response": {
    "statusCode": 200,
    "payload": {
      "id": "$.pathParam.id",
      "name": "$.fake.FirstName",
      "email": "$.fake.Email"
    }
  }
}
```

### With Conditions

```json
{
  "id": "create-user",
  "http": {
    "route": "/api/users",
    "httpMethod": "POST",
    "conditions": [
      { "field": "body.name", "assert": "exists" },
      { "field": "body.email", "assert": "contains", "value": "@" }
    ]
  },
  "response": {
    "statusCode": 201,
    "payload": {
      "id": "$.fake.UUID",
      "name": "$.req.name",
      "email": "$.req.email"
    }
  }
}
```

### With Headers

```json
{
  "id": "authenticated-endpoint",
  "http": {
    "route": "/api/protected",
    "httpMethod": "GET",
    "conditions": [
      { "field": "header.Authorization", "assert": "exists" }
    ]
  },
  "response": {
    "statusCode": 200,
    "headers": {
      "X-Request-Id": "$.fake.UUID"
    },
    "payload": { "status": "authorized" }
  }
}
```

### Query Parameters

```json
{
  "id": "search-users",
  "http": {
    "route": "/api/users",
    "httpMethod": "GET",
    "conditions": [
      { "field": "query.q", "assert": "exists" }
    ]
  },
  "response": {
    "statusCode": 200,
    "payload": {
      "query": "$.queryParams.q",
      "results": []
    }
  }
}
```

---

## gRPC Mocking

gRPC mocks require the `--proto` flag to point to your `.proto` files directory.

```bash
mockarty-cli serve -f mocks/ --proto ./protos --grpc-port 50051
```

### Mock Definition

```json
{
  "id": "grpc-get-user",
  "grpc": {
    "service": "UserService",
    "method": "GetUser"
  },
  "response": {
    "statusCode": 0,
    "payload": {
      "user_id": "$.req.user_id",
      "name": "$.fake.FirstName",
      "email": "$.fake.Email"
    }
  }
}
```

### With Metadata Conditions

```json
{
  "id": "grpc-with-auth",
  "grpc": {
    "service": "UserService",
    "method": "GetUser",
    "conditions": [
      { "field": "metadata.authorization", "assert": "exists" }
    ]
  },
  "response": {
    "statusCode": 0,
    "payload": {
      "user_id": "$.req.user_id",
      "name": "$.fake.FullName"
    }
  }
}
```

---

## SOAP Mocking

SOAP mocks match on the `SOAPAction` header.

```json
{
  "id": "soap-get-weather",
  "soap": {
    "action": "GetWeather"
  },
  "response": {
    "statusCode": 200,
    "headers": {
      "Content-Type": "text/xml; charset=utf-8"
    },
    "payload": "<?xml version=\"1.0\"?><soap:Envelope xmlns:soap=\"http://schemas.xmlsoap.org/soap/envelope/\"><soap:Body><GetWeatherResponse><Temperature>72</Temperature><City>$.req.City</City></GetWeatherResponse></soap:Body></soap:Envelope>"
  }
}
```

---

## MCP Mocking

MCP (Model Context Protocol) mocks support tools, resources, and prompts.

### Tool Mock

```json
{
  "id": "mcp-search-tool",
  "mcp": {
    "type": "tool",
    "name": "search"
  },
  "response": {
    "statusCode": 200,
    "payload": {
      "results": [
        { "title": "$.fake.Sentence", "url": "$.fake.URL" }
      ]
    }
  }
}
```

### Resource Mock

```json
{
  "id": "mcp-config-resource",
  "mcp": {
    "type": "resource",
    "name": "config://app-settings"
  },
  "response": {
    "statusCode": 200,
    "payload": {
      "theme": "dark",
      "language": "en"
    }
  }
}
```

### Prompt Mock

```json
{
  "id": "mcp-summary-prompt",
  "mcp": {
    "type": "prompt",
    "name": "summarize"
  },
  "response": {
    "statusCode": 200,
    "payload": {
      "text": "$.fake.Paragraph"
    }
  }
}
```

---

## Template Engine

The response payload supports dynamic value generation via template expressions.

### Faker Functions

Generate realistic fake data in responses:

| Expression | Example Output |
|-----------|---------------|
| `$.fake.UUID` | `a1b2c3d4-e5f6-7890-abcd-ef1234567890` |
| `$.fake.FirstName` | `Alice` |
| `$.fake.LastName` | `Johnson` |
| `$.fake.FullName` | `Alice Johnson` |
| `$.fake.Email` | `alice@example.com` |
| `$.fake.Phone` | `+1-555-0123` |
| `$.fake.URL` | `https://example.com/path` |
| `$.fake.IPv4` | `192.168.1.100` |
| `$.fake.Date` | `2025-03-15` |
| `$.fake.Sentence` | `The quick brown fox...` |
| `$.fake.Paragraph` | (lorem paragraph) |
| `$.fake.Int` | `42` |
| `$.fake.Float` | `3.14` |
| `$.fake.Bool` | `true` |
| `$.fake.CreditCard` | `4111111111111111` |
| `$.fake.Currency` | `USD` |
| `$.fake.Country` | `United States` |
| `$.fake.City` | `New York` |
| `$.fake.Zip` | `10001` |
| `$.fake.Company` | `Acme Corp` |
| `$.fake.JobTitle` | `Software Engineer` |

### JsonPath Expressions

Extract values from the request body:

```json
{
  "userId": "$.req.userId",
  "name": "$.req.user.profile.name",
  "firstItem": "$.req.items[0].name"
}
```

### Path Parameters

```json
{
  "id": "$.pathParam.id",
  "category": "$.pathParam.category"
}
```

### Query Parameters

```json
{
  "search": "$.queryParams.q",
  "page": "$.queryParams.page"
}
```

### Request Headers

```json
{
  "token": "$.reqHeader.Authorization[0]",
  "contentType": "$.reqHeader.Content-Type[0]"
}
```

### Store References

```json
{
  "counter": "$.gS.requestCount",
  "sessionId": "$.cS.sessionId",
  "tempValue": "$.mS.calculated"
}
```

### Math Operations

```json
{
  "total": "$.sum($.req.price, $.req.tax)",
  "doubled": "$.multiply($.req.amount, 2)",
  "next": "$.increment($.gS.counter)"
}
```

---

## Conditions

Conditions control when a mock is matched. Multiple conditions use AND logic -- all must pass.

### Condition Fields

| Field Prefix | Description |
|-------------|-------------|
| `body.` / request root | Body field (jsonpath) |
| `query.` | Query parameter |
| `header.` | Request header |
| `pathParam.` | Route parameter |
| `metadata.` | gRPC metadata |

### Assert Types

| Assert | Description | Example |
|--------|-------------|---------|
| `equals` | Exact match | `{ "field": "body.status", "assert": "equals", "value": "active" }` |
| `contains` | Substring match | `{ "field": "body.email", "assert": "contains", "value": "@" }` |
| `regex` | Regular expression | `{ "field": "body.phone", "assert": "regex", "value": "^\\+1" }` |
| `exists` | Field is present | `{ "field": "header.Authorization", "assert": "exists" }` |
| `not_exists` | Field is absent | `{ "field": "body.deleted", "assert": "not_exists" }` |
| `gt` | Greater than | `{ "field": "body.amount", "assert": "gt", "value": "100" }` |
| `lt` | Less than | `{ "field": "body.age", "assert": "lt", "value": "18" }` |

### Example with Multiple Conditions

```json
{
  "http": {
    "route": "/api/orders",
    "httpMethod": "POST",
    "conditions": [
      { "field": "body.items", "assert": "exists" },
      { "field": "body.total", "assert": "gt", "value": "0" },
      { "field": "header.Authorization", "assert": "regex", "value": "^Bearer " },
      { "field": "query.dry_run", "assert": "not_exists" }
    ]
  }
}
```

---

## OneOf Responses

Return different responses each time a mock is called.

### Ordered Responses

Responses are returned in sequence, cycling back to the first:

```json
{
  "id": "rotating-status",
  "http": { "route": "/api/status", "httpMethod": "GET" },
  "oneOfResponses": [
    { "statusCode": 200, "payload": { "status": "healthy" } },
    { "statusCode": 200, "payload": { "status": "degraded" } },
    { "statusCode": 503, "payload": { "status": "down" } }
  ]
}
```

### Random Responses

Add `"oneOfStrategy": "random"` for random selection:

```json
{
  "id": "flaky-endpoint",
  "http": { "route": "/api/data", "httpMethod": "GET" },
  "oneOfStrategy": "random",
  "oneOfResponses": [
    { "statusCode": 200, "payload": { "data": "success" } },
    { "statusCode": 500, "payload": { "error": "internal error" } },
    { "statusCode": 429, "payload": { "error": "rate limited" } }
  ]
}
```

---

## Delay Simulation

Add artificial latency to responses (in milliseconds):

```json
{
  "response": {
    "statusCode": 200,
    "delay": 500,
    "payload": { "message": "delayed response" }
  }
}
```

---

## Proxy Mode

Forward requests to a real service and return the actual response, with optional modifications:

```json
{
  "id": "proxy-to-staging",
  "http": { "route": "/api/users/:id", "httpMethod": "GET" },
  "proxy": {
    "target": "https://staging-api.example.com",
    "delay": 200,
    "replaceHeaders": {
      "X-Mock-Source": "mockarty"
    }
  }
}
```

Proxy mode is useful for:
- Testing timeouts by adding delay after the real response
- Adding custom headers to real responses
- Logging all requests passing through
- Simulating network conditions

---

## Store Systems

Stores allow stateful mocking across requests.

### Global Store (gS)

Namespace-scoped persistent state:

```json
{
  "extractors": [
    { "source": "body.userId", "target": "gS.lastUserId" }
  ],
  "response": {
    "statusCode": 200,
    "payload": {
      "lastUser": "$.gS.lastUserId",
      "counter": "$.increment($.gS.requestCount)"
    }
  }
}
```

### Chain Store (cS)

State shared across a chain of related mocks:

```json
{
  "extractors": [
    { "source": "body.orderId", "target": "cS.orderId" }
  ],
  "response": {
    "statusCode": 200,
    "payload": { "orderId": "$.cS.orderId" }
  }
}
```

### Mock Store (mS)

Ephemeral state for the current mock execution only:

```json
{
  "extractors": [
    { "source": "body.items.length", "target": "mS.itemCount" }
  ],
  "response": {
    "statusCode": 200,
    "payload": { "count": "$.mS.itemCount" }
  }
}
```

---

## Hot-Reload

Watch for file changes and reload mocks automatically:

```bash
mockarty-cli serve -f mocks/ --watch
```

When a file is added, modified, or deleted in the mocks directory, the server reloads all mocks without downtime.

---

## SDK-Compatible API

The mock server exposes a CRUD API at `/api/v1/mocks` that is compatible with the Mockarty admin node API. This means you can use the Go, Python, or Java SDK to manage mocks programmatically:

```bash
# List mocks
curl http://localhost:8080/api/v1/mocks

# Create a mock
curl -X POST http://localhost:8080/api/v1/mocks -H "Content-Type: application/json" -d @mock.json

# Get a specific mock
curl http://localhost:8080/api/v1/mocks/mock-id

# Delete a mock
curl -X DELETE http://localhost:8080/api/v1/mocks/mock-id
```

---

## Port Configuration

```bash
# HTTP port (default: 5770)
mockarty-cli serve -f mocks/ --port 8080

# gRPC port (default: 50051)
mockarty-cli serve -f mocks/ --proto protos/ --grpc-port 9090

# Both
mockarty-cli serve -f mocks/ --port 8080 --proto protos/ --grpc-port 9090
```

---

## Common Use Cases

### Microservice Dependency Mocking

Mock an external payment service during development:

```json
{
  "id": "payment-success",
  "http": { "route": "/payments/charge", "httpMethod": "POST" },
  "response": {
    "statusCode": 200,
    "delay": 150,
    "payload": {
      "transactionId": "$.fake.UUID",
      "status": "completed",
      "amount": "$.req.amount",
      "currency": "$.req.currency"
    }
  }
}
```

### Simulating Flaky Services

```json
{
  "id": "flaky-service",
  "http": { "route": "/api/external", "httpMethod": "GET" },
  "oneOfStrategy": "random",
  "oneOfResponses": [
    { "statusCode": 200, "payload": { "data": "ok" } },
    { "statusCode": 200, "payload": { "data": "ok" } },
    { "statusCode": 200, "payload": { "data": "ok" } },
    { "statusCode": 500, "payload": { "error": "random failure" } },
    { "statusCode": 429, "delay": 2000, "payload": { "error": "too many requests" } }
  ]
}
```

### Stateful Workflow (Order Flow)

Create order:

```json
{
  "id": "create-order",
  "http": { "route": "/api/orders", "httpMethod": "POST" },
  "extractors": [
    { "source": "response.orderId", "target": "gS.lastOrderId" }
  ],
  "response": {
    "statusCode": 201,
    "payload": {
      "orderId": "$.fake.UUID",
      "status": "created"
    }
  }
}
```

Get order:

```json
{
  "id": "get-order",
  "http": { "route": "/api/orders/:id", "httpMethod": "GET" },
  "response": {
    "statusCode": 200,
    "payload": {
      "orderId": "$.pathParam.id",
      "status": "processing",
      "lastOrder": "$.gS.lastOrderId"
    }
  }
}
```

### CI/CD Integration

```bash
# Start server in background
mockarty-cli serve -f mocks/ --port 8080 &

# Wait for readiness
mockarty-cli wait --server http://localhost:8080

# Run your application tests
go test ./...

# Clean up
kill %1
```

---

<p align="center"><sub>&copy; 2026 Mockarty. All rights reserved.</sub></p>
