---
name: ado-hybrid-pipeline
description: >
  Design and build an enterprise Azure DevOps hybrid pipeline architecture that
  combines Classic Release Pipelines (UI) with YAML pipelines triggered via a
  Python REST API bridge. Use this skill whenever someone is managing large
  numbers of Azure DevOps release pipelines (50+), wants to scale pipeline
  management without losing enterprise gates and approvals, asks about
  bootstrapping ADO environments programmatically, needs to design secret
  management for ADO pipelines targeting AWS workloads, or wants to eliminate
  manual UI work for pipeline lifecycle operations (create, update, decommission).
  Also trigger for questions about ADO variable groups at scale, registry-driven
  pipeline generation, or combining Classic and YAML pipelines in the same
  release flow.
---

# ADO Hybrid Pipeline — Design Skill

A design and implementation skill for enterprise Azure DevOps pipeline
architecture at scale (100–1500+ pipelines). The core pattern: Classic Release
Pipelines own enterprise orchestration (gates, approvals, audit trail) while
YAML pipelines own all deployment logic (version-controlled, templated, DRY).
A Python REST API bridge connects them.

---

## Core pattern

```
Classic Release Pipeline (UI)
  └── Stage: Python trigger task
        └── POST /pipelines/{id}/runs  →  YAML pipeline
              └── Deploys to target (AWS, etc.)
```

Release managers interact with the familiar Classic UI. All scaling complexity
lives in YAML and Python. The bridge is a Python script wrapped as a versioned
ADO Task Group.

---

## Four design pillars

### Pillar 1 — Scalability

**Problem**: 1000+ release pipelines are unmanageable if each one is a unique
UI artifact.

**Solution**: Registry-driven generation.

- `registry.json` is the source of truth. Every pipeline is a data record
  (name, yaml_id, env, stages, approvers, variable groups), not a UI object.
- One shared `deploy-template.yaml` with parameters. All pipelines are thin
  callers — `extends: template`. Fix one file, all 1000 pipelines inherit it.
- Python trigger wrapped as a **versioned ADO Task Group**. Update task group
  to v2, all release pipelines can adopt without manual editing.

**Repo structure**:
```
central-pipeline-repo/
├── registry.json          # every pipeline as a data record
├── vargroups/
│   └── config.json        # variable group definitions per env
├── templates/
│   └── deploy-template.yaml
├── trigger_app/
│   └── pipeline_trigger.py
└── bootstrap/
    └── bootstrap.py
```

---

### Pillar 2 — Security

**No Azure Key Vault access**: Use AWS Secrets Manager as the secret store.
Keep ADO variable groups for low-risk bootstrap credentials only.

#### Two IAM identity model

**Pipeline IAM user** (credentials in ADO variable group):
- Has exactly one permission: `sts:AssumeRole`
- Even if leaked: useless without the role ARN and trust policy
- Stored as secrets in `vg-pipeline-auth`

**Deploy role** (assumed at runtime via STS):
- Short-lived credentials (15–60 min TTL)
- Permission scoped to `secretsmanager:GetSecretValue` on `/pipelines/*` only
- Never stored anywhere — generated per pipeline run

#### Runtime secret resolution flow (Python trigger)

```
Step 1: Read bootstrap creds from ADO env vars (AWS_ACCESS_KEY_ID, DEPLOY_ROLE_ARN)
Step 2: boto3 sts.assume_role() → temp credentials (1hr TTL)
Step 3: secretsmanager.get_secret_value('/pipelines/{env}/credentials')
Step 4: POST to ADO REST API with isSecret:true on all injected variables
Step 5: Poll for YAML pipeline completion → exit 0 or 1
```

#### What lives where

| Variable | Location | Reason |
|---|---|---|
| `TARGET_ENV`, `AWS_REGION`, `LOG_LEVEL` | ADO vg-{env} | Not sensitive, config only |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | ADO vg-pipeline-auth (secret) | Bootstrap only, sts:AssumeRole permission only |
| `DEPLOY_ROLE_ARN` | ADO vg-pipeline-auth | Not sensitive |
| Deploy credentials, app secrets, DB passwords | AWS Secrets Manager | Never touches ADO |

