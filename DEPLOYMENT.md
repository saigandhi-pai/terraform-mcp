# Terraform MCP Server - K3s Deployment Guide

This repository contains the Kubernetes deployment configuration for the Terraform MCP Server, based on HashiCorp's official [terraform-mcp-server](https://github.com/hashicorp/terraform-mcp-server).

## Overview

The Terraform MCP Server provides seamless integration with Terraform Registry APIs, enabling AI assistants to interact with Infrastructure as Code through the Model Context Protocol.

### Features
- **Dual Transport Support**: Stdio and StreamableHTTP transports
- **Terraform Registry Integration**: Access to providers, modules, and policies
- **HCP Terraform & Terraform Enterprise Support**: Full workspace management
- **Workspace Operations**: Create, update, delete workspaces with variables and tags

## Architecture

```
┌─────────────────────┐
│   AI Assistant      │
│  (Claude, etc.)     │
└──────────┬──────────┘
           │ HTTPS
           ▼
┌─────────────────────┐
│  Nginx Ingress      │
│  + TLS Certificate  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Terraform MCP       │
│ K8s Service         │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Terraform MCP Pod   │
│ (streamable-http)   │
└─────────────────────┘
```

## Deployment Structure

```
terraform-mcp-server/
├── .github/
│   └── workflows/
│       ├── deploy-k3s.yaml       # Main deployment pipeline
│       └── backup-to-azure.yml   # Backup workflow
├── helm/
│   └── terraform-mcp/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── _helpers.tpl
│           ├── deployment.yaml
│           ├── service.yaml
│           ├── ingress.yaml
│           └── secret.yaml
└── Dockerfile                     # From HashiCorp upstream
```

## Prerequisites

1. **K3s Cluster** with:
   - Nginx Ingress Controller
   - Cert-manager for TLS certificates
   - DNS configured for `terraform-mcp.proptimiseai.com`

