# Product Analytics Platform — Phased Development Plan

> Candidate #38 · Created: 2026-05-25

---

## Technology Decisions & Rationale

### Architecture: Hybrid Relational + ClickHouse OLAP (Data Model Suggestion 2)

**Decision:** Adopt the Hybrid PostgreSQL + ClickHouse architecture from Data Model Suggestion 2, incorporating the "no Kafka for minimal deployment" principle and the materialized column patterns from Suggestion 4.

**Rationale:**
- **Proven pattern.** PostHog, OpenPanel, and Plausible all use this exact split. It is the only architecture validated at scale in production open-source analytics products.
- **Right tool for each job.** PostgreSQL handles ACID operational state (auth, flags, experiments) where correctness matters. ClickHouse handles append-only analytical queries over billions of events where columnar scan performance matters. No single database excels at both.
- **Simpler than event-sourced (Suggestion 3).** Event sourcing adds crypto-shredding, projection workers, eventual consistency, and a steep learning curve. The audit and temporal query benefits are valuable in regulated industries but are over-engineering for MVP scope. An audit_log table in ClickHouse provides 90% of the benefit at 10% of the complexity.
- **More scalable than PostgreSQL-only (Suggestion 1).** Suggestion 1 works up to ~10M events/day but product analytics routinely exceeds that. The hybrid model handles 100M+ events/day without fundamental rearchitecture.
- **Incorporates Suggestion 4's best ideas.** The wide-table Map(String, String) pattern with materialized columns for hot paths gives zero-migration flexibility for new event properties. We use this within the hybrid split rather than as a single-table-for-everything approach, keeping replay metadata, LLM events, and experiment assignments in purpose-built ClickHouse tables.
- **No Kafka required for self-hosting.** Direct HTTP ingestion to batch ClickHouse inserts for self-hosted deployments. Kafka as an optional scaling layer for cloud/high-volume deployments. This delivers on the "simpler than PostHog" self-hosting promise.

**Rejected alternatives:**
- *Suggestion 1 (PostgreSQL-only):* Insufficient analytical query performance beyond ~10M events/day; would require painful migration later.
- *Suggestion 3 (Event-sourced):* Excessive complexity for MVP; crypto-shredding and projection workers add months of development. Revisit for regulated-industry vertical if demand materializes.
- *Suggestion 4 (Single wide table):* Elegant but mixing all event types in one table complicates access control and debugging. The category-filtered ORDER BY is suboptimal for cross-category queries. We adopt its materialized column technique within dedicated tables.

### Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **API Server** | TypeScript / Node.js (Fastify) | Largest open-source analytics ecosystem (PostHog, OpenPanel use JS/TS); Fastify benchmarks 2-4x faster than Express; TypeScript provides SDK type safety |
| **Frontend** | React 19, TypeScript, Vite | React dominates the analytics dashboard space; every competitor uses it; largest component ecosystem for chart libraries |
| **Charting** | Apache ECharts or Recharts | ECharts handles funnel, retention, path, and trend visualizations; MIT licensed; used by OpenPanel |
| **Analytical DB** | ClickHouse | Apache 2.0 licensed; proven by PostHog/OpenPanel/Plausible; sub-second aggregations over billions of rows; MergeTree family engines with TTL and materialized views |
| **Operational DB** | PostgreSQL 16+ | ACID transactions, RLS for tenant isolation, JSONB for flexible properties, mature ecosystem |
| **Session Replay** | rrweb (MIT) | De-facto open-source session recording library; used by PostHog, FullStory, and OpenPanel; captures DOM snapshots as serializable events |
| **Object Storage** | S3 / MinIO | rrweb replay blobs stored externally; MinIO for self-hosted; S3 for cloud |
| **Auth** | OAuth 2.0 + OIDC (via Lucia or custom) | Standards-compliant; SSO for enterprise; PKCE for browser flows |
| **API Spec** | OpenAPI 3.1 | Industry standard; enables SDK auto-generation; JSON Schema draft 2020-12 alignment |
| **Event Schema Validation** | JSON Schema (draft 2020-12) | Tracking plan governance; matches Snowplow's self-describing event pattern |
| **Feature Flags** | Custom implementation | Embedded in the platform; avoids external dependency; evaluated against PostgreSQL cache for sub-ms latency |
| **Statistical Engine** | Custom (TypeScript) | Bayesian and frequentist significance testing for A/B experiments; no suitable MIT-licensed library exists |
| **Containerization** | Docker, Docker Compose | Single `docker compose up` for self-hosting; matches the "simpler than PostHog" promise |
| **Licence** | MIT (core) | Maximally permissive; no AGPL network-use obligations; competitive advantage over OpenPanel (AGPL) |

### Project Structure

```
product-analytics-platform/
├── apps/
│   ├── api/                    # Fastify API server (event ingestion + management API)
│   ├── web/                    # React frontend (dashboard, insights, settings)
│   └── worker/                 # Background workers (person sync, replay processing, aggregation)
├── packages/
│   ├── sdk-js/                 # JavaScript/TypeScript browser SDK
│   ├── sdk-node/               # Node.js server-side SDK
│   ├── sdk-react/              # React hooks wrapper
│   ├── db-postgres/            # PostgreSQL schema, migrations, queries (Drizzle ORM)
│   ├── db-clickhouse/          # ClickHouse schema, migrations, queries
│   ├── shared/                 # Shared types, constants, validation schemas
│   └── replay/                 # rrweb recording + playback utilities
├── deploy/
│   ├── docker-compose.yml      # Self-hosted deployment
│   ├── docker-compose.dev.yml  # Local development
│   └── helm/                   # Kubernetes Helm chart (cloud/enterprise)
├── docs/
│   ├── api/                    # OpenAPI 3.1 spec
│   ├── sdk/                    # SDK integration guides
│   └── self-hosting/           # Self-hosting documentation
└── tests/
    ├── e2e/                    # Playwright end-to-end tests
    ├── load/                   # k6 load tests for ingestion pipeline
    └── integration/            # API integration tests
```

**Monorepo tooling:** Turborepo for build orchestration; pnpm workspaces for dependency management.

---

## Phase Dependency Graph

```
Phase 1: Foundation
    │
    ├──▶ Phase 2: Event Ingestion & Core Analytics
    │       │
    │       ├──▶ Phase 3: Session Replay
    │       │       │
    │       │       └──▶ Phase 7: AI-Powered Features
    │       │
    │       ├──▶ Phase 4: Feature Flags & Experiments
    │       │       │
    │       │       └──▶ Phase 8: LLM Analytics Module
    │       │
    │       ├──▶ Phase 5: Privacy, Compliance & Data Governance
    │       │
    │       └──▶ Phase 6: Dashboards, Insights & Collaboration
    │               │
    │               └──▶ Phase 9: Integrations & Data Export
    │
    └──▶ Phase 10: Self-Hosting, Deployment & Monetization
```

**Critical path:** Phase 1 → Phase 2 → Phase 6 → Phase 9 (shortest path to a usable product with integrations).

**Parallelization opportunities:**
- Phases 3, 4, 5 can run in parallel after Phase 2 is complete (independent feature verticals).
- Phases 7, 8 can run in parallel after their respective prerequisites.
- Phase 10 has a dependency on Phase 1 (Docker infrastructure) but most of its work runs in parallel with Phases 6-9.

---

## Phase 1: Foundation & Infrastructure

**Duration:** 3-4 weeks
**Dependencies:** None (starting point)

### Task 1.1: Monorepo Setup & Build Pipeline

**What:** Initialize the Turborepo monorepo with pnpm workspaces. Create the directory structure for `apps/api`, `apps/web`, `apps/worker`, and all `packages/*`. Configure TypeScript with strict mode, path aliases, and shared `tsconfig` base. Set up ESLint, Prettier, and Husky pre-commit hooks. Configure CI/CD pipeline (GitHub Actions) for lint, type-check, test, and build on every PR.

**Design:**

```typescript
// turbo.json
{
  "pipeline": {
    "build": { "dependsOn": ["^build"], "outputs": ["dist/**"] },
    "dev": { "cache": false, "persistent": true },
    "lint": {},
    "test": { "dependsOn": ["build"] },
    "test:e2e": { "dependsOn": ["build"] }
  }
}

// packages/shared/src/types/event.ts
export interface AnalyticsEvent {
  uuid: string;
  projectId: string;
  distinctId: string;
  personId?: string;
  eventType: 'track' | 'page' | 'identify' | 'group' | 'alias';
  eventName: string;
  properties: Record<string, string>;
  timestamp: string;      // ISO 8601
  receivedAt: string;     // ISO 8601
  sessionId?: string;
  countryCode?: string;
  ipAddress?: string;
  userAgent?: string;
}

export interface Project {
  id: string;
  orgId: string;
  name: string;
  slug: string;
  apiKey: string;
  timezone: string;
  dataRetentionDays: number;
  settings: Record<string, unknown>;
}
```

**Testing:**
- `pnpm install` completes without errors across all workspaces
- `turbo run build` builds all packages and apps successfully
- `turbo run lint` passes with zero warnings
- `turbo run test` runs and passes (even if only placeholder tests exist)
- TypeScript strict mode catches type errors across package boundaries
- CI pipeline runs all checks on a PR and reports status

### Task 1.2: PostgreSQL Schema & Migration System

**What:** Implement the PostgreSQL operational schema using Drizzle ORM. Create tables for organizations, users, org_memberships, projects, api_keys, feature_flags, feature_flag_overrides, experiments, experiment_variants, surveys, event_schemas, dashboards, saved_insights, integrations, consent_records, and data_deletion_requests (18 tables from Data Model Suggestion 2). Set up Drizzle Kit for migration generation and execution. Implement Row-Level Security (RLS) policies for multi-tenant isolation.

**Design:**

```typescript
// packages/db-postgres/src/schema/organizations.ts
import { pgTable, uuid, text, jsonb, timestamp, boolean, uniqueIndex } from 'drizzle-orm/pg-core';

export const organizations = pgTable('organizations', {
  id: uuid('id').primaryKey().defaultRandom(),
  name: text('name').notNull(),
  slug: text('slug').notNull().unique(),
  plan: text('plan').notNull().default('free'),
  settings: jsonb('settings').notNull().default({}),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});

// packages/db-postgres/src/rls.ts
export const rlsPolicies = `
  ALTER TABLE projects ENABLE ROW LEVEL SECURITY;
  CREATE POLICY projects_tenant_isolation ON projects
    USING (org_id = current_setting('app.current_org')::UUID);
`;
```

