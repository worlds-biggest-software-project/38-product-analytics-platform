# Data Model Suggestion 4: Schema-Agnostic Wide Table with Materialized Views

> Project: Product Analytics Platform · Created: 2026-05-11

## Philosophy

This model pushes ClickHouse to its architectural extreme: a **single sparse wide table** stores all event data — user interactions, session replays, feature flag evaluations, experiment assignments, survey responses, and LLM calls — in one unified structure. The table uses `Map(String, String)` columns for all variable properties, with ClickHouse **materialized columns** and **materialized views** transforming raw events into query-optimized shapes at INSERT time.

This is the approach documented by ClickHouse Inc. in their official "Building Product Analytics" guide and used in production at Sumsub for schema-agnostic product analytics. The core insight is that ClickHouse's columnar storage engine only reads columns accessed by a query, so a table with 50+ columns costs nothing extra if a query only touches 5 of them. Combined with Map columns for dynamic properties and materialized columns for hot paths, this creates a system that is both maximally flexible (no schema migrations for new event types) and maximally performant (materialized columns have native column performance).

PostgreSQL is used only for authentication, project configuration, and feature flag evaluation — the absolute minimum operational state that requires ACID transactions. Everything else lives in ClickHouse.

**Best for:** Teams who want the simplest possible data architecture with the fewest moving parts, are comfortable with ClickHouse as the primary database, and prioritize rapid iteration on event schemas without migrations.

**Trade-offs:**
- (+) Single analytical table: no table proliferation, no inter-table JOINs, simplest possible query model
- (+) Zero-migration schema evolution: new event types and properties require no DDL changes
- (+) Materialized columns provide native column performance for hot paths without schema changes
- (+) Materialized views create pre-aggregated rollups automatically at INSERT time
- (+) Minimal operational complexity: one ClickHouse instance + one small PostgreSQL instance
- (+) ClickHouse's columnar storage means unused columns have zero query cost
- (-) Map column access is 2-5x slower than native columns — only mitigated by materialization
- (-) No referential integrity: ClickHouse has no foreign keys or constraints
- (-) UPDATE/DELETE are expensive: corrections require compensating events or partition rewrites
- (-) Single-table design makes access control harder — no table-level permissions per data type
- (-) All events share one ORDER BY key, which may not be optimal for every query pattern
- (-) Debugging is harder when all data types are in one table

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| GDPR (EU 2016/679) | TTL-based retention per event category; consent events tracked in the same table; deletion via partition rewrite |
| CCPA / CPRA | GPC signal stored as event property; data mapping via category column |
| OpenTelemetry Semantic Conventions | Property keys follow OTel attribute naming; GenAI conventions for LLM events |
| Segment Tracking Spec | Event categories map to Segment call types (track, page, identify, group) |
| ClickHouse Schema-Agnostic Pattern | Follows the Sumsub/ClickHouse Inc. recommended pattern for product analytics |
| JSON Schema (draft 2020-12) | Tracking plan schemas validated at ingestion before ClickHouse write |
| MCP (Model Context Protocol) | Single-table design simplifies MCP server queries — no JOINs needed |

---

## ClickHouse — The Universal Event Table