2. **GitHub Repository Secrets**:
   - `K3S_KUBE_CONFIG` - Base64 encoded kubeconfig
   - `GHCR_TOKEN` - GitHub Container Registry token (optional, defaults to GITHUB_TOKEN)
   - `TFE_TOKEN` - Terraform Cloud/Enterprise token (optional)
   - `TFE_ADDRESS` - Terraform address (optional, defaults to https://app.terraform.io)
   - `AZURE_STORAGE_ACCOUNT_NAME_BACKUPS` - For backup workflow
   - `AZURE_STORAGE_ACCESS_KEY_BACKUP` - For backup workflow

3. **Self-hosted GitHub Runner**:
   - `arc-runner-buildx` with Docker Buildx support for multi-arch builds

## Setup Instructions

### 1. Fork this Repository

```bash
# Fork on GitHub, then clone
git clone https://github.com/YOUR_USERNAME/terraform-mcp-server.git
cd terraform-mcp-server
```

### 2. Configure GitHub Secrets

Set required secrets using GitHub CLI:

```bash
# K3s cluster access
gh secret set K3S_KUBE_CONFIG --body "$(cat ~/.kube/config | base64 -w0)"

# Optional: Terraform Cloud/Enterprise credentials
gh secret set TFE_TOKEN --body "your-terraform-cloud-token"
gh secret set TFE_ADDRESS --body "https://app.terraform.io"

# Optional: Azure backup configuration
gh secret set AZURE_STORAGE_ACCOUNT_NAME_BACKUPS --body "your-storage-account"
gh secret set AZURE_STORAGE_ACCESS_KEY_BACKUP --body "your-storage-key"
```

### 3. Customize Configuration

Edit `helm/terraform-mcp/values.yaml`:

```yaml
# Update ingress host
ingress:
  hosts:
    - host: terraform-mcp.yourdomain.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: your-tls-secret
      hosts:
        - terraform-mcp.yourdomain.com

# Update CORS origins
env:
  MCP_ALLOWED_ORIGINS: "https://yourdomain.com"
```

### 4. Deploy to K3s

Push to main branch to trigger deployment:

```bash
git add .
git commit -m "Configure deployment for my cluster"
git push origin main
```

Or manually trigger via GitHub Actions:

```bash
gh workflow run deploy-k3s.yaml
```

### 5. Verify Deployment

```bash
# Check pods
kubectl -n terraform-mcp get pods

# Check service
kubectl -n terraform-mcp get svc

# Check ingress
kubectl -n terraform-mcp get ingress

# Test health endpoint
curl https://terraform-mcp.yourdomain.com/health
```

## Usage

### With Claude Code

Add to your MCP configuration:

```bash
# Add remote MCP server
claude mcp add --transport http terraform-mcp https://terraform-mcp.yourdomain.com/mcp
```

### With VS Code

Add to `.vscode/settings.json`:

```json
{
  "mcp": {
    "servers": {
      "terraform": {
        "url": "https://terraform-mcp.yourdomain.com/mcp"
      }
    }
  }
}
```

### With Claude Desktop

Add to `~/.config/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "terraform": {
      "url": "https://terraform-mcp.yourdomain.com/mcp"
    }
  }
}
```

## Configuration Options

### Environment Variables

Configure in `values.yaml` under `env:`:

| Variable | Description | Default |
|----------|-------------|---------|
| `TRANSPORT_MODE` | Transport protocol | `streamable-http` |
| `TRANSPORT_HOST` | Server bind address | `0.0.0.0` |
| `TRANSPORT_PORT` | Server port | `8080` |
| `MCP_ENDPOINT` | MCP endpoint path | `/mcp` |
| `MCP_SESSION_MODE` | Session mode (stateful/stateless) | `stateful` |
| `MCP_CORS_MODE` | CORS mode (strict/development/disabled) | `strict` |
| `MCP_ALLOWED_ORIGINS` | Comma-separated allowed origins | (empty) |

### Terraform Credentials

Credentials are stored in a Kubernetes secret and automatically created by the deployment workflow from GitHub secrets.

To update manually:

```bash
kubectl -n terraform-mcp create secret generic terraform-mcp-credentials \
  --from-literal=TFE_TOKEN="your-token" \
  --from-literal=TFE_ADDRESS="https://app.terraform.io" \
  --dry-run=client -o yaml | kubectl apply -f -
```

## Monitoring

### Check Logs

```bash
# Stream logs
kubectl -n terraform-mcp logs -f deployment/terraform-mcp

# Get recent logs
kubectl -n terraform-mcp logs --tail=100 deployment/terraform-mcp
```

### Health Check

```bash
# Using curl
curl https://terraform-mcp.yourdomain.com/health

# Using kubectl port-forward
kubectl -n terraform-mcp port-forward svc/terraform-mcp 8080:8080
curl http://localhost:8080/health
```

## Troubleshooting

### Pod Not Starting

```bash
# Describe pod
kubectl -n terraform-mcp describe pod -l app.kubernetes.io/name=terraform-mcp

# Check events
kubectl -n terraform-mcp get events --sort-by='.lastTimestamp'
```

### Certificate Issues

```bash
# Check certificate
kubectl -n terraform-mcp describe certificate

# Check cert-manager logs
kubectl -n cert-manager logs -l app=cert-manager
```

### Ingress Not Working

```bash
# Check ingress
kubectl -n terraform-mcp describe ingress

# Check nginx ingress logs
kubectl -n ingress-nginx logs -l app.kubernetes.io/component=controller
```

## Updating

The deployment automatically rebuilds and deploys on every push to main. To manually trigger:

```bash
gh workflow run deploy-k3s.yaml
```

## Backup

The backup workflow automatically runs on every push and creates:
- Git bundle (full repository history)
- ZIP archive (browseable backup)

Backups are stored in Azure Blob Storage with automatic cleanup (keeps last 10).

## Security Considerations

1. **TLS Required**: Always use HTTPS in production
2. **CORS Configuration**: Restrict `MCP_ALLOWED_ORIGINS` to trusted domains
3. **Secret Management**: Never commit secrets to git
4. **Network Policies**: Consider implementing Kubernetes network policies
5. **RBAC**: Use appropriate service account permissions

## References

- [Terraform MCP Server Official Docs](https://developer.hashicorp.com/terraform/mcp-server)
- [Model Context Protocol](https://modelcontextprotocol.io/introduction)
- [HashiCorp GitHub Repository](https://github.com/hashicorp/terraform-mcp-server)

## License

This deployment configuration is based on HashiCorp's terraform-mcp-server which is licensed under MPL-2.0.
