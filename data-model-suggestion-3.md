# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Product Analytics Platform · Created: 2026-05-11

## Philosophy

This model treats the raw event stream as the **single source of truth** for the entire platform. Every state change — whether a user interaction captured by the SDK, a feature flag toggle, an experiment assignment, or an admin action — is recorded as an immutable event in an append-only event store. Current state is derived by replaying events through materialized read models optimized for specific query patterns (CQRS).

This is the architecture used by financial trading systems, healthcare audit platforms, and compliance-heavy SaaS tools where the ability to answer "what was true at time T?" is a hard requirement. In the product analytics context, event sourcing is a natural fit because the core business *is* events — the platform already ingests billions of user interaction events. Extending the same pattern to platform operations (flag changes, experiment starts, dashboard edits) creates a unified audit trail and enables temporal queries across both product data and platform configuration.

The read side uses ClickHouse materialized views to project events into query-optimized shapes: denormalized wide tables for funnel analysis, pre-aggregated rollups for dashboards, and snapshot tables for current-state lookups. PostgreSQL serves only as a lightweight operational cache for low-latency reads (auth, flag evaluation).

**Best for:** Teams building for regulated industries (healthcare analytics, fintech product metrics, government digital services) where full audit trails, temporal queries, and provable data lineage are non-negotiable requirements.

**Trade-offs:**
- (+) Complete audit trail by design — every state change is permanently recorded
- (+) Temporal queries are trivial: replay events up to any point in time to reconstruct state
- (+) Multiple independent read models from the same event stream — add new views without changing the write path
- (+) Natural fit for the product analytics domain where events are already the primary data type
- (+) Simplifies debugging: every state is explainable by the events that produced it
- (-) Higher write amplification: every state change requires writing an event + updating read models
- (-) Eventual consistency between write and read models — read models may lag by seconds
- (-) Event schema evolution is complex: old events must remain parseable as schemas change
- (-) Correcting mistakes requires compensating events, not UPDATE statements
- (-) Higher storage costs: raw events are never deleted (only TTL on read model projections)
- (-) Steeper learning curve for developers unfamiliar with event sourcing / CQRS

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| GDPR (EU 2016/679) | Consent events in the event store provide a complete temporal audit trail; crypto-shredding pattern for right-to-erasure |
| CCPA / CPRA | Data subject events track opt-out state changes over time; GPC signal detection events |
| ISO/IEC 27001 | The event store *is* the audit log — every platform action is an event with timestamp, actor, and payload |
| ISO/IEC 27701 | Event-sourced PII processing records demonstrate full data lifecycle traceability |
| OpenTelemetry Semantic Conventions | Event naming follows OTel event conventions; GenAI events for LLM analytics |
| Segment Tracking Spec | SDK events mapped to standard Track/Page/Identify/Group types as event categories |
| Event Sourcing (Microsoft Azure Architecture) | Follows the canonical event sourcing pattern: append-only store, event replay, materialized projections |
| CQRS (Command Query Responsibility Segregation) | Strict separation of write path (event store) and read path (materialized views) |

---

## Event Store (ClickHouse — Write Model)

### Universal Event Table

