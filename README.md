# MedVault AI

MedVault AI is a role-based digital health-record application built for Smart India Hackathon 2026. It gives patients read-only access to their own medical history and allows verified doctors to manage assigned patients, maintain clinical records, view audit logs, and generate source-linked AI summaries.

## Live application

| Deployment | URL | Current status |
|---|---|---|
| Repository homepage / Render | [https://medvault-ai-fbul.onrender.com](https://medvault-ai-fbul.onrender.com) | DNS currently unavailable; the hostname could not be resolved during verification |
| Previous Railway deployment | [https://medvault-ai-production.up.railway.app](https://medvault-ai-production.up.railway.app) | DNS currently unavailable; appears to be a stale deployment URL |

> The application is not currently reachable from the two deployment hostnames recorded in this repository. The repository homepage metadata points to Render; the README previously recorded the Railway URL. Until the hosting service is restored, run MedVault locally with the instructions below.

## Demo access

| Role | Identifier | Access |
|---|---|---|
| Patient | `PAT-0001` through `PAT-0025` | Own profile, records, and latest AI summary |
| Doctor | `DOC-REG-0001` through `DOC-REG-0012` | Assigned-patient profile, records, audit logs, and AI summary generation |

Use the patient or doctor identifier as the demo login credential. This MVP uses identifiers instead of passwords or signed sessions.

## Key capabilities

- Separate patient and doctor workflows.
- Doctor-to-patient assignment enforced by server-side authorization.
- Patient, facility, diagnosis, record, summary, and audit data stored in PostgreSQL.
- Doctor-only patient registration and record creation/editing.
- Read-only patient access to records and existing summaries.
- Gemini-generated summaries containing only facts present in the supplied records.
- Every summary claim can reference its source record ID, title, and date.
- Verified and unverified records are separated in summary generation.
- Audit events for record viewing, additions, updates, AI generation, failures, and denied access.
- Single-service deployment model: Express serves both `/api` routes and the built React application.

## Technology stack

| Layer | Technology |
|---|---|
| UI | React 18, TypeScript, Vite, Tailwind CSS 4 |
| Routing/state | Wouter-style lightweight app view state and React hooks |
| UI primitives | Radix-style components and Lucide icons |
| API | Node.js 20+, Express 4, TypeScript, `tsx` |
| Database | PostgreSQL 15+, Drizzle ORM 0.31 |
| AI | Google Gemini API |
| API contracts | OpenAPI 3.1, generated React and Zod packages |
| Package system | pnpm workspaces |
| Hosting target | Render or Railway with PostgreSQL |

## Architecture

```mermaid
flowchart LR
    User[Patient or Doctor] --> UI[React + TypeScript UI]
    UI -->|REST /api requests| API[Express API]
    API --> Auth[Doctor verification + assignment gate]
    Auth --> Data[MedVault data layer]
    Auth --> Audit[Audit-event writer]
    Data --> DB[(PostgreSQL)]
    API --> Gemini[Google Gemini API]
    Gemini --> Summary[Structured JSON summary]
    Summary --> Data
    Data --> DB
    API --> Static[Built React files]
    Static --> UI
```

### Component responsibilities

1. **React application** renders the landing page, patient portal, doctor portal, dashboards, forms, modals, records, and AI summary views.
2. **Vite development server** exposes the UI on port `5173` and proxies `/api` to the Express server on port `3000`.
3. **Express application** owns CORS, JSON parsing, API routing, static-file hosting, and the SPA fallback.
4. **Route layer** validates identifiers and payloads, verifies doctor registration numbers, and calls assignment guards.
5. **Data layer** uses Drizzle to query and mutate PostgreSQL tables.
6. **Gemini integration** receives a record-only prompt and stores normalized, source-linked JSON claims.
7. **PostgreSQL** persists facilities, patients, doctors, assignments, records, documents, summaries, audit events, and consents.

## Activity flow

### Patient portal

```mermaid
flowchart TD
    A[Open MedVault] --> B{Choose role}
    B -->|Patient| C[Enter PAT-XXXX]
    C --> D{Validate format}
    D -->|Invalid| E[Show format error]
    D -->|Valid| F[Open patient dashboard]
    F --> G[GET /api/patients/:patientId]
    F --> H[GET /api/patients/:patientId/records]
    F --> I[GET /api/patients/:patientId/summary]
    G --> J[Render patient profile]
    H --> K[Render medical records]
    I --> L{Summary exists?}
    L -->|Yes| M[Show source-linked summary]
    L -->|No| N[Ask doctor to generate it]
```

### Doctor portal

```mermaid
flowchart TD
    A[Open MedVault] --> B{Choose role}
    B -->|Doctor| C[Enter DOC-REG-XXXX]
    C --> D[GET /api/doctors/:registrationNumber]
    D --> E{Doctor exists and verified?}
    E -->|No| F[Show access error]
    E -->|Yes| G[Load assigned patients]
    G --> H{Select action}
    H -->|Add patient| I[POST /api/patients]
    H -->|View patient| J[Load records and summary]
    H -->|Add/edit record| K[POST or PATCH clinical record]
    H -->|Generate summary| L[POST summary/generate]
    H -->|View audit| M[GET patient audit logs]
    I --> N[Auto-create doctor-patient assignment]
    J --> O[Server checks assignment]
    K --> O
    L --> O
    M --> O
    O -->|Not assigned| P[403 + ACCESS_DENIED audit event]
    O -->|Assigned| Q[Authorized data operation]
    L --> R[Send record facts to Gemini]
    R --> S[Validate and persist JSON summary]
```

## Interactions and authorization

```mermaid
sequenceDiagram
    actor P as Patient
    participant U as React UI
    participant A as Express API
    participant D as Drizzle Data Layer
    participant PG as PostgreSQL
    actor X as Doctor
    participant G as Gemini

    P->>U: Enter Patient ID
    U->>A: GET /api/patients/PAT-0001
    A->>D: Load patient by string ID
    D->>PG: SELECT patient + facility
    PG-->>D: Patient profile
    D-->>A: Serialized profile
    A-->>U: Patient data

    X->>U: Enter doctor registration number
    U->>A: GET /api/doctors/DOC-REG-0001
    A->>PG: Verify doctor and status
    PG-->>A: Doctor profile
    A-->>U: Doctor identity

    X->>U: Add or edit an assigned patient's record
    U->>A: POST/PATCH with ?doctorReg=...
    A->>PG: Verify doctor and doctor-patient assignment
    alt Assignment exists
        PG-->>A: Authorized
        A->>D: Insert or update record
        D->>PG: Write record
        A->>D: Write audit event
        D->>PG: Write audit event
        A-->>U: Saved record
    else Assignment missing
        A->>PG: Write ACCESS_DENIED audit event
        A-->>U: 403 Access denied
    end

    X->>U: Generate AI summary
    U->>A: POST summary/generate with ?doctorReg=...
    A->>D: Load patient and active records
    D->>PG: Read records
    A->>G: Send record facts only
    G-->>A: Structured JSON claims
    A->>D: Persist summary with sources
    D->>PG: Insert AI summary
    A->>PG: Write audit event
    A-->>U: Summary with disclaimer
```

### Authorization model

- Patient reads do not send `doctorReg`; the route loads the requested patient and exposes read-only operations.
- Doctor reads and writes send `?doctorReg=DOC-REG-XXXX`.
- The server validates the registration number and requires `verified = true`.
- Every patient-sensitive doctor operation is checked against `doctor_patient_assignments`.
- Unassigned access returns `403` and creates an `ACCESS_DENIED` audit event.
- The client is not trusted for authorization: assignment and doctor verification are enforced in Express.

> Authentication is demo-only. There are no passwords, JWTs, or signed sessions yet. Replace identifier-based login with real authenticated sessions before production use.

## Repository structure

```text
MedVault-AI/
├── .agents/                         # Repository-local agent skills or configuration
├── .conversation/                   # Local conversation or workspace metadata
├── .replit                          # Replit environment and deployment configuration
├── .replitignore                    # Files excluded from Replit processing
├── pnpm-workspace.yaml              # pnpm packages and workspace catalogs
├── pnpm-lock.yaml                   # Reproducible dependency lockfile
├── package.json                     # Root scripts and workspace dependency overrides
├── tsconfig.json                    # Root TypeScript project configuration
├── tsconfig.base.json               # Shared TypeScript compiler options
├── schema.sql                       # Root-level SQL entry/schema copy
├── replit.md                        # Replit deployment and repository operating notes
├── README.md                        # Project and setup documentation
│
├── artifacts/
│   ├── api-server/                  # Express API and production static-file host
│   │   ├── src/
│   │   │   ├── index.ts             # Starts the HTTP server and loads environment status
│   │   │   ├── app.ts               # Express middleware, API mount, static UI, SPA fallback
│   │   │   ├── env.ts               # Environment-variable loading/validation support
│   │   │   ├── lib/
│   │   │   │   ├── medvault.ts      # Database queries, mutations, assignment checks, AI summaries
│   │   │   │   └── logger.ts        # Pino logging setup
│   │   │   ├── middlewares/         # Reserved middleware directory
│   │   │   └── routes/
│   │   │       ├── index.ts         # Mounts MedVault routes under /api
│   │   │       └── medvault-routes.ts # Request validation, authorization, and API endpoints
│   │   ├── build.mjs                # API build helper
│   │   ├── start-api.cmd            # Windows API startup helper
│   │   ├── package.json             # API scripts and dependencies
│   │   └── tsconfig.api-server.json # API TypeScript configuration
│   │
│   └── medvault-ai/                 # React/Vite patient and doctor application
│       ├── public/
│       │   ├── favicon.svg          # Browser tab icon
│       │   └── robots.txt           # Search crawler directives
│       ├── src/
│       │   ├── main.tsx             # React DOM entry point
│       │   ├── index.ts             # Source entry/export support
│       │   ├── App.tsx              # Top-level role and dashboard view routing
│       │   ├── index.css            # Global Tailwind and application styles
│       │   ├── components/
│       │   │   ├── error-boundary.tsx # React runtime error fallback
│       │   │   └── ui/              # Reusable generated shadcn/Radix-style UI primitives
│       │   ├── hooks/
│       │   │   ├── use-mobile.tsx   # Responsive viewport helper
│       │   │   └── use-toast.ts     # Toast state helper
│       │   ├── lib/
│       │   │   ├── api.ts           # Typed fetch wrappers for all backend interactions
│       │   │   ├── recordTypes.ts   # Record types, icons, labels, and visual styles
│       │   │   └── utils.ts         # Shared frontend utilities
│       │   └── pages/
│       │       ├── Landing.tsx      # Product introduction and role selection
│       │       ├── PatientLogin.tsx # Patient ID entry
│       │       ├── DoctorLogin.tsx  # Doctor registration-number verification
│       │       ├── PatientDashboard.tsx # Patient profile, records, and summary
│       │       ├── DoctorDashboard.tsx # Patient assignment, record management, summary, audit
│       │       └── not-found.tsx    # Unknown frontend route
│       ├── index.html               # Vite HTML shell
│       ├── vite.config.ts           # Vite plugins, port, API proxy, path alias
│       ├── tsconfig.json            # Frontend TypeScript configuration
│       └── package.json             # Frontend scripts and dependencies
│
├── lib/
│   ├── db/
│   │   ├── src/
│   │   │   ├── index.ts             # PostgreSQL pool and exported Drizzle database
│   │   │   └── schema.ts            # Drizzle table, relation, and key definitions
│   │   ├── migrations/
│   │   │   └── 002_dedupe_and_assignments.sql # Assignment and deduplication migration
│   │   ├── schema.sql               # Base database schema
│   │   ├── seed.sql                 # Baseline facilities, patients, doctors, and records
│   │   ├── seed-assignments.sql     # Demo doctor-patient assignment rows
│   │   ├── drizzle.config.ts        # Drizzle Kit database configuration
│   │   ├── package.json             # Database workspace package
│   │   └── tsconfig.json            # Database TypeScript configuration
│   ├── api-spec/
│   │   ├── openapi.yaml             # API contract source
│   │   ├── orval.config.ts          # React API client code-generation configuration
│   │   └── package.json             # API-spec scripts
│   ├── api-client-react/
│   │   └── src/
│   │       ├── index.ts             # Generated client entry point
│   │       ├── custom-fetch.ts      # Shared fetch behavior
│   │       └── generated/           # Generated endpoints and schemas
│   └── api-zod/
│       └── src/
│           ├── index.ts             # Zod package entry point
│           └── generated/           # Generated Zod schemas and types
│
└── scripts/
    ├── copy-frontend.mjs            # Copies Vite dist into the API public directory
    ├── post-merge.sh                # Post-merge workspace setup helper
    ├── seed.ts                      # Seed utility source
    ├── src/hello.ts                 # Workspace smoke-test/example source
    ├── package.json                 # Scripts workspace package
    └── tsconfig.json                # Scripts TypeScript configuration
```

Generated `dist/`, `node_modules/`, TypeScript build-info files, and local environment files are intentionally not source files and are excluded from the repository map.

## Database model

```mermaid
erDiagram
    FACILITY ||--o{ PATIENT : serves
    FACILITY ||--o{ DOCTOR : employs
    PATIENT ||--o{ CLINICAL_RECORD : has
    DOCTOR ||--o{ CLINICAL_RECORD : creates_or_updates
    PATIENT ||--o{ AI_SUMMARY : receives
    PATIENT ||--o{ AUDIT_LOG : is_subject_of
    PATIENT ||--o{ CONSENT : grants
    DOCTOR }o--o{ PATIENT : assigned_through

    FACILITY {
        int id PK
        text name
        text city
        text state
    }
    PATIENT {
        int id PK
        text patientId
        text healthId
        text name
        int age
        text gender
    }
    DOCTOR {
        int id PK
        text registrationNumber
        text name
        boolean verified
    }
    CLINICAL_RECORD {
        int id PK
        int patientId FK
        text recordType
        text title
        text description
        date date
        boolean verified
    }
    AI_SUMMARY {
        int id PK
        int patientId FK
        jsonb claims
        text disclaimer
        int recordCount
    }
```

## API endpoints

| Method | Path | Access |
|---|---|---|
| `GET` | `/api/health` | Public |
| `GET` | `/api/doctors/:registrationNumber` | Public demo login lookup |
| `GET` | `/api/doctors/:doctorId/patients?doctorReg=...` | Verified doctor; own assigned patients |
| `POST` | `/api/patients?doctorReg=...` | Verified doctor |
| `GET` | `/api/facilities` | Public lookup |
| `GET` | `/api/patients/:patientId` | Patient own profile or assigned doctor |
| `GET` | `/api/patients/:patientId/records?doctorReg=...` | Patient own records or assigned doctor |
| `GET` | `/api/patients/:patientId/summary?doctorReg=...` | Patient own summary or assigned doctor |
| `POST` | `/api/patients/:patientId/records?doctorReg=...` | Assigned doctor |
| `PATCH` | `/api/records/:recordId?patientId=PAT-XXXX&doctorReg=...` | Assigned doctor |
| `POST` | `/api/patients/:patientId/summary/generate?doctorReg=...` | Assigned doctor |
| `GET` | `/api/patients/:patientId/audit-logs?doctorReg=...` | Assigned doctor |

## Local setup

### Prerequisites

- Node.js 20 or newer
- pnpm
- PostgreSQL 15 or newer
- Optional: a Google Gemini API key

### 1. Install dependencies

```bash
git clone https://github.com/pratik-2412-git/MedVault-AI.git
cd MedVault-AI
pnpm install
```

### 2. Configure environment variables

Create a root `.env` file:

```env
DATABASE_URL=postgresql://postgres:yourpassword@localhost:5432/medvault
NODE_ENV=development
PORT=3000
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3-flash-preview
```

The API also loads dotenv from its application location, but a root `.env` is the normal local configuration.

### 3. Create and seed PostgreSQL

```bash
psql -U postgres -c "CREATE DATABASE medvault;"
psql -U postgres -d medvault -f lib/db/schema.sql
psql -U postgres -d medvault -f lib/db/migrations/002_dedupe_and_assignments.sql
psql -U postgres -d medvault -f lib/db/seed.sql
psql -U postgres -d medvault -f lib/db/seed-assignments.sql
```

Run the SQL files in this order: schema, migration, seed, assignment seed.

### 4. Start development mode

```bash
pnpm dev
```

Open:

- Frontend: [http://localhost:5173](http://localhost:5173)
- API health: [http://localhost:3000/api/health](http://localhost:3000/api/health)

### 5. Production-style build

```bash
pnpm build
pnpm start
```

`pnpm build` builds the Vite frontend and copies `artifacts/medvault-ai/dist` into `artifacts/api-server/public`. `pnpm start` runs the Express server, which serves both the API and the built UI.

## Deployment

The intended deployment is a single web service plus PostgreSQL:

1. Deploy the repository root.
2. Set `DATABASE_URL` to the PostgreSQL connection string.
3. Set `NODE_ENV=production`.
4. Set `PORT` to the platform-provided port if the platform does not already inject it.
5. Set `GEMINI_API_KEY` and optionally `GEMINI_MODEL`.
6. Use `pnpm install && pnpm build` as the build command.
7. Use `pnpm start` as the start command.
8. Apply the database schema, migration, seed, and assignment seed to the deployed database.

The Express server allows production CORS requests and serves the React SPA fallback, so a separate frontend host is not required.

## AI safety

AI summaries are assistive and must not be treated as diagnosis or a prescription.

The current integration:

- Sends only the patient identity fields and active clinical records to Gemini.
- Requests structured JSON.
- Tells the model not to diagnose, prescribe, invent facts, or elevate unverified records.
- Separates unverified facts into `needsVerification`.
- Validates summary source IDs against the records used for generation.
- Stores the generated claims, source metadata, record count, generator name, and disclaimer.
- Returns a clear configuration or service error instead of silently inventing a summary.

## Security and MVP limitations

- Identifier-based login is demo authentication, not secure authentication.
- Production use requires passwords or an identity provider, signed sessions/JWTs, CSRF protection where relevant, HTTPS, account lockout, and audit-safe session identity.
- Database URLs and API keys must remain in environment variables and never in source control.
- The PostgreSQL pool currently enables TLS with `rejectUnauthorized: false`; production should use the provider's verified TLS configuration.
- The consent tables and generated API packages exist, but the full consent workflow is not the primary route implemented in `medvault-routes.ts`.
- `api-spec/openapi.yaml` is not fully aligned with every implemented route and should be treated as a contract under review rather than authoritative runtime documentation.

## License

No license file is currently included in this repository. All patient and doctor data is demo/fictional data for educational use. Add a license before distributing or open-sourcing the project.
