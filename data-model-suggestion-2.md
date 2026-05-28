# Data Model Suggestion 2: Hybrid Relational + ClickHouse OLAP

> Project: Product Analytics Platform · Created: 2026-05-11

## Philosophy

This model splits the data layer into two purpose-built databases: **PostgreSQL** for operational state (users, projects, feature flags, experiments, dashboards) and **ClickHouse** for high-volume analytical data (events, sessions, session replays). This is the proven architecture used by PostHog, OpenPanel, and Plausible — the three most successful open-source analytics platforms.

The insight behind this split is that operational data and analytical data have fundamentally different access patterns. Operational data is read-modify-write with low volume and high consistency requirements. Analytical data is append-mostly with extremely high volume and columnar scan requirements. No single database excels at both. PostgreSQL handles ACID transactions, RBAC, and complex business logic; ClickHouse handles sub-second aggregations over billions of events using columnar storage and vectorized execution.

Person data lives in PostgreSQL (source of truth) but is **replicated into ClickHouse** and **denormalized into the events table** to eliminate expensive distributed JOINs — the same strategy PostHog adopted after experiencing memory errors from person-event JOINs at scale. Session replay rrweb data is stored in object storage (S3/MinIO) with metadata indexed in ClickHouse.

**Best for:** Teams building a production-grade analytics platform that must handle 100M+ events/day while maintaining operational correctness for multi-tenant SaaS features.

**Trade-offs:**
- (+) Sub-second analytical queries over billions of events via ClickHouse columnar storage
- (+) Proven architecture: PostHog, OpenPanel, and Plausible all use this pattern
- (+) Each database is used for what it does best — no compromises
- (+) ClickHouse TTL and tiered storage automate data retention and cost management
- (+) Materialized views provide pre-aggregated rollups for dashboards
- (-) Two databases to deploy, monitor, back up, and upgrade
- (-) Data replication from PostgreSQL to ClickHouse adds complexity and potential consistency lag
- (-) ClickHouse does not support UPDATE/DELETE efficiently — event corrections require rewriting partitions
- (-) Operational overhead is significantly higher than a PostgreSQL-only approach
- (-) Developers need expertise in both PostgreSQL and ClickHouse SQL dialects

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| GDPR (EU 2016/679) | Consent records in PostgreSQL; ClickHouse TTL automates retention; deletion requires partition rewrites |
| CCPA / CPRA | GPC signal handling in consent_records; data mapping via PostgreSQL schema |
| ISO/IEC 27001 | Audit log in ClickHouse (immutable append-only); RLS in PostgreSQL for operational isolation |
| OpenTelemetry Semantic Conventions | ClickHouse event properties follow OTel attribute naming; GenAI conventions for LLM analytics |
| Segment Tracking Spec | Event ingestion API accepts Track/Page/Identify/Group/Alias; mapped to ClickHouse events table |
| JSON Schema (draft 2020-12) | Tracking plan schemas stored in PostgreSQL; validated at ingestion before ClickHouse write |
| ClickHouse Best Practices | MergeTree family engines; ORDER BY cardinality optimization; Map columns for flexible properties; materialized columns for hot paths |
| Snowplow Event Model | Self-describing event pattern with schema-validated properties echoes Snowplow's Iglu approach |
| MCP (Model Context Protocol) | MCP server reads from ClickHouse for conversational analytics via AI assistants |

---

## PostgreSQL — Operational Database

### Organization & Auth

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan            TEXT NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT NOT NULL UNIQUE,
    password_hash   TEXT,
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
    role            TEXT NOT NULL DEFAULT 'member',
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
```

### Persons (Source of Truth)

```sql
CREATE TABLE persons (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    properties      JSONB NOT NULL DEFAULT '{}',
    is_identified   BOOLEAN NOT NULL DEFAULT false,
    version         INTEGER NOT NULL DEFAULT 0,     -- incremented on every update; used by ClickHouse ReplacingMergeTree
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE person_distinct_ids (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    person_id       UUID NOT NULL REFERENCES persons(id) ON DELETE CASCADE,
    distinct_id     TEXT NOT NULL,
    version         INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, distinct_id)
);

