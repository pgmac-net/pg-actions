# pg-actions

Where I store my re-usable actions

In here, there is:

# Slack Notifications

Two reusable workflows that handle Slack notifications for GitHub Actions runs. They post a start message when a workflow begins and update it with the final status, timing, and colour when it finishes.

## slack-notify-start

Posts an initial "In Progress" Slack message via `chat.postMessage` and outputs the timing values needed by `slack-notify-end`.

### Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `channel` | No | `C01UGQ98P9U` | Slack channel ID to post to |

### Secrets

| Name | Required | Description |
|------|----------|-------------|
| `SLACK_BOT_TOKEN` | Yes | Slack bot token with `chat:write` permission |

### Outputs

| Name | Description |
|------|-------------|
| `ts` | Slack message timestamp — pass to `slack-notify-end` |
| `start` | Start time as epoch seconds — pass to `slack-notify-end` |
| `startfmt` | Start time formatted as ISO-8601 — pass to `slack-notify-end` |

### Usage

```yaml
jobs:
  slack-start:
    uses: pgmac-net/pg-actions/.github/workflows/slack-notify-start.yml@main
    secrets: inherit

  run:
    needs: [slack-start]
    runs-on: self-hosted
    steps:
      - run: echo "do the work here"

  slack-end:
    if: always()
    needs: [slack-start, run]
    uses: pgmac-net/pg-actions/.github/workflows/slack-notify-end.yml@main
    with:
      ts: ${{ needs.slack-start.outputs.ts }}
      start: ${{ needs.slack-start.outputs.start }}
      startfmt: ${{ needs.slack-start.outputs.startfmt }}
      status: ${{ needs.run.result }}
    secrets: inherit
```

For multi-job workflows where you want the overall status to reflect several parallel jobs:

```yaml
  slack-end:
    if: always()
    needs: [slack-start, job-a, job-b, job-c]
    uses: pgmac-net/pg-actions/.github/workflows/slack-notify-end.yml@main
    with:
      ts: ${{ needs.slack-start.outputs.ts }}
      start: ${{ needs.slack-start.outputs.start }}
      startfmt: ${{ needs.slack-start.outputs.startfmt }}
      status: ${{ (needs.job-a.result == 'failure' || needs.job-b.result == 'failure' || needs.job-c.result == 'failure') && 'failure' || (needs.job-a.result == 'cancelled' || needs.job-b.result == 'cancelled' || needs.job-c.result == 'cancelled') && 'cancelled' || 'success' }}
    secrets: inherit
```

## slack-notify-end

Updates the Slack message posted by `slack-notify-start` with the final status, colour, and timing information.

### Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `channel` | No | `C01UGQ98P9U` | Slack channel ID |
| `ts` | Yes | — | Slack message timestamp from `slack-notify-start` |
| `start` | Yes | — | Start time as epoch seconds from `slack-notify-start` |
| `startfmt` | Yes | — | Start time formatted as ISO-8601 from `slack-notify-start` |
| `status` | Yes | — | Overall job status: `success`, `failure`, or `cancelled` |

### Secrets

| Name | Required | Description |
|------|----------|-------------|
| `SLACK_BOT_TOKEN` | Yes | Slack bot token with `chat:write` permission |

### Status colours

| Status | Slack colour | Icon |
|--------|-------------|------|
| `success` | `good` (green) | ✅ |
| `failure` | `danger` (red) | 🛑 |
| `cancelled` | `warning` (yellow) | ⚠ |
| anything else | `grey` | ❓ |

---

# OpenSSF Scorecard

