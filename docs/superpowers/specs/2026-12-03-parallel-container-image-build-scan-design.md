# Parallel Container Image Build and Scan Design

## Goal

Run backend and frontend image builds and Trivy scans concurrently, with separate
GitHub Actions job results, while publishing only the exact images that passed
their scans.

## Design

Replace the combined `build-and-scan` job in
`.github/workflows/container-images.yml` with two independent jobs:
`build-and-scan-backend` and `build-and-scan-frontend`. Each job checks out the
repository, sets up Buildx, builds its runtime image, scans it with the existing
Trivy settings, and uploads that image as a distinct artifact.

The frontend job alone validates and passes `VITE_API_URL`. Both jobs retain the
current local image names, SHA tags, runtime targets, and HIGH/CRITICAL scan
thresholds. The publish job depends on both build-and-scan jobs, downloads both
artifacts, and pushes those images without rebuilding them.

## Behavior and scope

- Backend and frontend build/scan jobs can run concurrently and report failures
  independently.
- Publishing still runs only for pushes to `main`, and only after both scans
  succeed.
- Pull request and push triggers, GHCR names/tags, permissions, and Trivy
  behavior remain unchanged.
- No Dockerfile, Compose, application, or production configuration changes are
  part of this work.

## Verification

- Validate the workflow YAML and inspect the resulting job dependencies.
- Confirm each build-and-scan job uploads a uniquely named image artifact and
  that publish waits for both and downloads both artifacts.
