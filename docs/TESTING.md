<p align="center"><img src="https://raw.githubusercontent.com/mockarty/mockarty-cli/main/logo.svg" width="200" alt="Mockarty CLI"></p>

# API Testing

The `mockarty-cli run` command executes API test collections against any HTTP endpoint. It supports Mockarty's native collection format, Postman v2.1 collections (auto-detected), and HAR files. Test results can be output in 5 report formats simultaneously.

---

## Table of Contents

- [Quick Start](#quick-start)
- [Running Test Collections](#running-test-collections)
- [Mockarty Collection Format](#mockarty-collection-format)
- [Postman v2.1 Support](#postman-v21-support)
- [HAR-Based Testing](#har-based-testing)
- [Test Scripts](#test-scripts)
- [Variables and Environments](#variables-and-environments)
- [Reporters](#reporters)
- [Request Chaining](#request-chaining)
- [Exit Codes](#exit-codes)
- [Examples](#examples)

---

## Quick Start

```bash
# Create a simple test collection
cat > tests.json << 'EOF'
{
  "info": { "name": "Quick Smoke Test" },
  "variables": { "base_url": "http://localhost:8080" },
  "requests": [
    {
      "name": "Health Check",
      "method": "GET",
      "url": "{{base_url}}/health",
      "tests": "pm.test('is healthy', function() { pm.expect(pm.response.statusCode).to.equal(200); });"
    }
  ]
}
EOF

# Run it
mockarty-cli run -f tests.json
```

---

## Running Test Collections

### From a Single File

```bash
mockarty-cli run -f collection.json
```

### From a Directory

```bash
mockarty-cli run -f tests/
```

All `.json` files in the directory are executed as collections.

### From a HAR File

```bash
mockarty-cli run --har traffic.har
```

### From Multiple Sources

```bash
mockarty-cli run -f smoke-tests.json -f regression-tests.json
```

### With a Specific Reporter

```bash
mockarty-cli run -f tests/ --reporter junit:report.xml
```

### With Multiple Reporters

```bash
mockarty-cli run -f tests/ \
  --reporter cli \
  --reporter json:results.json \
  --reporter junit:report.xml \
  --reporter html:report.html \
  --reporter allure:allure-results
```

---

## Mockarty Collection Format

A Mockarty collection is a JSON file with the following structure:

```json
{
  "info": {
    "name": "My API Tests",
    "description": "Tests for the User API"
  },
  "variables": {
    "base_url": "http://localhost:8080",
    "api_key": "test-key-123"
  },
  "requests": [
    {
      "name": "Create User",
      "method": "POST",
      "url": "{{base_url}}/api/users",
      "headers": {
        "Content-Type": "application/json",
        "X-API-Key": "{{api_key}}"
      },
      "body": "{\"name\": \"John Doe\", \"email\": \"john@example.com\"}",
      "tests": "pm.test('created', function() { pm.expect(pm.response.statusCode).to.equal(201); }); pm.variables.set('user_id', pm.response.json().id);"
    },
    {
      "name": "Get User",
      "method": "GET",
      "url": "{{base_url}}/api/users/{{user_id}}",
      "headers": {
        "X-API-Key": "{{api_key}}"
      },
      "tests": "pm.test('found', function() { pm.expect(pm.response.statusCode).to.equal(200); pm.expect(pm.response.json().name).to.equal('John Doe'); });"
    },
    {
      "name": "Delete User",
      "method": "DELETE",
      "url": "{{base_url}}/api/users/{{user_id}}",
      "headers": {
        "X-API-Key": "{{api_key}}"
      },
      "tests": "pm.test('deleted', function() { pm.expect(pm.response.statusCode).to.equal(204); });"
    }
  ]
}
```

### Request Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Test name (displayed in reports) |
| `method` | string | HTTP method (GET, POST, PUT, PATCH, DELETE, etc.) |
| `url` | string | Request URL (supports `{{variable}}` interpolation) |
| `headers` | object | Request headers (supports `{{variable}}` interpolation) |
| `body` | string | Request body (supports `{{variable}}` interpolation) |
| `tests` | string | JavaScript test script |

---

## Postman v2.1 Support

Mockarty auto-detects Postman v2.1 collection format. Export your Postman collection and run it directly:

```bash
mockarty-cli run -f postman-collection.json
```

### Supported Postman Features

- Collection info and description
- Requests with method, URL, headers, body
- Pre-request scripts (limited)
- Test scripts with `pm.*` API
- Variables (collection and environment)
- Nested folders (flattened for execution)
- URL parameters and path variables

### With Postman Environment File

```bash
mockarty-cli run -f collection.json --env environment.json
```

---

## HAR-Based Testing

Run tests from an HTTP Archive (HAR) file:

```bash
mockarty-cli run --har traffic.har
```

Each HAR entry becomes a test case. The test verifies that the response status code matches the recorded status code.

### With Custom Assertions

```bash
mockarty-cli run --har traffic.har --assert-status
```

---

## Test Scripts

Test scripts use a JavaScript API compatible with Postman's `pm.*` object.

### pm.test()

Define a test assertion:

```javascript
pm.test('Status is 200', function() {
    pm.expect(pm.response.statusCode).to.equal(200);
});
```

### pm.expect()

Chai-style assertions:

```javascript
// Status code
pm.expect(pm.response.statusCode).to.equal(200);

// Response body
pm.expect(pm.response.json().name).to.equal('John');
pm.expect(pm.response.json().items).to.have.length(3);
pm.expect(pm.response.json().active).to.be.true;

// String assertions
pm.expect(pm.response.json().email).to.contain('@');
pm.expect(pm.response.json().id).to.not.be.empty;

// Type assertions
pm.expect(pm.response.json().count).to.be.a('number');
pm.expect(pm.response.json().tags).to.be.an('array');
```

### pm.response

Access the response:

```javascript
// Status code
pm.response.statusCode    // 200

// Response body as JSON
pm.response.json()        // parsed JSON object

// Response body as text
pm.response.text()        // raw string

// Response headers
pm.response.headers       // header object

// Response time
pm.response.responseTime  // milliseconds
```

### pm.variables

Manage variables across requests:

```javascript
// Set a variable (available to subsequent requests)
pm.variables.set('token', pm.response.json().token);
pm.variables.set('user_id', pm.response.json().id);

// Get a variable
pm.variables.get('token');
```

### Multiple Tests per Request

```javascript
pm.test('Status OK', function() {
    pm.expect(pm.response.statusCode).to.equal(200);
});

pm.test('Has required fields', function() {
    var json = pm.response.json();
    pm.expect(json.id).to.not.be.undefined;
    pm.expect(json.name).to.not.be.empty;
    pm.expect(json.email).to.contain('@');
});

pm.test('Response time OK', function() {
    pm.expect(pm.response.responseTime).to.be.below(500);
});
```

---

## Variables and Environments

### Collection Variables

Defined in the `variables` field of the collection:

```json
{
  "variables": {
    "base_url": "http://localhost:8080",
    "api_version": "v1"
  }
}
```

Used in URLs, headers, and body with `{{variable_name}}` syntax:

```json
{
  "url": "{{base_url}}/api/{{api_version}}/users"
}
```

### Runtime Variables

Set during test execution and available to subsequent requests:

```javascript
pm.variables.set('token', pm.response.json().token);
```

### Environment Variables (CLI)

Override variables from the command line:

```bash
mockarty-cli run -f tests.json --var base_url=http://staging.example.com --var api_key=staging-key
```

### Variable Precedence

1. CLI `--var` overrides (highest)
2. Runtime `pm.variables.set()` values
3. Environment file values
4. Collection `variables` values (lowest)

---

## Reporters

### CLI Reporter

Human-readable colored output in the terminal (default):

```bash
mockarty-cli run -f tests.json --reporter cli
```

Output:

```
My API Tests
  Create User .............. PASS (142ms)
  Get User ................. PASS (38ms)
  Delete User .............. PASS (25ms)

Results: 3 passed, 0 failed (205ms total)
```

### JSON Reporter

Machine-readable JSON output:

```bash
mockarty-cli run -f tests.json --reporter json:results.json
```

### JUnit XML Reporter

For CI/CD systems that parse JUnit XML (GitHub Actions, GitLab CI, Jenkins, etc.):

```bash
mockarty-cli run -f tests.json --reporter junit:report.xml
```

### Allure Reporter

For Allure dashboards:

```bash
mockarty-cli run -f tests.json --reporter allure:allure-results
```

This creates an `allure-results` directory with test results. Generate the report with:

```bash
allure serve allure-results
```

### HTML Reporter

Standalone HTML report with the Mockarty logo:

```bash
mockarty-cli run -f tests.json --reporter html:report.html
```

### Using Multiple Reporters

All 5 reporters can be used simultaneously:

```bash
mockarty-cli run -f tests.json \
  --reporter cli \
  --reporter json:results.json \
  --reporter junit:report.xml \
  --reporter html:report.html \
  --reporter allure:allure-results
```

---

## Request Chaining

Variables set in one request are available in all subsequent requests:

```json
{
  "info": { "name": "Order Flow" },
  "variables": { "base_url": "http://localhost:8080" },
  "requests": [
    {
      "name": "Login",
      "method": "POST",
      "url": "{{base_url}}/auth/login",
      "body": "{\"username\": \"admin\", \"password\": \"secret\"}",
      "tests": "pm.test('logged in', function() { pm.expect(pm.response.statusCode).to.equal(200); }); pm.variables.set('token', pm.response.json().token);"
    },
    {
      "name": "Create Order",
      "method": "POST",
      "url": "{{base_url}}/api/orders",
      "headers": { "Authorization": "Bearer {{token}}" },
      "body": "{\"item\": \"Widget\", \"quantity\": 3}",
      "tests": "pm.test('created', function() { pm.expect(pm.response.statusCode).to.equal(201); }); pm.variables.set('order_id', pm.response.json().id);"
    },
    {
      "name": "Verify Order",
      "method": "GET",
      "url": "{{base_url}}/api/orders/{{order_id}}",
      "headers": { "Authorization": "Bearer {{token}}" },
      "tests": "pm.test('order exists', function() { pm.expect(pm.response.statusCode).to.equal(200); pm.expect(pm.response.json().item).to.equal('Widget'); });"
    }
  ]
}
```

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | All tests passed |
| `1` | One or more tests failed |
| `2` | Execution error (file not found, parse error, network error, etc.) |

Use exit codes in CI/CD pipelines:

```bash
mockarty-cli run -f tests.json --reporter junit:report.xml
if [ $? -ne 0 ]; then
  echo "Tests failed!"
  exit 1
fi
```

---

## Examples

### Smoke Test Suite

```json
{
  "info": { "name": "Smoke Tests" },
  "variables": { "base_url": "http://localhost:8080" },
  "requests": [
    {
      "name": "Health endpoint",
      "method": "GET",
      "url": "{{base_url}}/health",
      "tests": "pm.test('healthy', function() { pm.expect(pm.response.statusCode).to.equal(200); });"
    },
    {
      "name": "API returns list",
      "method": "GET",
      "url": "{{base_url}}/api/v1/items",
      "tests": "pm.test('returns array', function() { pm.expect(pm.response.json()).to.be.an('array'); });"
    }
  ]
}
```

### CRUD Test Suite

```json
{
  "info": { "name": "CRUD Tests" },
  "variables": { "base_url": "http://localhost:8080" },
  "requests": [
    {
      "name": "Create",
      "method": "POST",
      "url": "{{base_url}}/api/items",
      "headers": { "Content-Type": "application/json" },
      "body": "{\"name\": \"Test Item\", \"price\": 9.99}",
      "tests": "pm.test('created', function() { pm.expect(pm.response.statusCode).to.equal(201); }); pm.variables.set('id', pm.response.json().id);"
    },
    {
      "name": "Read",
      "method": "GET",
      "url": "{{base_url}}/api/items/{{id}}",
      "tests": "pm.test('found', function() { pm.expect(pm.response.statusCode).to.equal(200); pm.expect(pm.response.json().name).to.equal('Test Item'); });"
    },
    {
      "name": "Update",
      "method": "PUT",
      "url": "{{base_url}}/api/items/{{id}}",
      "headers": { "Content-Type": "application/json" },
      "body": "{\"name\": \"Updated Item\", \"price\": 19.99}",
      "tests": "pm.test('updated', function() { pm.expect(pm.response.statusCode).to.equal(200); });"
    },
    {
      "name": "Delete",
      "method": "DELETE",
      "url": "{{base_url}}/api/items/{{id}}",
      "tests": "pm.test('deleted', function() { pm.expect(pm.response.statusCode).to.equal(204); });"
    },
    {
      "name": "Verify Deleted",
      "method": "GET",
      "url": "{{base_url}}/api/items/{{id}}",
      "tests": "pm.test('not found', function() { pm.expect(pm.response.statusCode).to.equal(404); });"
    }
  ]
}
```

### CI/CD with Multiple Reporters

```bash
# Run tests with JUnit for CI and HTML for artifacts
mockarty-cli run -f tests/ \
  --reporter cli \
  --reporter junit:test-results/report.xml \
  --reporter html:test-results/report.html \
  --reporter allure:test-results/allure

echo "Exit code: $?"
```

---

<p align="center"><sub>&copy; 2026 Mockarty. All rights reserved.</sub></p>