Two reusable workflows that run [OpenSSF Scorecard](https://scorecard.dev/) security checks against your repository. Results are kept local — nothing is published to the OpenSSF public API.

## scorecard-public

For **public** repositories. Runs the full Scorecard check suite, uploads results as an artifact, and uploads the SARIF report to the GitHub Security tab.

Also runs automatically on push to `main`/`master` and on a weekly schedule (Sunday midnight AEST) when used directly in `pg-actions`.

### Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `runs-on` | No | `ubuntu-latest` | Runner label |

### Permissions required in caller

```yaml
permissions:
  security-events: write
  contents: read
  actions: read
```

### Usage

```yaml
jobs:
  scorecard:
    uses: pgmac-net/pg-actions/.github/workflows/scorecard-public.yml@main
```

---

## scorecard-private

For **private** repositories. Runs Scorecard checks and uploads results as an artifact only. The GitHub Security tab upload is skipped (GHAS code scanning requires a paid plan for private repos).

Only callable via `workflow_call` — no standalone schedule trigger.

### Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `runs-on` | No | `ubuntu-latest` | Runner label |

### Permissions required in caller

```yaml
permissions:
  contents: read
  actions: read
```

### Usage

```yaml
jobs:
  scorecard:
    uses: pgmac-net/pg-actions/.github/workflows/scorecard-private.yml@main
```

---

# sbom

This will:

- create a SBoM of your repo
- Attest this SBoM
- Upload the SBoM as an artefact to your repo
- Upload the SBoM to Dependency Track
- Scan the SBoM for any known vulnerabilities in your dependencies

A second job will then:

- Pull down the SBoM artefact
- Verify the artefact attestation
- Scan the SBoM for any known vulnerabilities in your dependencies
- Save the results (as a SARIF file) and upload to the GHAS Security tab of your repo, making the dependencies known vulnerabilities visible

## Dependency Track project tags

The Dependency Track project is tagged on upload so vulnerabilities can be prioritised by where the code runs (pgmac-net/homelabia#267):

| Tag | Source |
|---|---|
| `source:repo` | always added |
| `repo:<owner>/<name>` | always added |
| `exposure:public` or `exposure:internal` | the `project-tags` input |

```yaml
jobs:
  sbom:
    uses: pgmac-net/pg-actions/.github/workflows/sbom.yml@<sha>
    with:
      project-tags: "exposure:public"
    secrets: inherit
```

The project is named after the repository and its version is the branch name, with the default branch marked latest, so a repo is one project. Pull requests do not upload to Dependency Track (they still build and scan the SBoM). Versions uploaded before this change are named after commit SHAs and can be deleted by hand.

A project with no `exposure:` tag is treated as public. Dependency Track applies tags when the project is created, so a tag added to an existing project may not appear until the audit (`dt-audit`) finds it and it is set by hand or by the sbom-scanner tag sync.

## Public repositories (public-self-hosted runners)

Public repositories can't use the `self-hosted` runners. They run on `public-self-hosted`, which is
isolated from the homelab network apart from the registry, Dependency Track's API server and the
macro SSH port (pgmac-net/homelabia#629). Those runners can't reach `https://<DT_HOST>` (the
ingress), so a public caller passes both inputs:

```yaml
    with:
      runs-on: public-self-hosted
      dt-api-url: http://dependency-track-api-server.ci.svc.cluster.local:8080
```

`DT_HOST` is still needed: it makes the project link in the job summary. pg-actions' own push and
pull-request runs use the public runners and the in-cluster API without inputs.

# image-sbom

A reusable workflow that builds a CycloneDX SBoM of a **container image, by digest**, with trivy and uploads it to Dependency Track as an image project (pgmac-net/pg-actions#202). It does not replace `sbom.yml`, which scans a directory.

It names the project the way the daily cluster scanner does (pgmac-net/sbom-scanner), so the scanner skips a digest CI already uploaded:

| | |
|---|---|
| Project name | the fully qualified image repository, e.g. `macro.int.pgmac.net:5000/budgeteer` |
| Project version | `<tag>@sha256:<digest>` (`@sha256:<digest>` with no tag) |
| Tags | `source:image`, `image:<repository>`. Exposure is set by the cluster scanner from the Cloudflare tunnel |

```yaml
jobs:
  build:
    runs-on: self-hosted
    outputs:
      digest: ${{ steps.push.outputs.digest }}
    steps:
      - id: push
        uses: docker/build-push-action@<sha>
        with: ...

  image-sbom:
    needs: build
    if: startsWith(github.ref, 'refs/tags/')
    uses: pgmac-net/pg-actions/.github/workflows/image-sbom.yml@<sha>
    with:
      image: macro.int.pgmac.net:5000/budgeteer
      digest: ${{ needs.build.outputs.digest }}
      tag: ${{ github.ref_name }}
    permissions:
      id-token: write
      attestations: write
      contents: read
    secrets: inherit
```

| Input | Default | |
|---|---|---|
| `image` | required | Fully qualified repository, no tag or digest |
| `digest` | required | `sha256:<64 hex>`, the `digest` output of `docker/build-push-action` |
| `tag` | empty | Used in the Dependency Track version |
| `runs-on` | `self-hosted` | Must reach the registry and Dependency Track |
| `dt-api-url` | `https://<DT_HOST>` | Dependency Track API base URL for the upload; public repos pass the in-cluster API server |
| `insecure-registry` | `false` | trivy `--insecure` for a registry with an untrusted certificate |
| `sbom-retention-days` | `7` | Artefact retention |

- **Pull requests** build and check the SBoM but never upload (as `sbom.yml`).
- **Public repositories** also attest the image with its SBoM (`actions/attest-sbom`, recorded on GitHub only). The step runs when `github.event.repository.visibility == 'public'`; in a reusable workflow that is the *caller's* repository, so private repositories skip it with no configuration.
- **No gating.** The workflow records the SBoM and never fails on findings; a caller decides what blocks a release (run a trivy vulnerability scan as a separate job).
- trivy is pinned to the version in the cluster scanner image, so both produce the same BOM, and exact duplicate components are dropped (Dependency Track 5 rejects them).

## What this isn't

This is not a SAST of your code, or the dependencies code.
It just scans for your dependenices (via the SBoM discovery) and maps your versions against known CVE's.

This is not a version upgrading tool
Other tools are better for that.
EG:
* DependaBot
* RenovateBot (You may notice some renovatebot stuff in here)

---

# Dependabot Alert Management

Two workflows that together automate the response to Dependabot security alerts. The orchestrator (`dependabot-alert.yml`) is adopted per repo — copied in by hand, see below — and fans out to the reusable worker (`dependabot-management.yml`) once per high/critical open alert.

> **Adoption is manual and currently limited to this repo.** An earlier design distributed the orchestrator via `terraform-github`, but that was never wired up and the dead configuration has since been removed (pgmac-net/terraform-github#20). Any repo that wants this pipeline needs the file copied in.

For each alert the system will:

1. Check the repo for an open issue matching the GHSA ID — skip if found
2. Create a GitHub issue in the affected repo, labelled `security`, `dependencies` and `severity:<level>`
3. Check for an existing fix PR — skip if found
4. Run Claude Code on a new branch to update the vulnerable package and lock files
5. Open a draft PR that closes the issue on merge

## dependabot-alert.yml

The per-repo orchestrator. Fetches all open high/critical Dependabot alerts and calls `dependabot-management.yml` once per alert via a matrix strategy. The copy in this repo is `workflow_dispatch` only; the snippet below adds the 6-hourly schedule that a real adopting repo wants.

This workflow is **not** callable — copy it directly into each repo's `.github/workflows/` directory. It requires no configuration; all secrets flow through via `secrets: inherit`.

### Permissions required in caller repo

```yaml
permissions:
  contents: write
  issues: write
  pull-requests: write
```

### Secrets required

| Name | Required | Description |
|------|----------|-------------|
| `CLAUDE_CODE_OAUTH_TOKEN` | No | Claude Code OAuth token — PR creation is skipped if absent |

### Usage

```yaml
# .github/workflows/dependabot-alert.yml
name: Dependabot Alert Management

on:
  schedule:
    - cron: '0 */6 * * *'
  workflow_dispatch:

permissions:
  contents: write
  issues: write
  pull-requests: write

jobs:
  get-alerts:
    name: List High/Critical Alerts
    runs-on: ubuntu-latest
    outputs:
      matrix: ${{ steps.alerts.outputs.matrix }}
      has_alerts: ${{ steps.alerts.outputs.has_alerts }}
    steps:
      - name: Fetch open high/critical Dependabot alerts
        id: alerts
        env:
          GH_TOKEN: ${{ github.token }}
          REPO: ${{ github.repository }}
        run: |
          ALERTS=$(gh api "/repos/${REPO}/dependabot/alerts" \
            --jq '[.[] | select(.state == "open") | select(.security_vulnerability.severity | test("^(high|critical)$"))]')
          COUNT=$(echo "$ALERTS" | jq 'length')
          echo "Found ${COUNT} high/critical open alert(s)"
          if [ "$COUNT" -eq 0 ]; then
            echo "has_alerts=false" >> "$GITHUB_OUTPUT"
            echo "matrix={\"include\":[]}" >> "$GITHUB_OUTPUT"
          else
            echo "has_alerts=true" >> "$GITHUB_OUTPUT"
            MATRIX=$(echo "$ALERTS" | jq -c '{include: [.[] | {
              alert_number: (.number | tostring),
              package_name: .dependency.package.name,
              package_ecosystem: .dependency.package.ecosystem,
              severity: .security_vulnerability.severity,
              summary: .security_advisory.summary,
              cve_id: (.security_advisory.cve_id // ""),
              ghsa_id: .security_advisory.ghsa_id,
              vulnerable_version_range: .security_vulnerability.vulnerable_version_range,
              first_patched_version: (.security_vulnerability.first_patched_version.identifier // "")
            }]}')
            echo "matrix=${MATRIX}" >> "$GITHUB_OUTPUT"
          fi

  manage:
    name: Process Alert
    needs: get-alerts
    if: needs.get-alerts.outputs.has_alerts == 'true'
    strategy:
      matrix: ${{ fromJSON(needs.get-alerts.outputs.matrix) }}
      fail-fast: false
    uses: pgmac-net/pg-actions/.github/workflows/dependabot-management.yml@main
    with:
      alert_number: ${{ matrix.alert_number }}
      package_name: ${{ matrix.package_name }}
      package_ecosystem: ${{ matrix.package_ecosystem }}
      severity: ${{ matrix.severity }}
      summary: ${{ matrix.summary }}
      cve_id: ${{ matrix.cve_id }}
      ghsa_id: ${{ matrix.ghsa_id }}
      vulnerable_version_range: ${{ matrix.vulnerable_version_range }}
      first_patched_version: ${{ matrix.first_patched_version }}
    secrets: inherit
```

---

## dependabot-management.yml

The reusable worker. Called once per alert by `dependabot-alert.yml`. Creates the GitHub issue and (when `CLAUDE_CODE_OAUTH_TOKEN` is available) opens a draft fix PR via Claude Code.

Can also be called directly from any workflow that already has alert metadata.

### Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `alert_number` | Yes | — | Dependabot alert number |
| `package_name` | Yes | — | Vulnerable package name |
| `package_ecosystem` | Yes | — | Package ecosystem (`npm`, `pip`, `maven`, etc.) |
| `severity` | Yes | — | `critical` or `high` |
| `summary` | Yes | — | Short vulnerability description |
| `cve_id` | No | `""` | CVE identifier if available |
| `ghsa_id` | Yes | — | GitHub Security Advisory ID (used as the dedup key) |
| `vulnerable_version_range` | Yes | — | Affected version range |
| `first_patched_version` | No | `""` | First version containing the fix |

### Secrets

| Name | Required | Description |
|------|----------|-------------|
| `CLAUDE_CODE_OAUTH_TOKEN` | No | Claude Code OAuth token — PR creation is skipped if absent; manual fix is required |

### Usage

```yaml
jobs:
  manage:
    uses: pgmac-net/pg-actions/.github/workflows/dependabot-management.yml@main
    with:
      alert_number: "42"
      package_name: "lodash"
      package_ecosystem: "npm"
      severity: "critical"
      summary: "Prototype Pollution in lodash"
      ghsa_id: "GHSA-jf85-cpcp-j695"
      cve_id: "CVE-2019-10744"
      vulnerable_version_range: "< 4.17.12"
      first_patched_version: "4.17.12"
    secrets: inherit
```

### What happens without `CLAUDE_CODE_OAUTH_TOKEN`

The GitHub issue is still created. The fix PR step is skipped and the issue URL is printed to the job log for manual action.

---

# Security and maintenance of this repo

- All third-party and GitHub-owned actions are pinned to a full commit SHA with a `# vX.Y.Z` comment.
  Renovate (`helpers:pinGitHubActionDigests`) keeps the pins current; Dependabot also covers `github-actions`.
- Every workflow declares a top-level `permissions: contents: read`; jobs request extra scopes only where needed.
  The `sbom` reusable workflow no longer needs `id-token`/`attestations: write` in the scan job or `security-events: write`
  in the SBoM job, so callers may grant less than before (the attest step in the SBoM job still needs `id-token` and `attestations: write`).
- `zizmor.yml` runs static analysis over the workflows and uploads SARIF to the Security tab.
- See [SECURITY.md](SECURITY.md) for how to report a vulnerability.
