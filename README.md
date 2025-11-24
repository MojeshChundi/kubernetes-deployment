# Kubernetes Deployment

Complete Kubernetes manifests for deploying a microservices application with monitoring, auto-scaling, and high availability.

## 🏗️ Components

- **Deployments**: Application pods with replicas
- **Services**: ClusterIP, NodePort, and LoadBalancer
- **ConfigMaps**: Configuration management
- **Secrets**: Sensitive data management
- **Ingress**: External access with SSL
- **Horizontal Pod Autoscaler**: Auto-scaling based on metrics
- **Persistent Volumes**: Data persistence
- **Service Monitor**: Prometheus integration

## 📋 Prerequisites

- Kubernetes cluster (1.20+)
- kubectl configured
- Helm 3.x (optional)

## 🚀 Quick Start

```bash
# Apply all manifests
kubectl apply -f k8s/

# Check deployment status
kubectl get all -n production

# View logs
kubectl logs -f deployment/app-backend -n production
```

## 📁 Project Structure

```
.
├── k8s/
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── secrets.yaml
│   ├── backend/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── hpa.yaml
│   ├── frontend/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   ├── database/
│   │   ├── statefulset.yaml
│   │   └── service.yaml
│   └── ingress.yaml
└── README.md
```

## 🔧 Namespaces

- **production**: Production environment
- **staging**: Staging environment
- **monitoring**: Monitoring stack

## 📊 Features

### Auto-Scaling
- Horizontal Pod Autoscaler (HPA)
- CPU and memory-based scaling
- Min: 2 replicas, Max: 10 replicas

### High Availability
- Multi-replica deployments
- Pod disruption budgets
- Anti-affinity rules

### Monitoring
- Prometheus metrics
- ServiceMonitor for scraping
- Grafana dashboards

### Security
- RBAC configurations
- Network policies
- Secrets management

## 🔒 Secrets Management

```bash
# Create secrets
kubectl create secret generic app-secrets \
  --from-literal=db-password=changeme \
  --from-literal=api-key=secret-key \
  -n production
```

## 📝 Configuration

### Update Image

```bash
kubectl set image deployment/app-backend \
  app-backend=your-registry/app:latest \
  -n production
```

### Scale Manually

```bash
kubectl scale deployment/app-backend \
  --replicas=5 \
  -n production
```

## 🔍 Monitoring

```bash
# View pod metrics
kubectl top pods -n production

# View node metrics
kubectl top nodes

# Describe HPA
kubectl describe hpa app-backend-hpa -n production
```

## 🧪 Testing

```bash
# Port forward to test locally
kubectl port-forward svc/app-backend 5000:5000 -n production

# Test health endpoint
curl http://localhost:5000/health
```

## 📄 License

MIT License