CREATE INDEX idx_persons_project ON persons(project_id);
CREATE INDEX idx_persons_properties ON persons USING GIN (properties);
```

### Feature Flags

```sql
CREATE TABLE feature_flags (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    key             TEXT NOT NULL,
    name            TEXT NOT NULL,
    description     TEXT,
    active          BOOLEAN NOT NULL DEFAULT false,
    rollout_percentage NUMERIC(5,2) DEFAULT 0,
    filters         JSONB NOT NULL DEFAULT '{}',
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
```

### Experiments

```sql
CREATE TABLE experiments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    feature_flag_id UUID REFERENCES feature_flags(id),
    name            TEXT NOT NULL,
    description     TEXT,
    hypothesis      TEXT,
    status          TEXT NOT NULL DEFAULT 'draft',
    start_date      TIMESTAMPTZ,
    end_date        TIMESTAMPTZ,
    goal_event      TEXT NOT NULL,
    goal_metric     TEXT NOT NULL DEFAULT 'conversion_rate',
    min_sample_size INTEGER,
    confidence_level NUMERIC(4,3) NOT NULL DEFAULT 0.950,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE experiment_variants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id   UUID NOT NULL REFERENCES experiments(id) ON DELETE CASCADE,
    key             TEXT NOT NULL,
    name            TEXT NOT NULL,
    rollout_percentage NUMERIC(5,2) NOT NULL,
    is_control      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (experiment_id, key)
);
```

### Surveys, Dashboards, Event Schemas, API Keys, Integrations

```sql
CREATE TABLE surveys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    type            TEXT NOT NULL,
    questions       JSONB NOT NULL,
    targeting       JSONB NOT NULL DEFAULT '{}',
    status          TEXT NOT NULL DEFAULT 'draft',
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE event_schemas (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    event_name      TEXT NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    schema          JSONB NOT NULL,
    description     TEXT,
    status          TEXT NOT NULL DEFAULT 'active',
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, event_name, version)
);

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
    insight_type    TEXT NOT NULL,
    query           JSONB NOT NULL,
    filters         JSONB NOT NULL DEFAULT '{}',
    refresh_frequency TEXT DEFAULT 'manual',
    last_refreshed_at TIMESTAMPTZ,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE integrations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    type            TEXT NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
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
    key_hash        TEXT NOT NULL,
    key_prefix      TEXT NOT NULL,
    scopes          TEXT[] NOT NULL DEFAULT '{}',
    last_used_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE consent_records (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id),
    distinct_id     TEXT NOT NULL,
    consent_type    TEXT NOT NULL,
    status          TEXT NOT NULL,
    lawful_basis    TEXT,
    gpc_signal      BOOLEAN NOT NULL DEFAULT false,
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE data_deletion_requests (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id),
    distinct_id     TEXT,
    person_id       UUID REFERENCES persons(id),
    request_type    TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending',
    requested_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## ClickHouse — Analytical Database

### Events (Core Analytical Table)

```sql
-- Main events table: denormalized wide table following ClickHouse best practices.
-- Person properties are denormalized into this table to avoid JOINs (PostHog pattern).
-- Properties use Map(String, String) for flexible schema with materialized columns for hot paths.

CREATE TABLE events (
    uuid            UUID,
    project_id      UUID,
    distinct_id     String,
    person_id       Nullable(UUID),

    -- Event identification
    event_type      LowCardinality(String),        -- 'track', 'page', 'identify', 'group', 'alias'
    event_name      LowCardinality(String),        -- '$pageview', 'signup_completed', 'button_clicked'

    -- Timestamps
    timestamp       DateTime64(3, 'UTC'),
    received_at     DateTime64(3, 'UTC'),

    -- Flexible properties (schema-agnostic)
    properties      Map(String, String),
    -- Example: {'$current_url': 'https://app.example.com/dashboard', '$browser': 'Chrome',
    --           'button_id': 'cta-signup', 'plan_selected': 'pro'}

    -- Materialized columns extracted from properties for fast filtering
    -- These are computed at INSERT time and stored as regular columns
    current_url     String MATERIALIZED properties['$current_url'],
    browser         LowCardinality(String) MATERIALIZED properties['$browser'],
    os              LowCardinality(String) MATERIALIZED properties['$os'],
    device_type     LowCardinality(String) MATERIALIZED properties['$device_type'],
    referrer        String MATERIALIZED properties['$referrer'],

    -- Denormalized person properties (replicated from PostgreSQL)
    person_properties Map(String, String),

    -- Session linkage
    session_id      Nullable(UUID),

    -- Geo and device context
    country_code    LowCardinality(String),        -- ISO 3166-1 alpha-2
    city            LowCardinality(String),
    ip_address      IPv4,

    -- Ingestion metadata
    created_at      DateTime64(3, 'UTC') DEFAULT now64(3)
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (project_id, toDate(timestamp), event_name, cityHash64(distinct_id))
TTL timestamp + INTERVAL 365 DAY DELETE
SETTINGS index_granularity = 8192;

-- Frequently used query patterns
CREATE INDEX idx_events_distinct_id ON events (distinct_id) TYPE bloom_filter GRANULARITY 3;
CREATE INDEX idx_events_person_id ON events (person_id) TYPE bloom_filter GRANULARITY 3;
CREATE INDEX idx_events_session_id ON events (session_id) TYPE bloom_filter GRANULARITY 3;
```

