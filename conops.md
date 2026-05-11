Project Update: "CyberMCP" — NIST/SSDF-Compliant DevSecOps Compliance & Dynamic Analysis Platform
Git Repo Structure (for rapid prototyping + CI/CD):
Bashcybermcp/
├── .github/workflows/              # GitHub Actions CI/CD (NIST SP 800-204D aligned)
│   ├── ci.yml                      # Lint, test, SBOM, vulnerability scan
│   ├── cd.yml                      # Build, sign, push images (SLSA L3+)
│   └── security.yml                # Trivy, Grype, OpenSCAP on PRs
├── backend/                        # FastAPI
│   ├── app/
│   │   ├── main.py
│   │   ├── tasks/                  # Celery + Podman sandbox
│   │   ├── tools/                  # oscap, saf, syft, grype wrappers
│   │   └── mcp/                    # MCP tool definitions
│   └── Dockerfile
├── frontend/                       # Next.js + shadcn/ui + TanStack Query
│   ├── app/
│   ├── components/                 # Dashboard, Chatbot, Report views
│   └── Dockerfile
├── sandbox/                        # Hardened baseline images & scripts
│   ├── Dockerfile.stig-base        # UBI9/RHEL with OpenSCAP + ComplianceAsCode
│   ├── runtime-diff.sh
│   └── entrypoint.sh
├── docker-compose.yml              # Local dev (Podman-compatible)
├── k8s/                            # Kubernetes manifests (ArgoCD-ready)
├── docs/
│   ├── CONOPS.md
│   ├── ARCHITECTURE.md
│   └── INTEGRATION_GUIDE.md
├── scripts/                        # Setup, pre-build baselines
└── README.md
CI/CD Pipeline (GitHub Actions + SLSA compliance):

Commit → Build: SAST (Semgrep), unit tests, SBOM (Syft).
Security Gates: Trivy/Grype on images, OpenSCAP on base, signed provenance (cosign + SLSA).
Deploy: To local Kind cluster or prod K8s with policy-as-code (Kyverno).
Fully aligned with NIST SP 800-204D (supply chain security in CI/CD) and SSDF (SP 800-218) practices: PW.1–PW.9, automated checks, provenance, etc.


CONOPS (Concept of Operations)
1. Purpose
CyberMCP is a unified, local-first, AI-augmented platform that enables organizations to perform static SCAP/STIG compliance, dynamic runtime security analysis of applications (from Git/Docker links), remediation via Ansible, and full RMF artifact generation — all while operating in a "serverless" ephemeral manner on developer laptops or air-gapped environments.
2. Scope

Supports XCCDF/OVAL/OCIL/Slang via ComplianceAsCode + OpenSCAP.
Dynamic analysis of arbitrary apps in STIG-hardened sandboxes (Podman/gVisor).
SBOM, vulnerability, license, SLSA, and runtime delta reporting.
AI Chatbot via MCP for natural-language interaction.
NIST RMF (SP 800-37) + SSDF + SP 800-190/204D alignment.

3. Users & Roles

Operators: Trigger scans/remediations.
Auditors: View RMF artifacts, reports.
Developers: Submit links for analysis in CI/CD.
AI Agents: Via MCP tools.

4. High-Level Operations

User/MCP submits target (STIG or app link).
Ephemeral STIG-hardened sandbox spins up.
Baseline → Install/Test → Post-analysis (diffs, SBOM, vulns, SAF).
Results stored, visualized, and used for RMF artifacts.
One-click Ansible remediation + re-scan.
All actions logged for audit (RMF Monitor).

5. Success Criteria

<15 min analysis turnaround locally.
100% traceability (SLSA + signed artifacts).
Full NIST 800-53 mapping and POA&M export.


High-Level Architecture
Local-First "Serverless" Design (ephemeral jobs, minimal daemons):

Frontend: Next.js 15 (App Router) + Tailwind + shadcn/ui + Recharts + TanStack Query + AI Chat (Vercel AI SDK or LangChain.js).
Backend: FastAPI + Celery (Redis) + Podman Python client.
Database: PostgreSQL (or SQLite for air-gapped local).
Sandbox Engine: Podman (rootless) + gVisor (runsc) or Firecracker microVMs.
MCP Server: Lightweight Python (FastMCP) or TypeScript service exposing tools.
Orchestration: Celery tasks for async + cleanup.
Deployment Tiers:
Local: docker-compose up (Podman compatible).
CI/CD: GitHub Actions → SLSA-signed images.
Prod: Kubernetes + ArgoCD + Kyverno policies.


Data Flow:
Link → Sandbox Task → Baseline Snapshot → Install → Tools (syft/grype/saf/oscap) → Diffs → DB → Dashboard/Chatbot.

TOOLSETS



























































CategoryToolsPurposeNIST/SSDF AlignmentScanningOpenSCAP + ComplianceAsCode (SSG), MITRE SAF CLISTIG/XCCDF eval, InSpec, OHDF normalizationRMF Assess, SSDF PW.7/8Dynamic AnalysisPodman/gVisor/Firecracker, custom runtime-diff scriptsEphemeral sandboxes + diffsSP 800-190, 800-204DSBOM/VulnSyft + Grype (Anchore), TrivySPDX SBOM, vulnerability scanningSupply Chain (800-204D)RemediationAnsible (generated via oscap) + AWX (optional)Automated fixesSSDF PW.9ReportingSAF CLI (to HDF/Heimdall), custom React tablesRMF artifacts (SAR, POA&M)RMF Authorize/MonitorAI/MCPFastMCP or xmcp + LLM (local via Ollama or Grok/Claude)Chatbot + agentic toolsHuman-in-loop automationProvenancecosign + SLSA + SigstoreBuild integritySSDF + 800-204DObservabilityPrometheus + Grafana (optional)Trends & metricsRMF Monitor

Plans & Instructions for SecDevOps Team
Phase 1: Setup & Local Prototyping (1-2 weeks)

Clone repo and run ./scripts/setup.sh (installs Podman, gVisor, baselines).
docker compose up -d (or Podman equivalent).
Pre-build STIG base: podman build -f sandbox/Dockerfile.stig-base -t stig-base:latest.
Test dynamic analysis: Submit a sample GitHub link via UI or MCP tool.

Phase 2: Core Integration (2-3 weeks)

Implement Celery task analyze_link(url) with baseline → install → tools → cleanup.
Integrate MITRE SAF: saf convert xccdf_results2hdf ... inside sandbox.
Wire MCP tools to FastAPI endpoints.
Build React dashboard with scan history, runtime diff tables, SBOM viewer, chatbot sidebar.

Phase 3: CI/CD & NIST Compliance (2 weeks)

Add GitHub Actions workflows per SP 800-204D (SAST/DAST/SCA, provenance signing).
Enforce SLSA L3+ (signed builds, reproducible).
Map all outputs to NIST 800-53 controls via ComplianceAsCode.
Generate RMF artifacts automatically.

Phase 4: Hardening & Scale

Add resource limits, timeouts, network policies.
Implement approval workflows for remediation.
Optional: Integrate with existing inventory (Ansible, Wazuh).

Security & Compliance Checklist (SSDF + RMF):

All images signed and scanned.
Ephemeral sandboxes only (no persistent untrusted workloads).
Full audit logging.
Least privilege everywhere.
Regular OpenSCAP self-scan of the platform itself.

Repository Initialization Command (for team):
Bashgit clone <your-repo>
cd cybermcp
./scripts/bootstrap.sh
This updated design is fully local/serverless-capable, rapidly prototypable via Git + CI/CD, and explicitly built for NIST/SSDF/SP 800-204D compliance.