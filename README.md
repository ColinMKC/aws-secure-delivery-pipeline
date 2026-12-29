# aws-secure-delivery-pipeline

A CI/CD pipeline that ships a containerized service to AWS Lambda **only if** it passes secret, SAST, IaC, and image-vulnerability gates. The design goals: no long-lived AWS keys, a signed and SBOM-backed image, and a committed detection rule that alerts if the deploy role is tampered with.

> **Design doc, not a tutorial.** Each stage states the threat, the control, and the pass/fail gate that proves it works. Evidence screenshots live in [`docs/evidence/`](docs/evidence/).

## Status

| Stage | What it proves | Status |
|---|---|---|
| 0 — Account guardrails | Root MFA, no access keys, budget alerts | ✅ Done |
| 1 — Local gate | A secret is blocked before it leaves the laptop | ✅ Done |
| 2 — CI gates | gitleaks · Semgrep · Checkov · Trivy block bad changes | ✅ Done |
| 3 — OIDC + least privilege | GitHub deploys with short-lived creds; non-`main` branches are denied | ⏳ In progress |
| 4 — Signed supply chain + deploy | Only the scanned, cosign-verified digest is deployed | ⬜ Planned |
| 5 — Detection | Editing the deploy role triggers an email alert | ⬜ Planned |
| 6 — Write-up | Findings, lessons, what I'd do at scale | 🔄 Ongoing |

<!-- STAGE 3 DONE? Change the Stage 3 row to:
| 3 — OIDC + least privilege | GitHub deploys with short-lived creds; non-`main` branches are denied | ✅ Done |
and un-comment the T1/T2 evidence rows in the Evidence section below. -->

## Threat model

| # | Threat | Control | Gate (how it's proven) |
|---|--------|---------|------------------------|
| T1 | Leaked AWS keys in repo / CI secrets | GitHub OIDC → short-lived STS creds; no access keys exist | Repo has zero AWS secrets; role assumed per run |
| T2 | Any branch / fork can deploy | Trust policy pinned to `repo:ColinMKC/aws-secure-delivery-pipeline:ref:refs/heads/main` | Non-`main` branch fails `AssumeRoleWithWebIdentity` |
| T3 | Secrets committed in code | gitleaks (pre-commit **and** CI) | Planted fake key blocks the commit, and the CI build |
| T4 | Vulnerable code / base image | Semgrep (SAST), Trivy (image CVEs) | Finding fails the build → fix → passes |
| T5 | Insecure infrastructure | Checkov on Terraform; every skip carries a written justification | Planted misconfig fails the build |
| T6 | Image swapped between scan and deploy | Immutable ECR tags; deploy by digest; cosign sign + verify | Unsigned digest is refused |
| T7 | Attacker widens the deploy role | EventBridge rule on IAM changes → SNS email (detection-as-code) | Edit the role → alert arrives |
| T8 | Surprise AWS bill | AWS Budgets alerts; teardown with `terraform destroy` | Budget visible, alert email received |

## Architecture

```
dev ──commit──▶ pre-commit (gitleaks) ──push──▶ GitHub Actions
                                                 ├─ scan job (every PR + main): gitleaks · Semgrep · Checkov · build · Trivy
                                                 └─ deploy job (main only, skipped until the role exists)
                                                      │  OIDC token ──▶ STS ──▶ deploy role (least privilege)
                                                      ├─ build ▶ push to ECR (immutable tags) ▶ Trivy on the pushed digest
                                                      ├─ Syft SBOM ▶ cosign sign (keyless) ▶ cosign verify
                                                      └─ Lambda update-function-code @digest
CloudTrail ──▶ EventBridge (us-east-1) ──▶ SNS ──▶ email   [detection]
```

The pipeline **fails fast**: the first failed gate skips every step after it, so nothing unscanned is ever built or deployed.

## Evidence