```sql
-- The single source of truth for the entire platform.
-- Every event — user interactions, platform operations, configuration changes —
-- is recorded here as an immutable fact.

CREATE TABLE event_store (
    -- Event identity
    event_id        UUID,
    sequence_number UInt64,                        -- monotonic per stream for ordering

    -- Stream identification (aggregate root)
    stream_type     LowCardinality(String),        -- 'user_interaction', 'platform_operation', 'flag_change',
                                                    -- 'experiment', 'person_lifecycle', 'consent', 'llm_call'
    stream_id       String,                        -- composite key: project_id + entity_id
    project_id      UUID,

    -- Event classification
    event_type      LowCardinality(String),        -- Detailed type within stream:
                                                    -- User interaction: '$pageview', 'button_clicked', 'form_submitted'
                                                    -- Platform: 'flag.created', 'flag.toggled', 'experiment.started'
                                                    -- Person: 'person.identified', 'person.merged', 'person.properties_set'
                                                    -- Consent: 'consent.granted', 'consent.withdrawn', 'deletion.requested'
                                                    -- LLM: 'llm.completion', 'llm.embedding', 'llm.error'

    -- Event payload (self-describing)
    payload         String,                        -- JSON string containing event-specific data
    -- Example payloads:
    --
    -- stream_type='user_interaction', event_type='$pageview':
    -- {"url": "https://app.example.com/dashboard", "referrer": "https://google.com",
    --  "title": "Dashboard", "browser": "Chrome", "os": "macOS"}
    --
    -- stream_type='flag_change', event_type='flag.toggled':
    -- {"flag_key": "new-checkout", "previous_state": false, "new_state": true,
    --  "rollout_percentage": 50, "reason": "Starting phased rollout"}
    --
    -- stream_type='consent', event_type='consent.granted':
    -- {"consent_types": ["analytics", "session_replay"], "lawful_basis": "consent",
    --  "gpc_signal": false, "ip_address": "192.168.1.1"}
    --
    -- stream_type='llm_call', event_type='llm.completion':
    -- {"gen_ai_system": "openai", "gen_ai_request_model": "gpt-4o",
    --  "input_tokens": 1500, "output_tokens": 800, "duration_ms": 2340,
    --  "estimated_cost_usd": 0.0345, "stop_reason": "end_turn"}

    -- Actor (who caused this event)
    actor_type      LowCardinality(String),        -- 'user', 'system', 'sdk', 'api'
    actor_id        Nullable(String),              -- user UUID, API key prefix, or 'system'

    -- Context
    distinct_id     Nullable(String),              -- end-user distinct_id for user_interaction events
    person_id       Nullable(UUID),
    session_id      Nullable(UUID),

    -- Causality
    causation_id    Nullable(UUID),                -- ID of the command/event that caused this event
    correlation_id  Nullable(UUID),                -- groups related events across streams

    -- Metadata
    schema_version  UInt16 DEFAULT 1,              -- payload schema version for evolution
    ip_address      Nullable(IPv4),
    country_code    LowCardinality(String) DEFAULT '',
    user_agent      String DEFAULT '',

    -- Timestamps
    occurred_at     DateTime64(3, 'UTC'),          -- when the event actually happened
    recorded_at     DateTime64(3, 'UTC') DEFAULT now64(3),  -- when we received it

    -- Crypto-shredding support for GDPR right-to-erasure
    encryption_key_id Nullable(String)             -- reference to per-person encryption key;
                                                    -- delete the key to "erase" the person's data
                                                    -- without rewriting the event store
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(occurred_at)
ORDER BY (project_id, stream_type, toDate(occurred_at), event_type, cityHash64(stream_id))
TTL occurred_at + INTERVAL 2190 DAY DELETE         -- 6 year retention (regulatory compliance)
SETTINGS index_granularity = 8192;

CREATE INDEX idx_event_store_stream_id ON event_store (stream_id) TYPE bloom_filter GRANULARITY 3;
CREATE INDEX idx_event_store_distinct_id ON event_store (distinct_id) TYPE bloom_filter GRANULARITY 3;
CREATE INDEX idx_event_store_person_id ON event_store (person_id) TYPE bloom_filter GRANULARITY 3;
CREATE INDEX idx_event_store_correlation ON event_store (correlation_id) TYPE bloom_filter GRANULARITY 3;
CREATE INDEX idx_event_store_event_type ON event_store (event_type) TYPE set(100) GRANULARITY 3;
```

---

## Read Models (ClickHouse — Materialized Projections)

### Projection 1: User Interaction Events (Analytics Query Optimized)