### Persons Replica (Replicated from PostgreSQL)

```sql
-- ReplacingMergeTree collapses duplicate rows by version, keeping the latest.
-- Not sharded — replicated to every node to avoid distributed JOINs.

CREATE TABLE persons (
    id              UUID,
    project_id      UUID,
    properties      Map(String, String),
    is_identified   UInt8,
    version         UInt32,
    created_at      DateTime64(3, 'UTC'),
    updated_at      DateTime64(3, 'UTC')
)
ENGINE = ReplacingMergeTree(version)
ORDER BY (project_id, id);

CREATE TABLE person_distinct_ids (
    project_id      UUID,
    person_id       UUID,
    distinct_id     String,
    version         UInt32,
    created_at      DateTime64(3, 'UTC')
)
ENGINE = ReplacingMergeTree(version)
ORDER BY (project_id, distinct_id);
```

### Sessions

```sql
CREATE TABLE sessions (
    id              UUID,
    project_id      UUID,
    person_id       Nullable(UUID),
    distinct_id     String,
    started_at      DateTime64(3, 'UTC'),
    ended_at        Nullable(DateTime64(3, 'UTC')),
    duration_ms     UInt32,
    event_count     UInt32 DEFAULT 0,
    pageview_count  UInt32 DEFAULT 0,

    -- Entry / exit
    entry_url       String,
    exit_url        String,
    referrer        String,

    -- UTM parameters
    utm_source      LowCardinality(String),
    utm_medium      LowCardinality(String),
    utm_campaign    LowCardinality(String),
    utm_content     String,
    utm_term        String,

    -- Device and geo
    country_code    LowCardinality(String),
    browser         LowCardinality(String),
    os              LowCardinality(String),
    device_type     LowCardinality(String),

    -- Engagement flags
    is_bounce       UInt8 DEFAULT 0,

    created_at      DateTime64(3, 'UTC') DEFAULT now64(3)
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(started_at)
ORDER BY (project_id, toDate(started_at), cityHash64(distinct_id))
TTL started_at + INTERVAL 365 DAY DELETE
SETTINGS index_granularity = 8192;
```

### Session Replay Metadata

```sql
-- rrweb snapshot blobs stored in S3/MinIO.
-- This table stores searchable metadata and aggregated interaction metrics.

CREATE TABLE session_recordings (
    id              UUID,
    project_id      UUID,
    session_id      UUID,
    person_id       Nullable(UUID),
    distinct_id     String,

    started_at      DateTime64(3, 'UTC'),
    ended_at        Nullable(DateTime64(3, 'UTC')),
    duration_ms     UInt32,

    -- Interaction metrics for search and filtering
    event_count     UInt32 DEFAULT 0,
    page_count      UInt16 DEFAULT 0,
    click_count     UInt32 DEFAULT 0,
    rage_click_count UInt16 DEFAULT 0,
    dead_click_count UInt16 DEFAULT 0,
    error_count     UInt16 DEFAULT 0,
    has_frustration_signals UInt8 DEFAULT 0,

    -- Storage reference
    storage_url     String,                        -- S3 path to rrweb snapshot blob
    storage_size_bytes UInt64,

    -- Privacy
    privacy_level   LowCardinality(String) DEFAULT 'mask_all_text',

    -- AI-generated summary
    ai_summary      Nullable(String),

    -- Entry page for filtering
    entry_url       String,

    created_at      DateTime64(3, 'UTC') DEFAULT now64(3)
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(started_at)
ORDER BY (project_id, toDate(started_at), session_id)
TTL started_at + INTERVAL 90 DAY DELETE
SETTINGS index_granularity = 8192;

CREATE INDEX idx_recordings_person ON session_recordings (person_id) TYPE bloom_filter GRANULARITY 3;
```