| Threat | Proof | Screenshot |
|---|---|---|
| T3 | Local pre-commit hook blocks a fake AWS key | [stage1-gitleaks-blocked](docs/evidence/stage1-gitleaks-blocked.png) |
| T3 | CI blocks a secret even when the local hook is bypassed (`--no-verify`) | [stage2-gitleaks-ci-blocked](docs/evidence/stage2-gitleaks-ci-blocked.png) |
| T4 | Semgrep blocks a container running as root (real finding) | [stage2-semgrep-root-user](docs/evidence/stage2-semgrep-root-user.png) |
| T4 | Trivy blocks HIGH CVEs in AWS's official base image (real finding) | [stage2-trivy-base-image-cves](docs/evidence/stage2-trivy-base-image-cves.png) |
| T5 / T6 | Checkov blocks mutable ECR tags (`CKV_AWS_51`) → revert → green | [failed](docs/evidence/stage2-checkov-mutable-tags.png) · [fixed](docs/evidence/stage2-checkov-fixed.png) |
| — | All four gates green after the fixes | [stage2-all-gates-green](docs/evidence/stage2-all-gates-green.png) |
<!-- STAGE 3 DONE? Un-comment these two rows:
| T1 | Deploy job assumes the role via OIDC — no stored AWS keys | [stage3-oidc-deploy-green](docs/evidence/stage3-oidc-deploy-green.png) |
| T2 | A non-main branch is denied `AssumeRoleWithWebIdentity` | [stage3-non-main-denied](docs/evidence/stage3-non-main-denied.png) |
-->

<details>
<summary>Show the key screenshots</summary>

**Semgrep — container running as root**
![Semgrep missing-user finding](docs/evidence/stage2-semgrep-root-user.png)

**Trivy — HIGH CVEs in the official Lambda base image**
![Trivy base-image CVEs](docs/evidence/stage2-trivy-base-image-cves.png)

**gitleaks in CI — caught after the local hook was bypassed**
![gitleaks CI finding](docs/evidence/stage2-gitleaks-ci-blocked.png)

</details>

## Findings fixed

The most useful results were **real problems the gates caught**, not the planted tests:

| Finding | Gate | Fix |
|---|---|---|
| Container ran as **root** (no `USER` in the Dockerfile) | Semgrep `dockerfile.security.missing-user` | `USER 1000:1000` (numeric UID; the slim base image has no `useradd`) |
| Fixable **HIGH CVEs** in AWS's official Lambda Python base image (`openssl`, `pcre2`, `rpm`) | Trivy | `dnf upgrade --releasever=latest`. A plain upgrade did nothing, because Amazon Linux 2023 pins its repos to the image's release. |
| Go `stdlib` CVE in the bundled Lambda Runtime Interface Emulator | Trivy | Removed the binary: it's for local testing only, and Lambda never runs it |
| Upstream action renamed its tags, which broke CI | CI itself | Pinned `trivy-action` to an **immutable commit SHA** |
| Deploy job failed before the AWS role existed | CI itself | Deploy is skipped until `AWS_DEPLOY_ROLE_ARN` is configured |

## Cloud-native translation (for interviews)

| Here | At a real company |
|------|-------------------|
| OIDC role pinned to `main` | Per-environment roles, GitHub Environments with required reviewers |
| Checkov skip with justification | Policy-as-code exceptions tracked in a risk register |
| cosign verify in the pipeline | Admission control (Kyverno / ECS & EKS signature verification) |
| One EventBridge rule | Detection-as-code repo → SIEM / Security Hub |
| AWS Budgets alert | FinOps guardrails, SCPs |

## What I learned

1. **"Official image" ≠ "patched image."** AWS's own Lambda base image had fixable HIGH CVEs, and patching it taught me how Amazon Linux 2023 pins its repositories (deterministic upgrades).
2. **Tags are pointers someone else controls.** My first CI run broke because an upstream action renamed its tags, so third-party actions are pinned by commit SHA.
3. **Local hooks are a convenience; the CI gate is the control.** A secret committed with `--no-verify` was still caught in CI. And deleting a secret doesn't remove it from history, so a real leak means revoke and rotate.

## Roadmap

- [ ] Stage 3 — apply the OIDC trust + least-privilege deploy role, prove non-`main` is denied
- [ ] Stage 4 — first signed deploy; prove an unsigned digest is refused; pin the base image by digest
- [ ] Stage 5 — confirm the deploy-role tamper alert end-to-end
- [x] Pin all third-party actions by commit SHA, and pin the runner OS (`ubuntu-24.04`)

## Repo layout

```
.github/workflows/pipeline.yml   # scan + deploy jobs
.pre-commit-config.yaml          # local gitleaks hook
app/                             # Lambda handler + hardened Dockerfile
infra/                           # Terraform: OIDC, deploy role, ECR, Lambda, budget, detection
docs/evidence/                   # screenshots proving each gate
```

## Cost & teardown

Designed for about $0: Lambda, EventBridge, SNS email and CloudTrail event history fit in the free tier, and ECR keeps at most 5 images. Tear down when idle:

```bash
cd infra && terraform destroy
```
