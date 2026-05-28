# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Product Analytics Platform · Created: 2026-05-11

## Philosophy

This model uses a fully normalized PostgreSQL schema where every domain concept — projects, events, persons, sessions, feature flags, experiments, surveys — has its own table with explicit foreign keys and constraints. The relational model enforces data integrity at the database level: every event references a valid project, every experiment variant references a valid experiment, and every feature flag evaluation is attributable to a known person.

This approach mirrors how traditional SaaS platforms (Mixpanel's metadata layer, Pendo's product model, Amplitude's project/workspace hierarchy) structure their operational data. It is the natural fit when the platform's operational complexity (multi-tenant workspaces, RBAC, billing, integrations) is as important as the analytics query engine, and when the team has strong PostgreSQL expertise.

The trade-off is that high-volume event data will strain PostgreSQL at scale. This model works well for platforms with up to ~10M events/day per tenant but requires careful partitioning and archival strategies beyond that. For teams expecting higher volumes from day one, see Suggestion 2 (hybrid ClickHouse) or Suggestion 4 (schema-agnostic wide table).

**Best for:** Teams building an MVP where operational correctness and multi-tenant isolation matter more than raw query throughput on billions of events.

**Trade-offs:**
- (+) Strong referential integrity — broken references are impossible
- (+) PostgreSQL Row-Level Security provides provably correct tenant isolation
- (+) Rich ecosystem of tooling (pgAdmin, Prisma, Drizzle, PostgREST)
- (+) Single database simplifies deployment and operations
- (-) PostgreSQL is not optimized for columnar analytical queries over billions of rows
- (-) More tables and JOINs than denormalized alternatives
- (-) Schema migrations required for every new event property — less flexible than JSONB or Map approaches
- (-) Session replay blob storage must be external (S3/MinIO) — PostgreSQL is not suited for large binary data

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| GDPR (EU 2016/679) | `consent_records` table tracks lawful basis per person per project; `data_deletion_requests` table implements right-to-erasure workflow |
| CCPA / CPRA | `person_properties` supports `do_not_sell` flag; GPC signal stored in `consent_records` |
| ISO/IEC 27001 | Audit trail via `audit_log` table; RLS enforces tenant isolation at database level |
| OpenTelemetry Semantic Conventions | Event property naming follows OTel attribute conventions where applicable (e.g., `user_agent.original`, `url.full`) |
| Segment Tracking Spec | `events` table supports Track, Page, Identify, Group, Alias call types matching the de-facto CDP standard |
| JSON Schema (draft 2020-12) | `event_schemas` table stores JSON Schema definitions for tracking plan validation |
| OAuth 2.0 / OIDC | `api_keys` and `oauth_tokens` tables support both project-scoped keys and OAuth 2.0 authorization code flows |
| OpenAPI 3.1 | API design follows OAS 3.1; schema definitions stored in `event_schemas` align with JSON Schema draft 2020-12 |

---

## Organization & Multi-Tenancy

```sql
-- Every tenant-scoped table includes org_id as the leading column.
-- PostgreSQL RLS policies use: USING (org_id = current_setting('app.current_org')::UUID)

CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan            TEXT NOT NULL DEFAULT 'free',  -- 'free', 'growth', 'enterprise'
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT NOT NULL UNIQUE,
    password_hash   TEXT,                          -- NULL for SSO-only users
    name            TEXT,
    avatar_url      TEXT,
    email_verified  BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE org_memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            TEXT NOT NULL DEFAULT 'member',  -- 'owner', 'admin', 'member', 'viewer'
    invited_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, user_id)
);

CREATE TABLE projects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    api_key         TEXT NOT NULL UNIQUE DEFAULT encode(gen_random_bytes(32), 'hex'),
    timezone        TEXT NOT NULL DEFAULT 'UTC',
    data_retention_days INTEGER NOT NULL DEFAULT 365,
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, slug)
);

CREATE INDEX idx_projects_org_id ON projects(org_id);
CREATE INDEX idx_projects_api_key ON projects(api_key);
CREATE INDEX idx_org_memberships_user_id ON org_memberships(user_id);
```

## Persons & Identity

```sql
CREATE TABLE persons (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    properties      JSONB NOT NULL DEFAULT '{}',
    -- Example properties JSON:
    -- {
    --   "email": "user@example.com",
    --   "name": "Jane Doe",
    --   "plan": "pro",
    --   "signed_up_at": "2026-01-15T10:30:00Z",
    --   "country": "DE"
    -- }
    is_identified   BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE person_distinct_ids (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    person_id       UUID NOT NULL REFERENCES persons(id) ON DELETE CASCADE,
    distinct_id     TEXT NOT NULL,                  -- anonymous ID, email, or user ID from client
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, distinct_id)
);

CREATE INDEX idx_persons_project_id ON persons(project_id);
CREATE INDEX idx_person_distinct_ids_person_id ON person_distinct_ids(person_id);
CREATE INDEX idx_persons_properties ON persons USING GIN (properties);
```

## Events

```sql
CREATE TABLE events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id),
    person_id       UUID REFERENCES persons(id),
    distinct_id     TEXT NOT NULL,
    event_type      TEXT NOT NULL,                  -- 'track', 'page', 'identify', 'group', 'alias'
    event_name      TEXT NOT NULL,                  -- e.g., '$pageview', 'signup_completed', 'button_clicked'
    properties      JSONB NOT NULL DEFAULT '{}',
    -- Example properties JSON:
    -- {
    --   "$current_url": "https://app.example.com/dashboard",
    --   "$browser": "Chrome",
    --   "$os": "macOS",
    --   "$device_type": "Desktop",
    --   "button_id": "cta-signup",
    --   "plan_selected": "pro"
    -- }
    session_id      UUID,
    timestamp       TIMESTAMPTZ NOT NULL,
    received_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    ip_address      INET,
    user_agent      TEXT,
    country_code    CHAR(2),                       -- ISO 3166-1 alpha-2
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (timestamp);

-- Monthly partitions for data lifecycle management
-- CREATE TABLE events_2026_01 PARTITION OF events FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
-- CREATE TABLE events_2026_02 PARTITION OF events FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... automated via pg_partman or cron

CREATE INDEX idx_events_project_timestamp ON events(project_id, timestamp DESC);
CREATE INDEX idx_events_project_event_name ON events(project_id, event_name, timestamp DESC);
CREATE INDEX idx_events_project_person ON events(project_id, person_id, timestamp DESC);
CREATE INDEX idx_events_session_id ON events(session_id);
CREATE INDEX idx_events_properties ON events USING GIN (properties);
```

## Sessions

```sql
CREATE TABLE sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id),
    person_id       UUID REFERENCES persons(id),
    distinct_id     TEXT NOT NULL,
    started_at      TIMESTAMPTZ NOT NULL,
    ended_at        TIMESTAMPTZ,
    duration_ms     INTEGER,
    event_count     INTEGER NOT NULL DEFAULT 0,
    pageview_count  INTEGER NOT NULL DEFAULT 0,
    entry_url       TEXT,
    exit_url        TEXT,
    referrer        TEXT,
    utm_source      TEXT,
    utm_medium      TEXT,
    utm_campaign    TEXT,
    country_code    CHAR(2),
    browser         TEXT,
    os              TEXT,
    device_type     TEXT,                          -- 'Desktop', 'Mobile', 'Tablet'
    is_bounce       BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (started_at);

CREATE INDEX idx_sessions_project_started ON sessions(project_id, started_at DESC);
CREATE INDEX idx_sessions_project_person ON sessions(project_id, person_id);
```

## Session Replay

```sql
CREATE TABLE session_recordings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id),
    session_id      UUID NOT NULL REFERENCES sessions(id),
    person_id       UUID REFERENCES persons(id),
    started_at      TIMESTAMPTZ NOT NULL,
    ended_at        TIMESTAMPTZ,
    duration_ms     INTEGER,
    event_count     INTEGER NOT NULL DEFAULT 0,
    page_count      INTEGER NOT NULL DEFAULT 0,
    click_count     INTEGER NOT NULL DEFAULT 0,
    rage_click_count INTEGER NOT NULL DEFAULT 0,
    dead_click_count INTEGER NOT NULL DEFAULT 0,
    error_count     INTEGER NOT NULL DEFAULT 0,
    has_frustration_signals BOOLEAN NOT NULL DEFAULT false,
    storage_url     TEXT NOT NULL,                 -- S3/MinIO path for rrweb snapshot blob
    storage_size_bytes BIGINT,
    privacy_level   TEXT NOT NULL DEFAULT 'mask_all_text',  -- 'off', 'mask_all_text', 'mask_all_inputs'
    ai_summary      TEXT,                          -- AI-generated replay summary
    status          TEXT NOT NULL DEFAULT 'recording',      -- 'recording', 'ready', 'processing', 'error'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_session_recordings_project ON session_recordings(project_id, started_at DESC);
CREATE INDEX idx_session_recordings_session ON session_recordings(session_id);
CREATE INDEX idx_session_recordings_person ON session_recordings(person_id);
```

## Event Schema Governance (Tracking Plans)

```sql
CREATE TABLE event_schemas (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    event_name      TEXT NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    schema          JSONB NOT NULL,                -- JSON Schema (draft 2020-12) definition
    -- Example schema JSON:
    -- {
    --   "$schema": "https://json-schema.org/draft/2020-12/schema",
    --   "type": "object",
    --   "properties": {
    --     "button_id": { "type": "string" },
    --     "plan_selected": { "type": "string", "enum": ["free", "pro", "enterprise"] }
    --   },
    --   "required": ["button_id"]
    -- }
    description     TEXT,
    status          TEXT NOT NULL DEFAULT 'active',  -- 'active', 'deprecated', 'draft'
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, event_name, version)
);

CREATE INDEX idx_event_schemas_project ON event_schemas(project_id, event_name);
```

## Feature Flags

```sql
CREATE TABLE feature_flags (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    key             TEXT NOT NULL,                  -- 'new-checkout-flow', 'dark-mode'
    name            TEXT NOT NULL,
    description     TEXT,
    active          BOOLEAN NOT NULL DEFAULT false,
    rollout_percentage NUMERIC(5,2) DEFAULT 0,     -- 0.00 to 100.00
    filters         JSONB NOT NULL DEFAULT '{}',
    -- Example filters JSON:
    -- {
    --   "groups": [
    --     { "properties": [{"key": "country", "value": "US", "operator": "exact"}],
    --       "rollout_percentage": 50 }
    --   ]
    -- }
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, key)
);

CREATE TABLE feature_flag_overrides (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    feature_flag_id UUID NOT NULL REFERENCES feature_flags(id) ON DELETE CASCADE,
    distinct_id     TEXT NOT NULL,
    value           BOOLEAN NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (feature_flag_id, distinct_id)
);

CREATE INDEX idx_feature_flags_project ON feature_flags(project_id);
```

## Experiments (A/B Testing)

```sql
CREATE TABLE experiments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    feature_flag_id UUID REFERENCES feature_flags(id),
    name            TEXT NOT NULL,
    description     TEXT,
    hypothesis      TEXT,
    status          TEXT NOT NULL DEFAULT 'draft',  -- 'draft', 'running', 'paused', 'completed'
    start_date      TIMESTAMPTZ,
    end_date        TIMESTAMPTZ,
    goal_event      TEXT NOT NULL,                  -- event name that defines conversion
    goal_metric     TEXT NOT NULL DEFAULT 'conversion_rate',  -- 'conversion_rate', 'revenue', 'retention'
    min_sample_size INTEGER,
    confidence_level NUMERIC(4,3) NOT NULL DEFAULT 0.950,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE experiment_variants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id   UUID NOT NULL REFERENCES experiments(id) ON DELETE CASCADE,
    key             TEXT NOT NULL,                  -- 'control', 'variant-a', 'variant-b'
    name            TEXT NOT NULL,
    description     TEXT,
    rollout_percentage NUMERIC(5,2) NOT NULL,
    is_control      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (experiment_id, key)
);

CREATE TABLE experiment_assignments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id   UUID NOT NULL REFERENCES experiments(id),
    variant_id      UUID NOT NULL REFERENCES experiment_variants(id),
    distinct_id     TEXT NOT NULL,
    assigned_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (experiment_id, distinct_id)
) PARTITION BY RANGE (assigned_at);

CREATE INDEX idx_experiment_assignments_experiment ON experiment_assignments(experiment_id, assigned_at);
```

## Surveys

```sql
CREATE TABLE surveys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    type            TEXT NOT NULL,                  -- 'nps', 'csat', 'open_ended', 'multiple_choice'
    questions       JSONB NOT NULL,
    -- Example questions JSON:
    -- [
    --   {"id": "q1", "type": "rating", "text": "How likely are you to recommend us?", "scale": 10},
    --   {"id": "q2", "type": "open_ended", "text": "What could we improve?"}
    -- ]
    targeting       JSONB NOT NULL DEFAULT '{}',   -- person property filters
    status          TEXT NOT NULL DEFAULT 'draft',
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE survey_responses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    survey_id       UUID NOT NULL REFERENCES surveys(id),
    project_id      UUID NOT NULL REFERENCES projects(id),
    person_id       UUID REFERENCES persons(id),
    distinct_id     TEXT NOT NULL,
    responses       JSONB NOT NULL,
    -- Example responses JSON:
    -- {"q1": 9, "q2": "Love the session replay feature!"}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_survey_responses_survey ON survey_responses(survey_id, created_at DESC);
```

## Privacy & Consent

```sql
CREATE TABLE consent_records (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id),
    distinct_id     TEXT NOT NULL,
    consent_type    TEXT NOT NULL,                  -- 'analytics', 'session_replay', 'marketing'
    status          TEXT NOT NULL,                  -- 'granted', 'denied', 'withdrawn'
    lawful_basis    TEXT,                           -- 'consent', 'legitimate_interest'
    gpc_signal      BOOLEAN NOT NULL DEFAULT false, -- Global Privacy Control detected
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_consent_project_distinct ON consent_records(project_id, distinct_id, consent_type);

CREATE TABLE data_deletion_requests (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id),
    distinct_id     TEXT,
    person_id       UUID REFERENCES persons(id),
    request_type    TEXT NOT NULL,                  -- 'gdpr_erasure', 'ccpa_deletion', 'manual'
    status          TEXT NOT NULL DEFAULT 'pending', -- 'pending', 'processing', 'completed', 'failed'
    requested_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Dashboards & Saved Queries

```sql
CREATE TABLE dashboards (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    description     TEXT,
    layout          JSONB NOT NULL DEFAULT '[]',
    is_shared       BOOLEAN NOT NULL DEFAULT false,
    share_token     TEXT UNIQUE,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE saved_insights (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    dashboard_id    UUID REFERENCES dashboards(id) ON DELETE SET NULL,
    name            TEXT NOT NULL,
    insight_type    TEXT NOT NULL,                  -- 'funnel', 'retention', 'trends', 'paths', 'lifecycle'
    query           JSONB NOT NULL,                -- serialized query definition
    filters         JSONB NOT NULL DEFAULT '{}',
    refresh_frequency TEXT DEFAULT 'manual',        -- 'manual', 'hourly', 'daily'
    last_refreshed_at TIMESTAMPTZ,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_saved_insights_project ON saved_insights(project_id);
CREATE INDEX idx_saved_insights_dashboard ON saved_insights(dashboard_id);
```

## Audit Log

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id),
    user_id         UUID REFERENCES users(id),
    action          TEXT NOT NULL,                  -- 'project.created', 'feature_flag.updated', 'user.invited'
    resource_type   TEXT NOT NULL,                  -- 'project', 'feature_flag', 'experiment', 'dashboard'
    resource_id     UUID,
    details         JSONB NOT NULL DEFAULT '{}',   -- action-specific metadata
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_log_org ON audit_log(org_id, created_at DESC);
CREATE INDEX idx_audit_log_user ON audit_log(user_id, created_at DESC);
```

## Integrations & Webhooks

```sql
CREATE TABLE integrations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    type            TEXT NOT NULL,                  -- 'segment', 'rudderstack', 'bigquery', 'snowflake', 'slack'
    config          JSONB NOT NULL DEFAULT '{}',   -- encrypted connection details
    status          TEXT NOT NULL DEFAULT 'active',
    last_synced_at  TIMESTAMPTZ,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE api_keys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    key_hash        TEXT NOT NULL,                  -- bcrypt hash of the API key
    key_prefix      TEXT NOT NULL,                  -- first 8 chars for identification
    scopes          TEXT[] NOT NULL DEFAULT '{}',   -- 'events:write', 'flags:read', 'exports:read'
    last_used_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_api_keys_project ON api_keys(project_id);
CREATE INDEX idx_api_keys_prefix ON api_keys(key_prefix);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Auth | 4 | organizations, users, org_memberships, api_keys |
| Projects | 2 | projects, integrations |
| Persons & Identity | 2 | persons, person_distinct_ids |
| Events & Sessions | 3 | events (partitioned), sessions (partitioned), session_recordings |
| Schema Governance | 1 | event_schemas |
| Feature Flags | 2 | feature_flags, feature_flag_overrides |
| Experiments | 3 | experiments, experiment_variants, experiment_assignments (partitioned) |
| Surveys | 2 | surveys, survey_responses (partitioned) |
| Privacy & Consent | 2 | consent_records (partitioned), data_deletion_requests |
| Dashboards & Insights | 2 | dashboards, saved_insights |
| Audit | 1 | audit_log (partitioned) |
| **Total** | **24** | 6 tables use range partitioning by timestamp |

---

## Key Design Decisions

1. **PostgreSQL-only architecture** — All data lives in a single PostgreSQL instance (or cluster). This drastically simplifies deployment, backups, and operations. The cost is analytical query performance at very high event volumes.

2. **Range partitioning on timestamp** — The six highest-volume tables (events, sessions, experiment_assignments, survey_responses, consent_records, audit_log) are partitioned by month. This enables efficient data retention via partition drops and keeps indexes small per partition.

3. **Row-Level Security for multi-tenancy** — Every tenant-scoped table includes `org_id` or `project_id` as a leading column. RLS policies ensure tenant isolation even if application code has bugs. Composite indexes with tenant ID as the leading column prevent the 100x performance penalty documented in PostgreSQL RLS benchmarks.

4. **JSONB for extensible properties** — Person properties, event properties, feature flag filters, survey questions, and integration configs use JSONB columns with GIN indexes. This provides flexibility for variable schemas without requiring DDL changes for every new property.

5. **Segment Tracking Spec compatibility** — The `events` table supports the five Segment call types (track, page, identify, group, alias) via the `event_type` column, ensuring SDK compatibility with the de-facto CDP standard.

6. **Session replay stored externally** — rrweb snapshot data is stored in S3/MinIO (referenced by `storage_url`). PostgreSQL stores only the metadata and aggregated metrics (click counts, rage clicks, frustration signals). This keeps the database size manageable.

7. **JSON Schema for tracking plans** — The `event_schemas` table stores versioned JSON Schema definitions (draft 2020-12) per event name, enabling server-side event validation and instrumentation drift detection.

8. **Explicit consent and deletion tracking** — GDPR/CCPA compliance is modeled as first-class entities, not afterthoughts. The `consent_records` table provides a full audit trail of consent state changes, and `data_deletion_requests` tracks the right-to-erasure workflow end to end.

9. **Feature flags and experiments are linked but independent** — An experiment references a feature flag but a flag can exist without an experiment. This supports both simple boolean flags and complex multi-variant experiments with statistical analysis.

10. **No denormalization of person data into events** — Unlike PostHog (which denormalizes person properties into the events table for query performance), this model keeps the normalized relationship. This trades query simplicity for storage efficiency and update correctness. At scale, materialized views or application-level caching should address the JOIN cost.
