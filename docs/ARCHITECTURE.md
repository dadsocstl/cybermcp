# Architecture

## Tech Stack
- **Frontend**: Next.js + shadcn/ui + Recharts
- **Backend**: FastAPI + Celery + Podman Python client
- **Sandbox**: Podman rootless + gVisor
- **Database**: PostgreSQL
- **MCP**: FastMCP / xmcp
- **Tools**: OpenSCAP, MITRE SAF, Syft+Grype, Ansible

**Deployment**: Docker Compose (local) → Kubernetes + ArgoCD (prod)

## Local Serverless
Ephemeral containers/VMs with strict limits and auto-cleanup.