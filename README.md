# GCP Proof Platform

**GCP Platform/DevOps reference implementation** — a public demonstration of
Google Cloud Platform engineering: Compute Engine, Cloud Run, BigQuery,
Artifact Registry, Cloud Build CI/CD, optional GKE + Helm, all FinOps-labelled
with **80% and 100% alerts** against a **$20/month budget**.

Built as an independent engineering portfolio project for GCP platform and DevOps engineering — the GCP-native
companion to the AWS `ai-platform-proof` project. It is a reference implementation, not a client production system.

## Architecture

```
                     ┌──────────────────────────────────────────┐
   clients ─────────▶│  ALWAYS-ON VM (Compute Engine e2-small)  │  ~$12-14/mo
                     │  gateway (TS) + rag-api (Python)         │
                     │  + dotnet-ingest (C#) + postgres/pgvector│
                     │  Docker Compose (startup script)         │
                     └──────────────────────────────────────────┘

   MLOps / analytics plane
   ┌────────────────────────────────────────────────────────────┐
   │ Cloud Scheduler ─▶ Cloud Run job (eval-to-bq) ─▶ BigQuery  │
   │ Cloud Build CI/CD: build → push → test → eval gate         │
   │ Artifact Registry: container images                        │
   │ Cloud Billing Budget: $20/mo, label-scoped, alerts         │
   │ GKE + Helm (OPTIONAL, ephemeral, disabled by default)      │
   └────────────────────────────────────────────────────────────┘
```

## Security

See [SECURITY.md](SECURITY.md) for the OWASP LLM Top 10 (2025) mapping, secure-by-design controls and residual gaps.

## Capabilities demonstrated

| Requirement | Where |
|---|---|
| **Compute Engine** | Always-on `e2-small` VM running the full stack (`infra/terraform/.../main.tf`) |
| **Cloud Run** | `eval-to-bq` job (2 vCPU / 2 GiB, 1800 s) that runs the deterministic gate, optionally scores with RAGAS, writes a trace object, and loads the rows into BigQuery |
| **BigQuery** | `ai_platform.eval_reports` dataset/table + loader pipeline (`mlops/bigquery`) |
| **GKE + Helm** | Optional module (`gke.tf`, on the hardened VPC) + charts (`infra/helm`) — spin up for demos |
| **Terraform** | Entire GCP footprint, `default_labels` FinOps taxonomy |
| **Cloud Build / DevSecOps** | `infra/cloudbuild/cloudbuild.yaml` — build → push → **Checkov (IaC)** → **Trivy (images)** → **SBOM** → eval gate → tests |
| **Networking** | Custom VPC + subnets + private Google access + **Private Service Connect** (`networking.tf`) |
| **Identity** | **Workload Identity Federation** for GitHub Actions (`wif.tf`) |
| **Observability** | Availability **SLO**, error-budget alert, ops dashboard (`monitoring.tf`) |
| **Data perimeter** | **VPC Service Controls** module, org-guarded (`vpcsc.tf`) |
| **FinOps** | Every resource labelled (`cost_center`, `workload`, `budget_owner`, ...) + **$20/mo budget** with 80%/100% alerts |
| **Grounded agent (five-day demo, separate from the always-on stack)** | ADK agent deployed keyless to Cloud Run (23–28 Nov 2026) with IAM-only access, private Cloud SQL + pgvector, and live BigQuery assets/escalations; phase-4 baseline + prompt fix: 8/8 exact tool trajectories, 8/8 final responses, safety faithfulness 0.6923 and PII 0.6 (below 0.70) (`evidence/adk-agent`) |

## Cost model (us-central1, always-on)

| Component | ~$/mo |
|---|---|
| Compute Engine e2-small VM | 12 |
| Cloud Run job (on demand; scheduler off by default) | ~1 |
| BigQuery (small eval pipeline) | ~1 |
| Artifact Registry (few GB) | ~0.50 |
| VPC / subnets / PSC / WIF / VPC-SC / Monitoring | $0 |
| Cloud Build / Monitoring (free tier) | 0 |
| **Total** | **~14** — within the **$20** budget |