### Experiment Assignments & Results

```sql
CREATE TABLE experiment_assignments (
    experiment_id   UUID,
    variant_key     LowCardinality(String),
    distinct_id     String,
    project_id      UUID,
    assigned_at     DateTime64(3, 'UTC')
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(assigned_at)
ORDER BY (project_id, experiment_id, cityHash64(distinct_id))
SETTINGS index_granularity = 8192;
```

### Survey Responses

```sql
CREATE TABLE survey_responses (
    id              UUID,
    survey_id       UUID,
    project_id      UUID,
    person_id       Nullable(UUID),
    distinct_id     String,
    responses       Map(String, String),           -- question_id -> response_value
    created_at      DateTime64(3, 'UTC') DEFAULT now64(3)
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(created_at)
ORDER BY (project_id, survey_id, created_at)
SETTINGS index_granularity = 8192;
```

### LLM Analytics (GenAI Semantic Conventions Aligned)

```sql
-- Aligned with OpenTelemetry GenAI Semantic Conventions
-- Tracks token usage, model performance, and conversation quality for AI product teams.

CREATE TABLE llm_events (
    uuid            UUID,
    project_id      UUID,
    distinct_id     String,
    person_id       Nullable(UUID),
    session_id      Nullable(UUID),

    -- GenAI Semantic Convention attributes
    gen_ai_system       LowCardinality(String),    -- 'openai', 'anthropic', 'google'
    gen_ai_request_model LowCardinality(String),   -- 'gpt-4o', 'claude-sonnet-4-20250514', 'gemini-2.0-flash'
    gen_ai_response_model LowCardinality(String),
    gen_ai_operation_name LowCardinality(String),  -- 'chat', 'completion', 'embedding'

    -- Token metrics
    gen_ai_usage_input_tokens  UInt32,
    gen_ai_usage_output_tokens UInt32,
    gen_ai_usage_total_tokens  UInt32,

    -- Performance
    duration_ms     UInt32,
    ttft_ms         Nullable(UInt32),              -- time to first token

    -- Cost (computed from model pricing)
    estimated_cost_usd Float64,

    -- Quality signals
    temperature     Nullable(Float32),
    max_tokens      Nullable(UInt32),
    stop_reason     LowCardinality(String),        -- 'end_turn', 'max_tokens', 'stop_sequence'

    -- Conversation context
    conversation_id Nullable(String),
    message_count   Nullable(UInt16),

    -- Custom properties
    properties      Map(String, String),

    timestamp       DateTime64(3, 'UTC'),
    created_at      DateTime64(3, 'UTC') DEFAULT now64(3)
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (project_id, gen_ai_system, gen_ai_request_model, toDate(timestamp))
TTL timestamp + INTERVAL 365 DAY DELETE
SETTINGS index_granularity = 8192;
```

### Materialized Views for Dashboards

```sql
-- Pre-aggregated daily event counts per project and event name.
-- Dramatically speeds up trend charts that would otherwise scan billions of raw events.

CREATE MATERIALIZED VIEW events_daily_mv
TO events_daily
AS SELECT
    project_id,
    event_name,
    toDate(timestamp) AS date,
    count() AS event_count,
    uniqExact(distinct_id) AS unique_users,
    uniqExact(session_id) AS unique_sessions
FROM events
GROUP BY project_id, event_name, date;

CREATE TABLE events_daily (
    project_id      UUID,
    event_name      LowCardinality(String),
    date            Date,
    event_count     AggregateFunction(count, UInt64),
    unique_users    AggregateFunction(uniqExact, String),
    unique_sessions AggregateFunction(uniqExact, Nullable(UUID))
)
ENGINE = AggregatingMergeTree()
PARTITION BY toYYYYMM(date)
ORDER BY (project_id, event_name, date);

-- Pre-aggregated daily LLM cost and token usage per project and model.
CREATE MATERIALIZED VIEW llm_daily_mv
TO llm_daily
AS SELECT
    project_id,
    gen_ai_system,
    gen_ai_request_model,
    toDate(timestamp) AS date,
    count() AS request_count,
    sum(gen_ai_usage_input_tokens) AS total_input_tokens,
    sum(gen_ai_usage_output_tokens) AS total_output_tokens,
    sum(estimated_cost_usd) AS total_cost_usd,
    avg(duration_ms) AS avg_duration_ms,
    avg(ttft_ms) AS avg_ttft_ms
FROM llm_events
GROUP BY project_id, gen_ai_system, gen_ai_request_model, date;

CREATE TABLE llm_daily (
    project_id      UUID,
    gen_ai_system   LowCardinality(String),
    gen_ai_request_model LowCardinality(String),
    date            Date,
    request_count   UInt64,
    total_input_tokens UInt64,
    total_output_tokens UInt64,
    total_cost_usd  Float64,
    avg_duration_ms Float64,
    avg_ttft_ms     Nullable(Float64)
)
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(date)
ORDER BY (project_id, gen_ai_system, gen_ai_request_model, date);
```

