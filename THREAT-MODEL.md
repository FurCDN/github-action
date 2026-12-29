# Threat model: FurCDN GitHub Action
<!-- threat-model-format: 1 -->

## System
Owner-review draft. A composite GitHub Action runs Bash in the caller's job. It purges cache, uploads certificates or deploys Pages through the v1 API.
The caller supplies secrets and chooses the API base, target and build directory. These are privileged choices, not properties of a branch name.
Runner isolation, workflow approvals and the selected API origin are trusted deployment decisions (assumed).
The test workflow and shell test scripts are not deployment steps.

## Principals
- P1 Build contributor: Controls: proposed files, ref names and messages. Trusted for: proposed content only.
- P2 API service: Controls: response status, JSON, deployment IDs and purge counts. Trusted for: results at the configured destination.
- P3 Workflow owner: Controls: action revision, inputs, job permissions and secrets. Trusted for: selecting the operation and destination.
- P4 Runner operator and action publisher: Controls: runtime tools, environment and shipped scripts. Trusted for: executing the approved job (assumed).

## Assets
- A1 API key and certificate private key: access to CDN resources and domain identity.
- A2 Target domain, cache contents and Pages releases: availability and publication integrity.
- A3 Job logs, temporary files and outputs: confidentiality and reliable signals for later steps.

## Wanted
- W1 (assumed) Disclosure of key material outside the intended job and service. Where: S1, S2. Why: those credentials outlive a step.
- W2 (assumed) A selective purge reported as successful for the wrong scope. Where: S1, S3. Why: downstream releases depend on cache state.
- W3 (assumed) A different artifact or site published than the caller selected. Where: S2, S3. Why: build content becomes externally visible.

## Not wanted

## Validation
- V1 (assumed) Record the synthetic workflow inputs, operation, destination, archive listing and parsed outputs. Distinguish partial node acknowledgement from total success.
- V2 (assumed) Use an isolated runner with dummy PEM data, a local API double and temporary output files. See `scripts/test-purge.sh` and `scripts/test-pages-deploy.sh`.

## Surfaces
### S1 Operation dispatch, purge and TLS upload
- paths: `action.yml`
- reached by: P1, P3, P4
- input: Action name, API base, credentials, domain ID, selectors and PEM values.
- invariants:
  - I1 The non-Pages step accepts purge or upload-ssl and requires a positive domain ID. Enforced: `action.yml` step `run`.
  - I2 Purge selectors are trimmed and limited by entry length and aggregate count. An empty normalized selection means a full purge. Enforced: `action.yml` `purge_normalize`, `purge_validate` and the purge branch.
- sinks: Authenticated purge and certificate requests, runner masking commands.

### S2 Pages artifact and deployment
- paths: `action.yml`, `scripts/pages-deploy.sh`
- reached by: P1, P3, P4
- input: Site slug, directory contents, branch, message, creation flag and API settings.
- invariants:
  - I3 Validate the slug, require a root index, reject discovered symlinks and bound files and bytes before packaging. Enforced: `scripts/pages-deploy.sh` preflight before `tar`.
  - I4 Encode branch and message as query values; request creation only when explicitly selected. Enforced: `scripts/pages-deploy.sh` `urlencode` and `create_site`.
- sinks: Workspace reads, temporary archive and authenticated deployment upload.

### S3 API acknowledgement and job outputs
- paths: `action.yml`, `scripts/pages-deploy.sh`
- reached by: P2, P3, P4
- input: HTTP status, response body and runner output destination.
- invariants:
  - I5 The purge result must match the requested mode and include at least one successful node; partial coverage produces a warning. Enforced: `action.yml` step `run` count checks.
  - I6 Pages success requires HTTP success, JSON and a deployment ID. Enforced: `scripts/pages-deploy.sh` `json_field` and `deployment_id` check.
- sinks: Step exit status, logs and GitHub outputs consumed by other jobs.

## Global invariants
- G1 Both operation paths require a nonempty API key and register it for runner masking. Enforced: `action.yml` `mask_input` and `scripts/pages-deploy.sh` `add-mask`. Masking is not a runner isolation guarantee.