> **Cloud NAT** is intentionally NOT deployed (flat ~$9–35/mo even when idle would
> break the cap; the VM egresses via its public IP). Documented as a pattern in
> `docs/architecture.md` for private-only workloads.

GKE management fee (~$73/mo) is intentionally **excluded** — GKE is on-demand only
(`enable_gke = true` → demo → `false`).

## Quick start

```bash
# 1. Provision (need gcloud authed as the project owner + terraform)
scripts\up.ps1

# 2. Live URL after the VM boots (~5 min)
curl http://<public-ip>:3002/health

# 3. Redeploy the stack to the VM
scripts\deploy.ps1

# 4. Run the eval-to-bigquery pipeline manually
gcloud run jobs execute eval-to-bq --region us-central1

# 5. Query the eval history
bq query --use_legacy_sql=false \
  'SELECT report_date, aggregate_score, passed FROM `gcp-proof-platform.ai_platform.eval_reports` ORDER BY report_date'

# 6. Tear down (back to ~$0/month)
scripts\down.ps1
```

## CI/CD (Cloud Build)

```bash
gcloud builds submit --config infra/cloudbuild/cloudbuild.yaml \
  --substitutions=_TAG=<git-sha>
```

Builds + pushes the 4 services and the eval pipeline to Artifact Registry, runs the
unit tests (Python/Node/.NET), and **fails the build if the deterministic gate fails**
— retrieval MAP@4/nDCG@4 below 0.80, a structurally incomplete record, or a number in
the answer that the reference does not support. Judge scores are recorded in the report
but never fail the build.

## Evaluation gate

The gate is deterministic; the judge is a report.

| Signal | Decides the build? |
|---|---|
| MAP@4, nDCG@4 (retrieval) | **yes** — both must be ≥ 0.80 |
| Structural completeness (answer, contexts, retrieved ids present) | **yes** |
| Numeric consistency (numbers in the answer must appear in the reference or the contexts) | **yes** |
| Faithfulness, answer relevancy (LLM, or the lexical fallback) | no — reported only |
| ROUGE-L | no — reported only |

Why: `evidence/eval-gate-audit.md` measured the judge scoring **1.0** for the same input
RAGAS scored **0.3333**, returning a constant **0.5** after an API failure, and moving
**0.25** between identical runs. A number like that can be reported, not used to block
work.

Each report also carries provenance (`run_id`, `arm`, `judge_model`, `dataset_sha256`,
`git_commit`) and judge spend. Exit codes: `0` gate passed, `1` gate failed, `2` judge
unavailable — a failure is an error, never a score.

**Two scoring arms, one contract.** `SCORING_ARM=openai` uses `gpt-4o-mini` with a mounted key;
`SCORING_ARM=vertex` uses `gemini-3-flash-preview` and `text-embedding-005` through Vertex AI,
authenticated by the job's service account — no key, nothing to leak. Both arms write the same
score keys and trace fields, checked against a pinned snapshot of the AWS run.

Known limit, kept as a test: an unsupported sentence **without a number** passes the
deterministic gate (the judge reports it). See `services/evaluator/tests/test_gate_split.py`.

## Repository map

```
├── services/                # gateway (TS), rag-api (Python), dotnet-ingest (C#), evaluator
├── infra/
│   ├── terraform/environments/dev/   # VM, Cloud Run, BigQuery, AR, budget, GKE(opt)
│   ├── helm/ai-platform/             # charts for the optional GKE demo
│   └── cloudbuild/                   # CI/CD pipeline with eval gate
├── mlops/
│   ├── bigquery/            # eval-to-bq pipeline (Cloud Run job)
│   └── ...
├── scripts/                 # up/down/status/deploy (gcloud-based)
└── docs/
```