# SWE-rebench -> ACR Mirror Workflow

Mirrors curriculum-ordered `swerebench/*` Docker images into a private container registry via GitHub Actions + `skopeo copy` (idempotent, 4-way parallel).

## Required Repository Secrets
- `ACR_REPO`: Target registry repository (`<host>/<namespace>/<repo>`)
- `ACR_USER`: Registry username
- `ACR_PASS`: Registry password
- *(Optional)* `DOCKERHUB_USER` / `DOCKERHUB_TOKEN` to avoid Docker Hub anonymous rate limits

## Usage
Trigger **Actions → Sync SWE-rebench Images to Aliyun ACR → Run workflow** with desired `start_index`, `count`, and `include_dev`.