**Testing:**
- `drizzle-kit generate` produces migration SQL matching the Data Model Suggestion 2 PostgreSQL schema
- `drizzle-kit migrate` applies migrations to a clean PostgreSQL instance without errors
- RLS policies prevent cross-tenant data access: insert data for org A, set session to org B, verify SELECT returns zero rows
- All 18 tables have correct columns, types, constraints, and indexes per the schema spec
- Foreign key cascades work: deleting an organization cascades to projects, memberships, and dependent entities
- JSONB columns accept and return arbitrary JSON structures
- Unique constraints prevent duplicate slugs, API keys, and org memberships

### Task 1.3: ClickHouse Schema & Migration System

**What:** Implement the ClickHouse analytical schema: events table (MergeTree with Map columns and materialized columns), sessions, session_recordings, persons replica (ReplacingMergeTree), person_distinct_ids replica, experiment_assignments, survey_responses, llm_events, audit_log, and materialized views (events_daily, llm_daily). Create a migration runner for ClickHouse DDL (no ORM; raw SQL with version tracking).

**Design:**

```typescript
// packages/db-clickhouse/src/migrations/001_events.ts
export const up = `
CREATE TABLE IF NOT EXISTS events (
    uuid            UUID,
    project_id      UUID,
    distinct_id     String,
    person_id       Nullable(UUID),
    event_type      LowCardinality(String),
    event_name      LowCardinality(String),
    timestamp       DateTime64(3, 'UTC'),
    received_at     DateTime64(3, 'UTC'),
    properties      Map(String, String),
    current_url     String MATERIALIZED properties['$current_url'],
    browser         LowCardinality(String) MATERIALIZED properties['$browser'],
    os              LowCardinality(String) MATERIALIZED properties['$os'],
    device_type     LowCardinality(String) MATERIALIZED properties['$device_type'],
    referrer        String MATERIALIZED properties['$referrer'],
    person_properties Map(String, String),
    session_id      Nullable(UUID),
    country_code    LowCardinality(String),
    city            LowCardinality(String),
    ip_address      IPv4,
    created_at      DateTime64(3, 'UTC') DEFAULT now64(3)
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (project_id, toDate(timestamp), event_name, cityHash64(distinct_id))
TTL timestamp + INTERVAL 365 DAY DELETE
SETTINGS index_granularity = 8192;
`;

// packages/db-clickhouse/src/client.ts
import { createClient } from '@clickhouse/client';

export function createClickHouseClient(config: ClickHouseConfig) {
  return createClient({
    url: config.url,
    username: config.username,
    password: config.password,
    database: config.database,
    clickhouse_settings: {
      async_insert: 1,
      wait_for_async_insert: 0,
    },
  });
}
```

**Testing:**
- Migration runner creates all 11 ClickHouse tables and 2 materialized views
- Events table accepts INSERT with Map(String, String) properties and correctly populates materialized columns
- Materialized views populate target tables on INSERT (insert event, verify events_daily row appears)
- ReplacingMergeTree for persons correctly keeps only the latest version after OPTIMIZE FINAL
- TTL configuration is correct: events 365 days, replay 90 days, audit 730 days
- Bloom filter indexes are created on distinct_id, person_id, and session_id columns
- ORDER BY cardinality is verified: project_id < date < event_name < distinct_id_hash

### Task 1.4: Docker Development Environment

**What:** Create `docker-compose.dev.yml` with PostgreSQL 16, ClickHouse 26, MinIO (S3-compatible object storage), and Redis (for rate limiting and caching). Configure volume mounts, health checks, and initialization scripts. Create a `Makefile` or `package.json` scripts for common development tasks.

**Design:**

```yaml
# deploy/docker-compose.dev.yml
services:
  postgres:
    image: postgres:16-alpine
    ports: ["5432:5432"]
    environment:
      POSTGRES_DB: analytics
      POSTGRES_USER: analytics
      POSTGRES_PASSWORD: dev_password
    volumes:
      - pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U analytics"]
      interval: 5s
      timeout: 3s
      retries: 5

  clickhouse:
    image: clickhouse/clickhouse-server:26.2
    ports: ["8123:8123", "9000:9000"]
    volumes:
      - ch_data:/var/lib/clickhouse
    healthcheck:
      test: ["CMD", "clickhouse-client", "--query", "SELECT 1"]
      interval: 5s
      timeout: 3s
      retries: 5

  minio:
    image: minio/minio:latest
    ports: ["9090:9000", "9091:9001"]
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    volumes:
      - minio_data:/data

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
```

**Testing:**
- `docker compose -f deploy/docker-compose.dev.yml up` starts all services within 60 seconds
- PostgreSQL accepts connections and returns version
- ClickHouse accepts HTTP queries on port 8123
- MinIO console accessible on port 9091; bucket creation works
- Redis accepts connections and responds to PING
- All services pass health checks
- Volume persistence: data survives `docker compose down && docker compose up`

### Task 1.5: Authentication & Authorization System

**What:** Implement user registration, login (email/password + OAuth 2.0 via Google/GitHub), session management, organization creation, member invitation, and role-based access control (owner, admin, member, viewer). Implement API key generation and validation for SDK authentication. Project-scoped API keys with configurable scopes (events:write, flags:read, exports:read).

**Design:**

```typescript
// apps/api/src/routes/auth.ts
import { FastifyInstance } from 'fastify';

export async function authRoutes(app: FastifyInstance) {
  // POST /api/auth/register
  app.post('/auth/register', {
    schema: {
      body: {
        type: 'object',
        required: ['email', 'password', 'name'],
        properties: {
          email: { type: 'string', format: 'email' },
          password: { type: 'string', minLength: 8 },
          name: { type: 'string', minLength: 1 },
        },
      },
    },
  }, async (req, reply) => {
    const { email, password, name } = req.body;
    const passwordHash = await argon2.hash(password);
    const user = await db.insert(users).values({ email, passwordHash, name }).returning();
    const session = await createSession(user[0].id);
    return reply.code(201).send({ user: user[0], token: session.token });
  });

  // POST /api/auth/login
  // POST /api/auth/oauth/google/callback
  // POST /api/auth/oauth/github/callback
  // POST /api/auth/logout
  // GET  /api/auth/me
}

// apps/api/src/middleware/auth.ts
export async function requireAuth(req: FastifyRequest, reply: FastifyReply) {
  const token = req.headers.authorization?.replace('Bearer ', '');
  if (!token) return reply.code(401).send({ error: 'Unauthorized' });
  const session = await validateSession(token);
  if (!session) return reply.code(401).send({ error: 'Invalid session' });
  req.user = session.user;
  req.orgId = session.orgId;
}

export async function requireApiKey(req: FastifyRequest, reply: FastifyReply) {
  const apiKey = req.headers['x-api-key'] as string;
  if (!apiKey) return reply.code(401).send({ error: 'API key required' });
  const prefix = apiKey.substring(0, 8);
  const keyRecord = await db.select().from(apiKeys).where(eq(apiKeys.keyPrefix, prefix)).limit(1);
  if (!keyRecord.length || !(await argon2.verify(keyRecord[0].keyHash, apiKey))) {
    return reply.code(401).send({ error: 'Invalid API key' });
  }
  req.projectId = keyRecord[0].projectId;
  req.apiKeyScopes = keyRecord[0].scopes;
}
```

**Testing:**
- Registration with valid email/password creates user and returns JWT
- Registration with duplicate email returns 409 Conflict
- Login with correct credentials returns JWT; wrong password returns 401
- OAuth flow with Google and GitHub completes end-to-end (mock OAuth provider in tests)
- JWT validation rejects expired, malformed, and revoked tokens
- Organization creation assigns the creating user as owner
- Member invitation sends email (mock SMTP) and creates pending membership
- Role-based access: viewer cannot create projects; admin cannot delete organization; owner can do both
- API key generation produces a key; first 8 chars match the stored prefix; full key validates via argon2
- API key scopes are enforced: a key with only `events:write` cannot access `flags:read` endpoints
- API key expiration is enforced: expired keys return 401

### Definition of Done — Phase 1

- [ ] Monorepo builds, lints, and passes type-checks across all packages
- [ ] PostgreSQL schema (18 tables) applies cleanly via migrations
- [ ] ClickHouse schema (11 tables + 2 materialized views) applies cleanly via migrations
- [ ] Docker Compose starts all services (PostgreSQL, ClickHouse, MinIO, Redis) with health checks passing
- [ ] User registration, login, and OAuth produce valid sessions
- [ ] API key generation and validation work for SDK authentication
- [ ] RBAC prevents unauthorized access across organization roles
- [ ] CI pipeline runs all checks and reports status on PRs

---

## Phase 2: Event Ingestion & Core Analytics

**Duration:** 4-5 weeks
**Dependencies:** Phase 1

### Task 2.1: Event Ingestion API

**What:** Build the HTTP event ingestion endpoint (`POST /api/capture`) that accepts batched events from SDKs. Implement request validation against the Segment Tracking Spec (track, page, identify, group, alias). Parse user-agent for browser/OS/device extraction. Geolocate IP addresses to country/city. Buffer events and batch-insert into ClickHouse using async inserts. Implement rate limiting per project API key (Redis-based token bucket).

**Design:**

```typescript
// apps/api/src/routes/capture.ts
import { FastifyInstance } from 'fastify';
import { AnalyticsEvent } from '@analytics/shared';

export async function captureRoutes(app: FastifyInstance) {
  // POST /api/capture — accepts single event or batch
  app.post('/capture', {
    preHandler: [requireApiKey],
    schema: {
      body: {
        oneOf: [
          { $ref: '#/definitions/SingleEvent' },
          { type: 'object', properties: { batch: { type: 'array', items: { $ref: '#/definitions/SingleEvent' } } } },
        ],
      },
    },
  }, async (req, reply) => {
    const events = Array.isArray(req.body.batch) ? req.body.batch : [req.body];

    // Rate limiting check
    const allowed = await rateLimiter.check(req.projectId, events.length);
    if (!allowed) return reply.code(429).send({ error: 'Rate limit exceeded' });

    // Enrich events
    const enriched = events.map(event => enrichEvent(event, {
      projectId: req.projectId,
      ip: req.ip,
      userAgent: req.headers['user-agent'],
    }));

    // Batch insert to ClickHouse
    await clickhouse.insert({
      table: 'events',
      values: enriched.map(toClickHouseRow),
      format: 'JSONEachRow',
    });

    // Handle identify calls: upsert person in PostgreSQL
    const identifyCalls = enriched.filter(e => e.eventType === 'identify');
    if (identifyCalls.length > 0) {
      await processIdentifyCalls(identifyCalls);
    }

    return reply.code(200).send({ status: 'ok', eventsProcessed: enriched.length });
  });
}

// apps/api/src/services/enrichment.ts
export function enrichEvent(event: RawEvent, context: EnrichmentContext): EnrichedEvent {
  const ua = parseUserAgent(context.userAgent);
  const geo = geolocate(context.ip);   // MaxMind GeoLite2
  return {
    uuid: event.uuid || crypto.randomUUID(),
    projectId: context.projectId,
    distinctId: event.distinctId,
    eventType: event.type,              // track, page, identify, group, alias
    eventName: event.event || `$${event.type}`,
    properties: event.properties || {},
    personProperties: {},               // populated from person cache if available
    timestamp: event.timestamp || new Date().toISOString(),
    receivedAt: new Date().toISOString(),
    sessionId: event.sessionId || null,
    countryCode: geo.countryCode || '',
    city: geo.city || '',
    ipAddress: context.ip,
    browser: ua.browser || '',
    os: ua.os || '',
    deviceType: ua.deviceType || '',
  };
}
```

**Testing:**
- POST /api/capture with valid single event returns 200 and event appears in ClickHouse
- POST /api/capture with batch of 100 events returns 200 and all 100 appear in ClickHouse
- Invalid event (missing required fields) returns 400 with validation error details
- Invalid API key returns 401
- Rate limiting: sending more than the limit within the window returns 429
- User-agent parsing correctly identifies Chrome/macOS/Desktop, Safari/iOS/Mobile, etc.
- IP geolocation populates country_code and city for known IPs
- Identify calls create or update person records in PostgreSQL
- ClickHouse materialized columns (current_url, browser, os) are populated from properties Map
- Materialized view events_daily is updated with correct counts after ingestion
- Concurrent batch inserts (10 parallel requests of 1000 events each) complete without data loss

### Task 2.2: JavaScript Browser SDK

**What:** Build a lightweight JavaScript SDK (`@analytics/sdk-js`) for browser environments. Auto-capture pageviews and sessions. Manual event tracking API. Automatic session management (30-minute inactivity timeout). Cookie-free device identification using fingerprinting fallback. Configurable privacy settings. Segment Tracking Spec compatible API surface.

**Design:**

```typescript
// packages/sdk-js/src/index.ts
export class Analytics {
  private config: AnalyticsConfig;
  private queue: AnalyticsEvent[] = [];
  private flushInterval: number;
  private sessionId: string;
  private distinctId: string;

  constructor(config: AnalyticsConfig) {
    this.config = config;
    this.distinctId = this.getOrCreateDistinctId();
    this.sessionId = this.getOrCreateSession();
    this.flushInterval = window.setInterval(() => this.flush(), config.flushIntervalMs || 5000);

    if (config.autocapture?.pageviews !== false) {
      this.trackPageview();
      this.observeHistoryChanges();
    }
  }

  track(eventName: string, properties?: Record<string, string>): void {
    this.enqueue({ type: 'track', event: eventName, properties });
  }

  page(pageName?: string, properties?: Record<string, string>): void {
    this.enqueue({
      type: 'page',
      event: '$pageview',
      properties: {
        $current_url: window.location.href,
        $referrer: document.referrer,
        $title: document.title,
        ...properties,
      },
    });
  }

  identify(distinctId: string, properties?: Record<string, string>): void {
    this.distinctId = distinctId;
    this.enqueue({ type: 'identify', properties });
  }

  private async flush(): Promise<void> {
    if (this.queue.length === 0) return;
    const batch = this.queue.splice(0, this.queue.length);
    await fetch(`${this.config.apiHost}/api/capture`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'X-API-Key': this.config.apiKey },
      body: JSON.stringify({ batch }),
      keepalive: true,  // survives page unload
    });
  }

  // Cookie-free identification using localStorage with fallback
  private getOrCreateDistinctId(): string {
    const stored = localStorage.getItem('__analytics_did');
    if (stored) return stored;
    const id = crypto.randomUUID();
    localStorage.setItem('__analytics_did', id);
    return id;
  }
}

// Usage:
// const analytics = new Analytics({ apiKey: 'proj_abc123', apiHost: 'https://analytics.example.com' });
// analytics.track('button_clicked', { button_id: 'cta-signup' });
// analytics.identify('user-123', { email: 'user@example.com', plan: 'pro' });
```

**Testing:**
- SDK initializes without errors in Chrome, Firefox, Safari, and Edge
- `analytics.track('event_name', { key: 'value' })` queues an event and flushes to the API
- `analytics.page()` captures current URL, referrer, and title
- `analytics.identify('user-id')` updates the distinctId and sends an identify event
- Auto-pageview fires on initial load and on SPA route changes (pushState/replaceState)
- Session management: 30 minutes of inactivity creates a new session ID
- Cookie-free: no cookies are set; distinct ID uses localStorage
- Batch flush: events are batched and sent every 5 seconds (configurable)
- `keepalive: true` ensures events are sent on page unload
- SDK bundle size is under 5 KB gzipped
- Privacy mode: when `respectDnt: true`, SDK sends no events if DNT/GPC is detected

### Task 2.3: Person Identity Resolution

**What:** Implement the person resolution pipeline. When an anonymous user is identified (via `identify()` call), merge their anonymous event history with their identified profile. Handle the distinct_id to person_id mapping in PostgreSQL (source of truth) with replication to ClickHouse. Implement person property merging (latest-wins for scalar properties, union for array properties).

**Design:**

```typescript
// apps/api/src/services/persons.ts
export class PersonService {
  async resolveOrCreate(projectId: string, distinctId: string): Promise<Person> {
    // Check if distinct_id already maps to a person
    const existing = await db.select()
      .from(personDistinctIds)
      .where(and(eq(personDistinctIds.projectId, projectId), eq(personDistinctIds.distinctId, distinctId)))
      .limit(1);

    if (existing.length > 0) {
      return db.select().from(persons).where(eq(persons.id, existing[0].personId)).limit(1).then(r => r[0]);
    }

    // Create new anonymous person
    const [person] = await db.insert(persons).values({
      projectId, properties: {}, isIdentified: false, version: 0,
    }).returning();

    await db.insert(personDistinctIds).values({ projectId, personId: person.id, distinctId, version: 0 });

    // Replicate to ClickHouse
    await this.replicateToClickHouse(person);
    return person;
  }

  async mergePersons(projectId: string, anonymousDistinctId: string, identifiedDistinctId: string, properties: Record<string, string>): Promise<Person> {
    // Find or create the identified person
    // Merge anonymous person's distinct_ids into the identified person
    // Update person properties (latest-wins merge)
    // Increment version for ClickHouse ReplacingMergeTree
    // Replicate updated person and distinct_id mappings to ClickHouse
  }
}
```

**Testing:**
- Anonymous user gets a new person record with `isIdentified: false`
- Second event from the same distinct_id resolves to the same person
- `identify()` call merges anonymous person into identified person; both distinct_ids map to one person
- Person properties merge correctly: later values overwrite earlier values for the same key
- PostgreSQL person version increments on every update
- ClickHouse ReplacingMergeTree receives the updated person with correct version
- After OPTIMIZE FINAL, only the latest version of each person exists in ClickHouse
- Person merge handles edge case: identifying an already-identified user updates properties without creating duplicates

### Task 2.4: Core Analytics Query Engine

**What:** Build the query engine that powers funnel analysis, retention curves, trend charts, and user path analysis. Queries execute against ClickHouse. Implement a query builder abstraction that translates frontend query definitions (JSON) into optimized ClickHouse SQL. Support filtering by person properties, event properties, date range, and cohort.

**Design:**

```typescript
// apps/api/src/services/query-engine.ts
export class QueryEngine {
  async executeFunnel(query: FunnelQuery): Promise<FunnelResult> {
    const { projectId, steps, dateRange, filters, conversionWindow } = query;
    // Build ClickHouse SQL for multi-step funnel
    const sql = buildFunnelSQL(projectId, steps, dateRange, filters, conversionWindow);
    const result = await clickhouse.query({ query: sql, format: 'JSONEachRow' });
    return parseFunnelResult(result);
  }

  async executeRetention(query: RetentionQuery): Promise<RetentionResult> {
    // Cohort retention: users who did event A, then returned to do event B in subsequent periods
  }

  async executeTrends(query: TrendsQuery): Promise<TrendsResult> {
    // Time-series of event counts, unique users, or unique sessions
    // Uses events_daily materialized view for performance when resolution is daily
  }

  async executePaths(query: PathsQuery): Promise<PathsResult> {
    // Discover common user journeys: sequences of events from a starting point
  }
}

// Query definition format (sent from frontend)
interface FunnelQuery {
  projectId: string;
  steps: Array<{ eventName: string; filters?: PropertyFilter[] }>;
  dateRange: { from: string; to: string };
  conversionWindow: { value: number; unit: 'minutes' | 'hours' | 'days' };
  breakdownBy?: string;   // property key for segmentation
  filters?: PropertyFilter[];
}
```

**Testing:**
- Two-step funnel (pageview → signup) returns correct user counts and conversion rate
- Three-step funnel with drop-off returns correct counts at each step
- Funnel with conversion window: users who convert after the window are excluded
- Funnel breakdown by country_code returns per-country conversion rates
- Retention cohort query returns correct weekly retention percentages
- Trend query returns daily event counts matching manual COUNT(*) verification
- Trend query for unique users returns correct uniqExact counts
- Path analysis from a starting event returns top 10 most common subsequent event sequences
- Property filters work for both event properties (Map access) and materialized columns
- Date range filtering correctly bounds queries
- Query performance: funnel over 1M events completes in under 2 seconds

### Task 2.5: Node.js Server-Side SDK

**What:** Build a lightweight Node.js SDK (`@analytics/sdk-node`) for server-side event tracking. Supports track, page, identify, group, and alias calls. Automatic batching with configurable flush interval and batch size. Graceful shutdown with final flush.

**Design:**

```typescript
// packages/sdk-node/src/index.ts
export class Analytics {
  private config: NodeAnalyticsConfig;
  private queue: AnalyticsEvent[] = [];
  private timer: NodeJS.Timer;

  constructor(config: NodeAnalyticsConfig) {
    this.config = config;
    this.timer = setInterval(() => this.flush(), config.flushIntervalMs || 10000);
  }

  track(params: { distinctId: string; event: string; properties?: Record<string, string> }): void {
    this.enqueue({ type: 'track', distinctId: params.distinctId, event: params.event, properties: params.properties });
  }

  identify(params: { distinctId: string; properties?: Record<string, string> }): void {
    this.enqueue({ type: 'identify', distinctId: params.distinctId, properties: params.properties });
  }

  async shutdown(): Promise<void> {
    clearInterval(this.timer);
    await this.flush();
  }

  private async flush(): Promise<void> {
    if (this.queue.length === 0) return;
    const batch = this.queue.splice(0, Math.min(this.queue.length, this.config.maxBatchSize || 500));
    await fetch(`${this.config.apiHost}/api/capture`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'X-API-Key': this.config.apiKey },
      body: JSON.stringify({ batch }),
    });
  }
}
```

**Testing:**
- `analytics.track()` queues event and flushes at interval
- `analytics.identify()` sends identify event with properties
- Batch size limit: flush sends at most `maxBatchSize` events per request
- `analytics.shutdown()` flushes remaining events before resolving
- Network failure: SDK retries with exponential backoff (up to 3 retries)
- Events appear in ClickHouse after flush

### Definition of Done — Phase 2

- [ ] Event ingestion endpoint accepts single and batch events, validates, enriches, and inserts into ClickHouse
- [ ] JavaScript SDK captures pageviews, custom events, and identify calls; bundle under 5 KB gzipped
- [ ] Node.js SDK supports server-side event tracking with batching and graceful shutdown
- [ ] Person identity resolution merges anonymous and identified users correctly
- [ ] Query engine returns correct funnel, retention, trend, and path analysis results
- [ ] Rate limiting prevents abuse of the ingestion endpoint
- [ ] All queries verified against manual ClickHouse SQL for correctness

---

## Phase 3: Session Replay

**Duration:** 3-4 weeks
**Dependencies:** Phase 2 (event ingestion, SDK, sessions)

### Task 3.1: rrweb Recording Integration

**What:** Integrate rrweb into the JavaScript SDK for session recording. Capture DOM snapshots and incremental mutations. Implement configurable privacy masking (mask all text, mask inputs only, mask nothing). Compress and batch-upload recording chunks to the API, which stores them in MinIO/S3. Link recordings to session_id and person_id.

**Design:**

```typescript
// packages/sdk-js/src/replay.ts
import { record } from 'rrweb';

export class ReplayRecorder {
  private events: rrwebEvent[] = [];
  private chunkSize = 500;  // events per chunk

  start(config: ReplayConfig): void {
    record({
      emit: (event) => {
        this.events.push(event);
        if (this.events.length >= this.chunkSize) {
          this.uploadChunk();
        }
      },
      maskAllText: config.privacyLevel === 'mask_all_text',
      maskAllInputs: config.privacyLevel !== 'off',
      blockSelector: config.blockSelector || '.analytics-block',
      maskInputOptions: { password: true, email: config.maskEmails ?? true },
    });
  }

  private async uploadChunk(): Promise<void> {
    const chunk = this.events.splice(0, this.chunkSize);
    const compressed = pako.gzip(JSON.stringify(chunk));
    await fetch(`${this.apiHost}/api/replay/chunk`, {
      method: 'POST',
      headers: {
        'X-API-Key': this.apiKey,
        'X-Session-Id': this.sessionId,
        'Content-Type': 'application/octet-stream',
      },
      body: compressed,
    });
  }
}
```

**Testing:**
- rrweb records DOM mutations and produces valid snapshot events
- Privacy masking: with `mask_all_text`, all text nodes are replaced with asterisks in the recording
- Privacy masking: with `mask_all_inputs`, input field values are masked but other text is visible
- Recording chunks are gzip-compressed and uploaded to the API
- Chunks are stored in MinIO/S3 with path: `{project_id}/{session_id}/{chunk_index}.gz`
- Session recording metadata (duration, page count, click count) is written to ClickHouse session_recordings table
- Recording survives page navigation within a SPA
- Recording pauses when the tab is hidden (visibility API) and resumes when visible

### Task 3.2: Session Replay Playback UI

**What:** Build the replay player in the frontend using rrweb-player. List session recordings with filtering by date, person, duration, frustration signals, and URL. Link replays to funnel drop-offs: clicking a funnel step shows replays of users who dropped off at that step. Display timeline markers for clicks, errors, and page navigations.

**Design:**

```typescript
// apps/web/src/components/replay/ReplayPlayer.tsx
import rrwebPlayer from 'rrweb-player';

export function ReplayPlayer({ recordingId }: { recordingId: string }) {
  const containerRef = useRef<HTMLDivElement>(null);
  const { data: chunks } = useQuery(['replay', recordingId], () => fetchReplayChunks(recordingId));

  useEffect(() => {
    if (!chunks || !containerRef.current) return;
    const events = chunks.flatMap(chunk => JSON.parse(pako.ungzip(chunk, { to: 'string' })));
    new rrwebPlayer({
      target: containerRef.current,
      props: { events, width: 1024, height: 768, autoPlay: false, showController: true },
    });
  }, [chunks]);

  return <div ref={containerRef} />;
}

// apps/web/src/pages/Replays.tsx
export function ReplaysPage() {
  // List recordings with filters: date range, person search, frustration signals,
  // minimum duration, URL contains, error count > 0
  // Each row shows: person name/id, duration, page count, click count, rage clicks,
  // entry URL, timestamp
  // Click a row to open the ReplayPlayer
}
```

**Testing:**
- Replay player loads recording chunks from S3/MinIO and plays them back
- Playback controls work: play, pause, speed (1x, 2x, 4x), seek via timeline
- Timeline markers appear for clicks, errors, and page navigations
- Recording list filters by date range, person, URL, and frustration signals
- Funnel integration: drilling into a funnel drop-off step shows relevant replays
- Rage click detection: 3+ clicks in the same 100x100px area within 1 second
- Dead click detection: click on a non-interactive element (no resulting DOM change)
- Replay list pagination works for large numbers of recordings

### Task 3.3: Frustration Signal Detection

**What:** Detect frustration signals in recorded sessions: rage clicks (3+ rapid clicks in same area), dead clicks (clicks with no resulting DOM mutation or navigation), and form abandonment (focus on form field, type, then leave without submitting). Store signals as metadata in ClickHouse session_recordings table. Surface high-frustration sessions in the replay list.

**Design:**

```typescript
// apps/worker/src/processors/frustration-detector.ts
export function detectFrustrationSignals(events: rrwebEvent[]): FrustrationSignals {
  const clicks = extractClicks(events);
  const rageClicks = detectRageClicks(clicks, { timeWindowMs: 1000, minClicks: 3, radiusPx: 100 });
  const deadClicks = detectDeadClicks(clicks, events);
  const formAbandons = detectFormAbandonment(events);

  return {
    rageClickCount: rageClicks.length,
    deadClickCount: deadClicks.length,
    formAbandonCount: formAbandons.length,
    hasFrustrationSignals: rageClicks.length > 0 || deadClicks.length > 0,
  };
}
```

**Testing:**
- Three rapid clicks in the same 100x100px area within 1s are detected as a rage click
- Click on a non-interactive element with no subsequent DOM mutation is detected as a dead click
- Form field interaction followed by page exit without form submission is detected as form abandonment
- Frustration signals are written to ClickHouse session_recordings metadata
- Replay list can filter by `has_frustration_signals = 1` and `rage_click_count > N`

### Definition of Done — Phase 3

- [ ] rrweb recording captures DOM snapshots with configurable privacy masking
- [ ] Recording chunks are compressed, uploaded, and stored in S3/MinIO
- [ ] Replay player plays back sessions with timeline controls and markers
- [ ] Frustration signals (rage clicks, dead clicks) are detected and stored
- [ ] Replay list supports filtering by frustration, person, date, and URL
- [ ] Funnel drop-off drills into relevant session replays

---

## Phase 4: Feature Flags & A/B Testing

**Duration:** 3-4 weeks
**Dependencies:** Phase 2 (event ingestion, person resolution, SDKs)

### Task 4.1: Feature Flag Engine

**What:** Build the feature flag evaluation engine. Flags are stored in PostgreSQL and cached in memory (refreshed every 30 seconds or on webhook). Evaluation supports: boolean flags, percentage rollout (deterministic hash on distinct_id), property-based targeting (person properties, geo, device), and user-level overrides. Expose evaluation via SDK method and server-side API.

**Design:**

```typescript
// apps/api/src/services/feature-flags.ts
export class FeatureFlagService {
  private cache: Map<string, FeatureFlag[]> = new Map();

  async evaluate(projectId: string, distinctId: string, personProperties: Record<string, string>): Promise<Record<string, boolean | string>> {
    const flags = await this.getFlags(projectId);
    const results: Record<string, boolean | string> = {};

    for (const flag of flags) {
      if (!flag.active) { results[flag.key] = false; continue; }

      // Check user-level override
      const override = await this.getOverride(flag.id, distinctId);
      if (override !== undefined) { results[flag.key] = override; continue; }

      // Check property-based targeting
      if (flag.filters.groups) {
        const matched = flag.filters.groups.some(group =>
          matchesProperties(personProperties, group.properties)
        );
        if (!matched) { results[flag.key] = false; continue; }
      }

      // Percentage rollout (deterministic hash)
      const hash = deterministicHash(`${flag.key}:${distinctId}`);
      const percentage = (hash % 10000) / 100;  // 0.00 to 99.99
      results[flag.key] = percentage < flag.rolloutPercentage;
    }
    return results;
  }

  private deterministicHash(input: string): number {
    // SHA-256 based hash for consistent flag evaluation
    const hash = crypto.createHash('sha256').update(input).digest();
    return hash.readUInt32BE(0);
  }
}

// SDK integration:
// const flags = await analytics.getFeatureFlags();
// if (flags['new-checkout']) { showNewCheckout(); }
```

**Testing:**
- Boolean flag with `active: true` returns `true` for all users
- Boolean flag with `active: false` returns `false` for all users
- 50% rollout returns `true` for approximately 50% of distinct_ids (test with 10,000 IDs, expect 49-51%)
- Rollout is deterministic: same distinct_id always gets the same result
- Property targeting: flag with filter `country = US` returns `true` only for US users
- User override: flag set to `false` globally but overridden to `true` for specific user returns `true` for that user
- Flag evaluation latency: under 5ms for 50 flags (reading from memory cache)
- Cache refresh: updating a flag in PostgreSQL is reflected within 30 seconds
- SDK `getFeatureFlags()` returns all flag states for the current user

### Task 4.2: A/B Testing & Experiment Framework

**What:** Build the experimentation framework on top of feature flags. Experiments link to a feature flag with multiple variants. Implement deterministic variant assignment (hash-based, same user always gets same variant). Track experiment exposure events and goal events. Implement statistical significance calculation (both frequentist chi-squared and Bayesian beta-binomial).

**Design:**

```typescript
// apps/api/src/services/experiments.ts
export class ExperimentService {
  async assignVariant(experimentId: string, distinctId: string): Promise<ExperimentVariant> {
    const experiment = await this.getExperiment(experimentId);
    if (experiment.status !== 'running') throw new Error('Experiment not running');

    // Check for existing assignment
    const existing = await this.getAssignment(experimentId, distinctId);
    if (existing) return existing;

    // Deterministic assignment based on hash
    const hash = deterministicHash(`${experimentId}:${distinctId}`);
    const bucket = (hash % 10000) / 100;
    let cumulative = 0;
    for (const variant of experiment.variants) {
      cumulative += variant.rolloutPercentage;
      if (bucket < cumulative) {
        await this.recordAssignment(experimentId, variant.key, distinctId);
        return variant;
      }
    }
    return experiment.variants[experiment.variants.length - 1];
  }

  async calculateResults(experimentId: string): Promise<ExperimentResults> {
    // Query ClickHouse for assignment counts and goal event counts per variant
    // Calculate conversion rate, confidence interval, and statistical significance
    const stats = await this.queryExperimentStats(experimentId);
    return {
      variants: stats.map(v => ({
        key: v.variantKey,
        participants: v.assignmentCount,
        conversions: v.conversionCount,
        conversionRate: v.conversionCount / v.assignmentCount,
        confidenceInterval: wilsonScoreInterval(v.conversionCount, v.assignmentCount, 0.95),
        isSignificant: chiSquaredTest(stats) < 0.05,
      })),
      winner: determineWinner(stats),
      sampleSizeReached: stats.every(v => v.assignmentCount >= experiment.minSampleSize),
    };
  }
}
```

**Testing:**
- Variant assignment is deterministic: same user always gets the same variant
- 50/50 split assigns approximately equal numbers to each variant (10,000 users, expect 49-51% each)
- Experiment exposure event is recorded in ClickHouse experiment_assignments table
- Goal event is correctly counted per variant
- Statistical significance: with 1000 users per variant and 10% vs 15% conversion rate, test correctly identifies significance
- Statistical significance: with 100 users per variant and 10% vs 11% conversion rate, test correctly reports not significant
- Experiment results API returns conversion rates, confidence intervals, and winner determination
- Paused experiment stops new assignments but keeps existing ones
- Completed experiment freezes results

### Task 4.3: Experiment Results Dashboard

**What:** Build the experiment results UI showing variant performance comparison, conversion rate over time, statistical significance indicator, and sample size progress. Include a visual timeline of the experiment lifecycle (created, started, significant result, completed).

**Design:**

```typescript
// apps/web/src/pages/ExperimentResults.tsx
export function ExperimentResultsPage({ experimentId }: { experimentId: string }) {
  const { data: experiment } = useQuery(['experiment', experimentId], () => fetchExperiment(experimentId));
  const { data: results } = useQuery(['experiment-results', experimentId], () => fetchExperimentResults(experimentId));

  return (
    <div>
      <ExperimentHeader experiment={experiment} />
      <VariantComparison variants={results.variants} />
      <ConversionOverTimeChart experimentId={experimentId} />
      <SignificanceIndicator
        isSignificant={results.variants.some(v => v.isSignificant)}
        sampleSizeReached={results.sampleSizeReached}
        confidenceLevel={experiment.confidenceLevel}
      />
      <SampleSizeProgress
        current={results.variants.reduce((sum, v) => sum + v.participants, 0)}
        target={experiment.minSampleSize * results.variants.length}
      />
    </div>
  );
}
```

**Testing:**
- Results page shows variant names, participant counts, conversion rates, and confidence intervals
- Conversion rate over time chart displays daily conversion per variant
- Significance indicator shows green check when p < 0.05 and sample size reached
- Significance indicator shows yellow warning when p < 0.05 but sample size not reached
- Winner badge displays on the variant with the highest statistically significant conversion rate
- Experiment lifecycle timeline shows correct dates for each state transition

### Definition of Done — Phase 4

- [ ] Feature flags evaluate correctly with boolean, percentage rollout, property targeting, and overrides
- [ ] Flag evaluation is under 5ms from memory cache
- [ ] Experiment variant assignment is deterministic and balanced
- [ ] Statistical significance is calculated correctly for experiment results
- [ ] Experiment results dashboard shows variant comparison, significance, and timeline
- [ ] SDKs expose `getFeatureFlags()` and `getExperimentVariant()` methods

---

## Phase 5: Privacy, Compliance & Data Governance

**Duration:** 2-3 weeks
**Dependencies:** Phase 2 (event ingestion, person data)

### Task 5.1: Consent Management & GPC Handling

**What:** Implement consent state tracking in PostgreSQL consent_records table. Detect Global Privacy Control (GPC) signal from HTTP headers and JavaScript API. When GPC is detected, suppress non-essential tracking. Implement consent mode: SDK only sends events when the user has granted consent for the relevant purpose (analytics, session_replay, marketing). Provide consent API for integration with third-party CMPs (Consent Management Platforms).

**Design:**

```typescript
// packages/sdk-js/src/consent.ts
export class ConsentManager {
  private consentState: Record<string, boolean> = {};

  detectGPC(): boolean {
    // Check navigator.globalPrivacyControl (JavaScript API)
    // Check if GPC header was sent (available via server-side check)
    return navigator.globalPrivacyControl === true;
  }

  setConsent(purposes: Record<string, boolean>): void {
    this.consentState = purposes;
    this.analytics.track('$consent_update', { ...purposes });
  }

  isAllowed(purpose: 'analytics' | 'session_replay' | 'marketing'): boolean {
    if (this.detectGPC() && purpose !== 'analytics') return false;
    return this.consentState[purpose] ?? this.config.defaultConsent ?? false;
  }
}

// apps/api/src/routes/consent.ts
// POST /api/consent — record consent state change
// GET /api/consent/:distinctId — get current consent state for a user
// POST /api/consent/gpc-check — check if GPC is active for a request
```

**Testing:**
- SDK detects `navigator.globalPrivacyControl = true` and suppresses non-essential tracking
- Consent state changes are recorded in PostgreSQL consent_records table with timestamp and lawful basis
- When analytics consent is denied, no events are sent from the SDK
- When session_replay consent is denied, rrweb recording does not start
- Consent API returns the current consent state for a given distinct_id
- GPC signal in HTTP header (`Sec-GPC: 1`) is detected server-side and recorded
- Consent records maintain a full audit trail (every state change is a new row, not an update)

### Task 5.2: Data Deletion (Right to Erasure)

**What:** Implement GDPR Article 17 right-to-erasure workflow. API endpoint to request deletion. Background worker that: (1) deletes person from PostgreSQL, (2) removes person properties from ClickHouse events (overwrite with empty map), (3) deletes session replay blobs from S3/MinIO, (4) records completion in data_deletion_requests table. Deletion must complete within 30 days (GDPR timeline).

**Design:**

```typescript
// apps/worker/src/processors/data-deletion.ts
export class DataDeletionWorker {
  async processDeletionRequest(requestId: string): Promise<void> {
    const request = await db.select().from(dataDeletionRequests).where(eq(dataDeletionRequests.id, requestId));

    // 1. Delete person from PostgreSQL
    await db.delete(persons).where(eq(persons.id, request.personId));
    await db.delete(personDistinctIds).where(eq(personDistinctIds.personId, request.personId));

    // 2. Nullify person data in ClickHouse events (ALTER TABLE UPDATE is expensive but necessary)
    await clickhouse.exec({
      query: `ALTER TABLE events UPDATE person_properties = map(), person_id = NULL
              WHERE project_id = '${request.projectId}' AND person_id = '${request.personId}'`,
    });

    // 3. Delete session replay blobs from S3
    const recordings = await clickhouse.query({
      query: `SELECT storage_url FROM session_recordings WHERE project_id = '${request.projectId}' AND person_id = '${request.personId}'`,
    });
    for (const recording of recordings) {
      await s3.deleteObject({ Bucket: 'replays', Key: recording.storage_url });
    }

    // 4. Delete session recording metadata from ClickHouse
    await clickhouse.exec({
      query: `ALTER TABLE session_recordings DELETE WHERE project_id = '${request.projectId}' AND person_id = '${request.personId}'`,
    });

    // 5. Mark request as completed
    await db.update(dataDeletionRequests).set({ status: 'completed', completedAt: new Date() }).where(eq(dataDeletionRequests.id, requestId));
  }
}
```

**Testing:**
- Deletion request API creates a record in data_deletion_requests with status 'pending'
- Worker processes the request and deletes person data from PostgreSQL
- Worker nullifies person_properties in ClickHouse events for the deleted person
- Session replay blobs for the deleted person are removed from S3/MinIO
- Session recording metadata is deleted from ClickHouse
- After deletion, queries referencing the person return no person data (but anonymized event counts remain)
- Deletion request status transitions correctly: pending → processing → completed
- Failed deletion transitions to 'failed' with error details preserved

### Task 5.3: Event Schema Governance (Tracking Plans)

**What:** Implement tracking plans: define expected event schemas (JSON Schema draft 2020-12) per project. Validate incoming events against their schemas at ingestion time. Flag schema violations (unexpected properties, missing required properties, type mismatches) without dropping events. Provide a UI for managing tracking plans: create/edit event schemas, view violation reports, detect schema drift.

**Design:**

```typescript
// apps/api/src/services/schema-validation.ts
import Ajv from 'ajv/dist/2020';

export class SchemaValidator {
  private ajv = new Ajv({ allErrors: true, strict: false });
  private schemaCache: Map<string, ValidateFunction> = new Map();

  async validate(projectId: string, eventName: string, properties: Record<string, unknown>): Promise<ValidationResult> {
    const schema = await this.getSchema(projectId, eventName);
    if (!schema) return { valid: true, warnings: ['No schema defined for this event'] };

    const validate = this.ajv.compile(schema);
    const valid = validate(properties);
    return {
      valid,
      errors: validate.errors?.map(e => ({ path: e.instancePath, message: e.message })),
    };
  }
}
```

**Testing:**
- Event matching its JSON Schema passes validation without errors
- Event with missing required property is flagged with a specific error
- Event with wrong property type (string instead of number) is flagged
- Event with unknown additional properties is flagged as a warning (not rejected)
- Events are never dropped due to validation failures (they are ingested with a validation warning)
- Tracking plan UI lists all defined event schemas for a project
- Schema drift detection: report showing events received that have no schema defined

### Definition of Done — Phase 5

- [ ] GPC signal detection works in SDK and server-side
- [ ] Consent state is tracked with full audit trail
- [ ] SDK respects consent state and suppresses tracking when consent is denied
- [ ] Data deletion processes person erasure across PostgreSQL, ClickHouse, and S3
- [ ] Tracking plans validate events at ingestion time with JSON Schema draft 2020-12
- [ ] Schema drift report identifies events without defined schemas

---

## Phase 6: Dashboards, Insights & Collaboration

**Duration:** 4-5 weeks
**Dependencies:** Phase 2 (query engine, event data)

### Task 6.1: Dashboard Builder

**What:** Build a drag-and-drop dashboard builder in the React frontend. Support grid-based layout with resizable and repositionable widgets. Widget types: trend chart (line/bar), funnel visualization, retention table, metric card (big number), table, and user list. Dashboards are saved to PostgreSQL (layout as JSONB). Support shared (public link) and private dashboards.

**Design:**

```typescript
// apps/web/src/components/dashboard/DashboardBuilder.tsx
import { Responsive, WidthProvider } from 'react-grid-layout';
const ResponsiveGrid = WidthProvider(Responsive);

export function DashboardBuilder({ dashboardId }: { dashboardId: string }) {
  const { data: dashboard } = useQuery(['dashboard', dashboardId], () => fetchDashboard(dashboardId));
  const [layout, setLayout] = useState(dashboard.layout);

  return (
    <ResponsiveGrid
      layouts={{ lg: layout }}
      onLayoutChange={(newLayout) => setLayout(newLayout)}
      cols={{ lg: 12, md: 8, sm: 4 }}
      rowHeight={80}
      isDraggable
      isResizable
    >
      {dashboard.widgets.map(widget => (
        <div key={widget.id}>
          <InsightWidget insight={widget.insight} />
        </div>
      ))}
    </ResponsiveGrid>
  );
}
```

**Testing:**
- Dashboard creates with a name and empty layout
- Adding a widget (trend chart) positions it in the grid
- Dragging a widget repositions it; layout persists after save
- Resizing a widget changes its grid dimensions; layout persists after save
- Shared dashboard: generating a share token creates a public URL that loads the dashboard without authentication
- Private dashboard: accessing without authentication returns 401
- Dashboard with multiple widget types (trend, funnel, metric card) renders all correctly
- Layout JSONB in PostgreSQL round-trips correctly (save, reload, identical layout)

### Task 6.2: Insight Builder (No-Code Query Construction)

**What:** Build the insight builder UI that allows non-technical users to construct funnel, retention, trend, and path queries without SQL. Step-by-step wizard: (1) choose insight type, (2) select events, (3) add property filters, (4) choose date range and granularity, (5) add breakdown dimension. Save insights to PostgreSQL saved_insights table. Pin insights to dashboards.

**Design:**

```typescript
// apps/web/src/components/insights/InsightBuilder.tsx
export function InsightBuilder() {
  const [insightType, setInsightType] = useState<'funnel' | 'retention' | 'trends' | 'paths'>('trends');
  const [steps, setSteps] = useState<EventStep[]>([]);
  const [filters, setFilters] = useState<PropertyFilter[]>([]);
  const [dateRange, setDateRange] = useState<DateRange>({ from: '-30d', to: 'now' });
  const [breakdown, setBreakdown] = useState<string | null>(null);

  const query = buildQuery(insightType, steps, filters, dateRange, breakdown);
  const { data: results } = useQuery(['insight', query], () => executeInsight(query));

  return (
    <div>
      <InsightTypeSelector value={insightType} onChange={setInsightType} />
      <EventStepBuilder steps={steps} onStepsChange={setSteps} />
      <PropertyFilterBuilder filters={filters} onFiltersChange={setFilters} />
      <DateRangePicker value={dateRange} onChange={setDateRange} />
      <BreakdownSelector value={breakdown} onChange={setBreakdown} />
      <InsightVisualization type={insightType} results={results} />
    </div>
  );
}
```

**Testing:**
- Selecting "Trends" and adding event "button_clicked" shows a line chart of daily event counts
- Selecting "Funnel" and adding two events shows a funnel visualization with conversion rate
- Adding a property filter (browser = Chrome) restricts results to matching events
- Changing date range from 30 days to 7 days updates the visualization
- Adding a breakdown by country_code shows separate lines/bars per country
- Saving an insight persists the query definition to PostgreSQL
- Loading a saved insight restores the query builder state and re-executes the query
- Pinning an insight to a dashboard adds a widget to the dashboard layout

### Task 6.3: Annotations & Team Collaboration

**What:** Implement annotation markers on time-series charts (mark deployments, incidents, experiments). Annotations are stored in PostgreSQL and displayed as vertical lines on trend charts. Implement basic team collaboration: shared dashboards, insight comments, and @mention notifications via Slack webhook.

**Design:**

```typescript
// PostgreSQL schema addition
// packages/db-postgres/src/schema/annotations.ts
export const annotations = pgTable('annotations', {
  id: uuid('id').primaryKey().defaultRandom(),
  projectId: uuid('project_id').notNull().references(() => projects.id),
  content: text('content').notNull(),
  annotationType: text('annotation_type').notNull(),  // 'deployment', 'incident', 'experiment', 'custom'
  timestamp: timestamp('timestamp', { withTimezone: true }).notNull(),
  createdBy: uuid('created_by').references(() => users.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
});
```

**Testing:**
- Creating an annotation with a timestamp displays a vertical line on trend charts at that timestamp
- Hovering over an annotation line shows the annotation content and creator
- Annotations are filtered by date range (only visible annotations within the chart's date range)
- Annotation types (deployment, incident) have distinct visual styles (color, icon)
- Dashboard sharing: generating a share link produces a token; accessing the link shows the dashboard read-only
- Slack notification fires when a user is @mentioned in an insight comment (mock Slack webhook)

### Definition of Done — Phase 6

- [ ] Dashboard builder supports drag-and-drop grid layout with resizable widgets
- [ ] Insight builder constructs funnel, retention, trend, and path queries without SQL
- [ ] Insights can be saved and pinned to dashboards
- [ ] Annotations appear on time-series charts for deployments and incidents
- [ ] Dashboard sharing via public link works for unauthenticated viewers
- [ ] Layout persists correctly across save/reload cycles

---

## Phase 7: AI-Powered Features

**Duration:** 4-5 weeks
**Dependencies:** Phase 3 (session replay), Phase 6 (dashboards, query engine)

### Task 7.1: Natural Language Query Interface (NLQ)

**What:** Build a natural language query interface that translates plain-English questions into ClickHouse queries against the event schema. User types "why did signups drop last Tuesday?" and the system: (1) parses intent, (2) maps to the relevant event names and date range, (3) generates ClickHouse SQL, (4) executes the query, (5) returns results with a natural language summary. Uses an LLM (Claude API) with the event schema as context.

**Design:**

```typescript
// apps/api/src/services/nlq.ts
export class NLQService {
  async query(projectId: string, question: string): Promise<NLQResult> {
    // Fetch project's event schema for context
    const eventSchemas = await this.getEventSchemas(projectId);
    const recentEventNames = await this.getRecentEventNames(projectId);

    // Generate ClickHouse SQL via LLM
    const prompt = buildNLQPrompt(question, eventSchemas, recentEventNames);
    const completion = await anthropic.messages.create({
      model: 'claude-sonnet-4-20250514',
      max_tokens: 2000,
      system: NLQ_SYSTEM_PROMPT,
      messages: [{ role: 'user', content: prompt }],
    });

    const generatedSQL = extractSQL(completion.content);

    // Validate and execute
    const validated = validateSQL(generatedSQL, projectId);  // prevent injection
    const results = await clickhouse.query({ query: validated, format: 'JSONEachRow' });

    // Generate summary
    const summary = await this.generateSummary(question, results);

    return { question, sql: generatedSQL, results, summary };
  }
}
```

**Testing:**
- "How many signups happened last week?" generates correct COUNT query and returns a number
- "Show me top 5 countries by pageviews" generates correct GROUP BY query
- "Why did signups drop on Tuesday?" generates comparison query (Tuesday vs previous days) with breakdown
- SQL injection attempt in the question is blocked by validation layer
- LLM-generated SQL is limited to SELECT statements (no INSERT, UPDATE, DELETE, DROP)
- Query results include both raw data and a natural language summary
- Event schema context: LLM correctly uses actual event names from the project, not hallucinated ones
- Response time is under 10 seconds for typical questions

### Task 7.2: Anomaly Detection & Alerting

**What:** Implement automated anomaly detection on key metrics. Background worker runs hourly, comparing current metric values against historical baselines (trailing 28-day mean + 2 standard deviations). When an anomaly is detected, generate a plain-English explanation of the likely cause (breakdown by dimensions: country, browser, device, campaign). Send alerts via Slack webhook and email.

**Design:**

```typescript
// apps/worker/src/processors/anomaly-detector.ts
export class AnomalyDetector {
  async detectAnomalies(projectId: string): Promise<Anomaly[]> {
    const metrics = await this.getMonitoredMetrics(projectId);
    const anomalies: Anomaly[] = [];

    for (const metric of metrics) {
      const current = await this.getCurrentValue(projectId, metric);
      const baseline = await this.getBaseline(projectId, metric, 28);  // 28-day trailing

      const zScore = (current.value - baseline.mean) / baseline.stddev;
      if (Math.abs(zScore) > 2) {
        const explanation = await this.explainAnomaly(projectId, metric, current, baseline);
        anomalies.push({
          metric: metric.name,
          currentValue: current.value,
          expectedRange: { low: baseline.mean - 2 * baseline.stddev, high: baseline.mean + 2 * baseline.stddev },
          zScore,
          direction: zScore > 0 ? 'spike' : 'drop',
          explanation,
        });
      }
    }

    return anomalies;
  }

  private async explainAnomaly(projectId: string, metric: Metric, current: MetricValue, baseline: Baseline): Promise<string> {
    // Break down the metric change by dimensions to find the root cause
    // e.g., "Signup drop of 35% is concentrated in Germany (mobile Chrome users),
    //         coinciding with a deployment annotation at 14:00 UTC"
  }
}
```

**Testing:**
- Normal metric value within 2 standard deviations of baseline does not trigger an alert
- Metric value 3 standard deviations above baseline triggers a "spike" anomaly
- Metric value 3 standard deviations below baseline triggers a "drop" anomaly
- Root cause explanation correctly identifies the dimension with the largest contribution to the change
- Slack webhook fires with anomaly details (mock webhook server)
- Email alert is sent (mock SMTP server)
- Anomaly detection runs hourly without manual intervention
- False positive rate: with synthetic normal data over 28 days, fewer than 5% of hours trigger false alerts

### Task 7.3: Session Replay AI Summarization

**What:** Process session replays with an LLM to generate plain-English summaries. Summarize: pages visited, key actions taken, errors encountered, frustration signals, and overall intent. Enable searching replays by AI-generated summary content. Cluster similar sessions by behavioral pattern.

**Design:**

```typescript
// apps/worker/src/processors/replay-summarizer.ts
export class ReplaySummarizer {
  async summarize(recordingId: string): Promise<string> {
    const recording = await this.getRecordingMetadata(recordingId);
    const events = await this.getSessionEvents(recording.sessionId);

    // Build a structured representation of the session for the LLM
    const sessionNarrative = buildSessionNarrative(events, recording);

    const completion = await anthropic.messages.create({
      model: 'claude-sonnet-4-20250514',
      max_tokens: 500,
      system: REPLAY_SUMMARY_SYSTEM_PROMPT,
      messages: [{ role: 'user', content: sessionNarrative }],
    });

    const summary = completion.content[0].text;

    // Store summary in ClickHouse
    await clickhouse.exec({
      query: `ALTER TABLE session_recordings UPDATE ai_summary = '${escapeSql(summary)}' WHERE id = '${recordingId}'`,
    });

    return summary;
  }
}
```

**Testing:**
- Summary correctly mentions the pages visited in order
- Summary identifies key actions (signup, purchase, form submission)
- Summary notes errors encountered during the session
- Summary mentions frustration signals (rage clicks, dead clicks)
- Summary is stored in ClickHouse session_recordings.ai_summary column
- Searching replays by summary content ("user tried to sign up but encountered an error") returns relevant sessions
- Summarization completes in under 15 seconds per session

### Definition of Done — Phase 7

- [ ] NLQ interface translates plain-English questions into ClickHouse queries with correct results
- [ ] SQL injection is prevented in LLM-generated queries
- [ ] Anomaly detection identifies metric spikes/drops with root-cause dimension breakdown
- [ ] Alerts fire via Slack and email for detected anomalies
- [ ] Session replay summaries are generated by AI and stored for search
- [ ] All AI features degrade gracefully when the LLM API is unavailable (feature disabled, not error)

---

## Phase 8: LLM Analytics Module

**Duration:** 2-3 weeks
**Dependencies:** Phase 4 (feature flags, experiment framework)

### Task 8.1: LLM Event Ingestion & Tracking

**What:** Build the LLM analytics ingestion endpoint and SDK methods for tracking GenAI API calls. Capture token usage (input/output), model metadata, latency, time-to-first-token (TTFT), estimated cost, stop reason, and conversation context. Align attribute naming with OpenTelemetry GenAI Semantic Conventions. Store in ClickHouse llm_events table with materialized views for daily aggregates.

**Design:**

```typescript
// packages/sdk-node/src/llm.ts
export class LLMAnalytics {
  trackCompletion(params: {
    distinctId: string;
    system: string;           // 'openai', 'anthropic', 'google'
    model: string;            // 'gpt-4o', 'claude-sonnet-4-20250514'
    operation: string;        // 'chat', 'completion', 'embedding'
    inputTokens: number;
    outputTokens: number;
    durationMs: number;
    ttftMs?: number;
    estimatedCostUsd?: number;
    stopReason?: string;
    conversationId?: string;
    properties?: Record<string, string>;
  }): void {
    this.analytics.track({
      distinctId: params.distinctId,
      event: '$llm_completion',
      properties: {
        gen_ai_system: params.system,
        gen_ai_request_model: params.model,
        gen_ai_operation_name: params.operation,
        gen_ai_usage_input_tokens: String(params.inputTokens),
        gen_ai_usage_output_tokens: String(params.outputTokens),
        gen_ai_duration_ms: String(params.durationMs),
        gen_ai_ttft_ms: params.ttftMs ? String(params.ttftMs) : undefined,
        gen_ai_cost_usd: params.estimatedCostUsd ? String(params.estimatedCostUsd) : undefined,
        gen_ai_stop_reason: params.stopReason,
        conversation_id: params.conversationId,
        ...params.properties,
      },
    });
  }
}
```

**Testing:**
- `trackCompletion()` sends an event that appears in ClickHouse llm_events table
- All OTel GenAI convention attributes are correctly stored (gen_ai_system, gen_ai_request_model, etc.)
- Token counts, duration, TTFT, and cost are stored as numeric types in ClickHouse
- Materialized view llm_daily is updated with aggregated token counts and costs
- Daily LLM cost query returns correct totals per model
- Conversation-level grouping: multiple completions with the same conversation_id can be queried together

### Task 8.2: LLM Analytics Dashboard

**What:** Build the LLM analytics dashboard showing: total token usage over time (input vs output), cost by model, latency distribution (P50/P95/P99), TTFT trends, error rate, and per-conversation quality metrics. Support breakdown by model, system, and custom properties.

**Design:**

```typescript
// apps/web/src/pages/LLMAnalytics.tsx
export function LLMAnalyticsPage() {
  return (
    <div>
      <MetricCards>
        <MetricCard title="Total Cost (30d)" query={llmTotalCostQuery} format="currency" />
        <MetricCard title="Total Requests (30d)" query={llmRequestCountQuery} format="number" />
        <MetricCard title="Avg Latency" query={llmAvgLatencyQuery} format="ms" />
        <MetricCard title="P95 TTFT" query={llmP95TTFTQuery} format="ms" />
      </MetricCards>
      <TokenUsageChart />        {/* Stacked area: input vs output tokens over time */}
      <CostByModelChart />       {/* Bar chart: cost breakdown by model */}
      <LatencyDistribution />    {/* Histogram: duration_ms distribution */}
      <ErrorRateChart />         {/* Line chart: error rate over time */}
      <ConversationTable />      {/* Table: recent conversations with quality scores */}
    </div>
  );
}
```

**Testing:**
- Token usage chart shows correct daily input vs output token counts
- Cost by model chart shows correct cost breakdown
- Latency distribution shows P50, P95, P99 values
- TTFT trend line tracks time-to-first-token over time
- Filtering by model (e.g., only Claude) updates all charts
- Filtering by date range updates all charts
- Cost calculation matches manual verification against known token prices

### Definition of Done — Phase 8

- [ ] LLM event ingestion captures all OTel GenAI convention attributes
- [ ] Daily aggregates compute correct token counts and costs via materialized views
- [ ] LLM dashboard displays cost, latency, TTFT, and token usage visualizations
- [ ] Breakdown by model and system filters work across all dashboard components

---

## Phase 9: Integrations & Data Export

**Duration:** 3-4 weeks
**Dependencies:** Phase 6 (dashboards, saved insights)

### Task 9.1: Data Warehouse Export

**What:** Implement scheduled event export to BigQuery and Snowflake. Export runs daily (configurable) and writes new events since the last export. Support full historical backfill. Export format: JSON or Parquet. Configuration stored in PostgreSQL integrations table.

**Design:**

```typescript
// apps/worker/src/processors/warehouse-export.ts
export class WarehouseExporter {
  async exportToBigQuery(integration: Integration): Promise<void> {
    const lastSync = integration.lastSyncedAt || new Date(0);
    const events = await clickhouse.query({
      query: `SELECT * FROM events WHERE project_id = '${integration.projectId}' AND received_at > '${lastSync.toISOString()}'`,
      format: 'JSONEachRow',
    });

    const bigquery = new BigQuery(integration.config.credentials);
    const dataset = bigquery.dataset(integration.config.dataset);
    const table = dataset.table(integration.config.table);

    await table.insert(events.map(toBigQueryRow));

    await db.update(integrations).set({ lastSyncedAt: new Date() }).where(eq(integrations.id, integration.id));
  }

  async exportToSnowflake(integration: Integration): Promise<void> {
    // Similar pattern: query ClickHouse, transform, insert into Snowflake
  }
}
```

**Testing:**
- BigQuery export writes events to the configured dataset/table
- Snowflake export writes events to the configured database/schema/table
- Incremental export: only events after lastSyncedAt are exported
- Full backfill: when lastSyncedAt is null, all historical events are exported
- Export handles 1M+ events without timeout (pagination/batching)
- Failed export retries 3 times with exponential backoff
- Export status is visible in the integrations UI

### Task 9.2: CDP Integration (Segment & RudderStack)

**What:** Accept events from Segment and RudderStack via their webhook destination format. Map incoming events to the platform's Segment Tracking Spec format. This allows teams using existing CDPs to route events to this platform without changing their SDK instrumentation.

**Design:**

```typescript
// apps/api/src/routes/integrations/segment.ts
export async function segmentWebhookRoute(app: FastifyInstance) {
  // POST /api/integrations/segment/webhook
  app.post('/integrations/segment/webhook', {
    preHandler: [verifySegmentSignature],
  }, async (req, reply) => {
    const segmentEvent = req.body;
    const analyticsEvent = mapSegmentEvent(segmentEvent);
    await ingestEvent(analyticsEvent);
    return reply.code(200).send({ ok: true });
  });
}

function mapSegmentEvent(segmentEvent: SegmentEvent): AnalyticsEvent {
  return {
    eventType: segmentEvent.type,   // track, page, identify, group, alias
    eventName: segmentEvent.event || `$${segmentEvent.type}`,
    distinctId: segmentEvent.userId || segmentEvent.anonymousId,
    properties: segmentEvent.properties || {},
    timestamp: segmentEvent.timestamp,
    // ... map remaining fields
  };
}
```

**Testing:**
- Segment webhook payload with valid signature is accepted and ingested
- Segment webhook with invalid signature returns 401
- Track, Page, Identify, Group, and Alias event types are correctly mapped
- RudderStack webhook (Segment-compatible format) is accepted and ingested
- Ingested events appear in ClickHouse with correct event_type and properties

### Task 9.3: MCP Server for AI Assistant Integration

**What:** Implement a Model Context Protocol (MCP) server that exposes the analytics data to AI assistants (Claude, ChatGPT, Cursor). The MCP server provides tools for querying event trends, funnel results, and person profiles. This enables conversational analytics: "Ask Claude about your product metrics."

**Design:**

```typescript
// apps/api/src/mcp/server.ts
import { Server } from '@modelcontextprotocol/sdk/server';

export function createMCPServer(queryEngine: QueryEngine) {
  const server = new Server({ name: 'product-analytics', version: '1.0.0' });

  server.setRequestHandler('tools/list', async () => ({
    tools: [
      { name: 'query_trends', description: 'Query event trends over time', inputSchema: trendsSchema },
      { name: 'query_funnel', description: 'Analyze conversion funnels', inputSchema: funnelSchema },
      { name: 'query_retention', description: 'Analyze user retention', inputSchema: retentionSchema },
      { name: 'search_persons', description: 'Search for users by properties', inputSchema: personSearchSchema },
      { name: 'get_experiment_results', description: 'Get A/B test results', inputSchema: experimentSchema },
    ],
  }));

  server.setRequestHandler('tools/call', async (request) => {
    switch (request.params.name) {
      case 'query_trends': return queryEngine.executeTrends(request.params.arguments);
      case 'query_funnel': return queryEngine.executeFunnel(request.params.arguments);
      // ... etc
    }
  });

  return server;
}
```

**Testing:**
- MCP server responds to `tools/list` with all available analytics tools
- `query_trends` tool returns correct event counts for a given date range
- `query_funnel` tool returns correct funnel conversion rates
- Authentication: MCP requests require a valid API key
- Invalid tool name returns appropriate error
- MCP server is accessible via HTTP transport for remote AI assistant connections

### Task 9.4: Slack Integration & Webhook Alerts

**What:** Implement Slack integration for delivering anomaly alerts, experiment results, and scheduled digest reports. Configure via OAuth 2.0 Slack app installation. Support webhook-based delivery to custom endpoints.

**Design:**

```typescript
// apps/api/src/services/slack.ts
export class SlackService {
  async sendAnomalyAlert(anomaly: Anomaly, slackConfig: SlackConfig): Promise<void> {
    await fetch(slackConfig.webhookUrl, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        blocks: [
          { type: 'header', text: { type: 'plain_text', text: `Anomaly Detected: ${anomaly.metric}` } },
          { type: 'section', text: { type: 'mrkdwn', text: `*${anomaly.direction}* of ${anomaly.metric}\nCurrent: ${anomaly.currentValue}\nExpected: ${anomaly.expectedRange.low} - ${anomaly.expectedRange.high}\n\n${anomaly.explanation}` } },
        ],
      }),
    });
  }
}
```

**Testing:**
- Slack webhook sends correctly formatted Block Kit message for anomaly alerts
- Slack webhook sends experiment results with variant comparison
- Custom webhook endpoint receives alert payload
- Failed webhook delivery retries 3 times
- Slack OAuth installation flow completes and stores access token

### Definition of Done — Phase 9

- [ ] BigQuery and Snowflake exports deliver incremental event data on schedule
- [ ] Segment and RudderStack webhook ingestion maps events correctly
- [ ] MCP server exposes analytics tools for AI assistant integration
- [ ] Slack alerts deliver anomaly and experiment notifications
- [ ] All integrations are configurable via the settings UI

---

## Phase 10: Self-Hosting, Deployment & Production Hardening

**Duration:** 3-4 weeks
**Dependencies:** Phase 1 (Docker infrastructure), runs in parallel with Phases 6-9

### Task 10.1: Production Docker Compose

**What:** Create a production-ready `docker-compose.yml` for self-hosting. Single `docker compose up` starts the complete platform: API server, web frontend (nginx), worker, PostgreSQL, ClickHouse, MinIO, and Redis. Include automated database migration on startup. Implement health check endpoints for all services. Document system requirements (CPU, RAM, disk).

**Design:**

```yaml
# deploy/docker-compose.yml
services:
  api:
    image: ghcr.io/org/analytics-api:latest
    ports: ["3000:3000"]
    environment:
      DATABASE_URL: postgres://analytics:${PG_PASSWORD}@postgres:5432/analytics
      CLICKHOUSE_URL: http://clickhouse:8123
      S3_ENDPOINT: http://minio:9000
      REDIS_URL: redis://redis:6379
    depends_on:
      postgres: { condition: service_healthy }
      clickhouse: { condition: service_healthy }
      minio: { condition: service_started }
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/api/health"]

  web:
    image: ghcr.io/org/analytics-web:latest
    ports: ["80:80"]
    depends_on: [api]

  worker:
    image: ghcr.io/org/analytics-worker:latest
    depends_on:
      postgres: { condition: service_healthy }
      clickhouse: { condition: service_healthy }

  postgres:
    image: postgres:16-alpine
    volumes: [pg_data:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U analytics"]

  clickhouse:
    image: clickhouse/clickhouse-server:26.2
    volumes: [ch_data:/var/lib/clickhouse]
    healthcheck:
      test: ["CMD", "clickhouse-client", "--query", "SELECT 1"]

  minio:
    image: minio/minio:latest
    command: server /data
    volumes: [minio_data:/data]

  redis:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
```

**Testing:**
- `docker compose up` starts all 7 services within 120 seconds
- API health endpoint returns 200 with database connectivity status
- Web frontend loads the login page
- Database migrations run automatically on first startup
- Subsequent `docker compose up` skips already-applied migrations
- All services recover after `docker compose restart`
- Data persists across `docker compose down && docker compose up` (volume mounts)
- System runs stably with 4 CPU cores and 8 GB RAM (minimum documented spec)

### Task 10.2: OpenAPI Documentation & SDK Auto-Generation

**What:** Generate OpenAPI 3.1 specification from the Fastify API routes (using fastify-swagger). Publish interactive API documentation via Scalar or Redocly. Auto-generate TypeScript client SDK from the OpenAPI spec for frontend consumption.

**Design:**

```typescript
// apps/api/src/plugins/swagger.ts
import fastifySwagger from '@fastify/swagger';
import fastifySwaggerUi from '@fastify/swagger-ui';

export async function registerSwagger(app: FastifyInstance) {
  await app.register(fastifySwagger, {
    openapi: {
      openapi: '3.1.0',
      info: { title: 'Product Analytics API', version: '1.0.0' },
      servers: [{ url: '/api' }],
      components: {
        securitySchemes: {
          apiKey: { type: 'apiKey', in: 'header', name: 'X-API-Key' },
          bearer: { type: 'http', scheme: 'bearer', bearerFormat: 'JWT' },
        },
      },
    },
  });
  await app.register(fastifySwaggerUi, { routePrefix: '/docs' });
}
```

**Testing:**
- `/docs` endpoint serves interactive API documentation
- OpenAPI spec includes all API routes with correct request/response schemas
- TypeScript client generated from the spec compiles without errors
- Generated client correctly calls the event capture endpoint

### Task 10.3: Load Testing & Performance Benchmarks

**What:** Create k6 load test scripts that simulate realistic ingestion workloads. Benchmark: event ingestion throughput (events/second), query engine latency (P50/P95/P99), and concurrent user dashboard loads. Establish baseline performance targets and regression thresholds.

**Design:**

```javascript
// tests/load/ingestion.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '1m', target: 50 },    // ramp up to 50 VUs
    { duration: '5m', target: 50 },    // sustain 50 VUs
    { duration: '1m', target: 100 },   // ramp up to 100 VUs
    { duration: '5m', target: 100 },   // sustain 100 VUs
    { duration: '1m', target: 0 },     // ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<200', 'p(99)<500'],  // 95th percentile under 200ms
    http_req_failed: ['rate<0.01'],                  // less than 1% failure rate
  },
};

export default function () {
  const payload = JSON.stringify({
    batch: Array.from({ length: 10 }, () => ({
      type: 'track',
      event: 'button_clicked',
      distinctId: `user-${Math.floor(Math.random() * 100000)}`,
      properties: { button_id: 'cta', page: '/home' },
      timestamp: new Date().toISOString(),
    })),
  });

  const res = http.post(`${__ENV.API_URL}/api/capture`, payload, {
    headers: { 'Content-Type': 'application/json', 'X-API-Key': __ENV.API_KEY },
  });

  check(res, { 'status is 200': (r) => r.status === 200 });
}
```

**Testing (performance targets):**
- Event ingestion: sustain 10,000 events/second at P95 < 200ms response time
- Funnel query (2-step, 1M events): complete in under 2 seconds
- Trend query (daily counts, 30-day range): complete in under 500ms (using materialized views)
- Dashboard load (5 widgets): complete in under 3 seconds total
- Session replay list (100 items, filtered by frustration): complete in under 1 second
- Concurrent users: 50 simultaneous dashboard users with no degradation

### Task 10.4: Security Hardening

**What:** Implement security best practices: HTTPS enforcement, CORS configuration, rate limiting on all endpoints, input sanitization, SQL injection prevention for ClickHouse queries, CSRF protection, secure cookie settings, and Content Security Policy headers. Conduct OWASP API Security Top 10 review.

**Design:**

```typescript
// apps/api/src/plugins/security.ts
export async function registerSecurity(app: FastifyInstance) {
  // Helmet for security headers
  await app.register(helmet, {
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        scriptSrc: ["'self'"],
        styleSrc: ["'self'", "'unsafe-inline'"],
      },
    },
  });

  // CORS
  await app.register(cors, {
    origin: config.allowedOrigins,
    credentials: true,
  });

  // Rate limiting
  await app.register(rateLimit, {
    max: 100,
    timeWindow: '1 minute',
    keyGenerator: (req) => req.ip,
  });

  // Request size limit (prevent DoS via large payloads)
  app.addHook('onRequest', async (req, reply) => {
    const contentLength = parseInt(req.headers['content-length'] || '0');
    if (contentLength > 5 * 1024 * 1024) {  // 5 MB max
      return reply.code(413).send({ error: 'Payload too large' });
    }
  });
}
```

**Testing:**
- HTTPS redirect: HTTP request returns 301 to HTTPS
- CORS: request from unlisted origin is blocked
- Rate limiting: exceeding 100 requests/minute returns 429
- SQL injection: ClickHouse query with injected SQL in filter values is sanitized
- CSRF: state-changing POST without valid token returns 403
- Payload size: request exceeding 5 MB returns 413
- Security headers: X-Content-Type-Options, X-Frame-Options, Strict-Transport-Security are present
- API keys are stored as argon2 hashes, never in plaintext
- Password requirements: minimum 8 characters, checked against common password lists

### Definition of Done — Phase 10

- [ ] Production Docker Compose starts all services with a single command
- [ ] Database migrations run automatically on startup
- [ ] OpenAPI 3.1 documentation is published at `/docs`
- [ ] Load tests pass all performance thresholds
- [ ] Security hardening covers OWASP API Top 10 risks
- [ ] Self-hosting documentation covers installation, configuration, backup, and upgrade procedures

---

## Summary

| Phase | Duration | Key Deliverables |
|-------|----------|-----------------|
| **1. Foundation** | 3-4 weeks | Monorepo, PostgreSQL (18 tables), ClickHouse (11 tables + 2 MVs), Docker, Auth |
| **2. Event Ingestion & Core Analytics** | 4-5 weeks | Capture API, JS SDK, Node SDK, Person Resolution, Query Engine (funnel, retention, trends, paths) |
| **3. Session Replay** | 3-4 weeks | rrweb recording, replay playback UI, frustration detection |
| **4. Feature Flags & A/B Testing** | 3-4 weeks | Flag engine, experiment framework, statistical significance, results dashboard |
| **5. Privacy & Compliance** | 2-3 weeks | Consent management, GPC, data deletion, tracking plans |
| **6. Dashboards & Collaboration** | 4-5 weeks | Dashboard builder, insight builder, annotations, sharing |
| **7. AI Features** | 4-5 weeks | NLQ interface, anomaly detection, replay summarization |
| **8. LLM Analytics** | 2-3 weeks | LLM event ingestion (OTel GenAI conventions), LLM dashboard |
| **9. Integrations** | 3-4 weeks | BigQuery/Snowflake export, Segment/RudderStack ingestion, MCP server, Slack |
| **10. Deployment & Hardening** | 3-4 weeks | Production Docker Compose, OpenAPI docs, load testing, security |

**Total estimated duration:** 32-41 weeks (8-10 months) with a team of 3-5 engineers.

**MVP milestone (Phases 1+2+5+6):** 13-17 weeks — delivers event analytics with funnel/retention/trends, privacy compliance, and dashboards. This is the minimum viable product for early adopters.

**v1.0 milestone (all phases):** 32-41 weeks — delivers the full platform competitive with PostHog and OpenPanel, with AI-native capabilities as a differentiator.
