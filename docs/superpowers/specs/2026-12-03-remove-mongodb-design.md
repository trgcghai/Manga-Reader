# Remove MongoDB from Active Project Use

## Context

The application has no MongoDB-backed business models or repositories. Business
data is handled through PostgreSQL and TypeORM. MongoDB is currently opened by
`MongooseModule` during application startup and is checked by `GET /health`,
which also reports a MongoDB status.

## Goal

Remove MongoDB from active application code, dependencies, and configuration.
The application must start and report healthy without a MongoDB server, while
continuing to use PostgreSQL, Redis, and object storage as before.

## Design

- Remove the Mongoose connection setup from `AppModule`.
- Remove the MongoDB connection injection and connection-state check from
  `HealthController`. Its success response will report only PostgreSQL, Redis,
  and storage; failures for those dependencies will retain their existing
  behavior.
- Update health unit and e2e tests to remove MongoDB mocks and expectations,
  while retaining checks for the remaining dependencies.
- Remove `@nestjs/mongoose` and `mongoose` from the backend manifest and lockfile.
  Keep TypeORM and PostgreSQL unchanged. TypeORM may retain optional MongoDB peer
  metadata, but MongoDB itself will not be installed as an application
  dependency.
- Remove `MONGODB_URI` from `docker-compose.yml` and the tracked root and backend
  `.env.example` files. Leave the ignored local `backend/.env` untouched.
- Update the README to remove claims that MongoDB is an optional or required
  service. Preserve dated design and plan documents as historical records.

There is no MongoDB data migration because no business data is stored there.

## Acceptance Criteria

1. The backend builds and starts without `MONGODB_URI` or a MongoDB server.
2. `GET /health` checks PostgreSQL, Redis, and object storage only, and returns
   those statuses without a MongoDB field.
3. Updated health unit and e2e tests pass, as do the backend test suite and
   build.
4. The backend dependency tree no longer installs Mongoose or the MongoDB
   driver; `npm ci` succeeds from the committed lockfile.
5. Active application code and tracked runtime configuration contain no
   MongoDB connection setup or `MONGODB_URI`. Historical specs/plans and
   TypeORM's optional peer metadata are excluded from this check.

## Out of Scope

- Replacing or changing PostgreSQL, TypeORM, Redis, or object storage.
- Editing historical design/plan documents or the ignored local environment
  file.
- Removing TypeORM's optional peer-dependency metadata for MongoDB.
