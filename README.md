# ArgoCD Setup and Usage Guide

## Installation

### Installing Latest/Stable Version of ArgoCD
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### Port Forwarding
```bash
# List services
k get services -n argocd

# Forward ports
kubectl port-forward service/argocd-server -n argocd 9090:443
```

### Getting Credentials
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

## CLI Setup

### Installing and Logging in via CLI
```bash
# Install ArgoCD CLI
brew install argocd

# Forward ports
kubectl port-forward svc/argocd-server -n argocd 9090:443

# Login
argocd login 127.0.0.1:9090
```

### Creating an Application
```bash
argocd app create webapp-kustom-prod \
    --repo https://github.com/devopsjourney1/argo-examples.git \
    --path kustom-webapp/overlays/prod \
    --dest-server https://kubernetes.default.svc \
    --dest-namespace prod
```

## Command Cheat Sheet

| Command | Description |
|---------|-------------|
| `argocd app create` | Create a new Argo CD application |
| `argocd app list` | List all applications in Argo CD |
| `argocd app logs <appname>` | Get the application's log output |
| `argocd app get <appname>` | Get information about an Argo CD application |
| `argocd app diff <appname>` | Compare the application's configuration to its source repository |
| `argocd app sync <appname>` | Synchronize the application with its source repository |
| `argocd app history <appname>` | Get information about an Argo CD application |
| `argocd app rollback <appname>` | Rollback to a previous version |
| `argocd app set <appname>` | Set the application's configuration |
| `argocd app delete <appname>` | Delete an Argo CD application |
