<p align="center"><img src="https://raw.githubusercontent.com/mockarty/mockarty-cli/main/logo.svg" width="200" alt="Mockarty CLI"></p>

# Contract Testing

The `mockarty-cli contract` command validates that your API implementations, mocks, and specifications stay in sync. It catches mock drift, breaking changes, and provider violations before they reach production.

---

## Table of Contents

- [Why Contract Testing?](#why-contract-testing)
- [Quick Start](#quick-start)
- [Subcommands](#subcommands)
- [Validate](#validate)
- [Verify](#verify)
- [Drift Detection](#drift-detection)
- [Can I Deploy?](#can-i-deploy)
- [Registry](#registry)
- [Report Formats](#report-formats)
- [CI/CD Integration](#cicd-integration)
- [Examples](#examples)

---

## Why Contract Testing?

In microservices architectures, teams depend on API contracts. When contracts break silently:

- Mocks return data that the real API no longer provides
- New required fields appear without consumers being updated
- Response types change and break deserialization
- Endpoints get removed without deprecation

Contract testing catches these issues automatically.

---

## Quick Start

```bash
# Validate that mocks conform to the spec
mockarty-cli contract validate --spec openapi.yaml

# Verify that a live API matches the spec
mockarty-cli contract verify --spec openapi.yaml --target http://api.staging.com

# Detect drift between spec and live API
mockarty-cli contract drift --target http://api.staging.com

# Check deployment readiness
mockarty-cli contract can-i-deploy --participant user-service
```

---

## Subcommands

| Subcommand | Description |
|------------|-------------|
| `contract validate` | Validate mock responses against an OpenAPI spec |
| `contract verify` | Verify a live API endpoint matches the spec |
| `contract drift` | Detect changes between spec versions or spec and live API |
| `contract can-i-deploy` | Check if a service version is safe to deploy |
| `contract registry list` | List registered contracts in the registry |

---

## Validate

Validates that your Mockarty mock responses conform to an OpenAPI specification.

### Basic Usage

```bash
mockarty-cli contract validate --spec openapi.yaml
```

### What It Checks

- Required fields are present in mock responses
- Field types match the schema (string, integer, array, object, boolean)
- Enum values are valid
- String patterns and format constraints (email, UUID, date-time)
- Min/max length and numeric bounds
- Nested object structure
- Array item schemas

### With Mock Files

```bash
mockarty-cli contract validate --spec openapi.yaml --mocks mocks/
```

### With Server Mocks

```bash
mockarty-cli contract validate --spec openapi.yaml --server http://localhost:5770
```

### Filter by Tags

```bash
mockarty-cli contract validate --spec openapi.yaml --tags users,orders
```

### Template-Aware Validation

Mockarty template expressions (`$.fake.Email`, `$.req.userId`, etc.) are detected and skipped for type validation. Only structural checks are performed on templated payloads.

### Output

```
Contract Validation: openapi.yaml
==================================

Endpoint: GET /api/users/{id}
  Mock: get-user-by-id
    PASS  Required field 'id' present
    PASS  Required field 'name' present
    PASS  Required field 'email' present
    PASS  Field 'id' type matches (string)
    WARN  Field 'email' uses template ($.fake.Email) - type check skipped

Endpoint: POST /api/users
  Mock: create-user
    PASS  Required field 'id' present
    FAIL  Missing required field 'created_at'
    PASS  Field 'name' type matches (string)

Results: 6 passed, 1 failed, 1 warning
```

---

## Verify

Verifies that a live API endpoint matches the OpenAPI specification by making real requests.

### Basic Usage

```bash
mockarty-cli contract verify --spec openapi.yaml --target http://api.staging.com
```

### What It Checks

- Endpoint exists and responds
- Response status codes match spec
- Response body structure matches schema
- Required fields are present
- Field types are correct
- Headers match spec declarations

### With Authentication

```bash
mockarty-cli contract verify \
  --spec openapi.yaml \
  --target http://api.staging.com \
  --header "Authorization: Bearer token"
```

### With Sample Data

```bash
mockarty-cli contract verify \
  --spec openapi.yaml \
  --target http://api.staging.com \
  --data samples.json
```

### Filter Endpoints

```bash
mockarty-cli contract verify \
  --spec openapi.yaml \
  --target http://api.staging.com \
  --include "/api/users/*" \
  --exclude "/api/internal/*"
```

---

## Drift Detection

Detects when a live API has drifted from its specification -- new endpoints, removed endpoints, changed response schemas, etc.

### Basic Usage

```bash
mockarty-cli contract drift --target http://api.staging.com
```

### Between Spec Versions

```bash
mockarty-cli contract drift --spec openapi-v1.yaml --spec-new openapi-v2.yaml
```

### Against Live API

```bash
mockarty-cli contract drift \
  --spec openapi.yaml \
  --target http://api.staging.com
```

### What It Detects

- New endpoints not in the spec
- Removed endpoints still in the spec
- Changed response schemas (new fields, removed fields, type changes)
- Changed request parameter requirements
- Modified authentication requirements
- Status code changes

### Output

```
Drift Detection Report
======================

ADDED endpoints (not in spec):
  GET /api/v2/users/search

REMOVED endpoints (in spec but not responding):
  DELETE /api/users/{id}/avatar

CHANGED endpoints:
  GET /api/users/{id}
    + New field: 'last_login' (string, optional)
    - Removed field: 'legacy_id'
    ~ Changed type: 'age' (string -> integer)

Summary: 1 added, 1 removed, 3 changes
```

---

## Can I Deploy?

Checks whether a service version is compatible with all its consumers and can be safely deployed.

### Basic Usage

```bash
mockarty-cli contract can-i-deploy --participant user-service
```

### With Specific Version

```bash
mockarty-cli contract can-i-deploy --participant user-service --version 2.3.0
```

### With Environment

```bash
mockarty-cli contract can-i-deploy \
  --participant user-service \
  --version 2.3.0 \
  --to production
```

### How It Works

1. Looks up the participant's contract in the registry
2. Finds all consumers that depend on this contract
3. Verifies the new version is compatible with all consumer expectations
4. Returns pass/fail with details

### Output

```
Can I Deploy? user-service@2.3.0 -> production
================================================

Consumer: order-service@1.5.0
  Contract: GET /api/users/{id} .... PASS
  Contract: POST /api/users ........ PASS

Consumer: notification-service@3.1.0
  Contract: GET /api/users/{id} .... PASS

Result: YES, user-service@2.3.0 can be deployed to production.
All 3 contracts verified successfully.
```

### Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Safe to deploy |
| `1` | Not safe to deploy (contract violations) |
| `2` | Error (registry unavailable, participant not found, etc.) |

---

## Registry

The contract registry stores versioned contracts for services.

### List Contracts

```bash
mockarty-cli contract registry list
```

### Filter by Participant

```bash
mockarty-cli contract registry list --participant user-service
```

### Output

```
Contract Registry
=================

user-service
  v2.3.0  2026-03-20  3 consumers
  v2.2.0  2026-03-15  3 consumers
  v2.1.0  2026-03-01  2 consumers

order-service
  v1.5.0  2026-03-18  1 consumer
  v1.4.0  2026-03-10  1 consumer
```

---

## Report Formats

### JUnit XML

```bash
mockarty-cli contract validate --spec openapi.yaml --report junit:contract-report.xml
```

### JSON

```bash
mockarty-cli contract verify --spec openapi.yaml --target http://api.com --report json:results.json
```

### Allure

```bash
mockarty-cli contract validate --spec openapi.yaml --report allure:allure-results
```

---

## CI/CD Integration

### GitHub Actions -- Full Contract Pipeline

```yaml
name: Contract Testing

on: [push, pull_request]

jobs:
  contract-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Mockarty CLI
        run: curl -sSL https://mockarty.ru/install.sh | sh

      - name: Validate Mocks
        run: |
          mockarty-cli contract validate \
            --spec openapi.yaml \
            --mocks mocks/ \
            --report junit:contract-validate.xml

      - name: Verify Staging API
        run: |
          mockarty-cli contract verify \
            --spec openapi.yaml \
            --target ${{ secrets.STAGING_URL }} \
            --header "Authorization: Bearer ${{ secrets.STAGING_TOKEN }}" \
            --report junit:contract-verify.xml

      - name: Drift Detection
        run: |
          mockarty-cli contract drift \
            --spec openapi.yaml \
            --target ${{ secrets.STAGING_URL }} \
            --report json:drift-report.json

      - name: Can I Deploy?
        run: |
          mockarty-cli contract can-i-deploy \
            --participant ${{ github.event.repository.name }} \
            --version ${{ github.sha }}

      - name: Upload Results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: contract-results
          path: |
            contract-validate.xml
            contract-verify.xml
            drift-report.json
```

### GitLab CI

```yaml
contract-test:
  script:
    - curl -sSL https://mockarty.ru/install.sh | sh
    - mockarty-cli contract validate --spec openapi.yaml --report junit:contract.xml
    - mockarty-cli contract verify --spec openapi.yaml --target $STAGING_URL --report junit:verify.xml
    - mockarty-cli contract can-i-deploy --participant $CI_PROJECT_NAME --version $CI_COMMIT_SHA
  artifacts:
    reports:
      junit:
        - contract.xml
        - verify.xml
```

### Pre-Deployment Gate

```bash
#!/bin/bash
set -e

echo "=== Validating mocks against spec ==="
mockarty-cli contract validate --spec openapi.yaml --mocks mocks/

echo "=== Verifying staging API ==="
mockarty-cli contract verify --spec openapi.yaml --target "$STAGING_URL"

echo "=== Checking deployment compatibility ==="
mockarty-cli contract can-i-deploy --participant "$SERVICE_NAME" --version "$VERSION" --to production

echo "CONTRACT: All checks passed. Safe to deploy."
```

---

## Examples

### Validate and Verify in One Script

```bash
#!/bin/bash

# Validate mocks match the spec
mockarty-cli contract validate --spec openapi.yaml --mocks mocks/
if [ $? -ne 0 ]; then
  echo "Mock validation failed. Update mocks to match the spec."
  exit 1
fi

# Verify live API matches the spec
mockarty-cli contract verify \
  --spec openapi.yaml \
  --target http://localhost:8080 \
  --report junit:contract-report.xml
if [ $? -ne 0 ]; then
  echo "API verification failed. API does not match the spec."
  exit 1
fi

echo "All contract checks passed."
```

### Monitor Drift Over Time

```bash
# Run daily in CI to detect gradual API drift
mockarty-cli contract drift \
  --spec openapi.yaml \
  --target http://staging.example.com \
  --report json:drift-$(date +%Y%m%d).json
```

### Multi-Service Contract Check

```bash
#!/bin/bash
SERVICES=("user-service" "order-service" "payment-service")

for svc in "${SERVICES[@]}"; do
  echo "=== Checking $svc ==="
  mockarty-cli contract can-i-deploy --participant "$svc" --to production
  if [ $? -ne 0 ]; then
    echo "BLOCKED: $svc cannot be deployed."
    exit 1
  fi
done

echo "All services are compatible. Deploy approved."
```

---

<p align="center"><sub>&copy; 2026 Mockarty. All rights reserved.</sub></p>
