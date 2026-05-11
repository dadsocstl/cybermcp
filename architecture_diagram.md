# CyberMCP Architecture Diagram

```mermaid
flowchart TB
  subgraph UI
    A[Next.js Frontend] -->|submits scan| B[FastAPI Backend]
    A -->|queries| C[AI Chatbot / MCP]
    A -->|displays| D[Dashboard + Reports]
  end

  subgraph Backend
    B -->|creates job| E[Celery Task Queue]
    B -->|reads/writes| F[PostgreSQL / SQLite]
    B -->|stores artifacts| G[Local Artifact Storage]
    C -->|calls tools| H[MCP Tool Server]
  end

  subgraph Analysis
    E --> I[Sandbox Provisioner]
    I --> J[Podman Container / gVisor / Firecracker]
    J --> K[Baseline STIG Image]
    J --> L[Target Application Source]
    J -->|runs| M[OpenSCAP + ComplianceAsCode]
    J -->|runs| N[Syft SBOM]
    J -->|runs| O[Grype / Trivy]
    J -->|runs| P[Runtime Diff Script]
    J -->|runs| Q[Ansible Remediation]
  end

  subgraph Reporting
    M --> R[HDF / SCAP Report]
    N --> S[Vulnerability Report]
    P --> T[Runtime Delta Report]
    Q --> U[Remediation Playbook]
    R --> V[RMF / POA&M Export]
    S --> V
    T --> V
    U --> V
    V --> D
    G --> D
  end

  subgraph CI/CD
    X[GitHub Actions]
    X -->|runs| Y[Lint / Unit Tests / SBOM]
    X -->|runs| Z[Security Scans / OpenSCAP Self-Scan]
    X -->|runs| AA[Build + Cosign Sign + Push]
    AA -->|publishes| G
  end

  H -->|exposes| B
  B -->|logs audit| W[Audit Trail]
  W --> F
  C -->|uses| F
  C -->|queries| V
```