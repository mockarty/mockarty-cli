<p align="center"><img src="https://raw.githubusercontent.com/mockarty/mockarty-cli/main/logo.svg" width="200" alt="Mockarty CLI"></p>

# Performance Testing

The `mockarty-cli perf run` command executes JavaScript-based load tests against your APIs. Write test scripts in a k6-compatible ESM syntax, configure virtual users (VUs) and duration, and get latency percentiles, APDEX scores, and throughput metrics.

---

## Table of Contents

- [Quick Start](#quick-start)
- [Command Reference](#command-reference)
- [Script Format](#script-format)
- [Virtual Users and Duration](#virtual-users-and-duration)
- [Thresholds](#thresholds)
- [Check and Sleep](#check-and-sleep)
- [Free vs PRO Limits](#free-vs-pro-limits)
- [Report Output](#report-output)
- [CI/CD Integration](#cicd-integration)
- [Examples](#examples)

---

## Quick Start

```bash
# Create a load test script
cat > loadtest.js << 'EOF'
import http from 'mockarty/http';
import { check, sleep } from 'mockarty';

export default function() {
    let res = http.get('http://localhost:8080/api/users');
    check(res, {
        'status is 200': (r) => r.status === 200,
        'response time < 500ms': (r) => r.timings.duration < 500,
    });
    sleep(1);
}
EOF

# Run with 10 virtual users for 30 seconds
mockarty-cli perf run -f loadtest.js --vus 10 --duration 30s
```

---

## Command Reference

```bash
mockarty-cli perf run [flags]
```

### Flags

| Flag | Short | Description | Default |
|------|-------|-------------|---------|
| `--file` | `-f` | Path to the JS test script | (required) |
| `--vus` | | Number of virtual users | `1` |
| `--duration` | | Test duration | `30s` |
| `--rps` | | Maximum requests per second (0 = unlimited) | `0` |
| `--report` | | Report output (format:path) | CLI output |
| `--threshold` | | Pass/fail thresholds | none |

---

## Script Format

Test scripts use JavaScript with ESM imports. The `default` export function is executed by each virtual user in a loop for the test duration.

### Basic Script

```javascript
import http from 'mockarty/http';
import { check, sleep } from 'mockarty';

export default function() {
    let res = http.get('http://localhost:8080/api/items');
    check(res, {
        'status is 200': (r) => r.status === 200,
    });
    sleep(1);
}
```

### POST with JSON Body

```javascript
import http from 'mockarty/http';
import { check } from 'mockarty';

export default function() {
    let payload = JSON.stringify({
        name: 'Load Test Item',
        price: 9.99,
    });

    let params = {
        headers: {
            'Content-Type': 'application/json',
            'Authorization': 'Bearer test-token',
        },
    };

    let res = http.post('http://localhost:8080/api/items', payload, params);
    check(res, {
        'created': (r) => r.status === 201,
        'has id': (r) => r.json().id !== undefined,
    });
}
```

### Multiple Requests per Iteration

```javascript
import http from 'mockarty/http';
import { check, sleep, group } from 'mockarty';

export default function() {
    group('Browse', function() {
        let list = http.get('http://localhost:8080/api/items');
        check(list, { 'list ok': (r) => r.status === 200 });

        let items = list.json();
        if (items.length > 0) {
            let detail = http.get(`http://localhost:8080/api/items/${items[0].id}`);
            check(detail, { 'detail ok': (r) => r.status === 200 });
        }
    });

    sleep(1);
}
```

### HTTP Methods

```javascript
import http from 'mockarty/http';

export default function() {
    http.get(url);
    http.post(url, body, params);
    http.put(url, body, params);
    http.patch(url, body, params);
    http.del(url, params);
    http.head(url, params);
    http.options(url, params);
}
```

### Response Object

```javascript
let res = http.get(url);

res.status;              // HTTP status code (number)
res.body;                // Response body (string)
res.json();              // Parse body as JSON
res.headers;             // Response headers (object)
res.timings.duration;    // Total response time in ms
res.timings.waiting;     // Time to first byte in ms
```

---

## Virtual Users and Duration

### Virtual Users (VUs)

Each VU simulates an independent user that repeatedly executes the script function:

```bash
# 1 user (default)
mockarty-cli perf run -f loadtest.js --vus 1

# 50 concurrent users
mockarty-cli perf run -f loadtest.js --vus 50

# 200 concurrent users
mockarty-cli perf run -f loadtest.js --vus 200
```

### Duration

How long the test runs:

```bash
mockarty-cli perf run -f loadtest.js --vus 10 --duration 30s
mockarty-cli perf run -f loadtest.js --vus 10 --duration 5m
mockarty-cli perf run -f loadtest.js --vus 10 --duration 1h
```

### RPS Limiter

Cap the request rate:

```bash
# Max 100 requests per second across all VUs
mockarty-cli perf run -f loadtest.js --vus 50 --duration 60s --rps 100
```

---

## Thresholds

Define pass/fail criteria for CI/CD gates:

```bash
mockarty-cli perf run -f loadtest.js \
  --vus 20 \
  --duration 60s \
  --threshold "p(95) < 500" \
  --threshold "p(99) < 1000" \
  --threshold "error_rate < 0.01"
```

### Available Threshold Metrics

| Metric | Description |
|--------|-------------|
| `p(50)` | 50th percentile response time (ms) |
| `p(90)` | 90th percentile response time (ms) |
| `p(95)` | 95th percentile response time (ms) |
| `p(99)` | 99th percentile response time (ms) |
| `avg` | Average response time (ms) |
| `max` | Maximum response time (ms) |
| `error_rate` | Fraction of failed requests (0.0 - 1.0) |
| `rps` | Requests per second |

### Exit Codes with Thresholds

When thresholds are defined:
- Exit code `0`: All thresholds passed
- Exit code `1`: One or more thresholds failed
- Exit code `2`: Execution error

---

## Check and Sleep

### check()

Validate response properties. Failed checks count toward the error rate:

```javascript
check(res, {
    'status is 200': (r) => r.status === 200,
    'body is not empty': (r) => r.body.length > 0,
    'response time < 200ms': (r) => r.timings.duration < 200,
    'has content-type': (r) => r.headers['Content-Type'] !== undefined,
});
```

### sleep()

Pause between iterations (seconds). Simulates user think time:

```javascript
sleep(1);     // 1 second
sleep(0.5);   // 500 milliseconds
sleep(Math.random() * 3);  // Random 0-3 seconds
```

### group()

Organize requests into logical groups for reporting:

```javascript
group('Authentication', function() {
    http.post(url + '/login', credentials);
});

group('Browse Products', function() {
    http.get(url + '/products');
    http.get(url + '/products/1');
});
```

### fail()

Abort the current iteration:

```javascript
let res = http.get(url + '/setup');
if (res.status !== 200) {
    fail('Setup endpoint not available');
}
```

---

## Free vs PRO Limits

| Parameter | Free | PRO |
|-----------|:----:|:---:|
| Virtual Users | 5 | Unlimited |
| RPS | 100 | Unlimited |
| Duration | 2 minutes | Unlimited |
| All metrics | Yes | Yes |
| All report formats | Yes | Yes |
| Thresholds | Yes | Yes |

---

## Report Output

### CLI Output (Default)

```bash
mockarty-cli perf run -f loadtest.js --vus 10 --duration 30s
```

Sample output:

```
Performance Test Results
========================

Duration:    30.0s
VUs:         10
Iterations:  2,847
RPS:         94.9

Response Times:
  avg ........... 102ms
  min ........... 12ms
  max ........... 892ms
  p(50) ......... 87ms
  p(90) ......... 198ms
  p(95) ......... 312ms
  p(99) ......... 654ms

APDEX Score: 0.94 (Excellent)

Checks:
  status is 200 ......... 99.7% (2839/2847)
  response time < 500ms .. 97.2% (2768/2847)

Thresholds:
  p(95) < 500 ........... PASS (312ms)
  error_rate < 0.01 ..... PASS (0.003)
```

### JSON Report

```bash
mockarty-cli perf run -f loadtest.js --vus 10 --duration 30s --report json:perf-results.json
```

### JUnit XML Report

```bash
mockarty-cli perf run -f loadtest.js --vus 10 --duration 30s --report junit:perf-report.xml
```

Each threshold becomes a test case. Failed thresholds appear as test failures.

### HTML Report

```bash
mockarty-cli perf run -f loadtest.js --vus 10 --duration 30s --report html:perf-report.html
```

---

## CI/CD Integration

### GitHub Actions

```yaml
- name: Install Mockarty CLI
  run: curl -sSL https://mockarty.ru/install.sh | sh

- name: Performance Test
  run: |
    mockarty-cli perf run \
      -f tests/loadtest.js \
      --vus 20 \
      --duration 60s \
      --threshold "p(95) < 500" \
      --threshold "error_rate < 0.01" \
      --report junit:perf-report.xml \
      --report json:perf-results.json

- name: Upload Results
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: perf-results
    path: |
      perf-report.xml
      perf-results.json
```

### GitLab CI

```yaml
perf-test:
  script:
    - curl -sSL https://mockarty.ru/install.sh | sh
    - mockarty-cli perf run -f tests/loadtest.js --vus 20 --duration 60s --threshold "p(95) < 500" --report junit:perf-report.xml
  artifacts:
    reports:
      junit: perf-report.xml
```

### Performance Gate Script

```bash
#!/bin/bash
mockarty-cli perf run \
  -f loadtest.js \
  --vus 20 \
  --duration 60s \
  --threshold "p(95) < 500" \
  --threshold "p(99) < 1000" \
  --threshold "error_rate < 0.01" \
  --report json:perf.json

if [ $? -eq 1 ]; then
  echo "PERFORMANCE: Thresholds exceeded. Blocking deployment."
  exit 1
fi

echo "PERFORMANCE: All thresholds passed."
```

---

## Examples

### Simple GET Test

```javascript
import http from 'mockarty/http';
import { check, sleep } from 'mockarty';

export default function() {
    let res = http.get('http://localhost:8080/api/health');
    check(res, {
        'healthy': (r) => r.status === 200,
    });
    sleep(1);
}
```

### Authenticated API Load Test

```javascript
import http from 'mockarty/http';
import { check, sleep, group } from 'mockarty';

const BASE_URL = 'http://localhost:8080';
const TOKEN = 'test-bearer-token';

const headers = {
    'Authorization': `Bearer ${TOKEN}`,
    'Content-Type': 'application/json',
};

export default function() {
    group('List users', function() {
        let res = http.get(`${BASE_URL}/api/users`, { headers });
        check(res, {
            'list ok': (r) => r.status === 200,
            'has users': (r) => r.json().length > 0,
        });
    });

    group('Create user', function() {
        let body = JSON.stringify({
            name: `LoadTest User ${Date.now()}`,
            email: `test-${Date.now()}@example.com`,
        });
        let res = http.post(`${BASE_URL}/api/users`, body, { headers });
        check(res, {
            'created': (r) => r.status === 201,
        });
    });

    sleep(0.5);
}
```

### Ramp-Up Pattern

```bash
# Start light, increase load
mockarty-cli perf run -f loadtest.js --vus 5 --duration 30s
mockarty-cli perf run -f loadtest.js --vus 20 --duration 60s
mockarty-cli perf run -f loadtest.js --vus 50 --duration 120s
```

---

<p align="center"><sub>&copy; 2026 Mockarty. All rights reserved.</sub></p>
