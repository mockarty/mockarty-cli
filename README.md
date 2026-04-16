<p align="center">
  <img src="logo.svg" width="200" alt="Mockarty CLI">
</p>

<h1 align="center">Mockarty CLI</h1>

<p align="center">
  <b>Mock Server &middot; API Testing &middot; Security Fuzzing &middot; Performance Testing &middot; Chaos Engineering &middot; Contract Testing</b><br>
  <i>All-in-one CLI for API mocking, testing, and CI/CD integration</i>
</p>

<p align="center">
  <a href="https://mockarty.ru">Website</a> &middot;
  <a href="https://mockarty.ru/docs">Docs</a> &middot;
  <a href="https://github.com/mockarty">GitHub</a>
</p>

---

## What is Mockarty CLI?

A single binary that replaces multiple tools in your API workflow:

| Replaces | With |
|----------|------|
| WireMock / Mockoon | `mockarty-cli serve` -- HTTP, gRPC, SOAP, MCP mock server |
| Newman (Postman) | `mockarty-cli run` -- Postman & Mockarty & HAR test collections |
| k6 / Artillery | `mockarty-cli perf run` -- load testing with JS scripts |
| OWASP ZAP | `mockarty-cli fuzz` -- API security fuzzing |
| Pact | `mockarty-cli contract` -- contract testing |
| Chaos Monkey | `mockarty-cli chaos` -- chaos engineering for Kubernetes |

**Zero dependencies. Single binary. Works offline. 5 report formats.**

## Installation

```bash
curl -sSL https://mockarty.ru/install.sh | sh           # macOS / Linux
brew install mockarty/tap/mockarty-cli                    # Homebrew
go install github.com/mockarty/mockarty-cli@latest       # Go
docker run --rm mockarty/cli version                     # Docker
```

See [docs/INSTALLATION.md](docs/INSTALLATION.md) for detailed instructions, shell completions, and configuration.

## Quick Start

```bash
# 1. Create a mock
echo '{"id":"hello","http":{"route":"/hello/:name","httpMethod":"GET"},
  "response":{"statusCode":200,"payload":{"message":"Hello, $.pathParam.name!","uuid":"$.fake.UUID"}}}' > mock.json

# 2. Start the mock server
mockarty-cli serve -f mock.json --port 8080

# 3. Call it
curl http://localhost:8080/hello/World
# {"message":"Hello, World!","uuid":"a1b2c3d4-..."}
```

---

## Features Overview

| Feature | Free | PRO |
|---------|:----:|:---:|
| Mock server (HTTP, gRPC, SOAP, MCP) | Yes | Yes |
| Test runner (Postman + Mockarty + HAR) | Yes | Yes |
| All reporters (CLI, JSON, JUnit, Allure, HTML) | Yes | Yes |
| Contract testing | Yes | Yes |
| Security fuzzing (1 thread, 2 min) | Yes | Yes |
| Performance testing (5 VU, 100 RPS, 2 min) | Yes | Yes |
| Interactive TUI, port forwarding, installer | Yes | Yes |
| Fuzzing unlimited threads & duration | | Yes |
| Performance testing unlimited VU/RPS/duration | | Yes |
| SARIF security reports | | Yes |
| Chaos engineering | | Yes |
| Traffic sniffer to HAR | | Yes |
| AI Agent chat | | Yes |
| Backup / restore | | Yes |
| Token management | | Yes |

Connect to a licensed Mockarty server or set `MOCKARTY_LICENSE_KEY` to unlock PRO features.

---

## Core Capabilities

### Mock Server

```bash
mockarty-cli serve -f mocks/                                    # From files
mockarty-cli serve --har traffic.har                            # From HAR recording
mockarty-cli serve -f mocks/ --proto protos/ --grpc-port 50051  # + gRPC
mockarty-cli serve -f mocks/ --watch                            # Hot-reload
```

4 protocols: HTTP/REST, gRPC (dynamic from .proto), SOAP, MCP. Template engine with conditions, faker, jsonpath, path params, stores, delay, and closest-match debug. SDK-compatible CRUD at `/api/v1/mocks`.

See [docs/MOCK_SERVER.md](docs/MOCK_SERVER.md) for the full guide.

### API Testing

```bash
mockarty-cli run -f collection.json                             # Mockarty format
mockarty-cli run -f postman-export.json                         # Postman v2.1 (auto-detect)
mockarty-cli run --har traffic.har                              # From HAR
mockarty-cli run -f tests/ --reporter cli --reporter junit:report.xml --reporter html:report.html
```

5 reporters: CLI (colored), JSON, JUnit XML, Allure, HTML. Supports request chaining, variables, and test scripts.

See [docs/TESTING.md](docs/TESTING.md) for the full guide.

### Security Fuzzing

```bash
mockarty-cli fuzz --target http://api.com --spec openapi.yaml
mockarty-cli fuzz --target http://api.com --har traffic.har --strategy all
```

Detects: SQLi, XSS, command injection, path traversal, stack traces, 5xx errors.

See [docs/FUZZING.md](docs/FUZZING.md) for the full guide.

### Performance Testing

```bash
mockarty-cli perf run -f loadtest.js --vus 50 --duration 60s
```