```sql
-- =============================================================================
-- THE SINGLE TABLE: All product analytics data lives here.
-- =============================================================================
--
-- Design principles:
-- 1. Every row is an event (user interaction, system event, or config change)
-- 2. Common fields are explicit columns with appropriate types
-- 3. Variable fields use Map(String, String) with materialized columns for hot paths
-- 4. LowCardinality for any column with <10K distinct values
-- 5. Nullable only when genuinely optional (not as a default)

CREATE TABLE events (
    -- =========================================================================
    -- Identity
    -- =========================================================================
    event_id        UUID DEFAULT generateUUIDv4(),
    project_id      UUID,

    -- Event classification
    category        LowCardinality(String),        -- 'interaction', 'page', 'identify', 'session',
                                                    -- 'replay', 'flag_eval', 'experiment', 'survey',
                                                    -- 'llm', 'consent', 'error', 'system'
    event_name      LowCardinality(String),        -- '$pageview', 'button_clicked', 'flag_evaluated',
                                                    -- 'experiment_assigned', 'survey_responded',
                                                    -- 'llm_completion', 'consent_granted'

    -- =========================================================================
    -- Actor / Subject
    -- =========================================================================
    distinct_id     String DEFAULT '',
    person_id       Nullable(UUID),
    session_id      Nullable(UUID),

    -- =========================================================================
    -- Timestamps
    -- =========================================================================
    timestamp       DateTime64(3, 'UTC'),
    received_at     DateTime64(3, 'UTC') DEFAULT now64(3),

    -- =========================================================================
    -- Web / Device Context (populated for interaction and page events)
    -- =========================================================================
    url             String DEFAULT '',
    referrer        String DEFAULT '',
    title           String DEFAULT '',
    browser         LowCardinality(String) DEFAULT '',
    browser_version String DEFAULT '',
    os              LowCardinality(String) DEFAULT '',
    device_type     LowCardinality(String) DEFAULT '',   -- 'Desktop', 'Mobile', 'Tablet'
    screen_width    UInt16 DEFAULT 0,
    screen_height   UInt16 DEFAULT 0,

    -- =========================================================================
    -- Geo (enriched at ingestion from IP)
    -- =========================================================================
    country_code    LowCardinality(String) DEFAULT '',   -- ISO 3166-1 alpha-2
    region          LowCardinality(String) DEFAULT '',
    city            LowCardinality(String) DEFAULT '',
    ip_address      Nullable(IPv4),

    -- =========================================================================
    -- UTM Campaign Tracking
    -- =========================================================================
    utm_source      LowCardinality(String) DEFAULT '',
    utm_medium      LowCardinality(String) DEFAULT '',
    utm_campaign    LowCardinality(String) DEFAULT '',
    utm_content     String DEFAULT '',
    utm_term        String DEFAULT '',

    -- =========================================================================
    -- Feature Flags (populated for flag_eval events)
    -- =========================================================================
    flag_key        LowCardinality(String) DEFAULT '',
    flag_value      String DEFAULT '',
    flag_variant    LowCardinality(String) DEFAULT '',

    -- =========================================================================
    -- Experiments (populated for experiment events)
    -- =========================================================================
    experiment_id   Nullable(UUID),
    experiment_variant LowCardinality(String) DEFAULT '',
    is_control      UInt8 DEFAULT 0,

    -- =========================================================================
    -- LLM / GenAI (populated for llm events — OTel GenAI conventions)
    -- =========================================================================
    gen_ai_system       LowCardinality(String) DEFAULT '',     -- 'openai', 'anthropic'
    gen_ai_model        LowCardinality(String) DEFAULT '',     -- 'gpt-4o', 'claude-sonnet-4-20250514'
    gen_ai_operation    LowCardinality(String) DEFAULT '',     -- 'chat', 'completion', 'embedding'
    gen_ai_input_tokens  UInt32 DEFAULT 0,
    gen_ai_output_tokens UInt32 DEFAULT 0,
    gen_ai_duration_ms   UInt32 DEFAULT 0,
    gen_ai_ttft_ms       UInt32 DEFAULT 0,                    -- time to first token
    gen_ai_cost_usd      Float64 DEFAULT 0,
    gen_ai_stop_reason   LowCardinality(String) DEFAULT '',
    gen_ai_conversation_id String DEFAULT '',

    -- =========================================================================
    -- Survey (populated for survey events)
    -- =========================================================================
    survey_id       Nullable(UUID),
    survey_response Map(String, String),           -- question_id -> response_value

    -- =========================================================================
    -- Error Tracking (populated for error events)
    -- =========================================================================
    error_type      LowCardinality(String) DEFAULT '',
    error_message   String DEFAULT '',
    error_stack     String DEFAULT '',

    -- =========================================================================
    -- Session Replay Metadata (populated for replay events)
    -- =========================================================================
    replay_duration_ms   UInt32 DEFAULT 0,
    replay_page_count    UInt16 DEFAULT 0,
    replay_click_count   UInt32 DEFAULT 0,
    replay_rage_clicks   UInt16 DEFAULT 0,
    replay_dead_clicks   UInt16 DEFAULT 0,
    replay_error_count   UInt16 DEFAULT 0,
    replay_storage_url   String DEFAULT '',
    replay_storage_bytes UInt64 DEFAULT 0,
    replay_ai_summary    String DEFAULT '',

    -- =========================================================================
    -- Consent (populated for consent events)
    -- =========================================================================
    consent_type    LowCardinality(String) DEFAULT '',   -- 'analytics', 'replay', 'marketing'
    consent_status  LowCardinality(String) DEFAULT '',   -- 'granted', 'denied', 'withdrawn'
    consent_basis   LowCardinality(String) DEFAULT '',   -- 'consent', 'legitimate_interest'
    gpc_signal      UInt8 DEFAULT 0,

    -- =========================================================================
    -- Flexible Properties (schema-agnostic catch-all)
    -- =========================================================================
    properties      Map(String, String) DEFAULT map(),
    -- Stores any event-specific properties not covered by explicit columns.
    -- Example for a 'button_clicked' event:
    -- {'button_id': 'cta-signup', 'button_text': 'Get Started', 'section': 'hero'}

    person_properties Map(String, String) DEFAULT map(),
    -- Denormalized person properties at ingestion time.
    -- Example: {'email': 'user@example.com', 'plan': 'pro', 'company': 'Acme'}

    -- =========================================================================
    -- Materialized columns extracted from properties Map for hot-path queries
    -- =========================================================================
    -- These are computed at INSERT time and stored as native columns.
    -- Add new materializations as query patterns emerge — no migration needed.
    prop_plan       String MATERIALIZED properties['plan'],
    prop_version    String MATERIALIZED properties['app_version'],
    prop_source     String MATERIALIZED properties['source']
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (project_id, category, toDate(timestamp), event_name, cityHash64(distinct_id))
TTL timestamp + INTERVAL 365 DAY DELETE
SETTINGS index_granularity = 8192;

-- =========================================================================
-- Indexes
-- =========================================================================
CREATE INDEX idx_distinct_id ON events (distinct_id) TYPE bloom_filter GRANULARITY 3;
CREATE INDEX idx_person_id ON events (person_id) TYPE bloom_filter GRANULARITY 3;
CREATE INDEX idx_session_id ON events (session_id) TYPE bloom_filter GRANULARITY 3;
CREATE INDEX idx_experiment_id ON events (experiment_id) TYPE bloom_filter GRANULARITY 3;
CREATE INDEX idx_survey_id ON events (survey_id) TYPE bloom_filter GRANULARITY 3;
CREATE INDEX idx_flag_key ON events (flag_key) TYPE set(1000) GRANULARITY 3;
CREATE INDEX idx_url ON events (url) TYPE tokenbf_v1(10240, 3, 0) GRANULARITY 3;
```

