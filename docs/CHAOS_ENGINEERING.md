<p align="center"><img src="https://raw.githubusercontent.com/mockarty/mockarty-cli/main/logo.svg" width="200" alt="Mockarty CLI"></p>

# Chaos Engineering

The `mockarty-cli chaos` command provides a full chaos engineering toolkit for Kubernetes. Run controlled fault injection experiments to test system resilience, use preset experiments for common scenarios, monitor experiments via an interactive TUI, and generate comprehensive reports.

---

## Table of Contents

- [Quick Start](#quick-start)
- [Subcommands](#subcommands)
- [Cluster Management](#cluster-management)
- [Running Experiments](#running-experiments)
- [Experiment Types](#experiment-types)
- [Preset Experiments](#preset-experiments)
- [YAML Experiment Format](#yaml-experiment-format)
- [Monitoring and Management](#monitoring-and-management)
- [Reporting](#reporting)
- [Operator Installation](#operator-installation)
- [TUI Dashboard](#tui-dashboard)
- [Examples](#examples)

---

## Quick Start

```bash
# 1. Add a cluster
mockarty-cli chaos cluster add --name staging --kubeconfig ~/.kube/config

# 2. Test connectivity
mockarty-cli chaos cluster test

# 3. Run a pod kill experiment
mockarty-cli chaos run --type pod_kill --deployment my-app --duration 5m

# 4. View results
mockarty-cli chaos report <experiment-id> --format html --output report.html
```

---

## Subcommands

| Subcommand | Description |
|------------|-------------|
| `chaos cluster` | Manage Kubernetes cluster connections |
| `chaos run` | Run a chaos experiment |
| `chaos preset` | Use pre-built experiment templates |
| `chaos list` | List experiments |
| `chaos get` | Get experiment details |
| `chaos abort` | Abort a running experiment |
| `chaos report` | Generate experiment reports |
| `chaos operator` | Install/manage the chaos operator |
| `chaos tui` | Interactive TUI dashboard |

---

## Cluster Management

Before running experiments, connect to a Kubernetes cluster.

### Add a Cluster

```bash
mockarty-cli chaos cluster add --name staging --kubeconfig ~/.kube/config
```

### With Specific Namespace

```bash
mockarty-cli chaos cluster add --name staging --kubeconfig ~/.kube/config --namespace default
```

### List Clusters

```bash
mockarty-cli chaos cluster list
```

### Switch Active Cluster

```bash
mockarty-cli chaos cluster use staging
```

### Test Connectivity

```bash
mockarty-cli chaos cluster test
```

### View Cluster Info

```bash
mockarty-cli chaos cluster info
```

### Remove a Cluster

```bash
mockarty-cli chaos cluster remove staging
```

---

## Running Experiments

### From Command-Line Flags

```bash
mockarty-cli chaos run \
  --type pod_kill \
  --deployment my-app \
  --namespace default \
  --duration 5m
```

### From a YAML File

```bash
mockarty-cli chaos run -f experiment.yaml
```

### With Labels Selector

```bash
mockarty-cli chaos run \
  --type pod_kill \
  --labels "app=frontend,version=v2" \
  --duration 3m
```

### With Steady-State Validation

```bash
mockarty-cli chaos run \
  --type network_partition \
  --deployment api-server \
  --duration 5m \
  --probe-url http://api-server:8080/health \
  --probe-interval 10s \
  --probe-expect-status 200
```

---

## Experiment Types

Mockarty supports 12 fault injection types:

| Type | Flag Value | Description |
|------|-----------|-------------|
| **Pod Kill** | `pod_kill` | Randomly kill pods in a deployment |
| **Pod Failure** | `pod_failure` | Mark pods as failed without deleting |
| **Network Partition** | `network_partition` | Isolate pods from network communication |
| **Network Latency** | `network_latency` | Add artificial latency to network calls |
| **Network Loss** | `network_loss` | Drop a percentage of network packets |
| **Network Corruption** | `network_corruption` | Corrupt network packets |
| **CPU Stress** | `cpu_stress` | Consume CPU resources |
| **Memory Stress** | `memory_stress` | Consume memory resources |
| **IO Stress** | `io_stress` | Stress I/O operations |
| **DNS Disruption** | `dns_disruption` | Disrupt DNS resolution |
| **Time Skew** | `time_skew` | Shift system clock |
| **Container Kill** | `container_kill` | Kill specific containers within a pod |

### Pod Kill

```bash
mockarty-cli chaos run --type pod_kill --deployment my-app --duration 5m
```

### Network Latency

```bash
mockarty-cli chaos run \
  --type network_latency \
  --deployment my-app \
  --duration 5m \
  --latency 200ms \
  --jitter 50ms
```

### Network Partition

```bash
mockarty-cli chaos run \
  --type network_partition \
  --deployment api-server \
  --duration 3m \
  --direction both
```

### CPU Stress

```bash
mockarty-cli chaos run \
  --type cpu_stress \
  --deployment compute-service \
  --duration 5m \
  --cpu-load 80
```

### Memory Stress

```bash
mockarty-cli chaos run \
  --type memory_stress \
  --deployment my-app \
  --duration 5m \
  --memory 256Mi
```

### DNS Disruption

```bash
mockarty-cli chaos run \
  --type dns_disruption \
  --deployment my-app \
  --duration 3m \
  --dns-pattern "external-api.example.com"
```

---

## Preset Experiments

Presets are pre-built experiment templates for common chaos scenarios.

### List Available Presets

```bash
mockarty-cli chaos preset list
```

Sample output:

```
Available Presets:
  chaos-monkey-basic      Kill random pods every 60s
  network-partition-basic  Isolate pods from network for 3m
  scale-to-zero           Scale deployment to 0 then restore
  dns-chaos               Disrupt DNS for 2m
  cpu-spike               80% CPU stress for 5m
  memory-pressure         Memory stress to 90% for 5m
  latency-injection       Add 500ms latency for 3m
  cascade-failure         Kill pods in dependency order
```

### Run a Preset

```bash
mockarty-cli chaos preset run --name network-partition-basic --deployment my-app
```

### Run a Preset with Overrides

```bash
mockarty-cli chaos preset run \
  --name chaos-monkey-basic \
  --deployment my-app \
  --duration 10m \
  --namespace staging
```

---

## YAML Experiment Format

Define experiments in YAML for version control and reproducibility:

```yaml
apiVersion: mockarty.io/v1
kind: ChaosExperiment
metadata:
  name: api-resilience-test
  namespace: default
spec:
  type: pod_kill
  target:
    deployment: api-server
    namespace: default
    labels:
      app: api-server
  duration: 5m
  interval: 30s
  steadyState:
    probes:
      - type: http
        url: http://api-server:8080/health
        interval: 10s
        expectStatus: 200
        timeout: 5s
  safety:
    minReplicas: 1
    denyNamespaces:
      - kube-system
      - monitoring
    autoRollback: true
```

### Network Latency Experiment

```yaml
apiVersion: mockarty.io/v1
kind: ChaosExperiment
metadata:
  name: latency-test
spec:
  type: network_latency
  target:
    deployment: payment-service
    namespace: default
  duration: 5m
  params:
    latency: 200ms
    jitter: 50ms
    correlation: 25%
  steadyState:
    probes:
      - type: http
        url: http://payment-service:8080/health
        interval: 15s
        expectStatus: 200
```

### Multi-Step Experiment

```yaml
apiVersion: mockarty.io/v1
kind: ChaosExperiment
metadata:
  name: cascade-test
spec:
  steps:
    - name: Kill database pods
      type: pod_kill
      target:
        deployment: postgres
      duration: 2m
    - name: Add network latency
      type: network_latency
      target:
        deployment: api-server
      duration: 3m
      params:
        latency: 500ms
    - name: CPU stress on workers
      type: cpu_stress
      target:
        deployment: worker
      duration: 3m
      params:
        cpuLoad: 90
  steadyState:
    probes:
      - type: http
        url: http://api-gateway:8080/health
        interval: 10s
        expectStatus: 200
```

---

## Monitoring and Management

### List Experiments

```bash
# All experiments
mockarty-cli chaos list

# Filter by status
mockarty-cli chaos list --status active
mockarty-cli chaos list --status completed
mockarty-cli chaos list --status failed
mockarty-cli chaos list --status aborted
```

### Get Experiment Details

```bash
mockarty-cli chaos get <experiment-id>
```

Shows:
- Experiment configuration
- Current status
- Timeline of events
- Steady-state probe results
- Affected pods

### Abort an Experiment

```bash
mockarty-cli chaos abort <experiment-id>
```

Immediately stops the experiment and triggers rollback of any active faults.

---

## Reporting

### Generate HTML Report

```bash
mockarty-cli chaos report <experiment-id> --format html --output report.html
```

The HTML report includes:
- Experiment summary and timeline
- Steady-state probe results with charts
- Affected pods and events
- Pass/fail verdict

### Generate JSON Report

```bash
mockarty-cli chaos report <experiment-id> --format json --output report.json
```

### Generate JUnit Report

```bash
mockarty-cli chaos report <experiment-id> --format junit --output report.xml
```

Steady-state probes become test cases. Failed probes appear as test failures.

### Multiple Formats

```bash
mockarty-cli chaos report <experiment-id> \
  --format html --output report.html \
  --format json --output report.json \
  --format junit --output report.xml
```

---

## Operator Installation

The chaos operator runs inside your Kubernetes cluster and executes fault injection commands.

### Install

```bash
mockarty-cli chaos operator install
```

### Install with Custom Namespace

```bash
mockarty-cli chaos operator install --namespace chaos-system
```

### Check Operator Status

```bash
mockarty-cli chaos operator status
```

### Uninstall

```bash
mockarty-cli chaos operator uninstall
```

---

## TUI Dashboard

Launch an interactive terminal dashboard for managing chaos experiments:

```bash
mockarty-cli chaos tui
```

The TUI provides:
- Real-time experiment status
- Cluster topology visualization
- Quick actions (run, abort, view report)
- Steady-state probe monitoring
- Pod status overview
- Log streaming

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `r` | Run new experiment |
| `a` | Abort selected experiment |
| `v` | View experiment details |
| `p` | View presets |
| `l` | View logs |
| `q` | Quit |
| `Tab` | Switch panels |

---

## Examples

### Verify Pod Recovery

```bash
# Kill pods and verify they recover within 60 seconds
mockarty-cli chaos run \
  --type pod_kill \
  --deployment my-app \
  --duration 5m \
  --interval 60s \
  --probe-url http://my-app:8080/health \
  --probe-interval 10s \
  --probe-expect-status 200
```

### Test Network Resilience

```bash
# Add 200ms latency and verify API still meets SLA
mockarty-cli chaos run \
  --type network_latency \
  --deployment api-server \
  --duration 5m \
  --latency 200ms \
  --probe-url http://api-gateway:8080/health \
  --probe-interval 10s \
  --probe-expect-status 200
```

### Full Resilience Suite

```bash
#!/bin/bash
DEPLOYMENT="my-app"
HEALTH_URL="http://my-app:8080/health"

echo "=== Phase 1: Pod Kill ==="
mockarty-cli chaos run --type pod_kill --deployment $DEPLOYMENT --duration 3m \
  --probe-url $HEALTH_URL --probe-expect-status 200
EXP1=$?

echo "=== Phase 2: Network Latency ==="
mockarty-cli chaos run --type network_latency --deployment $DEPLOYMENT --duration 3m \
  --latency 300ms --probe-url $HEALTH_URL --probe-expect-status 200
EXP2=$?

echo "=== Phase 3: CPU Stress ==="
mockarty-cli chaos run --type cpu_stress --deployment $DEPLOYMENT --duration 3m \
  --cpu-load 80 --probe-url $HEALTH_URL --probe-expect-status 200
EXP3=$?

if [ $EXP1 -ne 0 ] || [ $EXP2 -ne 0 ] || [ $EXP3 -ne 0 ]; then
  echo "RESILIENCE: Some experiments failed. System may not be resilient."
  exit 1
fi

echo "RESILIENCE: All experiments passed."
```

### CI/CD Gate

```yaml
# GitHub Actions
- name: Chaos Test
  run: |
    mockarty-cli chaos run \
      --type pod_kill \
      --deployment my-app \
      --duration 3m \
      --probe-url http://my-app:8080/health \
      --probe-expect-status 200

- name: Generate Report
  if: always()
  run: |
    mockarty-cli chaos report $(mockarty-cli chaos list --status latest --quiet) \
      --format junit --output chaos-report.xml \
      --format html --output chaos-report.html
```

---

<p align="center"><sub>&copy; 2026 Mockarty. All rights reserved.</sub></p>
