# 🚀 Multicloud Build Action (Composite) — *Open Source* & Stable `@v1`

Build and optionally push Docker images to **AWS ECR**, **Azure ACR** and **Google Artifact Registry** from a single action, or write them to image files.  
Optimized for **self-hosted AKS/EKS** runners (with a BuildKit sidecar) and works on **GitHub-hosted** runners too.  
Uses **Buildx Bake** for parallel multi-image builds and reads default registries from inputs.

🧩 **Open Source:** Maintained by **GitOps Manager, S.L.**, this action is part of the [**GitOps Manager**](https://gitopsmanager.io) open-source toolchain — powering both community and enterprise automation for multi-cloud Kubernetes environments.

> **Official Release:** This marks the first stable release under the new versioning policy (see below).  
> **Stable:** Pin to `@v1`. Immutable releases (e.g., `v1.0.0`) are also available.


---

## 🌐 GitOps Manager™ Enterprise Platform

[**GitOps Manager Enterprise**](https://gitopsmanager.io) is the full platform that powers this open-source action.  
It’s a **turnkey GitOps automation platform** for AWS and Azure — combining open-source GitHub Actions, Kubernetes infrastructure automation, and global-scale CI/CD.

**Highlights:**
- Secure, opinionated **multi-cloud GitOps automation** for Kubernetes workloads.  
- Deep integration with **ArgoCD**, **Argo Workflows**, **Traefik**, **ECK**, and **Kubernetes Dashboard**.  
- Built for **high availability**, **autoscaling**, and **managed upgrades**.  
- Supports **Workload Identity**, **Pod Identity**, and **private, network-isolated clusters**.  
- Enables **global deployments**, **secret management**, and **production-grade infrastructure** with **zero vendor lock-in**.

🔗 Learn more: [https://gitopsmanager.io](https://gitopsmanager.io)


---

## ✅ Highlights - Multicloud Build Action

- 🐳 **Build once** and **push** to **AWS**, **Azure**, **Google Cloud**, every registry you give, or **build-only**.  
- 📦 **Image files**: `push: file` writes each image to a `.tar` for a later job to load or push, with no registry involved.  
- 🧺 **Buildx Bake**: parallel multi-image builds from either:
  - a single `{ image, build_file, path }` triple, or
  - a **JSON array** of `{ context, build_file, image_name }`.  
- 🧠 **Smart cache**: BuildKit cache targeted to **the cloud the runner is on** (via `detect-cloud`), with sensible fallback on GitHub-hosted runners.   
- 🧰 **ECR ensure**: auto-creates the ECR repository on first push if missing.  

---




## 🔑 Required permissions

No additional permissions are required for the credential sources that come from
the runner itself (Pod Identity, Workload Identity, MSI, static keys). This
action works with the default `contents: read` that GitHub gives every job.

**GitHub OIDC is the exception.** If you set `aws_ecr_oidc_role_arn`,
`azure_acr_oidc_client_id` or `gcp_ar_oidc_workload_identity_provider`, the
calling workflow must grant the token — a composite action cannot grant it for
itself:

```yaml
permissions:
  id-token: write
  contents: read
```

Without it the action fails and says so, rather than quietly falling back to a
stored key.

### Where to put it

On the job that runs the action, so the rest of the workflow keeps the
repository default. Declaring `permissions:` makes it **exhaustive** — every
scope you do not list becomes `none` — so a workflow-level block can silently
revoke what another job was relying on:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: gitopsmanager/multicloud-build-action@v1
        with:
          push: both
          image: team/svc-a
          aws_registry:             ${{ vars.AWS_ECR_REGISTRY }}
          aws_ecr_oidc_role_arn:    ${{ vars.AWS_ECR_OIDC_ROLE_ARN }}
          azure_registry:           ${{ vars.AZURE_ACR_REGISTRY }}
          azure_acr_oidc_client_id: ${{ vars.AZURE_ACR_OIDC_CLIENT_ID }}
          azure_acr_oidc_tenant_id: ${{ vars.AZURE_ACR_OIDC_TENANT_ID }}
```

**If this action runs inside a reusable workflow, the grant must come from the
workflow that CALLS it.** Permissions only ever narrow down a chain: a called
workflow cannot give itself a scope the caller withheld, so adding the block to
the inner job alone leaves `id-token` at `none`.

```yaml
# the TOP-level workflow
jobs:
  build:
    uses: my-org/shared-actions/.github/workflows/docker-build.yaml@v1
    permissions:
      id-token: write
      contents: read
```

None of these values are secret — a role ARN and a client id are useless without
the trust relationship — so they belong in organisation **variables**, not
secrets.

---

## 📦 External Actions Used

| Action                               | Pinned Version | Purpose                                                                                 |
|--------------------------------------|----------------|-----------------------------------------------------------------------------------------|
| `actions/checkout`                   | `v4`           | Check out source repo (and optionally a CD repo)                                       |
| `actions/github-script`              | `v7`           | Registry config, ACR REST login, ECR ensure (SigV4), input normalization, bake file gen |
| `aws-actions/amazon-ecr-login`       | `v2`           | Docker login to ECR (Pod Identity / IMDS / static keys)                                |
| `docker/setup-buildx-action`         | `v3`           | Setup Docker Buildx on GitHub-hosted runners                                           |
| `docker/bake-action`                 | `v6`           | Build & push with BuildKit Bake                                                        |
| `gitopsmanager/detect-cloud`         | `v1`           | Detect cloud provider (AWS / Azure / Google Cloud / unknown)                           |

> 🔒 **Pinning advice:**  
> - For most users, pinning to the **major tag** (e.g., `@v3`) is a good balance of stability + updates.  
> - For **strict reproducibility**, pin by **commit SHA** (e.g., `docker/bake-action@<sha>`).

---

## 🧩 Inputs

| Input                   | Required | Default      | Description                                                                                                   |
|-------------------------|:--------:|--------------|---------------------------------------------------------------------------------------------------------------|
| `image_details`         | ❌       |              | **JSON array** of `{context, build_file, image_name}`. If set, takes precedence.                              |
| `image`                 | ❌*      |              | Single image repository/name (e.g., `team/svc-a`). **Required unless** `image_details` is provided.           |
| `build_file`            | ❌       | `Dockerfile` | Dockerfile path (absolute or relative to `$GITHUB_WORKSPACE`).                                                |
| `path`                  | ❌       | `.`          | Build context directory (absolute or relative to `$GITHUB_WORKSPACE`).                                        |
| `tag`                   | ❌       | `""`         | Optional extra tag. Images are **always** tagged with `GITHUB_RUN_ID`; if set, this tag is added as well.     |
| `push`                  | ❌       | `both`       | Where the image goes: `aws` \| `azure` \| `gcp` \| `both` \| `all` \| `none` \| `file`. `both` and `all` mean the same: **every registry you give**, at least one. `none` builds without pushing. `file` writes image files (see below). |
| `output_dir`            | ❌       | `image-out`  | `push: file` only: the folder the image files are written to (absolute or relative to `$GITHUB_WORKSPACE`).  |
| `buildkit_cache_mode`   | ❌       | `max`        | Cache mode: `none` \| `min` \| `max`. Cache is skipped when `push` is `none` or `file`, or `buildkit_cache_mode=none`. |
| `extra_args`            | ❌       | `""`         | Additional args to pass to BuildKit/Bake (advanced).                                                          |
| `aws_registry`          | ❌       | `""`         | AWS ECR registry URL (e.g., `123456789012.dkr.ecr.eu-west-1.amazonaws.com`). **Required if** `push` includes `aws`. |
| `azure_registry`        | ❌       | `""`         | Azure ACR registry URL (e.g., `myacr.azurecr.io`). **Required if** `push` includes `azure`.                   |
| `gcp_registry`          | ❌       | `""`         | Google Artifact Registry repository, as `<location>-docker.pkg.dev/<project>/<repository>` (e.g., `europe-west1-docker.pkg.dev/my-project/images`). **Required if** `push` is `gcp`. The repository must already exist. |
| `aws_ecr_oidc_role_arn` | ❌       | `""`         | IAM role assumed via GitHub OIDC to push to ECR. **Setting it makes OIDC the ECR auth method.** Account and region come from `aws_registry`. |
| `aws_ecr_oidc_audience` | ❌       | `sts.amazonaws.com` | Audience requested for the GitHub token. Must appear in the IAM OIDC provider's client ID list.        |
| `azure_acr_oidc_client_id` | ❌    | `""`         | Client ID of the Entra app registration with a federated credential for this repo. **Setting it makes OIDC the ACR auth method.** Not the same identity as `azure_client_id`. |
| `azure_acr_oidc_tenant_id` | ❌    | `""`         | Tenant of that app registration. Falls back to `azure_tenant_id`.                                        |
| `azure_acr_oidc_audience`  | ❌    | `api://AzureADTokenExchange` | Audience requested for the GitHub token on the Azure exchange.                          |
| `gcp_ar_oidc_workload_identity_provider` | ❌ | `""` | Workload Identity Federation provider that trusts this repo, as `projects/<number>/locations/global/workloadIdentityPools/<pool>/providers/<provider>`. **Setting it makes OIDC the Artifact Registry auth method.** |
| `gcp_ar_oidc_service_account` | ❌ | `""`         | Service account to act as after the exchange, with Artifact Registry Writer on the repository. Empty: the federated identity itself is used and needs that role directly. |
| `gcp_ar_oidc_audience`  | ❌       | `""`         | Audience requested for the GitHub token on the Google exchange. Empty: `https://iam.googleapis.com/<provider>`. |
| `azure_client_id`       | ❌       | `""`         | Azure client ID (fallback when not using WI/MSI).                                                             |
| `azure_client_secret`   | ❌       | `""`         | Azure client secret (fallback).                                                                               |
| `azure_tenant_id`       | ❌       | `""`         | Azure tenant ID (fallback).                                                                                   |
| `aws_access_key_id`     | ❌       | `""`         | AWS access key (fallback when not using Pod Identity / node role).                                            |
| `aws_secret_access_key` | ❌       | `""`         | AWS secret key (fallback).                                                                                    |

\* `image` is required **unless** you set `image_details` (array mode).

## 📤 Outputs

| Output       | Description                                                                                                   |
|--------------|---------------------------------------------------------------------------------------------------------------|
| `image_tag`  | The tag every image got: the run ID. `tag`, when given, is a second tag on the same image.                     |
| `images`     | JSON array, one entry per image: `{"image_name", "tags": [every reference built], "file"}`. `file` is set with `push: file` only. |
| `output_dir` | `push: file` only: the folder the image files were written to, relative to `$GITHUB_WORKSPACE`.                |

---

## 📊 Collection of Usage Metrics

To understand adoption and improve our open-source tooling, **GitOps Manager** collects minimal, anonymized usage data from automated GitHub Actions that use our workflows and integrations.

### What We Collect
Each participating GitHub Action sends a small JSON payload containing:
- **Action Type** – `"build"` or `"deploy"`
- **GitHub Organization** and **Repository** names — sent over HTTPS, then hashed on receipt (HMAC-SHA256 with a secret key). Only the hashes are stored, and only totals are published.
- **Timestamp** of the event

Example of what is stored (after hashing):
```json
{
  "action": "build",
  "org": "11a6114071b1...",
  "repo": "3ad2023afd63...",
  "timestamp": "2025-10-20T19:04:18Z"
}
```

---

## 🔐 Auth (automatic selection)

- **Azure (ACR):** **GitHub OIDC** → AKS **Workload Identity** → node **MSI** (UAMI/SAI via IMDS) → **client secret** fallback.  
- **AWS (ECR):** **GitHub OIDC** → **Pod Identity** (EKS) → **node role** (IMDS) → **static access keys** fallback.
- **Google Cloud (Artifact Registry):** **GitHub OIDC** → the **metadata server** (GKE Workload Identity, or a VM's service account). There is no stored-key fallback.

GitHub OIDC is only attempted when you name an identity for that cloud, and then
it is the **only** method tried: naming a role, client id or provider says which identity
to use, so falling back to a different one would defeat the point of configuring
it. Set neither and the chains behave exactly as they always have.

Because the token comes from GitHub rather than from the cloud the runner sits
in, the same identity works **from anywhere** — an EKS pod pushing to ACR, an AKS
pod pushing to ECR, or a GitHub-hosted runner with no cloud identity at all. It
is also the only option here that stores no key and no secret.

> ⚠️ **Token Expiry Notice**  
> Credentials obtained from Pod Identity, Node MSI/IMDS, or other metadata sources typically **expire after about one hour**.  
> If your builds may run longer, break them into smaller Bake targets or sequential jobs to avoid mid-build authentication failures.

> On **GitHub-hosted** runners, use GitHub OIDC — it needs no stored credential.
> Azure client secret and AWS access keys remain supported for installations that
> have not set up federated identity yet.

---

## ☁️ Google Artifact Registry

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: actions/checkout@v4
  - uses: gitopsmanager/multicloud-build-action@v1
    with:
      image: team/svc-a
      push: gcp
      gcp_registry: europe-west1-docker.pkg.dev/my-project/images
      gcp_ar_oidc_workload_identity_provider: ${{ vars.GCP_AR_PROVIDER }}
      gcp_ar_oidc_service_account: ${{ vars.GCP_AR_SERVICE_ACCOUNT }}
```

What has to exist in Google Cloud:

- **The repository** (`images` above), format Docker. Unlike ECR it is not created for you; the images inside it are created on first push.
- **From a GitHub-hosted runner:** a Workload Identity Federation pool and provider for `https://token.actions.githubusercontent.com`, with an attribute condition that admits only your repository. Either give a service account that has **Artifact Registry Writer** on the repository and grant the federated identity **Workload Identity User** on it, or leave the service account empty and grant the writer role to the federated identity itself.
- **From a self-hosted runner in Google Cloud:** nothing extra. Leave the two `gcp_ar_oidc_*` inputs empty and the runner's own identity is used (GKE Workload Identity, or the VM's service account). It needs **Artifact Registry Writer** on the repository.

The image is pushed as `<gcp_registry>/<image name>:<tag>`.

---

## 📦 Writing images to files

`push: file` builds each image and writes it to `<output_dir>/<image name>.tar`, in the format `docker load` and `crane push` read. Nothing is pushed and no registry sign-in happens. A slash in the image name becomes an underscore in the file name.

Use it to hand an image from one job to another, for example from a GitHub-hosted runner to a self-hosted one that can reach a registry the first cannot:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      image_tag: ${{ steps.build.outputs.image_tag }}
    steps:
      - uses: actions/checkout@v4
      - id: build
        uses: gitopsmanager/multicloud-build-action@v1
        with:
          image: team/svc-a
          push: file
      - uses: actions/upload-artifact@v4
        with:
          name: images
          path: ${{ steps.build.outputs.output_dir }}
          retention-days: 1

  push:
    needs: build
    runs-on: my-self-hosted-runner
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: images
          path: image-out
      - run: crane push image-out/team_svc-a.tar registry.internal:5000/team/svc-a:${{ needs.build.outputs.image_tag }}
```

No build cache is used with `push: file`, because there is no registry to keep it in.

---

## 🛠 What the action does

1. **Detects cloud** (`azure` / `aws` / `gcp` / `unknown`) using `gitopsmanager/detect-cloud@v1`.  
2. **Normalizes inputs** (single image or array) → generates `docker-bake.json`.  
3. **Provider-aware cache**: chooses exactly **one** registry for cache (`cache-to` / `cache-from`).  
4. **Logs into registries**:
   - **ACR:** REST flow (no `az`) with WI/MSI/secret.
   - **ECR:** Ensures repo exists (SigV4) and logs in (identity or keys).
   - **Artifact Registry:** REST flow (no `gcloud`) with GitHub OIDC or the metadata server.
5. **Runs Buildx Bake** with `source: .`, then pushes, or writes image files, as requested.

---

## 🔢 Versioning Policy — Official Release

Starting with this release, all future versions follow the new **stable semantic tagging policy**.

Previously, tags like `v1`, `v1.4`, and `v1.4.7` might have moved unpredictably.  
From now on, they will always follow these simple, reliable rules:

| Tag | Moves When | Purpose |
|------|-------------|----------|
| **`v1`** | Any new release in the `v1.x.x` series | Always points to the latest stable release in the major version line. |
| **`v1.4`** | A new patch in the same minor version (e.g. `v1.4.7 → v1.4.8`) | Stays within that feature line. Receives only bug fixes and optimizations — no breaking changes. |
| **`v1.4.7`** | Never | Fully immutable and reproducible. |

### How to choose
- **`@v1`** → Always up to date with the newest non-breaking changes.  
- **`@v1.4`** → Stable feature line with fixes only.  
- **`@v1.4.7`** → Frozen snapshot for exact reproducibility.

All tags will now **increment forward permanently** — no re-use or re-tagging of old versions.  
This marks the **official release** of the action under the **GitOps Manager** stable versioning model.



## 🧾 License

MIT © 2025 GitOps Manager, S.L. — see `LICENSE`.