---

## Materialized Views (Pre-Aggregated Rollups)

```sql
-- =========================================================================
-- Daily event metrics for trend charts
-- =========================================================================
CREATE TABLE daily_event_metrics (
    project_id      UUID,
    category        LowCardinality(String),
    event_name      LowCardinality(String),
    date            Date,
    event_count     UInt64,
    unique_users    UInt64,
    unique_sessions UInt64
)
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(date)
ORDER BY (project_id, category, event_name, date);

CREATE MATERIALIZED VIEW daily_event_metrics_mv TO daily_event_metrics AS
SELECT
    project_id,
    category,
    event_name,
    toDate(timestamp) AS date,
    count() AS event_count,
    uniqExact(distinct_id) AS unique_users,
    uniqExact(session_id) AS unique_sessions
FROM events
WHERE category IN ('interaction', 'page')
GROUP BY project_id, category, event_name, date;

-- =========================================================================
-- Daily LLM cost and usage aggregates
-- =========================================================================
CREATE TABLE daily_llm_metrics (
    project_id      UUID,
    gen_ai_system   LowCardinality(String),
    gen_ai_model    LowCardinality(String),
    date            Date,
    request_count   UInt64,
    total_input_tokens UInt64,
    total_output_tokens UInt64,
    total_cost_usd  Float64,
    avg_duration_ms Float64,
    avg_ttft_ms     Float64,
    p95_duration_ms UInt32,
    error_count     UInt64
)
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(date)
ORDER BY (project_id, gen_ai_system, gen_ai_model, date);

CREATE MATERIALIZED VIEW daily_llm_metrics_mv TO daily_llm_metrics AS
SELECT
    project_id,
    gen_ai_system,
    gen_ai_model,
    toDate(timestamp) AS date,
    count() AS request_count,
    sum(gen_ai_input_tokens) AS total_input_tokens,
    sum(gen_ai_output_tokens) AS total_output_tokens,
    sum(gen_ai_cost_usd) AS total_cost_usd,
    avg(gen_ai_duration_ms) AS avg_duration_ms,
    avg(gen_ai_ttft_ms) AS avg_ttft_ms,
    quantile(0.95)(gen_ai_duration_ms) AS p95_duration_ms,
    countIf(error_type != '') AS error_count
FROM events
WHERE category = 'llm'
GROUP BY project_id, gen_ai_system, gen_ai_model, date;

-- =========================================================================
-- Hourly session aggregates for web analytics dashboard
-- =========================================================================
CREATE TABLE hourly_session_metrics (
    project_id      UUID,
    hour            DateTime,
    total_sessions  UInt64,
    unique_users    UInt64,
    total_pageviews UInt64,
    bounce_count    UInt64,
    avg_duration_ms Float64
)
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(hour)
ORDER BY (project_id, hour);

CREATE MATERIALIZED VIEW hourly_session_metrics_mv TO hourly_session_metrics AS
SELECT
    project_id,
    toStartOfHour(timestamp) AS hour,
    uniqExact(session_id) AS total_sessions,
    uniqExact(distinct_id) AS unique_users,
    countIf(event_name = '$pageview') AS total_pageviews,
    0 AS bounce_count,  -- computed separately from session-level data
    0 AS avg_duration_ms
FROM events
WHERE category IN ('interaction', 'page')
GROUP BY project_id, hour;

-- =========================================================================
-- Experiment results aggregate
-- =========================================================================
CREATE TABLE experiment_results (
    project_id      UUID,
    experiment_id   UUID,
    experiment_variant LowCardinality(String),
    date            Date,
    assignments     UInt64,
    conversions     UInt64
)
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(date)
ORDER BY (project_id, experiment_id, experiment_variant, date);

CREATE MATERIALIZED VIEW experiment_results_mv TO experiment_results AS
SELECT
    project_id,
    experiment_id,
    experiment_variant,
    toDate(timestamp) AS date,
    countIf(event_name = 'experiment_assigned') AS assignments,
    0 AS conversions  -- conversions joined at query time against goal_event
FROM events
WHERE category = 'experiment'
    AND experiment_id IS NOT NULL
GROUP BY project_id, experiment_id, experiment_variant, date;

-- =========================================================================
-- Feature flag evaluation summary
-- =========================================================================
CREATE TABLE flag_eval_daily (
    project_id      UUID,
    flag_key        LowCardinality(String),
    flag_value      String,
    date            Date,
    eval_count      UInt64,
    unique_users    UInt64
)
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(date)
ORDER BY (project_id, flag_key, flag_value, date);

CREATE MATERIALIZED VIEW flag_eval_daily_mv TO flag_eval_daily AS
SELECT
    project_id,
    flag_key,
    flag_value,
    toDate(timestamp) AS date,
    count() AS eval_count,
    uniqExact(distinct_id) AS unique_users
FROM events
WHERE category = 'flag_eval'
GROUP BY project_id, flag_key, flag_value, date;
```