JavaScript-based load testing with VU scheduling, thresholds, APDEX scoring, and latency percentiles.

See [docs/PERFORMANCE.md](docs/PERFORMANCE.md) for the full guide.

### Contract Testing

```bash
mockarty-cli contract validate --spec openapi.yaml
mockarty-cli contract verify --spec openapi.yaml --target http://api.staging.com
mockarty-cli contract drift --target http://api.staging.com
mockarty-cli contract can-i-deploy --participant user-service
```

See [docs/CONTRACT_TESTING.md](docs/CONTRACT_TESTING.md) for the full guide.

### Chaos Engineering

```bash
mockarty-cli chaos run --type pod_kill --deployment my-app --duration 5m
mockarty-cli chaos preset run --name network-partition-basic
mockarty-cli chaos tui
```

12 fault types, safety guardrails, steady-state validation, preset experiments, and an interactive TUI dashboard.

See [docs/CHAOS_ENGINEERING.md](docs/CHAOS_ENGINEERING.md) for the full guide.

### Mock Generation

```bash
mockarty-cli generate openapi spec.yaml -o mocks/
mockarty-cli generate har recording.har -o mocks/
mockarty-cli generate postman collection.json -o mocks/
```

### Interactive TUI

```bash
mockarty-cli ui --server http://localhost:8080
```

Terminal UI for browsing mocks, running tests, managing stores, file browser, health monitoring, fuzz dashboard with sparkline, and K8s cluster management.

---

## Commands (28)

| Command | Description |
|---------|-------------|
| `login` | Authenticate with a Mockarty server |
| `logout` | Clear stored credentials |
| `config` | Connection contexts |
| `health` | Health check |
| `version` | Version and banner |
| `license` | License info |
| `token` | API token management (PRO) |
| `install` | Platform installer |
| `update` | Check for CLI updates |
| `setup` | Config generator (docker-compose, etc.) |
| `mock` | Mock CRUD (list, get, create, delete) |
| `run` | API tests (Postman / Mockarty / HAR) |
| `serve` | Mock server (HTTP / gRPC / SOAP / MCP) |
| `sniff` | Traffic sniffer to HAR (PRO) |
| `chaos` | Chaos engineering (cluster, run, preset, list, get, abort, report, operator, tui) |
| `contract` | Contract testing (validate, verify, drift, can-i-deploy, registry) |
| `perf` | Performance testing (`perf run`) |
| `fuzz` | Security fuzzing |
| `generate` | Generate mocks from specs (openapi, har, postman) |
| `store` | Store management |
| `namespace` / `ns` | Namespace management |
| `tunnel` | Port forwarding |
| `completion` | Shell completions (bash, zsh, fish, powershell) |
| `ui` | Interactive TUI |
| `agent` | AI Agent chat (PRO) |
| `backup` | Backup / restore (PRO) |
| `wait` | Wait for server ready (CI/CD) |
| `cluster` | Kubernetes cluster management (status, upgrade, scale, restart, logs, add-runner, add-resolver, remove-integration) |

---

## CI/CD

```yaml
# GitHub Actions
- run: curl -sSL https://mockarty.ru/install.sh | sh
- run: mockarty-cli serve -f mocks/ --port 8080 &
- run: mockarty-cli wait --server http://localhost:8080
- run: mockarty-cli run -f tests/ --reporter junit:report.xml --reporter html:report.html
- run: mockarty-cli fuzz --target http://localhost:8080 --spec openapi.yaml
```

**Exit codes:** 0 = pass, 1 = fail, 2 = error

See [docs/CI_CD.md](docs/CI_CD.md) for complete GitHub Actions, GitLab CI, and Jenkins examples.

---

## Security

- **Ed25519** license validation -- cannot be forged
- **HMAC-signed** license cache -- cannot be tampered
- **Server proof** -- fake servers cannot grant PRO features
- **0600 permissions** on stored credentials

---

## Documentation

| Document | Description |
|----------|-------------|
| [Installation](docs/INSTALLATION.md) | Installation methods, shell completions, configuration |
| [Mock Server](docs/MOCK_SERVER.md) | Mock server guide: protocols, templates, conditions, stores |
| [API Testing](docs/TESTING.md) | Test runner: collections, reporters, scripts, variables |
| [Security Fuzzing](docs/FUZZING.md) | Fuzzing: vulnerability detection, strategies, reports |
| [Performance Testing](docs/PERFORMANCE.md) | Load testing: JS scripts, VUs, thresholds, APDEX |
| [Chaos Engineering](docs/CHAOS_ENGINEERING.md) | Chaos: fault injection, presets, TUI, operator |
| [Contract Testing](docs/CONTRACT_TESTING.md) | Contracts: validation, verification, drift, can-i-deploy |
| [CI/CD Integration](docs/CI_CD.md) | CI/CD: GitHub Actions, GitLab CI, Jenkins, Docker |

---

<p align="center">
  <a href="https://mockarty.ru">mockarty.ru</a> &middot;
  <a href="https://mockarty.ru/docs">Documentation</a> &middot;
  <a href="https://mockarty.ru">Get PRO</a> &middot;
  <a href="https://github.com/mockarty">GitHub</a>
</p>

<p align="center"><sub>&copy; 2026 Mockarty. All rights reserved.</sub></p>
