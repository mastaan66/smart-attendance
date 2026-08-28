# smart-attendance

A multi tenant attendance service built with Next.js, Prisma, PostgreSQL and Redis. The system treats attendance as evidence, not as an automatic decision. Check ins are idempotent, scoped by enrollment, and backed by rotating session codes.

Attendance from a biometric match, QR token or GPS reading can be wrong or spoofed. The service requires an accessible non biometric path and a documented correction and appeal workflow. See `docs/ROADMAP.md:1` for the staged delivery plan and release gates.

## Why this exists

Manual roll calls do not scale and single signal checks are easy to spoof. The service centralises enrollment, session lifecycle and audit, while keeping verification replaceable and reviewable.

## What it does

- Institution onboarding with domain verification and onboarding token. Public signup creates only student accounts
- Tenant scoped classes and enrollments. Students see only active enrollments
- Teacher owned rotating session codes. Check in requires active enrollment
- Idempotent attendance writes with a database uniqueness constraint on student and session
- Statistics that count all eligible completed sessions since enrollment, so missing records are counted as absences
- PostgreSQL for persistence, Redis for rate limits and queues, Prisma migrations on container start

What is not ready for real student pilots is listed in `docs/ROADMAP.md`. Biometrics, identity provider integration, roster imports and audit exports have explicit gates.

## Architecture

```text
Next.js App Router
  -> API routes /src/app/api/*
  -> Prisma client -> PostgreSQL
  -> ioredis -> Redis (rate limits, BullMQ)
  -> external ML service (versioned, optional)
```

Key domain models are in `prisma/schema.prisma:1`.

- `Tenant` owns `Class` and `User`
- `User` with `tenantId`, `role`, `faceDescriptor`, `isBiometricVerified`
- `Class` with `geofenceLat`, `geofenceLng`, `geofenceRadius`
- `Enrollment` links student and class, scoped by tenant
- `Session` and `Attendance` with idempotency constraint

See `PROJECT_TECHNICAL_DOCUMENTATION.md:1` for the full stack and data model.

## Project structure

```text
.
├── src
│   ├── app
│   │   ├── api            # attendance, session, roster, teacher, student
│   │   ├── teacher
│   │   ├── student
│   │   └── auth
│   ├── components         # CameraCapture, FaceAuth, Theme
│   └── lib
├── prisma
│   ├── schema.prisma
│   └── migrations
├── docs
│   └── ROADMAP.md         # delivery sequence and pilot gates
├── __tests__              # jest tests
├── docker-compose.yml
├── Dockerfile
└── package.json
```

## Prerequisites

- Node 20 or later
- PostgreSQL 16 or later
- Redis 7 or later
- An external ML service if you use face verification. See `ML_SERVICE_URL` in `.env.example:1`

## Installation

```bash
git clone https://github.com/mastaan66/smart-attendance.git
cd smart-attendance

cp .env.example .env
# edit .env and set DATABASE_URL, REDIS_HOST, NEXTAUTH_SECRET, UNIVERSITY_ONBOARDING_TOKEN

npm install
npx prisma migrate deploy
npm run build
```

## Configuration

All required secrets are listed in `.env.example:1`.

```text
DATABASE_URL
DB_USER
DB_PASSWORD
REDIS_HOST
REDIS_PORT
ML_SERVICE_URL
NEXTAUTH_URL
NEXTAUTH_SECRET
UNIVERSITY_ONBOARDING_TOKEN
CRON_SECRET
```

The container applies committed Prisma migrations before startup. See `Dockerfile:1` and `docker-compose.yml:1`.

## Usage

Start the development server

```bash
npm run dev
```

Open `http://localhost:3000`.

Run the production build with Compose

```bash
docker compose up --build
```

The API is under `/api`. Example routes are `src/app/api/attendance/checkin/route.ts:1`, `src/app/api/session/start/route.ts:1` and `src/app/api/teacher/classes/route.ts:1`.

## Testing and quality

```bash
npm run lint
npm test
npm run test:watch
```

Tests use Jest and ts-jest. The repo includes `__tests__/qr.test.ts:1` and performance tests via `test:performance`. Linting uses `eslint.config.mjs:1` and TypeScript `tsconfig.json:1`.

## Deployment readiness

This is a hardened foundation, not a production ready high stakes attendance product. Before using it with real students, complete the gates in `docs/ROADMAP.md`.

- Privacy, retention and breach workflows
- Presentation attack detection and liveness testing
- Identity provider integration with OIDC or SAML and SCIM provisioning
- Roster import from OneRoster or controlled CSV staging
- Audit, metrics, tracing and restore drills

Each gate lists the evidence required to proceed to the next stage.

## Roadmap

The maintained sequence is in `docs/ROADMAP.md:1`. It covers biometric safety, roster lifecycle, attendance policy and auditability, anti spoofing without surveillance creep, and operations and resilience. Future platform work includes OneRoster, LTI, departments and privacy preserving analytics.

## Contributing

Open issues and pull requests are welcome. Keep changes small and include tests for enrollment, session and attendance logic.

## License

Private until a license is added. If you intend to open source, add a `LICENSE` file.