---

## PostgreSQL — Minimal Operational Store

```sql
-- Only tables that REQUIRE ACID transactions live in PostgreSQL.
-- Everything else is in ClickHouse.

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
    email_verified  BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE org_memberships (
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            TEXT NOT NULL DEFAULT 'member',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (org_id, user_id)
);

CREATE TABLE projects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    api_key         TEXT NOT NULL UNIQUE DEFAULT encode(gen_random_bytes(32), 'hex'),
    timezone        TEXT NOT NULL DEFAULT 'UTC',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, slug)
);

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

CREATE TABLE experiments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    feature_flag_id UUID REFERENCES feature_flags(id),
    name            TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'draft',
    goal_event      TEXT NOT NULL,
    goal_metric     TEXT NOT NULL DEFAULT 'conversion_rate',
    confidence_level NUMERIC(4,3) NOT NULL DEFAULT 0.950,
    variants        JSONB NOT NULL DEFAULT '[]',
    -- Example variants JSON:
    -- [
    --   {"key": "control", "name": "Control", "rollout_percentage": 50, "is_control": true},
    --   {"key": "variant-a", "name": "New Checkout", "rollout_percentage": 50, "is_control": false}
    -- ]
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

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
    status          TEXT NOT NULL DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, event_name, version)
);

CREATE TABLE dashboards (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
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
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE integrations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    type            TEXT NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    status          TEXT NOT NULL DEFAULT 'active',
    last_synced_at  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Query Examples

### Funnel Analysis (Single Table, No JOINs)

```sql
-- Two-step funnel: $pageview on /pricing → signup_completed, last 30 days
SELECT
    country_code,
    count(DISTINCT step1_user) AS saw_pricing,
    count(DISTINCT step2_user) AS signed_up,
    round(count(DISTINCT step2_user) / count(DISTINCT step1_user) * 100, 2) AS conversion_pct
