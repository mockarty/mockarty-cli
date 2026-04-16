<p align="center"><img src="https://raw.githubusercontent.com/mockarty/mockarty-cli/main/logo.svg" width="200" alt="Mockarty CLI"></p>

# Security Fuzzing

The `mockarty-cli fuzz` command automatically generates thousands of malformed and malicious requests against your API to find security vulnerabilities and bugs. It detects SQL injection, cross-site scripting (XSS), command injection, path traversal, information leaks, and server errors.

---

## Table of Contents

- [What It Detects](#what-it-detects)
- [Quick Start](#quick-start)
- [Usage with OpenAPI Spec](#usage-with-openapi-spec)
- [Usage with HAR File](#usage-with-har-file)
- [Strategies](#strategies)
- [Configuration](#configuration)
- [Free vs PRO Limits](#free-vs-pro-limits)
- [Report Formats](#report-formats)
- [CI/CD Integration](#cicd-integration)
- [Examples](#examples)

---

## What It Detects

| Category | Description | Examples |
|----------|-------------|---------|
| **SQL Injection** | Database query manipulation | `' OR 1=1--`, `UNION SELECT`, blind SQLi timing |
| **XSS** | Cross-site scripting | `<script>alert(1)</script>`, event handlers, SVG payloads |
| **Command Injection** | OS command execution | `; ls`, `$(whoami)`, pipe injection |
| **Path Traversal** | File system access | `../../etc/passwd`, `..%2f..%2f`, null byte injection |
| **Stack Traces** | Information leakage | Java/Python/Go/Node.js stack traces in responses |
| **5xx Errors** | Server crashes | 500, 502, 503 responses from unexpected inputs |
| **Prototype Pollution** | Object injection | `__proto__`, `constructor.prototype` |
| **SSRF** | Server-side request forgery | Internal URL references, cloud metadata endpoints |
| **Header Injection** | HTTP header manipulation | CRLF injection, host header attacks |
| **Integer Overflow** | Numeric boundary issues | `MAX_INT`, negative values, zero division |
| **Null Byte** | Null byte injection | `%00` in paths and parameters |
| **XXE** | XML external entity | Entity declarations in XML/SOAP payloads |
| **NoSQL Injection** | NoSQL query manipulation | `$gt`, `$where`, MongoDB operators |

---

## Quick Start

```bash
# Fuzz an API using its OpenAPI spec
mockarty-cli fuzz --target http://localhost:3000 --spec openapi.yaml

# Fuzz using recorded traffic
mockarty-cli fuzz --target http://localhost:3000 --har traffic.har
```

> **Warning:** Never fuzz production systems. Fuzzing sends malicious payloads that can corrupt data, crash services, or trigger security alerts. Always target staging or test environments.

---

## Usage with OpenAPI Spec

The fuzzer uses your OpenAPI/Swagger specification to understand API endpoints, parameters, and expected types, then generates intelligent mutations:

```bash
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml
```

### With Authentication

```bash
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml \
  --header "Authorization: Bearer your-token"
```

### Filter Endpoints

```bash
# Fuzz only specific paths
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml \
  --include "/api/users/*" \
  --include "/api/orders/*"

# Exclude paths
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml \
  --exclude "/api/health" \
  --exclude "/api/metrics"
```

---

## Usage with HAR File

Use recorded HTTP traffic as seed requests:

```bash
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --har traffic.har
```

The fuzzer takes each request from the HAR file, mutates parameters, headers, and body fields, then checks responses for vulnerability indicators.

### Combining Sources

```bash
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml \
  --har traffic.har
```

---

## Strategies

Control which vulnerability categories to test:

### All Strategies (Default)

```bash
mockarty-cli fuzz --target http://localhost:3000 --spec openapi.yaml --strategy all
```

### Specific Strategies

```bash
# Only SQL injection and XSS
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml \
  --strategy sqli \
  --strategy xss

# Only command injection
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml \
  --strategy cmdi
```

### Available Strategies

| Strategy | Flag | Description |
|----------|------|-------------|
| All | `all` | Run all strategies |
| SQL Injection | `sqli` | SQL injection payloads |
| XSS | `xss` | Cross-site scripting payloads |
| Command Injection | `cmdi` | OS command injection payloads |
| Path Traversal | `path` | Directory traversal payloads |
| Header Injection | `header` | HTTP header injection payloads |
| Integer Overflow | `int` | Numeric boundary payloads |
| Null Byte | `null` | Null byte injection payloads |
| NoSQL Injection | `nosql` | NoSQL query injection payloads |
| XXE | `xxe` | XML external entity payloads |
| SSRF | `ssrf` | Server-side request forgery payloads |
| Prototype Pollution | `proto` | JavaScript prototype pollution payloads |

---

## Configuration

### Threads

Control concurrency (Free: 1 thread, PRO: unlimited):

```bash
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml \
  --threads 10
```

### Duration

Set maximum fuzzing duration (Free: 2 minutes max, PRO: unlimited):

```bash
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml \
  --duration 10m
```

### Timeout per Request

```bash
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml \
  --timeout 5s
```

### Custom Headers

```bash
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml \
  --header "Authorization: Bearer token" \
  --header "X-Custom: value"
```

---

## Free vs PRO Limits

| Parameter | Free | PRO |
|-----------|:----:|:---:|
| Threads | 1 | Unlimited |
| Duration | 2 minutes | Unlimited |
| All strategies | Yes | Yes |
| All report formats | Yes | Yes |

---

## Report Formats

### JSON Report

```bash
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml \
  --report json:fuzz-results.json
```

Output includes:
- Summary (total requests, findings count by severity)
- Each finding: URL, method, parameter, payload, response status, vulnerability type, severity

### JUnit XML Report

For CI/CD systems:

```bash
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml \
  --report junit:fuzz-report.xml
```

Each finding becomes a test failure in the JUnit report, making it easy to track in CI dashboards.

### Allure Report

```bash
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml \
  --report allure:allure-results
```

### Multiple Reports

```bash
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml \
  --report json:results.json \
  --report junit:report.xml \
  --report allure:allure-results
```

---

## CI/CD Integration

### GitHub Actions

```yaml
- name: Install Mockarty CLI
  run: curl -sSL https://mockarty.ru/install.sh | sh

- name: Security Fuzzing
  run: |
    mockarty-cli fuzz \
      --target http://localhost:3000 \
      --spec openapi.yaml \
      --report junit:fuzz-report.xml \
      --report json:fuzz-results.json \
      --duration 5m

- name: Upload Fuzz Results
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: fuzz-results
    path: |
      fuzz-report.xml
      fuzz-results.json
```

### GitLab CI

```yaml
fuzz:
  script:
    - curl -sSL https://mockarty.ru/install.sh | sh
    - mockarty-cli fuzz --target $API_URL --spec openapi.yaml --report junit:fuzz-report.xml
  artifacts:
    reports:
      junit: fuzz-report.xml
```

### Exit Codes

| Code | Meaning |
|------|---------|
| `0` | No vulnerabilities found |
| `1` | Vulnerabilities found |
| `2` | Execution error |

---

## Examples

### Full Scan with All Reports

```bash
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml \
  --strategy all \
  --threads 5 \
  --duration 10m \
  --header "Authorization: Bearer test-token" \
  --report json:results.json \
  --report junit:report.xml \
  --report allure:allure-results
```

### Quick SQLi-Only Scan

```bash
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --spec openapi.yaml \
  --strategy sqli \
  --duration 2m
```

### Fuzz from Recorded Traffic

```bash
# Step 1: Record traffic with sniff (PRO)
mockarty-cli sniff --target http://localhost:3000 --output traffic.har

# Step 2: Fuzz using recorded requests
mockarty-cli fuzz \
  --target http://localhost:3000 \
  --har traffic.har \
  --strategy all
```

### Pre-Deployment Security Gate

```bash
#!/bin/bash
mockarty-cli fuzz \
  --target "$STAGING_URL" \
  --spec openapi.yaml \
  --report junit:fuzz.xml \
  --duration 5m

if [ $? -eq 1 ]; then
  echo "SECURITY: Vulnerabilities found. Blocking deployment."
  exit 1
fi

echo "SECURITY: No vulnerabilities found. Deployment approved."
```

---

<p align="center"><sub>&copy; 2026 Mockarty. All rights reserved.</sub></p>
