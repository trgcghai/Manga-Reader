# Parallel Container Image Build and Scan Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and scan backend and frontend images concurrently while allowing GHCR publishing only after both scans pass.

**Architecture:** Split the combined image job into two independent GitHub Actions jobs, each of which builds, scans, and uploads its own image tarball. Make the publish job depend on both jobs and load both scanned artifacts instead of rebuilding.

**Tech Stack:** GitHub Actions, Docker Buildx, Trivy, upload-artifact/download-artifact, Python PyYAML.

---

### Task 1: Split image build and scan into independent jobs

**Files:**
- Modify: `.github/workflows/container-images.yml`

- [x] **Step 1: Replace the combined build-and-scan job**

Replace `build-and-scan` with the two following independent jobs. Keep the existing workflow triggers, global permissions, image names/tags, action versions, and Trivy settings unchanged:

```yaml
  build-and-scan-backend:
    name: Build and scan backend
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Check out repository
        uses: actions/checkout@v7.0.1

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4.4.1

      - name: Build backend runtime image
        uses: docker/build-push-action@v7.4.0
        with:
          context: ./backend
          file: ./backend/Dockerfile
          target: runtime
          load: true
          tags: local/manga-reader-backend:${{ github.sha }}

      - name: Scan backend image with Trivy
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          image-ref: local/manga-reader-backend:${{ github.sha }}
          format: table
          exit-code: "1"
          severity: HIGH,CRITICAL
          vuln-type: os,library
          ignore-unfixed: false

      - name: Save scanned backend image
        run: docker save --output "$RUNNER_TEMP/backend.tar" "local/manga-reader-backend:${GITHUB_SHA}"

      - name: Upload scanned backend image
        uses: actions/upload-artifact@v7.0.2
        with:
          name: scanned-backend-image
          path: ${{ runner.temp }}/backend.tar
          if-no-files-found: error
          retention-days: 5
          compression-level: 0

  build-and-scan-frontend:
    name: Build and scan frontend
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Check out repository
        uses: actions/checkout@v7.0.1

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4.4.1

      - name: Require frontend API URL
        shell: bash
        env:
          VITE_API_URL: ${{ vars.VITE_API_URL }}
        run: |
          if [ -z "$VITE_API_URL" ]; then
            echo "::error::Set the VITE_API_URL repository variable before building the frontend image."
            exit 1
          fi

      - name: Build frontend runtime image
        uses: docker/build-push-action@v7.4.0
        with:
          context: ./frontend
          file: ./frontend/Dockerfile
          target: runtime
          load: true
          tags: local/manga-reader-frontend:${{ github.sha }}
          build-args: |
            VITE_API_URL=${{ vars.VITE_API_URL }}

      - name: Scan frontend image with Trivy
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          image-ref: local/manga-reader-frontend:${{ github.sha }}
          format: table
          exit-code: "1"
          severity: HIGH,CRITICAL
          vuln-type: os,library
          ignore-unfixed: false

      - name: Save scanned frontend image
        run: docker save --output "$RUNNER_TEMP/frontend.tar" "local/manga-reader-frontend:${GITHUB_SHA}"

      - name: Upload scanned frontend image
        uses: actions/upload-artifact@v7.0.2
        with:
          name: scanned-frontend-image
          path: ${{ runner.temp }}/frontend.tar
          if-no-files-found: error
          retention-days: 5
          compression-level: 0
```

- [x] **Step 2: Gate publishing on both scans and load both artifacts**

Change the existing publish job dependency and replace its single artifact download/load steps:

```yaml
    needs:
      - build-and-scan-backend
      - build-and-scan-frontend
```

```yaml
      - name: Download scanned backend image
        uses: actions/download-artifact@v8.0.2
        with:
          name: scanned-backend-image
          path: ${{ runner.temp }}/scanned-images/backend

      - name: Download scanned frontend image
        uses: actions/download-artifact@v8.0.2
        with:
          name: scanned-frontend-image
          path: ${{ runner.temp }}/scanned-images/frontend

      - name: Load scanned images
        run: |
          docker load --input "$RUNNER_TEMP/scanned-images/backend/backend.tar"
          docker load --input "$RUNNER_TEMP/scanned-images/frontend/frontend.tar"
```

Keep the existing publish condition, GHCR login, image SHA/`latest` tags, and push commands unchanged.

- [x] **Step 3: Validate workflow structure**

Run:

```powershell
python -c "import yaml; from pathlib import Path; w=yaml.safe_load(Path('.github/workflows/container-images.yml').read_text()); j=w['jobs']; names={'build-and-scan-backend', 'build-and-scan-frontend'}; assert names <= j.keys(); assert all(not j[name].get('needs') for name in names); assert set(j['publish']['needs']) == names; uploads={s['with']['name'] for name in names for s in j[name]['steps'] if s.get('uses', '').startswith('actions/upload-artifact@')}; downloads={s['with']['name'] for s in j['publish']['steps'] if s.get('uses', '').startswith('actions/download-artifact@')}; assert uploads == downloads == {'scanned-backend-image', 'scanned-frontend-image'}; loads=[s.get('run', '') for s in j['publish']['steps'] if 'docker load --input' in s.get('run', '')]; assert len(loads) == 1 and loads[0].count('docker load --input') == 2; print('Image jobs are independent; publish waits for and loads both scanned artifacts.')"
git diff --check
```

Expected: the Python check prints its success message and `git diff --check` exits with status 0. Review the workflow diff to confirm each image job uploads a uniquely named artifact, the frontend job alone validates `VITE_API_URL`, and publish loads both artifacts before tagging or pushing. Do not commit unless explicitly requested.