```sql
-- Materialized view projecting user_interaction events into a denormalized
-- wide table optimized for funnel, retention, and trend queries.
-- This is what the analytics query engine reads from.

CREATE TABLE analytics_events (
    project_id      UUID,
    event_name      LowCardinality(String),
    distinct_id     String,
    person_id       Nullable(UUID),
    session_id      Nullable(UUID),
    timestamp       DateTime64(3, 'UTC'),

    -- Extracted from payload for fast columnar access
    current_url     String,
    browser         LowCardinality(String),
    os              LowCardinality(String),
    device_type     LowCardinality(String),
    referrer        String,
    country_code    LowCardinality(String),

    -- Full properties for ad-hoc queries
    properties      Map(String, String),

    -- Person properties denormalized at projection time
    person_properties Map(String, String)
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (project_id, toDate(timestamp), event_name, cityHash64(distinct_id))
TTL timestamp + INTERVAL 365 DAY DELETE
SETTINGS index_granularity = 8192;

CREATE MATERIALIZED VIEW analytics_events_mv TO analytics_events AS
SELECT
    project_id,
    event_type AS event_name,
    distinct_id,
    person_id,
    session_id,
    occurred_at AS timestamp,
    JSONExtractString(payload, 'url') AS current_url,
    JSONExtractString(payload, 'browser') AS browser,
    JSONExtractString(payload, 'os') AS os,
    JSONExtractString(payload, 'device_type') AS device_type,
    JSONExtractString(payload, 'referrer') AS referrer,
    country_code,
    CAST(JSONExtract(payload, 'Map(String, String)'), 'Map(String, String)') AS properties,
    map() AS person_properties  -- enriched asynchronously by a separate worker
FROM event_store
WHERE stream_type = 'user_interaction';
```

### Projection 2: Daily Aggregates (Dashboard Rollups)

```sql
CREATE TABLE daily_metrics (
    project_id      UUID,
    event_name      LowCardinality(String),
    date            Date,
    event_count     UInt64,
    unique_users    UInt64,
    unique_sessions UInt64
)
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(date)
ORDER BY (project_id, event_name, date);

CREATE MATERIALIZED VIEW daily_metrics_mv TO daily_metrics AS
SELECT
    project_id,
    event_type AS event_name,
    toDate(occurred_at) AS date,
    count() AS event_count,
    uniqExact(distinct_id) AS unique_users,
    uniqExact(session_id) AS unique_sessions
FROM event_store
WHERE stream_type = 'user_interaction'
GROUP BY project_id, event_name, date;
```

### Projection 3: Current Person State (Snapshot)

```sql
-- Rebuilt from person_lifecycle events.
-- ReplacingMergeTree keeps only the latest version.

CREATE TABLE persons_current (
    project_id      UUID,
    person_id       UUID,
    properties      Map(String, String),
    is_identified   UInt8,
    distinct_ids    Array(String),                 -- all known distinct_ids for this person
    first_seen_at   DateTime64(3, 'UTC'),
    last_seen_at    DateTime64(3, 'UTC'),
    version         UInt64                         -- sequence_number of the latest person event
)
ENGINE = ReplacingMergeTree(version)
ORDER BY (project_id, person_id);

-- Populated by a projection worker that processes person_lifecycle events
-- and maintains the current state view.
```

### Projection 4: Feature Flag State (Snapshot)

```sql
CREATE TABLE flags_current (
    project_id      UUID,
    flag_key        String,
    flag_id         UUID,
    name            String,
    active          UInt8,
    rollout_percentage Float32,
    filters         String,                        -- JSON
    updated_by      Nullable(String),
    updated_at      DateTime64(3, 'UTC'),
    version         UInt64
)
ENGINE = ReplacingMergeTree(version)
ORDER BY (project_id, flag_key);
```

### Projection 5: LLM Analytics

