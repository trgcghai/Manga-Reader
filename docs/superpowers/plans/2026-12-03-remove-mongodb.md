# Remove MongoDB Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Remove MongoDB from active application code, dependencies, and configuration so the app starts and reports health without MongoDB.

**Architecture:** PostgreSQL/TypeORM remains the business-data store. Remove the Mongoose startup connection and health probe; keep `/health` checking PostgreSQL, Redis, and object storage. Clean tracked environment examples, Compose, dependencies, and current README claims while preserving historical specs/plans and the ignored local `backend/.env`.

**Tech Stack:** NestJS, TypeScript, TypeORM, Jest, npm, Docker Compose.

---

### Task 1: Remove MongoDB from the health contract

**Files:**
- Modify: `backend/src/health.controller.spec.ts`
- Modify: `backend/test/app.e2e-spec.ts`
- Modify: `backend/src/health.controller.ts`
- Modify: `backend/src/app.module.ts`

- [ ] **Step 1: Add a failing unit test for health without MongoDB**

In `backend/src/health.controller.spec.ts`, retain the existing test helper’s Mongo connection mock for this red step. Add a test that sets `mongoReadyState: 0` and expects the health response without a MongoDB property:

```typescript
it('returns ok without a MongoDB connection', async () => {
  const { controller } = createController({ mongoReadyState: 0 });

  await expect(controller.getHealth()).resolves.toEqual({
    status: 'ok',
    postgres: 'connected',
    redis: 'connected',
    storage: 'connected',
  });
});
```

Update the existing successful-response expectation in that file to the same four-field object. Keep the existing MongoDB-disconnected test temporarily; it will be removed after the behavior changes.

- [ ] **Step 2: Run the focused unit test and verify the expected failure**

Run: `npm --prefix backend test -- --runInBand src/health.controller.spec.ts`

Expected: FAIL because the old controller rejects a disconnected MongoDB connection and still includes `mongodb` in its success response.

- [ ] **Step 3: Update the controller and application module**

In `backend/src/health.controller.ts`, remove the `InjectConnection`, `Connection`, and `ConnectionStates` imports, the injected connection constructor parameter, and the MongoDB connection-state branch. Remove `mongodb: 'connected'` from the success response.

In `backend/src/app.module.ts`, remove the `MongooseModule` import and its `forRootAsync` registration. Leave the TypeORM/PostgreSQL, Redis, and storage setup unchanged.

- [ ] **Step 4: Remove MongoDB test wiring**

In `backend/src/health.controller.spec.ts`, remove the Mongoose `Connection` import, `mongoReadyState` option, mock constructor argument, and MongoDB-disconnected test. Retain the successful-response expectation from Step 1 and the existing PostgreSQL, Redis, and storage tests.

In `backend/test/app.e2e-spec.ts`, remove `getConnectionToken` and its Mongo provider. Remove `mongodb: 'connected'` from the expected `GET /health` response.

- [ ] **Step 5: Run health unit and e2e tests**

Run: `npm --prefix backend test -- --runInBand src/health.controller.spec.ts`

Expected: PASS with no MongoDB dependency in the unit-test constructor.

Run: `npm --prefix backend run test:e2e`

Expected: PASS; `GET /health` succeeds using only PostgreSQL, Redis, and storage mocks.

### Task 2: Remove MongoDB dependencies and active configuration

**Files:**
- Modify: `backend/package.json`
- Modify: `backend/package-lock.json`
- Modify: `docker-compose.yml`
- Modify: `.env.example`
- Modify: `backend/.env.example`
- Modify: `README.md`

- [ ] **Step 1: Remove Mongoose packages using npm**

From the repository root, run:

```powershell
Push-Location backend
npm uninstall @nestjs/mongoose mongoose
Pop-Location
```

Expected: both dependencies are removed from `backend/package.json` and the lockfile is regenerated.

Regenerate the lockfile with the Node 24 image's npm version to keep optional peer
entries compatible with Docker builds:

```powershell
Push-Location backend
npx --yes npm@11.21.3 install --package-lock-only
Pop-Location
```

- [ ] **Step 2: Remove MongoDB URI from active configuration**

Delete the `MONGODB_URI` entry from `docker-compose.yml`, `.env.example`, and `backend/.env.example`. Do not edit the ignored `backend/.env`.

- [ ] **Step 3: Update current README requirements**

In `README.md`, remove the MongoDB “optional, for future use” service entry and remove MongoDB from the list of separately operated production dependencies. Point the production setup instructions at the active `.env.example` and `.env` files, because the production Compose configuration uses `.env`. Keep PostgreSQL, Redis, and S3-compatible storage documentation intact.

- [ ] **Step 4: Verify dependency installation**

Run: `npm --prefix backend ci`

Expected: clean install succeeds from `backend/package-lock.json`.

Run:

```powershell
node -e "const packages = require('./backend/package-lock.json').packages; const found = Object.keys(packages).filter(path => /(?:^|\/)node_modules\/(?:@nestjs\/mongoose|mongoose|mongodb)$/.test(path)); if (found.length) { console.error(found); process.exit(1); } console.log('No installed Mongoose or MongoDB driver package entries.');"
```

Expected: `No installed Mongoose or MongoDB driver package entries.` TypeORM’s optional MongoDB peer metadata is not an installed application dependency and remains unchanged.

### Task 3: Verify complete active removal

**Files:**
- Verify: `backend/src/app.module.ts`
- Verify: `backend/src/health.controller.ts`
- Verify: `backend/src/health.controller.spec.ts`
- Verify: `backend/test/app.e2e-spec.ts`
- Verify: `docker-compose.yml`
- Verify: `.env.example`
- Verify: `backend/.env.example`
- Verify: `README.md`

- [ ] **Step 1: Run the backend test suite**

Run: `npm --prefix backend test -- --runInBand`

Expected: no new failures. The current baseline includes a failure in
`src/modules/file/file.module.spec.ts` when `STORAGE_ENDPOINT` is undefined;
record it if it persists, and do not change that unrelated test as part of this
work.

- [ ] **Step 2: Build the backend**

Run: `npm --prefix backend run build`

Expected: NestJS compilation succeeds without Mongoose.

- [ ] **Step 3: Search active code and tracked configuration**

Run:

```powershell
rg -n -i 'MONGODB_URI|MongooseModule|InjectConnection|mongoose|mongodb' backend\src backend\test backend\package.json backend\package-lock.json docker-compose.yml .env.example backend\.env.example README.md
```

Expected: no MongoDB connection setup or URI remains in application source or active configuration. TypeORM's optional peer metadata may still match in the lockfile. Exclude dated `docs/superpowers/specs/` and `docs/superpowers/plans/` because they are preserved as historical records; exclude ignored local `backend/.env`.

- [ ] **Step 4: Check the final diff**

Run: `git diff --check`

Expected: no whitespace errors. Do not commit unless explicitly requested.
