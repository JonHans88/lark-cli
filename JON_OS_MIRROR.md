# Jon OS Mirror Notes｜Lark CLI

This repository is Jon's public GitHub Fork of the official Lark CLI source:

- Upstream: https://github.com/larksuite/cli
- Fork: https://github.com/JonHans88/lark-cli
- License: MIT; retain upstream copyright and license notices.

## Branch and tag policy

- `main`: control branch for this mirror workflow and Jon's mirror notes. Do not force-sync this branch from upstream.
- `upstream-main`: exact snapshot of upstream `main`, updated by GitHub Actions.
- Git tags: upstream version tags are mirrored without force. A moved upstream tag causes the run to fail for manual review.
- The workflow never installs, builds, or executes the mirrored source as a deployment action.

## Automation

Workflow: [Mirror upstream Lark CLI](.github/workflows/lark-cli-upstream-mirror.yml)

- Schedule: daily at 03:41 UTC.
- Manual trigger: GitHub Actions → Mirror upstream Lark CLI → Run workflow.
- Uses a repository-scoped Fine-grained PAT stored as Actions secret `UPSTREAM_SYNC_TOKEN`.
- Required PAT permissions, only for this repository: Contents read/write and Workflows read/write.
- The token must never be committed, logged, or shared in chat.

## One-time setup

1. Create a Fine-grained PAT owned by `JonHans88`.
2. Restrict repository access to this repository only.
3. Grant Contents: Read and write; Workflows: Read and write.
4. Add it under Settings → Secrets and variables → Actions as `UPSTREAM_SYNC_TOKEN`.
5. Run the workflow manually once and verify the result.

## Version policy

- Source mirror and deployed CLI version are separate.
- Production/local installation remains pinned to a reviewed stable release (currently v1.0.101).
- Beta/prerelease versions are not automatically installed.
- Upstream changes are mirrored for preservation and review, not automatic deployment.

## Security

Do not commit App IDs if they are private, App Secrets, access tokens, refresh tokens, Verification Tokens, Encrypt Keys, cookies, personal data, or Jon OS private business/research files. This public Fork is for upstream open-source source preservation only.