```sql
CREATE TABLE llm_analytics (
    project_id      UUID,
    distinct_id     String,
    person_id       Nullable(UUID),
    session_id      Nullable(UUID),
    gen_ai_system   LowCardinality(String),
    gen_ai_model    LowCardinality(String),
    operation       LowCardinality(String),
    input_tokens    UInt32,
    output_tokens   UInt32,
    total_tokens    UInt32,
    duration_ms     UInt32,
    ttft_ms         Nullable(UInt32),
    estimated_cost_usd Float64,
    stop_reason     LowCardinality(String),
    conversation_id Nullable(String),
    timestamp       DateTime64(3, 'UTC')
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (project_id, gen_ai_system, gen_ai_model, toDate(timestamp))
TTL timestamp + INTERVAL 365 DAY DELETE
SETTINGS index_granularity = 8192;

CREATE MATERIALIZED VIEW llm_analytics_mv TO llm_analytics AS
SELECT
    project_id,
    distinct_id,
    person_id,
    session_id,
    JSONExtractString(payload, 'gen_ai_system') AS gen_ai_system,
    JSONExtractString(payload, 'gen_ai_request_model') AS gen_ai_model,
    event_type AS operation,
    JSONExtractUInt(payload, 'input_tokens') AS input_tokens,
    JSONExtractUInt(payload, 'output_tokens') AS output_tokens,
    JSONExtractUInt(payload, 'input_tokens') + JSONExtractUInt(payload, 'output_tokens') AS total_tokens,
    JSONExtractUInt(payload, 'duration_ms') AS duration_ms,
    JSONExtractUInt(payload, 'ttft_ms') AS ttft_ms,
    JSONExtractFloat(payload, 'estimated_cost_usd') AS estimated_cost_usd,
    JSONExtractString(payload, 'stop_reason') AS stop_reason,
    JSONExtractString(payload, 'conversation_id') AS conversation_id,
    occurred_at AS timestamp
FROM event_store
WHERE stream_type = 'llm_call';
```

### Projection 6: Session Replay Index

```sql
CREATE TABLE replay_index (
    project_id      UUID,
    session_id      UUID,
    person_id       Nullable(UUID),
    distinct_id     String,
    started_at      DateTime64(3, 'UTC'),
    ended_at        Nullable(DateTime64(3, 'UTC')),
    duration_ms     UInt32,
    page_count      UInt16,
    click_count     UInt32,
    rage_click_count UInt16,
    error_count     UInt16,
    has_frustration_signals UInt8,
    entry_url       String,
    storage_url     String,
    ai_summary      Nullable(String),
    version         UInt64
)
ENGINE = ReplacingMergeTree(version)
PARTITION BY toYYYYMM(started_at)
ORDER BY (project_id, toDate(started_at), session_id);
```

---

## PostgreSQL — Operational Cache

PostgreSQL serves as a **read-optimized cache** for low-latency operational lookups. It is NOT the source of truth — the event store is. PostgreSQL tables are populated by projection workers that consume events.

```sql
-- Minimal operational tables for auth, flag evaluation, and experiment assignment.
-- These are projections of the event store, not primary data.

CREATE TABLE organizations (
    id              UUID PRIMARY KEY,
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan            TEXT NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE TABLE users (
    id              UUID PRIMARY KEY,
    email           TEXT NOT NULL UNIQUE,
    password_hash   TEXT,
    name            TEXT,
    email_verified  BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE TABLE org_memberships (
    org_id          UUID NOT NULL REFERENCES organizations(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    role            TEXT NOT NULL DEFAULT 'member',
    PRIMARY KEY (org_id, user_id)
);

CREATE TABLE projects (
    id              UUID PRIMARY KEY,
    org_id          UUID NOT NULL REFERENCES organizations(id),
    name            TEXT NOT NULL,
    api_key         TEXT NOT NULL UNIQUE,
    timezone        TEXT NOT NULL DEFAULT 'UTC',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

-- Feature flags cache for sub-millisecond flag evaluation at SDK request time
CREATE TABLE feature_flags_cache (
    project_id      UUID NOT NULL REFERENCES projects(id),
    key             TEXT NOT NULL,
    active          BOOLEAN NOT NULL DEFAULT false,
    rollout_percentage NUMERIC(5,2) DEFAULT 0,
    filters         JSONB NOT NULL DEFAULT '{}',
    updated_at      TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (project_id, key)
);

-- Experiment config cache for variant assignment
CREATE TABLE experiments_cache (
    id              UUID PRIMARY KEY,
    project_id      UUID NOT NULL REFERENCES projects(id),
    feature_flag_key TEXT,
    status          TEXT NOT NULL DEFAULT 'draft',
    goal_event      TEXT NOT NULL,
    variants        JSONB NOT NULL,
    confidence_level NUMERIC(4,3) NOT NULL DEFAULT 0.950,
    updated_at      TIMESTAMPTZ NOT NULL
);

-- Event schemas for ingestion-time validation
CREATE TABLE event_schemas (
    project_id      UUID NOT NULL REFERENCES projects(id),
    event_name      TEXT NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    schema          JSONB NOT NULL,
    status          TEXT NOT NULL DEFAULT 'active',
    PRIMARY KEY (project_id, event_name, version)
);

-- API keys for authentication
CREATE TABLE api_keys (
    id              UUID PRIMARY KEY,
    project_id      UUID NOT NULL REFERENCES projects(id),
    key_hash        TEXT NOT NULL,
    key_prefix      TEXT NOT NULL,
    scopes          TEXT[] NOT NULL DEFAULT '{}',
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_api_keys_prefix ON api_keys(key_prefix);

-- Dashboard and insight configs (not in event store — they're UI state)
CREATE TABLE dashboards (
    id              UUID PRIMARY KEY,
    project_id      UUID NOT NULL REFERENCES projects(id),
    name            TEXT NOT NULL,
    layout          JSONB NOT NULL DEFAULT '[]',
    is_shared       BOOLEAN NOT NULL DEFAULT false,
    share_token     TEXT UNIQUE,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE TABLE saved_insights (
    id              UUID PRIMARY KEY,
    project_id      UUID NOT NULL REFERENCES projects(id),
    dashboard_id    UUID REFERENCES dashboards(id),
    name            TEXT NOT NULL,
    insight_type    TEXT NOT NULL,
    query           JSONB NOT NULL,
    filters         JSONB NOT NULL DEFAULT '{}',
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);
```