### Audit Log (Immutable)

```sql
CREATE TABLE audit_log (
    id              UUID,
    org_id          UUID,
    user_id         Nullable(UUID),
    action          LowCardinality(String),
    resource_type   LowCardinality(String),
    resource_id     Nullable(UUID),
    details         String,                        -- JSON string
    ip_address      Nullable(IPv4),
    user_agent      String,
    created_at      DateTime64(3, 'UTC') DEFAULT now64(3)
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(created_at)
ORDER BY (org_id, created_at)
TTL created_at + INTERVAL 730 DAY DELETE           -- 2 year retention for audit
SETTINGS index_granularity = 8192;
```

---

## Data Flow Architecture

```
SDK / API  ──▶  Ingestion Service  ──▶  ClickHouse (events, sessions, llm_events)
                     │
                     ├──▶  PostgreSQL (persons, identify calls, flag evaluations)
                     │
                     └──▶  S3/MinIO (rrweb replay snapshots)

PostgreSQL  ──▶  Replication Worker  ──▶  ClickHouse (persons, person_distinct_ids)
                 (CDC / periodic sync)
```

### Example Query: Funnel Analysis

```sql
-- Two-step funnel: $pageview → signup_completed, last 30 days, by country
SELECT
    country_code,
    count(DISTINCT step1_user) AS step1_users,
    count(DISTINCT step2_user) AS step2_users,
    round(count(DISTINCT step2_user) / count(DISTINCT step1_user) * 100, 2) AS conversion_rate
FROM (
    SELECT
        e1.distinct_id AS step1_user,
        e2.distinct_id AS step2_user,
        e1.country_code
    FROM events e1
    LEFT JOIN events e2 ON e1.project_id = e2.project_id
        AND e1.distinct_id = e2.distinct_id
        AND e2.event_name = 'signup_completed'
        AND e2.timestamp > e1.timestamp
        AND e2.timestamp < e1.timestamp + INTERVAL 7 DAY
    WHERE e1.project_id = '...'
        AND e1.event_name = '$pageview'
        AND e1.timestamp >= now() - INTERVAL 30 DAY
)
GROUP BY country_code
ORDER BY step1_users DESC;
```

### Example Query: Retention Cohort

```sql
-- Weekly retention for users who signed up in the last 8 weeks
WITH cohorts AS (
    SELECT
        distinct_id,
        toMonday(min(timestamp)) AS cohort_week
    FROM events
    WHERE project_id = '...'
        AND event_name = 'signup_completed'
        AND timestamp >= now() - INTERVAL 8 WEEK
    GROUP BY distinct_id
)
SELECT
    c.cohort_week,
    count(DISTINCT c.distinct_id) AS cohort_size,
    count(DISTINCT IF(toMonday(e.timestamp) = c.cohort_week + INTERVAL 1 WEEK, e.distinct_id, NULL)) AS week_1,
    count(DISTINCT IF(toMonday(e.timestamp) = c.cohort_week + INTERVAL 2 WEEK, e.distinct_id, NULL)) AS week_2,
    count(DISTINCT IF(toMonday(e.timestamp) = c.cohort_week + INTERVAL 3 WEEK, e.distinct_id, NULL)) AS week_3,
    count(DISTINCT IF(toMonday(e.timestamp) = c.cohort_week + INTERVAL 4 WEEK, e.distinct_id, NULL)) AS week_4
FROM cohorts c
LEFT JOIN events e ON c.distinct_id = e.distinct_id
    AND e.project_id = '...'
    AND e.timestamp >= c.cohort_week
GROUP BY c.cohort_week
ORDER BY c.cohort_week;
```

