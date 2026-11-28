# Browser Automation

**Build visual workflows. Automate browser tasks with AI. Watch every step execute.**

Browser Automation is a full-stack, node-based workflow builder for automating repetitive web tasks. It combines a collaborative React Flow canvas with AI-assisted browser operations, background task orchestration, and live execution monitoring.

Instead of writing a separate browser script for every task, users connect configurable actions, pass outputs between steps, and run the resulting workflow against a managed browser session.

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?logo=postgresql&logoColor=white)
![Trigger.dev](https://img.shields.io/badge/Trigger.dev-background%20tasks-333333)
![Status](https://img.shields.io/badge/status-active%20development-yellow)

[Features](#features) · [Architecture](#architecture) · [Quick start](#quick-start) · [Node reference](#node-reference) · [Development status](#development-status)

> **Development status:** The repository contains implemented browser action executors, graph persistence, collaboration, background execution, live monitoring and replay integration. It requires configured external services to run. Production-grade execution isolation, authorization hardening and side-effect safety are not yet established.

## Table of contents

- [Why Browser Automation?](#why-browser-automation)
- [Features](#features)
- [Interface previews](#interface-previews)
- [Example workflow](#example-workflow)
- [Architecture](#architecture)
- [Execution lifecycle](#execution-lifecycle)
- [Node reference](#node-reference)
- [Workflow data flow](#workflow-data-flow)
- [Technology stack](#technology-stack)
- [Quick start](#quick-start)
- [Environment variables](#environment-variables)
- [Browser infrastructure](#browser-infrastructure)
- [HTTP interfaces](#http-interfaces)
- [Data model](#data-model)
- [Reliability and security](#reliability-and-security)
- [Repository structure](#repository-structure)
- [Development commands](#development-commands)
- [Troubleshooting](#troubleshooting)
- [Development status](#development-status)

## Why Browser Automation?

Many repetitive business tasks involve websites that do not provide a suitable API: navigating pages, finding information, reading results and delivering them to another system. Conventional scripts can require site-specific selectors and ongoing maintenance.

This project explores a visual approach:

- **Composable workflows:** represent a task as a graph of reusable actions.
- **Natural-language browser instructions:** use Stagehand and Gemini to observe, interact with and extract information from the current page.
- **Shared execution context:** preserve browser state across connected browser actions in a run.
- **Asynchronous orchestration:** move browser work outside the Next.js request lifecycle.
- **Observable execution:** inspect progress, outputs, errors and browser recordings.
- **Collaborative editing:** let organization members work on the same graph.

Example applications include public-page information extraction, repetitive internal portal navigation, research summaries and email notifications. Only automate systems and data you are authorized to access. AI-assisted actions are not guaranteed to work on every website.

## Features

| Capability | Implementation |
| --- | --- |
| Visual workflow builder | React Flow canvas, node palette, configurable inspector, animated connections and node states. |
| Collaborative editing | Liveblocks-synchronized graph, cursors and collaborator avatars. |
| Organization workspaces | Clerk sign-in, organization selection, workflow ownership and room access. |
| Workflow persistence | Neon PostgreSQL and Drizzle ORM store workflow metadata and graph snapshots. |
| Browser navigation | Open a URL using the shared Stagehand browser context. |
| AI-assisted page interaction | Observe, Act, Extract and Agent nodes powered by Stagehand. |
| Output references | Resolve previous node outputs using `{{ nodeId.path }}` expressions. |
| Graph validation | Exactly one Start node, at least one edge and cycle detection before execution. |
| Background execution | Trigger.dev task loads the graph and executes connected nodes in topological order. |
| Live browser view | Steel debug viewer available while a browser session is active. |
| Execution console | Run history, step status, duration, outputs and thrown errors via Trigger.dev metadata. |
| Session replay | Poll Steel's HLS recording endpoint and play the recording after it becomes available. |
| Email integration | Resend sends configured workflow output as HTML email. |
| Cancellation | Stop control requests cancellation of a Trigger.dev run. |
| Observability | Sentry application/task error monitoring and Trigger.dev logs. |

Billing is currently disabled. Features above describe the source implementation, not a fresh end-to-end provider verification.

## Interface previews

The repository includes design reference images for the workflow editor, node configuration and execution console. These are existing design assets, not newly captured screenshots of a verified live run.

### Visual workflow canvas

![Workflow canvas design](design/canvas.png)

### Node configuration

![Node editor design](design/node-editor-1.png)

### Execution console and output inspection

![Logs and output panel design](design/logs-with-output-panel.png)

Additional references are available in the [design directory](design/).

## Example workflow

A simple information extraction workflow might navigate to an authorized public page, extract its title and key details, and optionally send the result to a verified test email address.

```mermaid
flowchart LR
    Start(["Start"]) --> Open["Open URL"]
    Open --> Observe["Observe"]
    Observe --> Extract["Extract"]
    Extract --> Email["Send Email"]
```

Example configuration:

| Node | Example |
| --- | --- |
| Start | Manual execution from the editor. |
| Open URL | `https://example.com/` |
| Observe | Find the main heading on the page. |
| Extract | Extract the heading and summarize the main paragraph. |
| Send Email (optional) | Send the extracted result to your authorized test recipient. |

Build and connect the first four nodes before adding email. Browser actions use real model and browser resources and may consume provider quota. Email sends a real message; use a controlled test account.

## Architecture

The application separates its interactive editor, persisted workflow snapshot, task execution and browser infrastructure.

```mermaid
flowchart TB
    subgraph Web["Next.js application"]
        UI["React Flow workflow editor"]
        Console["Run console / live viewer"]
        Actions["Server actions"]
        Clerk["Clerk authentication"]
        Replay["Replay API"]
        UI --> Actions
        UI --> Clerk
        Console --> Replay
    end

    Liveblocks["Liveblocks rooms / shared graph"]
    DB[("Neon PostgreSQL")]
    Trigger["Trigger.dev task runner"]
    Registry["Node executor registry"]
    Stagehand["Stagehand v3"]
    Gemini["Google Gemini"]
    Steel["Steel browser session"]
    Resend["Resend email"]
    Sentry["Sentry monitoring"]

    UI <-->|"Live graph state"| Liveblocks
    Actions -->|"Save graph"| DB
    Actions -->|"Trigger run"| Trigger
    Trigger -->|"Load graph"| DB
    Trigger --> Registry
    Registry --> Stagehand
    Stagehand <-->|"Model requests"| Gemini
    Stagehand <-->|"CDP"| Steel
    Registry --> Resend
    Trigger -->|"Realtime metadata"| Console
    Steel -->|"Live debug URL"| Console
    Replay -->|"HLS playlist"| Steel
    Web -.-> Sentry
    Trigger -.-> Sentry
```

### Architectural responsibilities

| Component | Responsibility |
| --- | --- |
| Next.js | App Router pages, authenticated workspace, server actions and integration routes. |
| React Flow | Visual graph representation and editing. |
| Liveblocks | Shared graph state and collaborator presence. |
| PostgreSQL | Organization-owned workflow records and persisted run-time graph snapshots. |
| Trigger.dev | Background task lifecycle, retries, cancellation requests and realtime run metadata. |
| Stagehand | Natural-language browser observation, interaction and extraction. |
| Steel | Browser session lifecycle, CDP access, debug viewer and recording. |
| Resend | Email delivery. |
| Sentry | Error reporting, logging and instrumentation. |

Steel provides the browser; Stagehand is the browser-action abstraction. Although the package uses the Browserbase SDK ecosystem, the current workflow runner connects Stagehand to Steel over CDP rather than creating a Browserbase-managed session.

## Execution lifecycle

```mermaid
sequenceDiagram
    participant User
    participant App as Next.js
    participant DB as Neon
    participant Task as Trigger.dev
    participant Steel
    participant AI as Stagehand / Gemini

    User->>App: Run workflow
    App->>App: Validate graph and resolve organization
    App->>DB: Save graph
    App->>Task: Trigger run-workflow
    Task->>DB: Load workflow graph
    Task->>Task: Topological sort and seed pending steps
    Task->>Steel: Create session on first browser node
    Steel-->>Task: Session ID and CDP endpoint
    Task-->>App: Publish viewer URL and progress
    loop Connected nodes
        Task->>Task: Resolve input references
        Task->>AI: Execute browser node when applicable
        AI-->>Task: Return output
        Task-->>App: Update step status, output and duration
    end
    Task->>Steel: Release session in cleanup
    App->>Steel: Request recording via replay API
```

The runner in [run-workflow.ts](features/workflows/tasks/run-workflow.ts) implements the following:

1. Load the saved workflow by organization and workflow ID.
2. Topologically sort the graph and skip isolated nodes that do not touch an edge.
3. Publish the initial step list with pending statuses.
4. Create a Steel session lazily when the first browser executor needs Stagehand.
5. Interpolate node values using previously produced outputs.
6. Execute actions sequentially in dependency order.
7. Publish step metadata before and after execution.
8. Record thrown errors and stop the current attempt when an executor throws.
9. Close Stagehand and attempt to release the Steel session in nested finally blocks.

The Start node has no executor and is marked done. Email-only runs do not need to create a browser session.

**Important:** A topological sort provides dependency ordering, not parallel scheduling or conditional branching. The current runner executes all edge-connected nodes, not only nodes reachable from Start. It reads the persisted graph when the task begins, so this is not an immutable per-run workflow version.

### Step states

| Status | Meaning |
| --- | --- |
| `pending` | Step has been enumerated but not started. |
| `running` | Executor is in progress. |
| `done` | Executor returned without throwing. |
| `failed` | Executor threw; error and duration are published. |

A done state does not independently verify the real-world result. Some browser executors return a success flag in their output without throwing when that flag is false. Inspect the actual output before treating a run as successful.

## Node reference

The typed manifest in [node-registry.ts](features/workflows/nodes/node-registry.ts) defines node labels, fields, icons and advertised outputs. [node-executors.ts](features/workflows/nodes/node-executors.ts) maps action types to their implementations.

| Node | Type key | Inputs | Outputs |
| --- | --- | --- | --- |
| Start | `start` | None | None |
| Open URL | `open-url` | URL | URL, title |
| Observe | `observe` | Instruction | Matches, selectors, descriptions |
| Act | `act` | Instruction | Success, message, current URL |
| Extract | `extract` | Instruction | Extraction |
| Agent | `agent` | Instruction | Report, success, message, completed |
| Send Email | `send-email` | Recipient, subject, body | Email ID |

### Browser nodes

- **Open URL:** navigate the shared browser to the supplied URL.
- **Observe:** identify elements that match a natural-language request.
- **Act:** perform a natural-language browser action and return Stagehand's result.
- **Extract:** return the extraction produced by Stagehand.
- **Agent:** delegate a multi-action browser task to Stagehand's agent and return its report.

Agent execution is present in this repository. It is distinct from a deterministic browser script and does not provide guaranteed accuracy, unrestricted website compatibility or verified outcomes.

### Email node

The Send Email executor uses Resend and returns the provider's email ID. Provider errors are converted to thrown errors so the step is marked failed. The sender is currently hard-coded to `onboarding@resend.dev`; custom sender configuration and arbitrary recipient delivery require the appropriate Resend account/domain setup and code changes.

## Workflow data flow

The workflow graph uses React Flow nodes and edges. Node configuration values are stored as strings. At execution time the interpolator replaces placeholders with outputs produced earlier in the run.

```text
{{ nodeId.path }}
```

Examples (replace the illustrative node IDs with actual IDs from your graph):

```text
{{ open-node.title }}
{{ observe-node.matches[0].selector }}
{{ extract-node.extraction }}
```

A Send Email body could use:

```text
<h2>Extracted information</h2>
<p>{{ extract-node.extraction }}</p>
```

Interpolation supports dotted and bracketed paths. Objects and arrays are serialized as JSON; missing or null references become empty strings. References do not create dependency edges automatically, so connect the producing and consuming nodes in the appropriate order.

The current implementation performs string substitution, not schema-validated typed data mapping or automatic HTML escaping. Treat extracted content as untrusted.

### Graph validation

Before saving for a run, [validate-graph.ts](features/workflows/lib/validate-graph.ts) checks:

- Exactly one trigger node.
- At least one edge.
- No directed cycles.

Client-side checks improve feedback; the server also validates before persisting the graph. Full reachability, schema enforcement, permission-aware action validation and strict output binding remain areas for further development.

## Technology stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16, React 19, TypeScript |
| Styling and UI | Tailwind CSS 4, shadcn/ui, Lucide, next-themes |
| Workflow editor | React Flow (@xyflow/react) |
| Collaboration | Liveblocks React, React Flow and Node SDKs |
| Authentication | Clerk with organization workspaces |
| Persistence | Neon serverless PostgreSQL, Drizzle ORM and Drizzle Kit |
| Background jobs | Trigger.dev v4 |
| Graph ordering | toposort |
| Browser actions | Stagehand v3 |
| Model provider | Google Gemini |
| Browser sessions | Steel Browser, Chrome DevTools Protocol (CDP) |
| Replay | HLS, hls.js |
| Email | Resend |
| Observability | Sentry |
| Local infrastructure | Docker Compose |
| Code quality | ESLint, TypeScript compiler, Prettier |

## Quick start

### 1. Prerequisites

- Git, npm and a recent supported Node.js version (Node.js 22 recommended).
- Docker with Compose v2 if using local Steel.
- Development projects/accounts for Clerk, Neon, Liveblocks and Trigger.dev.
- A Google AI API key for AI-assisted browser actions.
- A Resend API key for the email integration.
- Steel Cloud credentials only if using the managed browser service.

These services may have usage limits or charges. Running Steel locally does not make the entire external-service stack offline or free.

### 2. Clone and install

```bash
git clone https://github.com/ashoka0402/browser-automation.git
cd browser-automation
npm ci
```

The repository includes a package lock. Use npm ci for reproducible dependency installation.

### 3. Configure environment variables

Create a private `.env.local` in the root using the template in [Environment variables](#environment-variables). Do not commit it.

Configure your own provider projects rather than relying on identifiers in the repository.

### 4. Configure the database

Create a development database in Neon and set its connection strings. The Drizzle schema is the source of truth, and no generated migration directory is currently committed.

For an empty development database:

```bash
npm run db:push
```

Review the schema changes before approving them. Never use schema push casually against an existing production database. For a migration-based workflow, generate and review migrations first:

```bash
npm run db:generate
npm run db:migrate
```

### 5. Configure Trigger.dev

Create a Trigger.dev project and replace the project reference in [trigger.config.ts](trigger.config.ts) with your own project reference. Set its development secret in the local environment.

Ensure the worker receives the database, model, browser and email settings it needs. Next.js and the Trigger.dev worker have separate runtime environments; hosted workers require provider settings in their own environment.

### 6. Start the browser service

For local development:

```bash
docker compose -f infra/steel/docker-compose.yml up -d
curl http://localhost:3100/v1/health
```

Use curl.exe in Windows PowerShell if curl resolves to an alias. See [Browser infrastructure](#browser-infrastructure) for networking and security notes.

### 7. Start the application and worker

Open two terminals in the repository root.

Terminal 1:

```bash
npm run dev
```

Terminal 2:

```bash
npx trigger.dev@4.5.6 dev
```

Open [http://localhost:3000](http://localhost:3000), sign in, and create or select a Clerk organization.

Create a workflow from the workspace, add and configure nodes, connect them, then press Run. The Trigger.dev development worker must be online to execute the task.

## Environment variables

The following is a development template based on the source and SDK configuration conventions. Replace every placeholder with your own value. No actual credentials belong in documentation or source control.

```dotenv
# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

# Neon PostgreSQL
DATABASE_URL=your_neon_connection_string
DATABASE_URL_UNPOOLED=your_neon_direct_connection_string

# Liveblocks
LIVEBLOCKS_SECRET_KEY=your_liveblocks_secret_key

# Trigger.dev
TRIGGER_SECRET_KEY=your_trigger_dev_development_secret

# Gemini / Stagehand
GOOGLE_API_KEY=your_google_api_key
STAGEHAND_MODEL=google/gemini-3.5-flash-lite

# Steel Local
STEEL_BASE_URL=http://localhost:3100
STEEL_PUBLIC_URL=http://localhost:3100

# Resend
RESEND_API_KEY=your_resend_api_key

# Optional: customize task monitoring / source-map uploads
# SENTRY_DSN=your_sentry_dsn
# SENTRY_AUTH_TOKEN=your_sentry_auth_token
```

| Setting | Notes |
| --- | --- |
| Clerk keys | Use a development Clerk instance with Organizations enabled. |
| DATABASE_URL | Required by the application's Neon HTTP driver. |
| DATABASE_URL_UNPOOLED | Preferred direct connection for Drizzle DDL; falls back to DATABASE_URL. |
| LIVEBLOCKS_SECRET_KEY | Server-only key for room creation and organization identity tokens. |
| TRIGGER_SECRET_KEY | Server/worker integration with the selected Trigger.dev project. |
| GOOGLE_API_KEY | Model provider key. The runner also accepts GOOGLE_GENERATIVE_AI_API_KEY as a fallback. |
| STAGEHAND_MODEL | Optional model override. The value shown is the current source default; verify provider availability. |
| STEEL_BASE_URL | Server-side Steel API address; defaults to the Steel Cloud endpoint if unset. |
| STEEL_PUBLIC_URL | Browser-visible base URL for a fallback debug viewer link. |
| STEEL_API_KEY | Set only for an authenticated Steel service; omit for the included local setup. |
| RESEND_API_KEY | Required by the configured email integration. |
| SENTRY_DSN / SENTRY_AUTH_TOKEN | Task DSN override and optional build/deployment source-map credentials. |

Sentry project identifiers and some DSNs are currently configured in source files. Review and replace the existing Sentry configuration with your own before sending telemetry. In particular, inspect the Next.js instrumentation files, next.config.ts, features/init.ts and trigger.config.ts.

## Browser infrastructure

### Local Steel

The included [Docker Compose configuration](infra/steel/docker-compose.yml) starts Steel Browser with its API/UI and CDP ports mapped away from the Next.js port.

| Service | Local endpoint |
| --- | --- |
| Next.js | [http://localhost:3000](http://localhost:3000) |
| Steel API | [http://localhost:3100](http://localhost:3100) |
| Steel UI | [http://localhost:3100/ui](http://localhost:3100/ui) |
| Steel CDP | localhost:9323 |

The bundled Compose file uses the Steel latest image and maps ports without an explicit loopback bind. For trusted local-only use, restrict host/network access (or change the port bindings to loopback) before starting it. Do not expose an unauthenticated browser/CDP endpoint to the public internet.

The local setup is intended for development and is documented as single-session infrastructure. It is not a multi-tenant browser fleet.

### Steel Cloud

To use Steel Cloud, replace the local configuration with:

```dotenv
STEEL_BASE_URL=https://api.steel.dev
STEEL_PUBLIC_URL=https://api.steel.dev
STEEL_API_KEY=your_steel_api_key
```

The Steel adapter sends authentication server-side and constructs a CDP URL for Stagehand. The live viewer uses the provider's debug URL when available.

A hosted Trigger.dev worker cannot reach Steel on your laptop's localhost. Use a managed or securely reachable browser endpoint, with proper network and access controls, for hosted execution.

### Session lifecycle and replay

A browser session is opened only when needed and reused for browser nodes in a run. The task publishes its session ID and debug URL to Trigger.dev metadata immediately so the UI can show the live browser. The requested viewer configuration is non-interactive.

When execution finishes, the task attempts to close the Stagehand connection and release the Steel session. The replay route requests the HLS playlist server-side; when Steel reports that the recording is not ready, the route returns HTTP 202 and the player polls every two seconds.

Recording availability depends on the provider and browser support. HLS.js is used where supported, with native HLS as a fallback. Session replay is a video recording, not a recorded-action workflow generator.

Stop the local browser infrastructure with:

```bash
docker compose -f infra/steel/docker-compose.yml down
```

For additional setup details, see [infra/steel/README.md](infra/steel/README.md).

## HTTP interfaces

The project uses Next.js Server Actions for workflow mutations and dedicated route handlers for collaboration and replay.

| Method / interface | Path or function | Purpose |
| --- | --- | --- |
| GET | / | Public landing page |
| GET | /dashboard | Workspace entry |
| GET | /workflows/:id | Workflow editor and run history |
| GET | /sign-in, /sign-up | Clerk authentication |
| GET | /billing | Disabled billing placeholder |
| POST | /api/liveblocks/auth | Identify the active Clerk organization user to Liveblocks |
| POST | /api/liveblocks/users | Resolve collaborator names/avatars for the active organization |
| GET | /api/replays/:sessionId | Fetch Steel HLS playlist via server-side integration |
| Server Action | createWorkflowAction | Create an organization-owned workflow |
| Server Action | deleteWorkflowAction | Delete a workflow and its Liveblocks room |
| Server Action | runWorkflowAction | Validate/save graph and trigger background execution |
| Server Action | cancelWorkflowRunAction | Request task cancellation |

Realtime task history uses a read token scoped to the workflow's Trigger.dev tag. This is not a general-purpose public REST automation API.

## Data model

The [Drizzle schema](lib/db/schema.ts) currently defines a workflows table:

| Field | Type | Purpose |
| --- | --- | --- |
| id | UUID | Workflow identifier; also used as the Liveblocks room ID |
| org_id | Text | Owning Clerk organization |
| name | Text | Workflow display name |
| graph | JSONB, nullable | Persisted React Flow nodes and edges |
| created_at | Timestamp | Creation time |
| updated_at | Timestamp | Last persisted graph update |

```mermaid
flowchart LR
    Org["Clerk organization"] -->|"Owns"| W["PostgreSQL workflow"]
    W -->|"Same workflow ID"| R["Liveblocks room"]
    R -->|"Graph snapshot on Run"| W
    W -->|"Workflow ID + organization"| T["Trigger.dev task"]
    T -->|"Run metadata and output"| H["Trigger.dev run history"]
```

Liveblocks stores the collaborative editing state, PostgreSQL stores the saved graph, and Trigger.dev provides run history and outputs. The current database does not contain dedicated immutable workflow-version, execution-step or audit-log tables.

## Reliability and security

### Current controls

- Structural graph checks before a run.
- Organization-scoped workflow list, save, read and delete operations.
- Workflow page membership verification and organization-scoped Liveblocks room access.
- Dependency ordering and sequential execution.
- Realtime step states, duration, output and thrown error details.
- Lazy browser creation and cleanup in finally blocks.
- Configured Trigger.dev retry policy: up to three attempts by default, with exponential randomized backoff.
- Run-tag-scoped realtime read tokens.
- Server-side integration keys and Git-ignored environment files.

### Production considerations

This is an active development project and has not been established as a production security boundary. Before deploying it for untrusted or multi-tenant users:

- Audit resource-level ownership checks for every run, session, replay and mutation.
- Restrict browser destinations and network access; add protection against access to internal services and untrusted page instructions.
- Implement immutable execution snapshots, idempotency and safe retry policies for side-effecting operations.
- Enforce quotas, concurrency limits, timeouts, cancellation reconciliation and orphan-session cleanup.
- Validate action outcomes, distinguish failed provider results from successful actions, and add human review for consequential operations.
- Protect recorded pages, extracted content, logs and model inputs; establish retention and redaction policies.
- Configure private telemetry and verified email identities.

The configured Trigger.dev retries can repeat a workflow attempt, including actions already executed before failure. The current runner does not implement per-step durable checkpoints or exactly-once email delivery. A finally block provides normal cleanup but cannot guarantee recovery after abrupt worker termination.

Do not claim guaranteed AI accuracy, arbitrary-site compatibility, autonomous recovery, or production tenant isolation.

## Repository structure

```text
browser-automation/
├── app/
│   ├── (auth)/                    # Organization selection
│   ├── (dashboard)/               # Workspace, billing and workflow pages
│   ├── api/
│   │   ├── liveblocks/            # Collaboration identity and user resolution
│   │   └── replays/               # Steel recording playlist proxy
│   ├── sign-in/                   # Clerk sign-in
│   ├── sign-up/                   # Clerk sign-up
│   └── page.tsx                   # Public landing page
├── components/
│   └── ui/                        # Shared interface components
├── features/
│   ├── init.ts                    # Task monitoring initialization
│   └── workflows/
│       ├── actions.ts             # Workflow Server Actions
│       ├── data.ts                # Database operations
│       ├── components/            # Canvas, inspector, logs, live view, replay
│       ├── hooks/                 # Workflow hooks
│       ├── lib/
│       │   ├── interpolate.ts     # Output reference resolution
│       │   └── validate-graph.ts  # Structural graph checks
│       ├── nodes/                 # Typed node registry and action executors
│       └── tasks/run-workflow.ts  # Background execution engine
├── infra/steel/                   # Local Steel Docker setup
├── lib/
│   ├── db/                        # Drizzle schema and Neon client
│   ├── liveblocks.ts              # Liveblocks server client
│   ├── steel.ts                   # Browser session API adapter
│   └── resend.ts                  # Email client
├── design/                        # Interface design reference images
├── templates/                     # Supporting UI templates
├── liveblocks.config.ts           # Collaboration types
├── drizzle.config.ts              # Database tooling
├── trigger.config.ts              # Task runtime and retry configuration
├── proxy.ts                       # Clerk middleware integration
├── package.json
└── package-lock.json
```

## Development commands

| Command | Purpose |
| --- | --- |
| npm run dev | Start the Next.js development server. |
| npm run build | Build the Next.js application. |
| npm run start | Serve the production build locally. |
| npm run lint | Run ESLint. |
| npm run typecheck | Run TypeScript checks without emitting files. |
| npm run format | Format TypeScript/TSX source (modifies files). |
| npm run db:generate | Generate database migrations. |
| npm run db:migrate | Apply generated migrations. |
| npm run db:push | Synchronize a development database schema. |
| npm run db:studio | Inspect the database through Drizzle Studio. |
| npx trigger.dev@4.5.6 dev | Start the local task development worker. |

### Verification

```bash
npm run lint
npm run typecheck
npm run build
```

The current package does not define an automated test script. The above are static/build checks, not substitutes for integration tests.

For a controlled end-to-end smoke test, use a fresh test organization and database, create Start → Open URL → Extract, run against example.com, verify the extracted output and confirm that Steel releases the session. Inspect the live viewer and recording, then separately test a deliberate invalid graph and a failed provider action. Add email only with an authorized test recipient.

No fresh build, test or live provider verification is claimed by this documentation update.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| DATABASE_URL is not set | Create .env.local and supply a valid Neon connection string. |
| Workflows table not found | Apply the Drizzle schema to the intended development database. |
| No active organization | Create/select an organization in the configured Clerk instance. |
| Canvas cannot load | Check the Liveblocks secret, organization identity and room access. |
| Run remains queued | Start the Trigger.dev worker and verify its project and development environment. |
| Steel session creation fails | Check Docker health or cloud credentials and API endpoint. |
| Stagehand connection fails | Check CDP reachability from the worker and Steel networking configuration. |
| Gemini action fails | Check the model identifier, API key, quota and page compatibility. |
| Replay remains pending | Steel may still be processing the recording; inspect provider status and session lifecycle. |
| Email step fails | Verify the Resend key, test recipient and sender restrictions. |
| Build or worker reports Sentry errors | Replace existing project identifiers and check source-map upload credentials. |

## Development status

The current codebase demonstrates a modular foundation for AI-assisted browser workflows. The following are suggested engineering priorities, not claims of implemented features:

| Area | Further development |
| --- | --- |
| Workflow execution | Reachability validation, strict action schemas, immutable run snapshots and durable checkpoints. |
| Reliability | Outcome verification, safe retries, duplicate side-effect prevention and interruption recovery. |
| Security | Run/session ownership enforcement, browser network policy, credential isolation and audit logging. |
| Workflow primitives | Conditional branches, scheduling, webhooks and approval steps. |
| Browser infrastructure | Session concurrency, resource budgets and controlled lifecycle reconciliation. |
| Testing | Unit coverage for graph/interpolation logic and mocked plus controlled live integration tests. |
| Deployment | Environment-specific configuration, private telemetry and secure hosted browser connectivity. |

This repository is the existing Next.js browser automation implementation. Its documentation follows the code present here rather than importing features from a separate product roadmap.

## License and contributions

The package is marked private and no repository-wide license was found in the current tree. Do not infer redistribution or licensing permissions from the repository's visibility. Consult the owner before reusing its code.

For changes, keep node definitions and executors aligned, preserve organization boundaries, and document the behavior of new actions and their side effects. Never commit API keys or private browser recordings.

---

**Browser Automation** — collaborative visual workflows, AI-assisted browser execution and observable background runs.

[Source repository](https://github.com/ashoka0402/browser-automation)
