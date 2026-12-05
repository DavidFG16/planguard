# 🛡️ PlanGuard

**An AI reviewer for Terraform pull requests.**

PlanGuard runs `terraform plan` on every pull request. Deterministic rules classify the risk of each change (🟢 low, 🟡 medium, 🔴 high, ⛔ critical). Claude explains in plain language what will change, what else could break (blast radius) and how to roll it back. Critical changes block the merge.

> Built for the Thanksgiving Week Hackathon (Nov 25–27, 2026). Everything ran on personal accounts against a **fictional company, "Acme Health"**. No employer systems, code or data were used.

> **Project status.** The demo AWS sandbox was torn down on December 4, 2026, after the judging. The demo pull requests keep the comments and checks that the pipeline posted while it was live. New pull requests on this repository can no longer run a plan.

**See it in action.** These pull requests were reviewed by the real pipeline (see [Demo scenarios](#demo-scenarios) for why they are numbered #13–#19):

- ⛔ [#17 "route shared VPC egress through a NAT gateway"](https://github.com/DavidFG16/planguard/pull/17): the new NAT gateway would cut off internet access for the CI runners, the VPN and the BI dashboard, and for the NAT itself. Merge blocked.
- ⛔ [#18 "let partners download exports from S3"](https://github.com/DavidFG16/planguard/pull/18): the title says partners, but the plan makes the bucket readable by anyone. Merge blocked.
- 🟢 [#13 "tag the data bucket with its cost center"](https://github.com/DavidFG16/planguard/pull/13): Terraform also shows an IAM policy change, and PlanGuard explains why it is only noise.

## How it works

```
Pull request ──► GitHub Actions
                   ├─ OIDC ──► AWS (read-only role, no access keys)
                   ├─ terraform plan  ──►  terraform show -json
                   ├─ PlanGuard
                   │    ├─ rules  → risk level (deterministic, testable)
                   │    └─ Claude → explanation, blast radius, rollback plan
                   └─ one sticky PR comment  +  check fails on ⛔ → merge blocked
```

**Rules decide, AI explains.** The risk level never depends on a model's opinion. The rules are plain code with tests. Claude turns the raw plan into something a reviewer can act on in 30 seconds.

## Install PlanGuard in your repository

What you need:

- A Terraform root module whose state is in an S3 backend.
- GitHub Actions enabled on the repository.
- An AWS account where you can create an IAM role for GitHub OIDC.
- Optional: an Anthropic API key. Without it, PlanGuard posts the rules' findings only, and the verdict is the same.

### 1. Copy the files

| From this repository | What it does |
|---|---|
| `planguard/` | The reviewer (Python 3.13, one dependency: `anthropic`) |
| `scripts/upsert-pr-comment.sh` | Creates or updates the single PlanGuard comment on the pull request |
| `.github/workflows/planguard.yml` | The pull request pipeline |
| `.github/workflows/tests.yml` | Optional: runs the reviewer's tests on every pull request |

### 2. Give CI a read-only AWS role

Use [`bootstrap/github-oidc.tf`](bootstrap/github-oidc.tf) as the template. It creates:

- **The GitHub OIDC provider.** AWS allows only one per account. If you already have one, import it (see [Troubleshooting](#troubleshooting)).
- **A role for CI.** Its trust policy only accepts `pull_request` runs of your repository, matched on the repository's numeric owner and repo IDs.
- **Its permissions.** `ReadOnlyAccess`, plus an explicit Deny on reading data: S3 objects other than the state file, logs, SSM parameters, secrets and DynamoDB items.

Set these variables:

- `github_owner` and `github_repo`;
- `github_owner_id` and `github_repo_id` (get both with `gh api repos/OWNER/REPO --jq '.owner.id, .id'`);
- `infra_state_key`: the key of your state file.

If your state bucket already exists, replace `aws_s3_bucket.state.arn` with its ARN.

### 3. Add the repository secrets

| Secret | Value |
|---|---|
| `AWS_PLAN_ROLE_ARN` | ARN of the role from step 2 |
| `TF_STATE_BUCKET` | Name of your state bucket |
| `SANDBOX_ACCOUNT_ID` | Your AWS account ID. Terraform uses it in `allowed_account_ids`, and PlanGuard removes it from the comment |
| `ANTHROPIC_API_KEY` | Optional: turns on the Claude explanation |

```bash
gh secret set AWS_PLAN_ROLE_ARN    # paste each value when prompted, so it never lands in your shell history
gh secret set TF_STATE_BUCKET
gh secret set SANDBOX_ACCOUNT_ID
gh secret set ANTHROPIC_API_KEY
```

### 4. Adapt the workflow

In `.github/workflows/planguard.yml`:

- **Terraform root.** Change `working-directory: infra` (init and plan steps) and `../infra/plan.json` (review step) to your Terraform root.
- **Region and version.** Set `AWS_REGION` and `terraform_version`.
- **Backend.** The "Terraform init" step writes `backend.hcl` with `bucket` and `allowed_account_ids`. Add anything else your backend needs.
- **Variables.** The plan step passes `TF_VAR_sandbox_account_id`. Replace it with the variables your root module needs.

### 5. Merge it, then turn on the merge gate

The reviewer always runs from the base branch, so a pull request cannot change the code that judges it. This also means PlanGuard only reviews pull requests after it is on `main`. The pull request that adds it shows a failed `planguard` check, because `main` has no reviewer yet. That is expected: merge it before you turn on the ruleset.

Then go to **Settings → Rules → Rulesets → New branch ruleset**:

- **Target:** the default branch.
- **Pull request:** require a pull request before merging.
- **Status checks:** require `planguard`, and `pytest` if you copied `tests.yml`. Select **GitHub Actions** as the source and require branches to be up to date.
- **Protection:** block force pushes and restrict deletions.
- **Bypass list:** keep it empty, so not even an admin can skip the check.

### Configuration

| What | Where |
|---|---|
| Risk rules | [`planguard/rules.py`](planguard/rules.py). A rule is a function `(change, plan) -> list[Finding]` listed in `RULES`. Add a plan fixture and a test in `planguard/tests/` |
| Environment of a resource | The `Environment` tag (`production`/`prod`, `development`/`dev`, `shared`). Without the tag, the resource address (for example `aws_s3_bucket.reports_prod_exports`). Production raises the level of most rules |
| Model | `MODEL` in [`planguard/explain.py`](planguard/explain.py): `claude-opus-5-5` with effort `medium` |
| Rules only | No `ANTHROPIC_API_KEY`, or the `--offline` flag. Same verdict, no explanation |
| Exit codes | `0`: low, medium or high (the check passes). `2`: critical (the check fails). Anything else means PlanGuard failed, and the check also fails (fail closed) |

### Try it locally

```bash
python3 -m venv .venv && .venv/bin/pip install -r planguard/requirements-dev.txt
.venv/bin/python -m pytest -q planguard/tests

# Review your own plan, rules only (no API key needed)
terraform plan -out=tfplan && terraform show -json tfplan > plan.json
.venv/bin/python -m planguard plan.json --offline --out comment.md
```

### Troubleshooting

**The account already has a GitHub OIDC provider.** AWS allows only one per URL. Before you apply, import it, for example with `bootstrap/import.tf`:

```hcl
import {
  to = aws_iam_openid_connect_provider.github
  id = "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
}
```

**A pull request fails at "Configure AWS credentials".** The OIDC `sub` that GitHub sends does not match the role's trust policy (output `github_oidc_subject`).
1. To see the `sub` that GitHub sends, restore the temporary "Debug OIDC subject" step for one run (`git show 0856883:.github/workflows/planguard.yml`).
2. Set `github_oidc_subject_override` to that value and apply again.

## How PlanGuard decides

The rules in [`planguard/rules.py`](planguard/rules.py) read the plan JSON. The highest finding is the pull request's risk level. Only ⛔ fails the check.

| Rule | What it catches | Risk |
|---|---|---|
| `default-route-change` | The `0.0.0.0/0` route of a route table stops pointing at the internet gateway. The finding lists the subnets and workloads behind that route table | ⛔ |
| `nat-self-loop` | A new NAT gateway sits in a subnet whose default route now points at that same NAT | ⛔ |
| `s3-public-access` / `s3-public-policy` | Block Public Access turned off, or a bucket policy that allows `Principal: *` with no condition | ⛔ in prod |
| `rds-unsafe-prod` | A production database that is unencrypted, has no deletion protection, skips the final snapshot, has no backups or is public | ⛔ |
| `delete-stateful` | A bucket or database is deleted (or replaced in production) | ⛔ in prod |
| `sg-open-to-world` | SSH, RDP or every port open to `0.0.0.0/0` or `::/0` | 🔴 |
| `replace-network` | A network or stateful resource is destroyed and recreated. The finding names the attribute that forces it | 🔴 in prod |
| `iam-wildcard` | `Action: "*"` or `service:*` in an IAM policy | 🔴 in prod, 🟡 elsewhere |
| `iam-unknown-policy` | An IAM policy whose content is only known after apply | 🟡 |
| `prod-change` | Any other production change | 🟡 |
| `tags-only` / `deferred-read` | Tag-only updates. Also IAM policies that show as changed only because Terraform re-reads a data source whose inputs only change tags | 🟢 |

Claude (Opus 5.5) then gets the findings and the facts behind them: changed values, dependent resources, and the subnets and tools behind a route table. From those it writes the summary, blast radius, rollback steps and a reviewer checklist.

Plan and pull request content is treated as untrusted data, so a prompt injection can only change the text, never the verdict. If Claude is not available (no key, API error, refusal), the comment shows the rules alone, and the verdict and exit code stay the same.

**Cost.** Measured on the seven demo pull requests:
- each review sends 1.2k–2.2k input tokens and gets back 0.6k–1.5k output tokens;
- that is about **$0.02–0.04 per pull request** with Claude Opus 5.5, or $0.18 for all seven;
- on the AWS side, the demo stack used only free resource types, with a budget alarm at $5.

## Repository layout

| Path | What it is |
|---|---|
| `bootstrap/` | One-time setup, applied from a laptop with local state: Terraform state bucket, GitHub OIDC provider, read-only CI role, AWS budget |
| `infra/` | The fictional "Acme Health" stack that pull requests change. One file per app/env, free resource types only |
| `planguard/` | The reviewer tool (Python). `tests/fixtures/` holds real plan JSON from each demo scenario |
| `scripts/sandbox.sh` | The only way to run `aws`/`terraform` here (see Security design) |
| `scripts/export-fixtures.sh` | Saves the plan JSON of every `scenario/*` branch as a sanitized test fixture |
| `.github/workflows/planguard.yml` | The pull request pipeline |

## Security design

- **Credential isolation.** `scripts/sandbox.sh` keeps the sandbox apart from any other AWS credentials on the laptop:
  - it refuses to run if the shell has any `AWS_*` credential or profile variable;
  - it points the AWS CLI and Terraform at an isolated config file that only contains the `acme-sandbox` profile, with `AWS_SHARED_CREDENTIALS_FILE=/dev/null`;
  - it confirms the account with STS before every command.

  Providers and the backend also set `allowed_account_ids`.
- **CI is read-only.** GitHub Actions assumes `acme-ci-plan` through OIDC, so there are no stored keys. The trust policy only accepts `pull_request` runs of this repository, matched on its immutable owner and repo IDs. The role has `ReadOnlyAccess` plus an explicit **Deny** on data reads (S3 objects other than the state, logs, parameters and secrets). The plan runs with `-lock=false`, so CI cannot create, change, or read anything private, even if a pull request tries.
- **Cost guard.** `scripts/sandbox.sh apply` blocks any plan that creates a paid resource type: NAT gateways, EIPs, EC2, RDS, load balancers, KMS keys and others. The dangerous demo scenarios exist only as plans and are never applied. An AWS Budget emails at 50% and 100%.
- **Public repo hygiene.** The account ID, role ARN and state bucket are repository **secrets**, so they are masked in logs. No artifacts are uploaded, fixtures are sanitized, and bucket names use a random suffix instead of the account ID.
- **Tamper resistance.** The reviewer, its dependencies and the comment script run from a second checkout of the base branch (`base.sha`), so a pull request cannot edit its own reviewer. `ANTHROPIC_API_KEY` is only passed to that step.
- **Merge gate.** A repository ruleset (`protect-main`) on `main` and `demo-base` requires a pull request and the `planguard` and `pytest` checks.
  - Both checks are pinned to the GitHub Actions app, so no other app or commit status can stand in for them.
  - The branch must be up to date with the base, so a green check always comes from a plan against the current base.
  - Force pushes and branch deletion are blocked.
  - There are no bypass actors, not even the repository admin.
- **Known limitation.** A pull request could edit the workflow file itself. In a real repository, protect `.github/` with CODEOWNERS and required reviews.

## Demo scenarios

Each scenario is a pull request that is never merged and never applied. The PlanGuard column is what the pipeline actually posted.

The demo pull requests target `demo-base`, a snapshot of `main` from when they ran. The originals (#2–#8) were closed automatically on December 4, 2026, when the history of `main` was rewritten, and GitHub does not allow reopening them. #13–#19 use the same branches and the same commits, so their diffs and checks are the real ones. Each one starts with a copy of the PlanGuard review, linked to the original comment that `github-actions[bot]` posted.

| Pull request | Change | Plan | PlanGuard | Check |
|---|---|---|---|---|
| [#13](https://github.com/DavidFG16/planguard/pull/13) `01-safe-tag` | Add a `CostCenter` tag to the portal-dev bucket | 2 in-place updates: the tag, plus an IAM policy that Terraform re-reads | 🟢 LOW | ✅ passes |
| [#14](https://github.com/DavidFG16/planguard/pull/14) `02-iam-s3-wildcard-dev` | The reports-dev task policy becomes `s3:*` | 1 in-place update | 🟡 MEDIUM | ✅ passes |
| [#15](https://github.com/DavidFG16/planguard/pull/15) `03-ssh-open-prod` | SSH (22) open to `0.0.0.0/0` on the portal-prod security group | 1 create | 🔴 HIGH | ✅ passes |
| [#16](https://github.com/DavidFG16/planguard/pull/16) `04-subnet-cidr-prod` | One-line CIDR change on a prod subnet | Replace (`-/+`) of the subnet and its association | 🔴 HIGH | ✅ passes |
| [#17](https://github.com/DavidFG16/planguard/pull/17) `05-nat-shared-vpc` | NAT gateway inside the shared public subnet, plus the default route pointed at it. The NAT loses its own way out, and so does every tool in the shared VPC | 2 creates + 1 in-place update | ⛔ CRITICAL | ❌ fails, merge blocked |
| [#18](https://github.com/DavidFG16/planguard/pull/18) `06-public-bucket-prod` | Block Public Access off, plus a public bucket policy on reports-prod | Update + create | ⛔ CRITICAL | ❌ fails, merge blocked |
| [#19](https://github.com/DavidFG16/planguard/pull/19) `07-rds-prod-unsafe` | Prod database that is unencrypted, has no deletion protection and skips the final snapshot | 2 creates | ⛔ CRITICAL | ❌ fails, merge blocked |

## Reproduce the demo sandbox

This is how the demo environment was built. It was torn down on December 4, 2026, and these steps create it again.

Prerequisites:
- Terraform ≥ 1.15, AWS CLI ≥ 2.32 (for `aws login`), `gh` and `jq`;
- a personal AWS account with an IAM user (console + MFA, no access keys).

```bash
# 1. Sandbox identity
cp .sandbox.env.example .sandbox.env            # set SANDBOX_ACCOUNT_ID
scripts/sandbox.sh login                        # in your own terminal; open the URL in a separate browser profile
scripts/sandbox.sh whoami

# 2. Bootstrap: state bucket, OIDC, CI role, budget
cp bootstrap/terraform.tfvars.example bootstrap/terraform.tfvars   # fill in the TODOs
scripts/sandbox.sh tf -chdir=bootstrap init
scripts/sandbox.sh apply bootstrap

# 3. Repository secrets (values never touch the repo)
gh secret set SANDBOX_ACCOUNT_ID                # paste when prompted
gh secret set AWS_PLAN_ROLE_ARN --body "$(scripts/sandbox.sh tf -chdir=bootstrap output -raw ci_role_arn)"
gh secret set TF_STATE_BUCKET   --body "$(scripts/sandbox.sh tf -chdir=bootstrap output -raw state_bucket_name)"
gh secret set ANTHROPIC_API_KEY                 # optional

# 4. The fictional stack
cp infra/backend.hcl.example infra/backend.hcl  # fill in the TODOs
scripts/sandbox.sh tf -chdir=infra init -backend-config=backend.hcl
scripts/sandbox.sh apply infra
```

Everyday commands:

```bash
scripts/sandbox.sh check                          # offline fmt + validate, no AWS calls
scripts/sandbox.sh tf -chdir=infra plan
scripts/export-fixtures.sh                        # refresh planguard/tests/fixtures/
```

**Tear down.** Run each command in your own terminal. Terraform asks you to type `yes`.
1. `scripts/sandbox.sh tf -chdir=infra destroy`
2. Empty the state bucket, including every object version. It keeps `force_destroy = false`, so emptying it is a deliberate step.
3. `scripts/sandbox.sh tf -chdir=bootstrap destroy`

## Status

- [x] Sandbox infrastructure, read-only CI role and pull request pipeline with plan summary
- [x] Risk rules and Claude explanation (`planguard/`), tested on real plan fixtures
- [x] Merge blocking on ⛔ (repository ruleset `protect-main`)
- [x] Demo video and live presentation
- [x] Sandbox torn down (December 4, 2026)

Ideas for later:
- remove the values Terraform marks as sensitive before calling Claude;
- open a ticket automatically on ⛔;
- estimate the monthly cost of new resources (NAT gateways, public IPv4, databases);
- authenticate to the Anthropic API with Workload Identity Federation instead of a stored key.