#### Secret path structure in Secrets Manager (Terraform-managed)
```
/pipelines/dev/credentials
/pipelines/staging/credentials
/pipelines/prod/credentials
```

#### Security controls checklist
- [ ] PAT for ADO REST API: 30-day max expiry, dedicated service account, `Build: Read & Execute` scope only
- [ ] Branch policy on template repo: mandatory PR + reviewer before merge
- [ ] Semver on deploy-template.yaml (v1.0, v1.1) — staged rollouts
- [ ] `isSecret: true` on all REST API variable injections
- [ ] CloudTrail enabled on Secrets Manager — every GetSecretValue logged
- [ ] Deploy role trust policy locked to pipeline IAM user ARN only
- [ ] ADO audit log enabled at org level

---

### Pillar 3 — Bootstrap capability (1000 pipelines in ~20–30 min)

**Problem**: New environment = blank ADO project. Should reach 1000 pipelines
without any UI clicking.

**Bootstrap sequence** (order matters — var groups must exist before pipelines
reference them):

```
Step 1  Create variable groups        POST /variablegroups
        11 groups (10 env + 1 auth)   ~30 seconds

Step 2  Create YAML pipeline defs     POST /pipelines
        1000 pipelines → templates    ~5–8 minutes, parallelised

Step 3  Create release pipeline defs  POST /release/definitions
        Stages, gates, var group      ~15–20 minutes
        links, Task Group assignment  20–50 concurrent threads

Step 4  Drift check                   GET and compare vs registry.json
```

**Parallelism**: `ThreadPoolExecutor` with 20–50 workers. ADO rate limiter is
the bottleneck — add exponential backoff retry. Realistic total: 20–25 minutes
for 1000 pipelines from blank.

---

### Pillar 4 — Maintainability

All lifecycle operations are file edits + re-run bootstrap. No UI work.

| Operation | How |
|---|---|
| Add new application domain | New entry in `registry.json` + `git push` + re-run bootstrap |
| Decommission domain | Set `"status": "disabled"` in registry + bootstrap in delete mode |
| Add new environment | New entry in `vargroups/config.json` + `--add-env env11` mode |
| Update deploy logic | PR to `deploy-template.yaml` — all pipelines inherit on next run |
| Update trigger app | Bump Task Group version — release pipelines adopt via group version |
| Drift detection | Scheduled script: compare live ADO state (GET) vs registry.json |

---

## Variable group design

**Problem**: 10 environments × 10–12 variables × 1000 pipelines = thousands of
manual UI operations if done by hand.

**Solution**: `vargroups/config.json` is the definition. `bootstrap.py` creates
all groups via REST API. No UI clicking.

### Two-group pattern per pipeline stage

Every release pipeline stage links exactly two variable groups:

```
Stage: deploy-to-dev
  Links: vg-pipeline-auth   ← AWS_ACCESS_KEY_ID, SECRET, ROLE_ARN (shared, all pipelines)
         vg-dev             ← TARGET_ENV=dev, AWS_REGION, LOG_LEVEL, etc.

Stage: deploy-to-prod
  Links: vg-pipeline-auth   ← same group — one rotation point for all
         vg-prod            ← TARGET_ENV=prod, LOG_LEVEL=warn, etc.
```

**Why separate**: Keeping AWS auth in one shared group means key rotation
happens in one place. All 1000 pipelines pick it up automatically.

### Variable group inventory (example 10-env setup)

```
vg-pipeline-auth      shared across all pipelines
  AWS_ACCESS_KEY_ID   (secret)
  AWS_SECRET_ACCESS_KEY (secret)
  DEPLOY_ROLE_ARN

vg-dev / vg-staging / vg-uat / vg-perf / vg-qa /
vg-preprod / vg-prod / vg-dr / vg-sandbox / vg-demo
  TARGET_ENV          differs per group
  AWS_REGION          may differ per group
  LOG_LEVEL           debug in dev, warn in prod
  TIMEOUT_SECONDS     may differ
  APP_DOMAIN          same across envs
  PIPELINE_YAML_ID    injected from registry.json
  ... (remaining vars to reach 10–12 total)
```