FROM (
    SELECT
        e1.distinct_id AS step1_user,
        e2.distinct_id AS step2_user,
        e1.country_code
    FROM events e1
    LEFT JOIN events e2 ON e1.project_id = e2.project_id
        AND e1.distinct_id = e2.distinct_id
        AND e2.category = 'interaction'
        AND e2.event_name = 'signup_completed'
        AND e2.timestamp > e1.timestamp
        AND e2.timestamp < e1.timestamp + INTERVAL 7 DAY
    WHERE e1.project_id = '...'
        AND e1.category = 'page'
        AND e1.event_name = '$pageview'
        AND e1.url LIKE '%/pricing%'
        AND e1.timestamp >= now() - INTERVAL 30 DAY
)
GROUP BY country_code
ORDER BY saw_pricing DESC;
```

### Ad-Hoc Property Query (Using Map Column)

```sql
-- Count events by a custom property that isn't a materialized column
SELECT
    properties['payment_method'] AS payment_method,
    count() AS event_count,
    uniqExact(distinct_id) AS unique_users
FROM events
WHERE project_id = '...'
    AND category = 'interaction'
    AND event_name = 'purchase_completed'
    AND timestamp >= now() - INTERVAL 7 DAY
GROUP BY payment_method
ORDER BY event_count DESC;
```

### Session Replay Search (Filtered by Frustration)

```sql
SELECT
    session_id,
    distinct_id,
    replay_duration_ms,
    replay_click_count,
    replay_rage_clicks,
    replay_dead_clicks,
    replay_error_count,
    replay_storage_url,
    replay_ai_summary
FROM events
WHERE project_id = '...'
    AND category = 'replay'
    AND replay_rage_clicks > 3
    AND timestamp >= now() - INTERVAL 7 DAY
ORDER BY replay_rage_clicks DESC
LIMIT 50;
```

### LLM Cost Analysis by Model

```sql
-- Uses the pre-aggregated materialized view
SELECT
    gen_ai_system,
    gen_ai_model,
    sum(request_count) AS total_requests,
    sum(total_input_tokens) AS input_tokens,
    sum(total_output_tokens) AS output_tokens,
    round(sum(total_cost_usd), 2) AS total_cost,
    round(avg(avg_duration_ms), 0) AS avg_latency_ms
FROM daily_llm_metrics
WHERE project_id = '...'
    AND date >= today() - 30
GROUP BY gen_ai_system, gen_ai_model
ORDER BY total_cost DESC;
```

### Adding a New Materialized Column (Zero Downtime)

```sql
-- When a new property becomes frequently queried, materialize it.
-- This requires no application code changes — just a DDL statement.
-- New inserts will populate the column; historical data accessed via Map.

ALTER TABLE events ADD COLUMN prop_checkout_step String
    MATERIALIZED properties['checkout_step'];