---

## Table Count Summary

| Category | Database | Tables | Notes |
|----------|----------|--------|-------|
| Organization & Auth | PostgreSQL | 4 | organizations, users, org_memberships, api_keys |
| Projects & Integrations | PostgreSQL | 3 | projects, integrations, event_schemas |
| Persons (Source of Truth) | PostgreSQL | 2 | persons, person_distinct_ids |
| Feature Flags | PostgreSQL | 2 | feature_flags, feature_flag_overrides |
| Experiments (Config) | PostgreSQL | 2 | experiments, experiment_variants |
| Surveys (Config) | PostgreSQL | 1 | surveys |
| Privacy & Consent | PostgreSQL | 2 | consent_records, data_deletion_requests |
| Dashboards & Insights | PostgreSQL | 2 | dashboards, saved_insights |
| **PostgreSQL Total** | | **18** | |
| Events (Analytical) | ClickHouse | 1 | events (partitioned, TTL) |
| Sessions | ClickHouse | 1 | sessions (partitioned, TTL) |
| Session Replay Metadata | ClickHouse | 1 | session_recordings (partitioned, TTL) |
| Persons (Replica) | ClickHouse | 2 | persons, person_distinct_ids (ReplacingMergeTree) |
| Experiment Assignments | ClickHouse | 1 | experiment_assignments |
| Survey Responses | ClickHouse | 1 | survey_responses |
| LLM Analytics | ClickHouse | 1 | llm_events |
| Materialized Views | ClickHouse | 2 | events_daily, llm_daily (+ MV definitions) |
| Audit Log | ClickHouse | 1 | audit_log |
| **ClickHouse Total** | | **11** | |
| **Grand Total** | | **29** | 18 PostgreSQL + 11 ClickHouse |

---

## Key Design Decisions

1. **Two-database split** — PostgreSQL handles ACID operational data; ClickHouse handles append-only analytical data. This mirrors PostHog's production architecture, which processes billions of events for tens of thousands of customers.

2. **Person denormalization into events** — Person properties are copied into the ClickHouse events table at ingestion time. This eliminates the person-event JOIN that caused memory errors at scale in PostHog's early architecture. The trade-off is stale person properties on historical events (acceptable for most analytics queries).

3. **Map(String, String) for event properties** — ClickHouse Map columns provide schema-agnostic flexibility. Frequently queried properties are extracted into materialized columns at INSERT time, giving near-native column performance for hot paths while keeping the flexibility to query any arbitrary property.

4. **MergeTree with monthly partitions** — All ClickHouse tables use MergeTree family engines with monthly partitioning. TTL policies automate data retention (365 days for events, 90 days for replays, 730 days for audit logs). Partition drops are instantaneous.

5. **ORDER BY cardinality optimization** — ClickHouse ORDER BY keys are arranged in ascending cardinality order (project_id → date → event_name → distinct_id hash), following ClickHouse best practices for granule skipping efficiency.

6. **ReplacingMergeTree for person replicas** — Person data replicated from PostgreSQL uses ReplacingMergeTree with a version column. ClickHouse deduplicates rows during background merges, keeping only the latest version. Queries use FINAL or explicit deduplication to get consistent results.

7. **LLM analytics aligned with OpenTelemetry GenAI conventions** — The `llm_events` table follows OTel GenAI semantic convention attribute naming (`gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`), enabling cross-tool compatibility for AI product teams already using OTel.

8. **Materialized views for dashboard performance** — Pre-aggregated daily rollups (events_daily, llm_daily) use AggregatingMergeTree and SummingMergeTree engines. Dashboard trend charts query these rollups instead of scanning billions of raw events.

9. **Session replay blobs in object storage** — rrweb snapshot data is stored in S3/MinIO (referenced by `storage_url` in ClickHouse). Only searchable metadata (duration, click counts, frustration signals) is indexed in ClickHouse. This keeps ClickHouse storage efficient while supporting replay search and filtering.

10. **No Kafka in the minimal deployment** — Unlike PostHog (which requires Kafka + ClickHouse), this schema is designed to work with a direct HTTP ingestion → ClickHouse batch insert pipeline for self-hosted deployments. Kafka can be added as an optional scaling layer for high-volume deployments, reducing operational complexity for the target "simple self-hosting" value proposition.
