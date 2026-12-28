# Security and Secure-by-Design Mapping

**Scope:** GCP Proof Platform — Terraform-provisioned GCP footprint (Compute Engine, Cloud Run,
BigQuery, Artifact Registry, optional GKE + Helm, networking, WIF, VPC Service Controls,
monitoring, budget alerts, Cloud Build CI/CD) plus the grounded ADK agent demo.
**Evidence reviewed:** 2026-12-28.
**Status:** reference implementation on synthetic data; not a production or certified system.
Some controls are represented in Terraform/CI but deployed evidence is as described in README/evidence.

## Assets and trust boundaries

| Asset | Boundary / control |
|---|---|
| CI identity / deployment | **Workload Identity Federation** for GitHub Actions (`wif.tf`) — keyless federation, no long-lived service-account keys in CI |
| Build and supply chain | Cloud Build pipeline: build → push → **Checkov (IaC)** → **Trivy (images)** → **SBOM** → eval gate → tests (`infra/cloudbuild/cloudbuild.yaml`) |
| Network perimeter | Custom VPC + subnets, private Google access, **Private Service Connect**, **VPC Service Controls** module (org-guarded) (`networking.tf`, `vpcsc.tf`) |
| Runtime identity | Dedicated service accounts; ADK agent runs **IAM-only** on private Cloud Run/Cloud SQL; BigQuery assets/escalations; no API keys |
| Data | Synthetic data; pgvector on Cloud SQL (private/shared-core); BigQuery eval reports; Vertex embeddings; no customer data |
| Cost boundary | Every resource labelled (FinOps taxonomy `cost_center`, `workload`, `budget_owner`, …) and a **$20/month budget** with 80%/100% alerts; GKE disabled by default (on-demand only) |
| Observability | Availability SLO, error-budget alert, ops dashboard (`monitoring.tf`) |

## OWASP Top 10 for LLM Applications (2025)

| ID | Risk | Status | Implemented control / evidence | Residual gap |
|---|---|---|---|---|
| LLM01 | Prompt Injection | **Gap** | The ADK agent is grounded with retrieval; eval records exact-tool-trajectory results | No prompt-injection filter/screening documented; `gcp-agent-engineering` carries the fail-closed learning from the earlier eval-gate audit |
| LLM02 | Sensitive Information Disclosure | **Partial** | Private IAM-only ADK/Cloud Run/Cloud SQL access; keyless authentication; synthetic data; eval records PII score 0.6 (below 0.70 target) | No PII redaction/DLP; demo VM exposes gateway on its public IP (`http://<public-ip>:3002/health`); production needs private ingress/IAP |
| LLM03 | Supply Chain | **Partial / Mitigated** | Checkov IaC scan, Trivy image scan, SBOM generation, pinned Terraform/container builds in Cloud Build; WIF keyless CI | No image signing/attestation or dependency hash pinning documented; SBOM consumer/retention policy not shown |
| LLM04 | Data and Model Poisoning | **Partial** | Synthetic data; BigQuery eval history; retrieval comparison recorded with sample caveats | No corpus provenance or ingestion review; no poisoning test |
| LLM05 | Improper Output Handling | **Partial** | Eval gate in Cloud Build, groundedness scoring; ADK evidence discloses safety faithfulness 0.6923 / PII 0.6 (below 0.70 target) | Gate does not currently meet its own target on the ADK safety/PII check; no output moderation/escaping |
| LLM06 | Excessive Agency | **Partial / Mitigated** | ADK agent runs IAM-only, private; least-privilege service accounts; read-only retrieval path; GKE off by default | No human-in-the-loop approval gate documented for any agent action; agent tool scope should be re-checked before enabling writes |
| LLM07 | System Prompt Leakage | **Gap** | No credentials in prompts | No prompt-leakage test or output filter |
| LLM08 | Vector and Embedding Weaknesses | **Partial** | Vertex embeddings on private Cloud SQL pgvector; eval found a similarity threshold unsafe on the small set and shipped no cutoff; retrieval eval 16 questions with explicit "tiny sample" caveat | No document/tenant ACLs, poisoning tests or embedding-access controls |
| LLM09 | Misinformation | **Partial** | Eval gate + retrieval comparison + disclosed scores; honest evidence notes (ADK phase-4 baseline/prompt-fix results; 8/8 exact tool trajectories/final responses; safety faithfulness 0.6923 and PII 0.6 below 0.70) | Safety/PII targets are not met; evaluate before production |
| LLM10 | Unbounded Consumption | **Partial / Mitigated** | Terraform budget ($20/mo) with 80/100% alerts; scale-to-zero Cloud Run job; Cloud Run max instances; GKE off by default; optional budget alert 50%/90% in agent lab | No per-request/token rate limits or user quotas documented; budget is account-level, not a runtime kill-switch |

## Additional secure-by-design controls

- **Keyless CI and deployment:** Workload Identity Federation; no static service-account keys in GitHub Actions.
- **Defence in depth at the network layer:** custom VPC, Private Service Connect, VPC Service Controls (org-guarded) and IAM-only data services.
- **Pipeline security gates:** Checkov on IaC, Trivy on images, SBOM generation, eval gate and tests in Cloud Build.
- **Cost as a security control:** labels on every resource, hard $20/month budget with alerts; expensive GKE disabled by default and Cloud Run scale-to-zero.
- **Evidence discipline:** README/evidence distinguish implemented services, live checks and limits; ADK phase-4 results disclose below-target safety/PII scores.

## NIST AI RMF 1.0 alignment (informative)

| Function | Evidence |
|---|---|
| GOVERN | Documented scope/limits, Terraform ownership boundaries, budget/finance labels, evidence notes |
| MAP | This threat model; network/IAM/data trust boundaries |
| MEASURE | Eval gate, retrieval comparison, ADK trajectory/safety/PII results, SLO/error-budget monitoring |
| MANAGE | Checkov/Trivy/SBOM gates, IAM-only private services, VPC-SC/PSC, budget alerts, Cloud Run limits, teardown scripts |

## ISO/IEC 27001:2022 alignment pointers (not certified)

Informative pointers: **A.5.15/A.5.18** access control and rights (IAM-only, least privilege), **A.8.20/A.8.21/A.8.22** network security (VPC, PSC, VPC-SC), **A.8.25/A.8.31** secure development and environment separation (Cloud Build gates, Terraform), **A.8.9** configuration management (IaC), **A.8.15/A.8.16** monitoring (SLO, error-budget alerts), **A.5.30/A.8.30** supplier/cloud provider assurance (GCP shared responsibility).

## Known gaps and next steps

1. Remove the demo VM public IP exposure (use IAP/private ingress or SSH tunnel) before using any non-synthetic data.
2. Add prompt-injection screening, PII redaction and prompt-leakage tests; close the safety/PII eval gaps (currently below 0.70).
3. Add image signing/attestation and SBOM retention/scanning policy; add dependency hashing.
4. Add per-tenant/document ACLs for pgvector/BigQuery and a poisoning-review workflow.
5. Add runtime token/cost quotas and per-user rate limits in front of the Cloud Run API.