-- Optionally backfill:
-- ALTER TABLE events MATERIALIZE COLUMN prop_checkout_step;
```

---

## Table Count Summary

| Category | Database | Tables | Notes |
|----------|----------|--------|-------|
| Universal Events | ClickHouse | 1 | events (the single analytical table) |
| Rollup: Event Metrics | ClickHouse | 1 | daily_event_metrics (MV) |
| Rollup: LLM Metrics | ClickHouse | 1 | daily_llm_metrics (MV) |
| Rollup: Sessions | ClickHouse | 1 | hourly_session_metrics (MV) |
| Rollup: Experiments | ClickHouse | 1 | experiment_results (MV) |
| Rollup: Flag Evals | ClickHouse | 1 | flag_eval_daily (MV) |
| **ClickHouse Total** | | **6** | 1 base table + 5 rollup tables |
| Organization & Auth | PostgreSQL | 4 | organizations, users, org_memberships, api_keys |
| Projects & Integrations | PostgreSQL | 3 | projects, integrations, event_schemas |
| Feature Flags | PostgreSQL | 1 | feature_flags |
| Experiments | PostgreSQL | 1 | experiments (config only; assignments in ClickHouse) |
| Surveys | PostgreSQL | 1 | surveys (config only; responses in ClickHouse) |
| Dashboards | PostgreSQL | 2 | dashboards, saved_insights |
| **PostgreSQL Total** | | **12** | |
| **Grand Total** | | **18** | Fewest tables of any model |

---

## Key Design Decisions

1. **Single ClickHouse table for all event data** — User interactions, flag evaluations, experiment assignments, survey responses, LLM calls, replay metadata, consent events, and errors all go into one table. The `category` column partitions them logically. ClickHouse's columnar storage means category-specific columns (e.g., `gen_ai_model` for LLM events) occupy zero space for rows where they are empty.

2. **Sparse wide table over multiple narrow tables** — A wide table with 60+ columns sounds wasteful in a row-store database but is optimal in ClickHouse. Only queried columns are read from disk. The alternative (one table per event type) would require JOINs that are expensive in ClickHouse and complicate the query engine.

3. **Map(String, String) for unlimited flexibility** — The `properties` and `person_properties` Map columns accept any key-value pair without schema changes. This means new event properties can be tracked immediately — no DDL migration, no deployment, no downtime.

4. **Materialized columns for hot-path performance** — Frequently queried properties (plan, app_version, source) are extracted from the Map into native columns at INSERT time using ClickHouse's MATERIALIZED column feature. These columns have identical performance to regular columns but require no application code changes to add. The `ALTER TABLE ADD COLUMN ... MATERIALIZED` command is a zero-downtime operation.

5. **ORDER BY includes category** — The ORDER BY key is `(project_id, category, date, event_name, distinct_id_hash)`. Including `category` means queries filtered by event type (e.g., all LLM events, all replay metadata) can skip granules for other categories entirely.

6. **Experiment variants stored in JSONB** — Unlike the normalized model (Suggestion 1) which has separate `experiment_variants` and `experiment_assignments` tables, this model stores variant configuration as JSONB in PostgreSQL and records assignments as events in ClickHouse. This eliminates two tables and simplifies the experiment lifecycle.

7. **No separate persons table in ClickHouse** — Person properties are denormalized into the `person_properties` Map column at ingestion time. There is no separate persons table and no person-event JOIN. Person identity resolution (merging distinct_ids) is handled at the ingestion layer and the merged person_id is written into the event.

8. **Five materialized views for dashboard performance** — Pre-aggregated rollups for event trends, LLM costs, session metrics, experiment results, and flag evaluations are computed at INSERT time using ClickHouse materialized views with SummingMergeTree engines. Dashboard queries hit these rollups instead of scanning billions of raw events.

9. **Session replay blobs in object storage** — Like all suggestions, rrweb snapshot data is stored in S3/MinIO. The `events` table stores only searchable metadata (duration, click counts, rage clicks, AI summary) as columns in the replay-category rows. The `replay_storage_url` column references the blob.

10. **Minimal PostgreSQL footprint** — PostgreSQL stores only 12 tables: auth, project config, feature flags, experiments, surveys, dashboards, event schemas, and API keys. Everything high-volume lives in ClickHouse. This is the simplest operational model of any suggestion and the easiest to self-host.