---

## Crypto-Shredding for GDPR Right-to-Erasure

In an event-sourced system, you cannot delete events without breaking the event stream. Instead, this model uses **crypto-shredding**:

1. Each person's event payloads containing PII are encrypted with a per-person encryption key
2. The key ID is stored in the `encryption_key_id` column
3. To "erase" a person under GDPR Article 17, delete their encryption key from the key store
4. The events remain in the event store but their PII payloads become permanently unreadable
5. Non-PII aggregate data (event counts, funnel positions) remains available for analytics

```sql
-- Encryption key store (PostgreSQL — operational)
CREATE TABLE encryption_keys (
    id              TEXT PRIMARY KEY,              -- key_id referenced by event_store.encryption_key_id
    project_id      UUID NOT NULL REFERENCES projects(id),
    person_id       UUID NOT NULL,
    encrypted_key   BYTEA NOT NULL,                -- AES-256 key, encrypted with a master key
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ                    -- non-null means "shredded"
);

CREATE INDEX idx_encryption_keys_person ON encryption_keys(project_id, person_id);
```

---

## Data Flow Architecture

```
                         COMMAND PATH (Write)
SDK / API  ──▶  Command Handler  ──▶  Event Store (ClickHouse)
                     │                        │
                     │                        ▼
                     │               Projection Workers
                     │                   │    │    │
                     │                   ▼    ▼    ▼
                     │            analytics  daily  persons   flags    llm      replay
                     │            _events   metrics _current  _current analytics _index
                     │
                     └──▶  PostgreSQL Cache (auth, flag eval, experiment config)

                         QUERY PATH (Read)
Dashboard UI  ──▶  Query Engine  ──▶  ClickHouse Read Models
Flag SDK      ──▶  Flag Service  ──▶  PostgreSQL Cache (sub-ms)
Admin UI      ──▶  Admin API     ──▶  PostgreSQL Cache + Event Store (for history)
```

### Example: Temporal Query — "What flags were active on March 15?"

```sql
-- Replay flag_change events up to the target timestamp to reconstruct state
SELECT
    JSONExtractString(payload, 'flag_key') AS flag_key,
    event_type,
    JSONExtractBool(payload, 'new_state') AS was_active,
    JSONExtractFloat(payload, 'rollout_percentage') AS rollout_pct,
    occurred_at
FROM event_store
WHERE project_id = '...'
    AND stream_type = 'flag_change'
    AND occurred_at <= '2026-03-15 23:59:59'
ORDER BY stream_id, sequence_number ASC;

-- Application code replays these events per flag_key to compute the state
-- as of 2026-03-15T23:59:59Z
```

### Example: Audit Query — "Who changed experiment X and when?"

