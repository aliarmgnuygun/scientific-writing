# Microservice Recovery Strategies - Reproducibility Guide

## Overview
This repository contains the complete experimental setup for evaluating automated recovery strategies (Restart, Reroute, Scale) in Kubernetes-based microservice architectures, as described in the paper "Evaluating Automated Recovery Strategies for Microservice Failures: Restart, Reroute, and Scale" by Ali Armağan Uygun (December 2025).

## Table of Contents
- [Prerequisites](#prerequisites)
- [Environment Setup](#environment-setup)
- [Architecture Deployment](#architecture-deployment)
- [Monitoring Stack Setup](#monitoring-stack-setup)
- [Failure Scenarios](#failure-scenarios)
- [Running Experiments](#running-experiments)
- [Data Collection](#data-collection)
- [Expected Results](#expected-results)

---

## Prerequisites

### Required Software
```bash
# Docker Engine
docker --version  # Tested with Docker 20.10+

# Minikube
minikube version  # Tested with v1.32+

# kubectl
kubectl version --client  # Tested with v1.28+

# Helm
helm version  # Tested with v3.12+

# k6 Load Testing Tool
k6 version  # Tested with v0.47+
```

### System Requirements
- **CPU**: 4+ cores recommended
- **RAM**: 8GB minimum, 16GB recommended
- **Disk**: 20GB free space
- **OS**: Linux, macOS, or Windows with WSL2

---

## Environment Setup

### 1. Start Minikube Cluster
```bash
# Start Minikube with sufficient resources
minikube start \
  --cpus=4 \
  --memory=8192 \
  --driver=docker \
  --kubernetes-version=v1.28.0

# Enable required addons
minikube addons enable metrics-server
minikube addons enable ingress

# Verify cluster is running
kubectl cluster-info
kubectl get nodes
```

### 2. Install Chaos Mesh
```bash
# Add Chaos Mesh Helm repository
helm repo add chaos-mesh https://charts.chaos-mesh.org
helm repo update

# Install Chaos Mesh
kubectl create namespace chaos-mesh
helm install chaos-mesh chaos-mesh/chaos-mesh \
  --namespace=chaos-mesh \
  --version 2.6.3 \
  --set chaosDaemon.runtime=containerd \
  --set chaosDaemon.socketPath=/var/run/docker.sock

# Verify installation
kubectl get pods -n chaos-mesh
```

---

## Architecture Deployment

### 3. Deploy Three-Tier Microservice Architecture

Create the following YAML files in `k8s/` directory:

#### `k8s/namespace.yaml`
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: microservice-test
```

#### `k8s/data-layer.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: data-layer
  namespace: microservice-test
spec:
  replicas: 3
  selector:
    matchLabels:
      app: data-layer
  template:
    metadata:
      labels:
        app: data-layer
    spec:
      containers:
      - name: data-service
        image: nginx:1.24-alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "500m"
            memory: "512Mi"
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 5
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 3
---
apiVersion: v1
kind: Service
metadata:
  name: data-layer
  namespace: microservice-test
spec:
  selector:
    app: data-layer
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

#### `k8s/service-layer.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: service-layer
  namespace: microservice-test
spec:
  replicas: 3
  selector:
    matchLabels:
      app: service-layer
  template:
    metadata:
      labels:
        app: service-layer
    spec:
      containers:
      - name: service
        image: nginx:1.24-alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "500m"
            memory: "512Mi"
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 5
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 3
---
apiVersion: v1
kind: Service
metadata:
  name: service-layer
  namespace: microservice-test
spec:
  selector:
    app: service-layer
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

#### `k8s/api-gateway.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
  namespace: microservice-test
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-gateway
  template:
    metadata:
      labels:
        app: api-gateway
    spec:
      containers:
      - name: gateway
        image: nginx:1.24-alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "500m"
            memory: "512Mi"
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 5
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 3
---
apiVersion: v1
kind: Service
metadata:
  name: api-gateway
  namespace: microservice-test
spec:
  type: NodePort
  selector:
    app: api-gateway
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
    nodePort: 30080
```

#### `k8s/hpa.yaml`
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: service-layer-hpa
  namespace: microservice-test
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: service-layer
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```

#### Deploy the Architecture
```bash
# Apply all configurations
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/data-layer.yaml
kubectl apply -f k8s/service-layer.yaml
kubectl apply -f k8s/api-gateway.yaml
kubectl apply -f k8s/hpa.yaml

# Verify deployments
kubectl get pods -n microservice-test
kubectl get svc -n microservice-test
kubectl get hpa -n microservice-test
```

---

## Monitoring Stack Setup

### 4. Install Prometheus and Grafana

```bash
# Add Prometheus Helm repository
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install Prometheus
kubectl create namespace monitoring
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false

# Verify installation
kubectl get pods -n monitoring

# Port forward Prometheus
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090 &

# Port forward Grafana (default credentials: admin/prom-operator)
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80 &
```

### 5. Configure ServiceMonitor for Metrics Collection

#### `k8s/servicemonitor.yaml`
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: microservice-monitor
  namespace: microservice-test
spec:
  selector:
    matchLabels:
      app: api-gateway
  endpoints:
  - port: http
    interval: 10s
```

```bash
kubectl apply -f k8s/servicemonitor.yaml
```

---

## Failure Scenarios

### Scenario 1: Service Crash (Restart Strategy)

#### Manual Pod Deletion
```bash
# Get pod name
POD_NAME=$(kubectl get pods -n microservice-test -l app=service-layer -o jsonpath='{.items[0].metadata.name}')

# Delete pod and observe recovery
kubectl delete pod $POD_NAME -n microservice-test

# Monitor recovery time
kubectl get pods -n microservice-test -w
```

#### Chaos Mesh CPU Stress
Create `chaos/cpu-stress.yaml`:
```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: StressChaos
metadata:
  name: cpu-stress-test
  namespace: microservice-test
spec:
  mode: one
  selector:
    namespaces:
      - microservice-test
    labelSelectors:
      app: service-layer
  stressors:
    cpu:
      workers: 4
      load: 100
  duration: "60s"
```

```bash
kubectl apply -f chaos/cpu-stress.yaml
```

#### Chaos Mesh Memory Leak
Create `chaos/memory-stress.yaml`:
```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: StressChaos
metadata:
  name: memory-stress-test
  namespace: microservice-test
spec:
  mode: one
  selector:
    namespaces:
      - microservice-test
    labelSelectors:
      app: service-layer
  stressors:
    memory:
      workers: 4
      size: "512MB"
  duration: "60s"
```

```bash
kubectl apply -f chaos/memory-stress.yaml
```

---

### Scenario 2: Overload (Scale Strategy)

#### k6 Load Test Script
Create `loadtests/overload-test.js`:
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export let options = {
  stages: [
    { duration: '1m', target: 100 },   // Ramp up to 100 VUs
    { duration: '2m', target: 500 },   // Increase to 500 VUs
    { duration: '2m', target: 1000 },  // Peak at 1000 VUs
    { duration: '1m', target: 2000 },  // Aggressive load: 2000 VUs
    { duration: '2m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],
  },
};

export default function () {
  const MINIKUBE_IP = __ENV.MINIKUBE_IP || '192.168.49.2';
  const url = `http://${MINIKUBE_IP}:30080`;
  
  let res = http.get(url);
  
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 500ms': (r) => r.timings.duration < 500,
  });
  
  sleep(0.1);
}
```

#### Run Load Test
```bash
# Get Minikube IP
export MINIKUBE_IP=$(minikube ip)

# Run k6 test
k6 run -e MINIKUBE_IP=$MINIKUBE_IP loadtests/overload-test.js

# Monitor HPA in another terminal
kubectl get hpa -n microservice-test -w
```

---

### Scenario 3: Network Latency (Reroute Strategy)

#### Using tc Command (Linux Traffic Control)
```bash
# Get pod name
POD_NAME=$(kubectl get pods -n microservice-test -l app=service-layer -o jsonpath='{.items[0].metadata.name}')

# Inject 500ms delay
kubectl exec -n microservice-test $POD_NAME -- \
  tc qdisc add dev eth0 root netem delay 500ms

# Remove delay after test
kubectl exec -n microservice-test $POD_NAME -- \
  tc qdisc del dev eth0 root
```

#### Using Chaos Mesh
Create `chaos/network-latency.yaml`:
```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: network-delay-test
  namespace: microservice-test
spec:
  action: delay
  mode: one
  selector:
    namespaces:
      - microservice-test
    labelSelectors:
      app: service-layer
  delay:
    latency: "500ms"
    jitter: "50ms"
  duration: "120s"
```

```bash
kubectl apply -f chaos/network-latency.yaml
```

#### Run Latency Test
Create `loadtests/latency-test.js`:
```javascript
import http from 'k6/http';
import { check } from 'k6';

export let options = {
  vus: 50,
  duration: '3m',
  thresholds: {
    http_req_duration: ['p(95)<100', 'p(99)<200'],
  },
};

export default function () {
  const MINIKUBE_IP = __ENV.MINIKUBE_IP || '192.168.49.2';
  const url = `http://${MINIKUBE_IP}:30080`;
  
  let res = http.get(url);
  
  check(res, {
    'status is 200': (r) => r.status === 200,
  });
}
```

```bash
k6 run -e MINIKUBE_IP=$MINIKUBE_IP loadtests/latency-test.js
```

---

## Data Collection

### Prometheus Queries for Metrics

#### 1. Average Response Time
```promql
# Average response time
rate(http_request_duration_seconds_sum[5m]) / 
rate(http_request_duration_seconds_count[5m])

# P95 Response Time
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))

# P99 Response Time
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))
```

#### 2. Availability
```promql
# Success rate
sum(rate(http_requests_total{status=~"2.."}[5m])) / 
sum(rate(http_requests_total[5m])) * 100
```

#### 3. Resource Utilization
```promql
# CPU Utilization
rate(container_cpu_usage_seconds_total{namespace="microservice-test"}[5m]) * 100

# Memory Utilization
container_memory_working_set_bytes{namespace="microservice-test"} / 
container_spec_memory_limit_bytes{namespace="microservice-test"} * 100
```

#### 4. Recovery Time
```promql
# Time to pod ready state
kube_pod_status_ready{namespace="microservice-test"}
```

### Export Metrics
```bash
# Query Prometheus API
curl "http://localhost:9090/api/v1/query?query=YOUR_QUERY_HERE" \
  | jq '.' > results/metrics.json

# Or export from Grafana dashboard as CSV
```

---

## Expected Results

### Scenario 1: Service Crash
- **Recovery Time**: ~2 seconds
- **Availability**: 100% (due to 3-replica setup)
- **Observed Behavior**: Kubernetes Deployment Controller rapidly restarts failed pod

### Scenario 2: Overload
- **Baseline p95 Latency**: 13.5ms
- **Under 2000 VU Load p95 Latency**: 689.03ms (51× increase)
- **CPU Utilization**: ~1% (HPA not triggered)
- **Error Rate**: 0%
- **Observed Behavior**: HPA ineffective due to non-CPU bottleneck

### Scenario 3: Network Latency
- **Baseline p95 Latency**: 5.33ms
- **With 500ms Delay p95 Latency**: 33.09ms (6.2× degradation)
- **Availability**: 100%
- **Observed Behavior**: Degraded pod continues receiving traffic

---

## Cleanup

```bash
# Delete Chaos experiments
kubectl delete -f chaos/

# Delete microservice architecture
kubectl delete namespace microservice-test

# Delete monitoring stack
helm uninstall prometheus -n monitoring
kubectl delete namespace monitoring

# Delete Chaos Mesh
helm uninstall chaos-mesh -n chaos-mesh
kubectl delete namespace chaos-mesh

# Stop Minikube
minikube stop
minikube delete
```

---

## Troubleshooting

### Issue: HPA not scaling
```bash
# Check metrics-server
kubectl get apiservices | grep metrics

# Check HPA status
kubectl describe hpa -n microservice-test

# Verify resource requests are set
kubectl get pods -n microservice-test -o yaml | grep -A 5 resources
```

### Issue: Chaos Mesh experiments not applying
```bash
# Check Chaos Mesh logs
kubectl logs -n chaos-mesh -l app.kubernetes.io/component=chaos-daemon

# Verify experiment status
kubectl describe networkchaos network-delay-test -n microservice-test
```

### Issue: Prometheus not scraping metrics
```bash
# Check ServiceMonitor
kubectl get servicemonitor -n microservice-test

# Check Prometheus targets
# Open http://localhost:9090/targets
```

---

## Citation

If you use this experimental setup in your research, please cite:

```bibtex
@article{uygun2025microservice,
  title={Evaluating Automated Recovery Strategies for Microservice Failures: Restart, Reroute, and Scale},
  author={Uygun, Ali Armağan},
  institution={University of Basel},
  year={2025},
  month={December}
}
```

---

## License

This experimental setup is provided for academic and research purposes.

## Contact

For questions or issues, please open an issue in this repository.