---

## registry.json schema (reference)

```json
{
  "pipelines": [
    {
      "name": "service-x-release",
      "status": "active",
      "yaml_pipeline_id": 42,
      "template": "deploy-template.yaml",
      "domain": "payments",
      "stages": [
        {
          "name": "deploy-to-dev",
          "env": "dev",
          "variable_groups": ["vg-pipeline-auth", "vg-dev"],
          "approvers": [],
          "gates": ["pre-deploy-query"]
        },
        {
          "name": "deploy-to-prod",
          "env": "prod",
          "variable_groups": ["vg-pipeline-auth", "vg-prod"],
          "approvers": ["release-managers-aad-group"],
          "gates": ["pre-deploy-query", "post-deploy-monitor"]
        }
      ]
    }
  ]
}
```

---

## Key design decisions to surface to users

1. **Where does registry.json live?**
   - Central repo (recommended for 500+ pipelines): simpler drift detection,
     single PR gate, subfolders per domain with CODEOWNERS
   - Per-app repo: more team ownership, harder global bootstrap

2. **PAT vs service principal for ADO REST API**
   - PAT: simpler, works immediately, but user-scoped and expires
   - Service principal: correct long-term choice, requires AAD app registration
   - For POC: PAT is fine. Flag for replacement before production.

3. **Vault OSS on VM vs AWS Secrets Manager**
   - Vault on VM: more ops burden (patching, HA, backups, unseal after reboot),
     single VM = SPOF for all pipelines
   - AWS Secrets Manager: no infra, Terraform-native, CloudTrail audit built-in,
     automatic rotation, managed availability
   - Recommendation: AWS Secrets Manager if already AWS-native

4. **Task Group versioning strategy**
   - Always wrap the Python trigger as a Task Group, not inline script
   - Use draft → preview → release versioning
   - Never auto-update all pipelines to major versions; use minor for safe
     rollout, major for opt-in

---

## POC → Production roadmap

| Phase | Scope | Target |
|---|---|---|
| POC | 1 Python task, 1 YAML pipeline, ADO var groups, polling loop | Now |
| Pilot | 10–20 pipelines, template library, basic logging, Task Group v1 | +2 weeks |
| Scale | bootstrap.py full run, all var groups generated, 100+ pipelines | August |
| Production | Service principal replaces PAT, Secrets Manager integrated, drift detection, App Insights | September |

---

## Common pitfalls

- **Variable groups must exist before release pipeline definitions reference them**
  — always run Step 1 before Step 3 in bootstrap sequence
- **PAT in vg-pipeline-auth must have `Build: Read & Execute` only** — not org
  admin; a leaked admin PAT is catastrophic
- **isSecret: true on all REST API variable injections** — without this, secrets
  appear in YAML pipeline run logs
- **Template repo branch policy is non-negotiable** — a bad commit to
  deploy-template.yaml affects every pipeline; require PR + reviewer
- **Single VM Vault = SPOF** — if Vault VM reboots, all pipelines needing
  secrets are blocked until unseal; AWS Secrets Manager avoids this entirely
- **ADO rate limits**: bootstrap with 20–50 threads max; add exponential backoff
  or the REST API will throttle and fail silently

---

## References

- ADO REST API — Release definitions: `POST /release/definitions`
- ADO REST API — Variable groups: `POST /distributedtask/variablegroups`
- ADO REST API — Pipeline runs: `POST /pipelines/{id}/runs`
- AWS STS AssumeRole: `boto3.client('sts').assume_role()`
- AWS Secrets Manager: `boto3.client('secretsmanager').get_secret_value()`
- ADO Task Groups: `Pipelines > Task Groups > Import/Export`
- ADO audit log: `Organization Settings > Audit`
