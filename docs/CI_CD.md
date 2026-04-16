<p align="center"><img src="https://raw.githubusercontent.com/mockarty/mockarty-cli/main/logo.svg" width="200" alt="Mockarty CLI"></p>

# CI/CD Integration

Mockarty CLI is designed for CI/CD pipelines. This guide covers complete workflow examples for GitHub Actions, GitLab CI, and Jenkins, including mock servers, API testing, security fuzzing, performance gates, and contract testing.

---

## Table of Contents

- [Quick Reference](#quick-reference)
- [GitHub Actions](#github-actions)
- [GitLab CI](#gitlab-ci)
- [Jenkins Pipeline](#jenkins-pipeline)
- [Generic CI/CD Pattern](#generic-cicd-pattern)
- [Using with Docker](#using-with-docker)
- [Mock Server in CI](#mock-server-in-ci)
- [Report Artifacts](#report-artifacts)
- [Exit Codes](#exit-codes)
- [Environment Variables](#environment-variables)
- [Contract Testing in CI](#contract-testing-in-ci)
- [Fuzzing in CI](#fuzzing-in-ci)
- [Performance Gates in CI](#performance-gates-in-ci)

---

## Quick Reference

```bash
# Install
curl -sSL https://mockarty.ru/install.sh | sh

# Start mock server in background
mockarty-cli serve -f mocks/ --port 8080 &

# Wait for readiness
mockarty-cli wait --server http://localhost:8080

# Run tests
mockarty-cli run -f tests/ --reporter junit:report.xml

# Security fuzz
mockarty-cli fuzz --target http://localhost:8080 --spec openapi.yaml --report junit:fuzz.xml

# Performance test
mockarty-cli perf run -f loadtest.js --vus 20 --duration 60s --threshold "p(95) < 500" --report junit:perf.xml

# Contract validation
mockarty-cli contract validate --spec openapi.yaml --report junit:contract.xml
```

**Exit codes:** `0` = pass, `1` = fail, `2` = error

---

## GitHub Actions

### Complete Workflow

```yaml
name: API Testing

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  api-tests:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Install Mockarty CLI
        run: curl -sSL https://mockarty.ru/install.sh | sh

      # Start your application
      - name: Start Application
        run: |
          docker compose up -d
          sleep 5

      # --- Mock Server ---
      - name: Start Mock Server (for external dependencies)
        run: |
          mockarty-cli serve -f mocks/ --port 9090 &
          mockarty-cli wait --server http://localhost:9090

      # --- API Tests ---
      - name: Run API Tests
        run: |
          mockarty-cli run -f tests/ \
            --reporter cli \
            --reporter junit:test-results/api-tests.xml \
            --reporter html:test-results/api-tests.html

      # --- Contract Testing ---
      - name: Contract Validation
        run: |
          mockarty-cli contract validate \
            --spec openapi.yaml \
            --mocks mocks/ \
            --report junit:test-results/contract.xml

      # --- Security Fuzzing ---
      - name: Security Fuzzing
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        run: |
          mockarty-cli fuzz \
            --target http://localhost:8080 \
            --spec openapi.yaml \
            --duration 5m \
            --report junit:test-results/fuzz.xml \
            --report json:test-results/fuzz.json

      # --- Performance Testing ---
      - name: Performance Test
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        run: |
          mockarty-cli perf run \
            -f tests/loadtest.js \
            --vus 20 \
            --duration 60s \
            --threshold "p(95) < 500" \
            --threshold "error_rate < 0.01" \
            --report junit:test-results/perf.xml

      # --- Upload Artifacts ---
      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: test-results/

      # --- JUnit Report ---
      - name: Publish JUnit Results
        if: always()
        uses: mikepenz/action-junit-report@v4
        with:
          report_paths: test-results/*.xml
```

### Minimal Workflow (Tests Only)

```yaml
name: API Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Mockarty CLI
        run: curl -sSL https://mockarty.ru/install.sh | sh

      - name: Start Mock Server
        run: |
          mockarty-cli serve -f mocks/ --port 8080 &
          mockarty-cli wait --server http://localhost:8080

      - name: Run Tests
        run: mockarty-cli run -f tests/ --reporter junit:report.xml

      - name: Upload Report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: report.xml
```

---

## GitLab CI

### Complete Pipeline

```yaml
stages:
  - test
  - security
  - performance
  - contract

variables:
  MOCKARTY_PORT: "8080"

.install_mockarty: &install_mockarty
  before_script:
    - curl -sSL https://mockarty.ru/install.sh | sh

api-tests:
  stage: test
  <<: *install_mockarty
  script:
    - mockarty-cli serve -f mocks/ --port $MOCKARTY_PORT &
    - mockarty-cli wait --server http://localhost:$MOCKARTY_PORT
    - mockarty-cli run -f tests/ --reporter junit:report.xml --reporter html:report.html
  artifacts:
    reports:
      junit: report.xml
    paths:
      - report.html
    when: always

security-fuzz:
  stage: security
  <<: *install_mockarty
  script:
    - mockarty-cli fuzz --target $STAGING_URL --spec openapi.yaml --duration 5m --report junit:fuzz.xml --report json:fuzz.json
  artifacts:
    reports:
      junit: fuzz.xml
    paths:
      - fuzz.json
    when: always
  only:
    - main

performance:
  stage: performance
  <<: *install_mockarty
  script:
    - mockarty-cli perf run -f tests/loadtest.js --vus 20 --duration 60s --threshold "p(95) < 500" --report junit:perf.xml
  artifacts:
    reports:
      junit: perf.xml
    when: always
  only:
    - main

contract:
  stage: contract
  <<: *install_mockarty
  script:
    - mockarty-cli contract validate --spec openapi.yaml --mocks mocks/ --report junit:contract-validate.xml
    - mockarty-cli contract verify --spec openapi.yaml --target $STAGING_URL --report junit:contract-verify.xml
    - mockarty-cli contract can-i-deploy --participant $CI_PROJECT_NAME --version $CI_COMMIT_SHA
  artifacts:
    reports:
      junit:
        - contract-validate.xml
        - contract-verify.xml
    when: always
```

---

## Jenkins Pipeline

### Declarative Pipeline

```groovy
pipeline {
    agent any

    environment {
        MOCKARTY_PORT = '8080'
    }

    stages {
        stage('Install') {
            steps {
                sh 'curl -sSL https://mockarty.ru/install.sh | sh'
            }
        }

        stage('Start Mock Server') {
            steps {
                sh '''
                    mockarty-cli serve -f mocks/ --port ${MOCKARTY_PORT} &
                    mockarty-cli wait --server http://localhost:${MOCKARTY_PORT}
                '''
            }
        }

        stage('API Tests') {
            steps {
                sh '''
                    mockarty-cli run -f tests/ \
                        --reporter junit:test-results/api-tests.xml \
                        --reporter html:test-results/api-tests.html
                '''
            }
            post {
                always {
                    junit 'test-results/api-tests.xml'
                    archiveArtifacts artifacts: 'test-results/api-tests.html', allowEmptyArchive: true
                }
            }
        }

        stage('Contract Testing') {
            steps {
                sh '''
                    mockarty-cli contract validate \
                        --spec openapi.yaml \
                        --mocks mocks/ \
                        --report junit:test-results/contract.xml
                '''
            }
            post {
                always {
                    junit 'test-results/contract.xml'
                }
            }
        }

        stage('Security Fuzzing') {
            when { branch 'main' }
            steps {
                sh '''
                    mockarty-cli fuzz \
                        --target http://localhost:${MOCKARTY_PORT} \
                        --spec openapi.yaml \
                        --duration 5m \
                        --report junit:test-results/fuzz.xml
                '''
            }
            post {
                always {
                    junit 'test-results/fuzz.xml'
                }
            }
        }

        stage('Performance Testing') {
            when { branch 'main' }
            steps {
                sh '''
                    mockarty-cli perf run \
                        -f tests/loadtest.js \
                        --vus 20 \
                        --duration 60s \
                        --threshold "p(95) < 500" \
                        --report junit:test-results/perf.xml
                '''
            }
            post {
                always {
                    junit 'test-results/perf.xml'
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'test-results/**', allowEmptyArchive: true
        }
    }
}
```

---

## Generic CI/CD Pattern

For any CI/CD system, follow this pattern:

```bash
#!/bin/bash
set -e

# 1. Install
curl -sSL https://mockarty.ru/install.sh | sh

# 2. Start mock server (for external dependency mocking)
mockarty-cli serve -f mocks/ --port 9090 &
MOCK_PID=$!
mockarty-cli wait --server http://localhost:9090

# 3. Start your application
# (your app start command here)

# 4. Run API tests
mockarty-cli run -f tests/ \
  --reporter cli \
  --reporter junit:results/api-tests.xml \
  --reporter html:results/api-tests.html
TEST_EXIT=$?

# 5. Contract validation
mockarty-cli contract validate --spec openapi.yaml --report junit:results/contract.xml
CONTRACT_EXIT=$?

# 6. Security fuzzing (optional, on main branch)
mockarty-cli fuzz \
  --target http://localhost:8080 \
  --spec openapi.yaml \
  --report junit:results/fuzz.xml
FUZZ_EXIT=$?

# 7. Performance testing (optional, on main branch)
mockarty-cli perf run \
  -f tests/loadtest.js \
  --vus 20 \
  --duration 60s \
  --threshold "p(95) < 500" \
  --report junit:results/perf.xml
PERF_EXIT=$?

# 8. Cleanup
kill $MOCK_PID 2>/dev/null

# 9. Report results
if [ $TEST_EXIT -ne 0 ] || [ $CONTRACT_EXIT -ne 0 ]; then
  echo "FAILED: Tests or contracts failed."
  exit 1
fi

echo "PASSED: All checks completed."
```

---

## Using with Docker

### Docker-Based CI

```yaml
# GitHub Actions example with Docker
- name: Run Mockarty in Docker
  run: |
    # Start mock server
    docker run -d --name mockarty-server \
      -v $(pwd)/mocks:/mocks:ro \
      -p 8080:8080 \
      mockarty/cli serve -f /mocks --port 8080

    # Wait for readiness
    docker run --rm --network host mockarty/cli wait --server http://localhost:8080

    # Run tests
    docker run --rm --network host \
      -v $(pwd)/tests:/tests:ro \
      -v $(pwd)/results:/results \
      mockarty/cli run -f /tests --reporter junit:/results/report.xml

    # Cleanup
    docker rm -f mockarty-server
```

### Docker Compose for Testing

```yaml
# docker-compose.test.yml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "8080:8080"

  mock-server:
    image: mockarty/cli
    command: serve -f /mocks --port 9090
    volumes:
      - ./mocks:/mocks:ro
    ports:
      - "9090:9090"

  tests:
    image: mockarty/cli
    depends_on:
      - app
      - mock-server
    command: >
      sh -c "
        mockarty-cli wait --server http://app:8080 &&
        mockarty-cli run -f /tests --reporter junit:/results/report.xml
      "
    volumes:
      - ./tests:/tests:ro
      - ./results:/results
```

Run:

```bash
docker compose -f docker-compose.test.yml up --abort-on-container-exit --exit-code-from tests
```

---

## Mock Server in CI

A common pattern is starting a mock server for external dependencies, then running your application and tests against it.

### Pattern: serve + wait + run

```bash
# Start mock server in background
mockarty-cli serve -f mocks/ --port 9090 &

# Wait until it's ready
mockarty-cli wait --server http://localhost:9090

# Start your application (configured to call localhost:9090 for external APIs)
MY_APP_EXTERNAL_URL=http://localhost:9090 ./my-app &

# Wait for your app
mockarty-cli wait --server http://localhost:8080

# Run tests against your app
mockarty-cli run -f tests/ --reporter junit:report.xml

# Clean up
kill %1 %2
```

### The `wait` Command

`mockarty-cli wait` polls a server until it responds with a healthy status:

```bash
# Default (polls /health, 30s timeout)
mockarty-cli wait --server http://localhost:8080

# Custom timeout
mockarty-cli wait --server http://localhost:8080 --timeout 60s

# Custom endpoint
mockarty-cli wait --server http://localhost:8080 --path /api/ready
```

---

## Report Artifacts

### JUnit XML -- for CI Parsers

Most CI/CD systems can parse JUnit XML to display test results in their UI:

- **GitHub Actions**: Use `mikepenz/action-junit-report` or `dorny/test-reporter`
- **GitLab CI**: Use `artifacts.reports.junit` in `.gitlab-ci.yml`
- **Jenkins**: Use `junit` step in pipeline

```bash
mockarty-cli run -f tests/ --reporter junit:report.xml
```

### HTML -- for Human Review

Standalone HTML report viewable in a browser:

```bash
mockarty-cli run -f tests/ --reporter html:report.html
```

Upload as an artifact for team review.

### Allure -- for Dashboards

For teams using Allure reporting:

```bash
mockarty-cli run -f tests/ --reporter allure:allure-results
```

Then generate the Allure report:

```bash
allure generate allure-results -o allure-report
allure open allure-report
```

### JSON -- for Custom Processing

```bash
mockarty-cli run -f tests/ --reporter json:results.json
```

Parse with `jq` or your own tools for custom dashboards, Slack notifications, etc.

### Recommended Combination

```bash
mockarty-cli run -f tests/ \
  --reporter cli \
  --reporter junit:report.xml \
  --reporter html:report.html
```

- `cli` for immediate feedback in the CI log
- `junit` for CI system integration
- `html` for artifact download and review

---

## Exit Codes

All Mockarty CLI commands use consistent exit codes:

| Code | Meaning |
|------|---------|
| `0` | Success (all tests passed, no vulnerabilities, thresholds met) |
| `1` | Failure (test failures, vulnerabilities found, thresholds exceeded) |
| `2` | Error (file not found, parse error, network error, invalid arguments) |

### Using Exit Codes in CI

```bash
# Fail the pipeline on test failure
mockarty-cli run -f tests/ --reporter junit:report.xml || exit 1

# Continue pipeline but record failure
mockarty-cli fuzz --target http://localhost:8080 --spec openapi.yaml --report junit:fuzz.xml || true

# Custom handling
mockarty-cli perf run -f loadtest.js --vus 20 --duration 60s --threshold "p(95) < 500"
PERF_EXIT=$?
if [ $PERF_EXIT -eq 1 ]; then
  echo "WARNING: Performance thresholds exceeded"
  # Send Slack notification, etc.
fi
if [ $PERF_EXIT -eq 2 ]; then
  echo "ERROR: Performance test failed to execute"
  exit 2
fi
```

---

## Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `MOCKARTY_SERVER` | Default server URL | `http://mockarty.internal:5770` |
| `MOCKARTY_TOKEN` | API token | `mk_abc123` |
| `MOCKARTY_LICENSE_KEY` | PRO license key | `eyJ...` |
| `MOCKARTY_NAMESPACE` | Default namespace | `staging` |
| `NO_COLOR` | Disable colored output | `1` |

### Using in CI

```yaml
# GitHub Actions
env:
  MOCKARTY_SERVER: ${{ secrets.MOCKARTY_SERVER }}
  MOCKARTY_TOKEN: ${{ secrets.MOCKARTY_TOKEN }}
  MOCKARTY_LICENSE_KEY: ${{ secrets.MOCKARTY_LICENSE_KEY }}
```

```yaml
# GitLab CI
variables:
  MOCKARTY_SERVER: $MOCKARTY_SERVER
  MOCKARTY_TOKEN: $MOCKARTY_TOKEN
```

---

## Contract Testing in CI

Run contract checks on every PR:

```yaml
# GitHub Actions
- name: Contract Validation
  run: |
    mockarty-cli contract validate --spec openapi.yaml --mocks mocks/ --report junit:contract.xml
    mockarty-cli contract can-i-deploy --participant ${{ github.event.repository.name }} --version ${{ github.sha }}
```

Run verification on the staging environment after deployment:

```yaml
- name: Post-Deploy Contract Verification
  run: |
    mockarty-cli contract verify --spec openapi.yaml --target $STAGING_URL --report junit:verify.xml
    mockarty-cli contract drift --spec openapi.yaml --target $STAGING_URL --report json:drift.json
```

---

## Fuzzing in CI

Run fuzzing on main branch merges:

```yaml
- name: Security Fuzzing
  if: github.ref == 'refs/heads/main'
  run: |
    mockarty-cli fuzz \
      --target http://localhost:8080 \
      --spec openapi.yaml \
      --duration 5m \
      --report junit:fuzz.xml \
      --report json:fuzz.json

- name: Check Fuzz Results
  if: always() && github.ref == 'refs/heads/main'
  run: |
    if [ -f fuzz.json ]; then
      FINDINGS=$(cat fuzz.json | python3 -c "import sys,json; print(json.load(sys.stdin).get('summary',{}).get('total_findings',0))")
      echo "Fuzzing found $FINDINGS issues"
    fi
```

---

## Performance Gates in CI

Block deployments when performance degrades:

```yaml
- name: Performance Gate
  run: |
    mockarty-cli perf run \
      -f tests/loadtest.js \
      --vus 20 \
      --duration 60s \
      --threshold "p(95) < 500" \
      --threshold "p(99) < 1000" \
      --threshold "error_rate < 0.01" \
      --report junit:perf.xml

- name: Performance Report
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: perf-report
    path: perf.xml
```

### Baseline Comparison Pattern

```bash
#!/bin/bash
# Run perf test and compare against baseline
mockarty-cli perf run \
  -f tests/loadtest.js \
  --vus 20 \
  --duration 60s \
  --report json:perf-current.json

# Extract p95 from current run
P95=$(cat perf-current.json | python3 -c "import sys,json; print(json.load(sys.stdin)['percentiles']['p95'])")
echo "Current p95: ${P95}ms"

# Compare against baseline (e.g., 500ms)
if [ $(echo "$P95 > 500" | bc -l) -eq 1 ]; then
  echo "PERFORMANCE REGRESSION: p95 is ${P95}ms (threshold: 500ms)"
  exit 1
fi

echo "Performance OK: p95 is ${P95}ms"
```

---

<p align="center"><sub>&copy; 2026 Mockarty. All rights reserved.</sub></p>