```sql
SELECT
    event_type,
    actor_type,
    actor_id,
    payload,
    occurred_at
FROM event_store
WHERE project_id = '...'
    AND stream_type = 'experiment'
    AND stream_id = concat(toString(project_id), ':', toString('experiment-uuid-here'))
ORDER BY sequence_number ASC;

-- Returns the complete history: experiment.created → experiment.variant_added →
-- experiment.started → experiment.paused → experiment.completed
```

---

## Table Count Summary

| Category | Database | Tables | Notes |
|----------|----------|--------|-------|
| Event Store | ClickHouse | 1 | event_store (the single source of truth) |
| Read Model: Analytics | ClickHouse | 1 | analytics_events (MV projection) |
| Read Model: Aggregates | ClickHouse | 1 | daily_metrics (MV projection) |
| Read Model: Persons | ClickHouse | 1 | persons_current (ReplacingMergeTree) |
| Read Model: Flags | ClickHouse | 1 | flags_current (ReplacingMergeTree) |
| Read Model: LLM | ClickHouse | 1 | llm_analytics (MV projection) |
| Read Model: Replays | ClickHouse | 1 | replay_index (ReplacingMergeTree) |
| **ClickHouse Total** | | **7** | 1 source + 6 read models |
| Auth & Org | PostgreSQL | 4 | organizations, users, org_memberships, api_keys |
| Project Config | PostgreSQL | 1 | projects |
| Operational Caches | PostgreSQL | 3 | feature_flags_cache, experiments_cache, event_schemas |
| UI State | PostgreSQL | 2 | dashboards, saved_insights |
| Privacy | PostgreSQL | 1 | encryption_keys |
| **PostgreSQL Total** | | **11** | All are caches/projections except encryption_keys |
| **Grand Total** | | **18** | Fewer tables because the event store replaces many dedicated tables |

---

## Key Design Decisions

1. **Single event store as source of truth** — All platform state derives from the `event_store` table. This provides a complete, immutable audit trail by design. There is no separate audit_log table because the event store *is* the audit log.

2. **Stream-based event organization** — Events are grouped by `stream_type` (user_interaction, platform_operation, flag_change, experiment, person_lifecycle, consent, llm_call) and `stream_id`. This enables efficient per-entity replay while keeping all events in a single physical table for cross-stream correlation queries.

3. **CQRS separation** — Commands (SDK events, admin actions) write only to the event store. Queries read only from materialized projections. This allows independent scaling and optimization of write and read paths.

4. **Crypto-shredding for GDPR erasure** — Rather than deleting events (which would break the event stream), PII in event payloads is encrypted with per-person keys. Deleting the encryption key makes the PII permanently unreadable while preserving the non-PII event structure for analytics continuity.

5. **Schema versioning in events** — The `schema_version` column enables payload schema evolution. Old events remain parseable because projection workers use version-aware deserializers. New fields can be added without migrating historical data.

6. **PostgreSQL as operational cache, not source of truth** — PostgreSQL tables are explicitly labeled as caches populated by projection workers. This means the system can be rebuilt from the event store alone — PostgreSQL data is disposable and re-derivable.

7. **Causation and correlation tracking** — `causation_id` links an event to the command that caused it; `correlation_id` groups related events across streams. This enables full causal chain reconstruction for debugging (e.g., "this experiment result was caused by this flag change which was triggered by this admin action").

8. **Fewer total tables** — The event-sourced model has 18 tables vs. 29 in the hybrid model (Suggestion 2). The event store replaces dedicated tables for consent records, audit logs, experiment assignments, and survey responses — all of which become stream types within the unified event store.

9. **6-year event retention** — The event store uses a 6-year TTL to satisfy regulatory retention requirements (GDPR requires demonstrating compliance history; financial regulations may require longer). Read model projections use shorter TTLs (1 year for analytics, 90 days for replays) because they can be rebuilt from the event store.

10. **Trade-off: eventual consistency** — Read models may lag the event store by seconds during high-volume ingestion. This is acceptable for analytics dashboards but means feature flag evaluation reads from the PostgreSQL cache (which is updated synchronously by the command handler) rather than from ClickHouse projections.
