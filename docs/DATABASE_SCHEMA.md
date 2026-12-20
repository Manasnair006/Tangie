# WellMind Database Schema and Data Dictionary

**Document status:** Baseline v1.0 --- logical schema and implementation
guide\
**Database:** PostgreSQL\
**Access layer:** pgx + sqlc recommended\
**Team size:** 3 developers\
**Last updated:** 20 December 2026

------------------------------------------------------------------------

## 1. Database design principles

1.  PostgreSQL is the source of truth.
2.  Every user-owned record has an explicit owner relationship.
3.  Every private query is scoped by authenticated `user_id`.
4.  Use UUID primary keys (`gen_random_uuid()` where available).
5.  Use `TIMESTAMPTZ` for instants and store the user's IANA timezone
    separately.
6.  Use foreign keys and constraints to protect integrity.
7.  Use normalized relational tables for core entities and join tables
    for many-to-many relations.
8.  Use JSONB only for flexible preferences/provider metadata---not as a
    substitute for relational design.
9.  Store binary attachments in private object storage, not PostgreSQL.
10. Use migrations in source control; never edit production schema
    manually.
11. Sensitive fields require explicit access, retention and deletion
    rules.
12. Derived analytics are reproducible from source records or clearly
    versioned.
13. Do not use database IDs as authorization tokens.
14. Use parameterized SQL and transaction boundaries.

### 1.1 Conventions

-   Table names: plural `snake_case`.
-   Column names: `snake_case`.
-   Primary key: `id UUID`.
-   Owner column: `user_id UUID`.
-   Created/updated timestamps: `created_at`, `updated_at`.
-   Foreign keys named `<table>_id`.
-   Enum-like values: PostgreSQL enum only if values are stable;
    otherwise `TEXT` plus `CHECK` constraint for easier evolution.
-   Soft deletion only where there is a defined recovery/audit need.
    Otherwise perform deletion and propagate it to derived stores.
-   Avoid storing redundant values that can be derived, unless a
    documented snapshot is required.

------------------------------------------------------------------------

## 2. Entity relationship overview

``` text
users
  |-- user_preferences
  |-- user_consents
  |-- mood_entries --< mood_entry_emotions >-- emotions
  |       |
  |       +--------< mood_entry_triggers >-- triggers
  |
  |-- journal_entries --< journal_attachments
  |       |
  |       +------------ optional mood_entry_id
  |
  |-- chat_sessions --< chat_messages
  |       |
  |       +------------ AI context references (optional, minimized)
  |
  |-- calendar_connections --< calendar_selections
  |                           |
  |                           +-- calendar_events (optional cached metadata)
  |
  |-- cycle_logs
  |-- notifications
  |-- article_bookmarks >-- articles
  |-- data_export_jobs
  |-- account_deletion_requests
```

This is a logical model. Some later modules can be omitted from MVP
migrations until the feature is approved.

------------------------------------------------------------------------

## 3. Core tables

### 3.1 `users`

Purpose: internal application identity linked to an external OIDC
subject.

  -----------------------------------------------------------------------
  Column                  Type                    Constraints / notes
  ----------------------- ----------------------- -----------------------
  `id`                    UUID                    PK

  `oidc_issuer`           TEXT                    Not null; identity
                                                  provider issuer

  `oidc_subject`          TEXT                    Not null; provider
                                                  subject

  `email`                 CITEXT or TEXT          Optional depending on
                                                  provider; normalized

  `email_verified`        BOOLEAN                 Not null default false

  `display_name`          TEXT                    Optional

  `avatar_url`            TEXT                    Optional; validate
                                                  source and avoid
                                                  trusting arbitrary HTML

  `timezone`              TEXT                    IANA timezone, default
                                                  chosen during
                                                  onboarding

  `locale`                TEXT                    e.g. `en-IN`

  `status`                TEXT                    `active`,
                                                  `deletion_pending`,
                                                  `deleted`, `suspended`

  `created_at`            TIMESTAMPTZ             Not null default now

  `updated_at`            TIMESTAMPTZ             Not null default now

  `last_login_at`         TIMESTAMPTZ             Optional
  -----------------------------------------------------------------------

Constraints: - Unique `(oidc_issuer, oidc_subject)`. - Do not assume
email is globally unique across issuers unless account-linking policy
guarantees it. - Never use email as the internal foreign key.

Indexes: - Unique OIDC identity. - Optional normalized email index for
account support, with privacy review.

### 3.2 `user_preferences`

Purpose: user-selected experience preferences.

  Column                       Type          Notes
  ---------------------------- ------------- ---------------------------------
  `user_id`                    UUID          PK and FK users
  `theme`                      TEXT          `system`, `light`, `dark`
  `tone`                       TEXT          e.g. `calm`, `direct`, `gentle`
  `language`                   TEXT          User preference
  `week_starts_on`             SMALLINT      0--6, documented convention
  `notification_preferences`   JSONB         Non-sensitive delivery settings
  `dashboard_preferences`      JSONB         Visible widgets/date range
  `created_at`                 TIMESTAMPTZ   Not null
  `updated_at`                 TIMESTAMPTZ   Not null

Do not put consent decisions or sensitive health data in this table.

### 3.3 `user_consents`

Purpose: auditable, granular permission records.

  ------------------------------------------------------------------------
  Column                  Type                    Notes
  ----------------------- ----------------------- ------------------------
  `id`                    UUID                    PK

  `user_id`               UUID                    FK users

  `purpose`               TEXT                    `ai_mood_context`,
                                                  `ai_journal_context`,
                                                  `ai_calendar_context`,
                                                  `ai_cycle_context`,
                                                  `google_calendar`,
                                                  `cycle_tracking`,
                                                  `analytics`, etc.

  `status`                TEXT                    `granted`, `denied`,
                                                  `revoked`

  `policy_version`        TEXT                    Version shown to user

  `granted_at`            TIMESTAMPTZ             Nullable if not granted

  `revoked_at`            TIMESTAMPTZ             Nullable

  `created_at`            TIMESTAMPTZ             Not null

  `metadata`              JSONB                   Minimal evidence such as
                                                  UI version; no excess
                                                  data
  ------------------------------------------------------------------------

Indexes: - `(user_id, purpose, created_at DESC)`. - Current-consent
lookup by `(user_id, purpose)`.

Design note: - Keep a history of consent changes. - A current consent
view can be queried or maintained transactionally. - Do not silently
treat an old consent as covering a new purpose.

------------------------------------------------------------------------

## 4. Mood tracking tables

### 4.1 `mood_entries`

Purpose: one mood check-in or daily reflection. Multiple entries per
user/day are allowed.

  Column           Type          Constraints / notes
  ---------------- ------------- ------------------------------------
  `id`             UUID          PK
  `user_id`        UUID          FK users, not null
  `period`         TEXT          `current` or `daily_reflection`
  `mood_score`     SMALLINT      1--10, not null
  `energy_score`   SMALLINT      Optional 1--10
  `stress_score`   SMALLINT      Optional 1--10
  `description`    TEXT          Optional, length-limited
  `local_date`     DATE          Date in user's timezone at capture
  `timezone`       TEXT          IANA timezone snapshot at capture
  `recorded_at`    TIMESTAMPTZ   Actual instant
  `created_at`     TIMESTAMPTZ   Not null
  `updated_at`     TIMESTAMPTZ   Not null

Constraints: - `mood_score BETWEEN 1 AND 10`. - Optional scores also
between 1 and 10. - `period IN ('current', 'daily_reflection')`. -
`description` has an application-level maximum length. - Owner FK and
user-scoped queries required.

Indexes: - `(user_id, recorded_at DESC)`. -
`(user_id, local_date DESC)`. - Optional partial index for active
records if soft delete is adopted.

Important: - Do not enforce one entry per day. - `local_date` is a
capture-time snapshot; do not recalculate historical dates using a
changed timezone. - Define slider anchors consistently in product copy.
A 1 is not a diagnosis or objective measure.

### 4.2 `emotions`

Controlled vocabulary for selectable emotions.

  -----------------------------------------------------------------------
  Column                  Type                    Notes
  ----------------------- ----------------------- -----------------------
  `id`                    UUID                    PK

  `slug`                  TEXT                    Unique stable
                                                  identifier

  `label`                 TEXT                    Display label

  `category`              TEXT                    Optional grouping

  `description`           TEXT                    Optional plain-language
                                                  explanation

  `is_active`             BOOLEAN                 Allows retiring an
                                                  emotion without
                                                  deleting history

  `sort_order`            INTEGER                 UI ordering

  `created_at`            TIMESTAMPTZ             Not null
  -----------------------------------------------------------------------

Seed with balanced options, for example: - happy, content, calm,
grateful, excited, motivated - anxious, worried, overwhelmed,
frustrated, angry - sad, lonely, disappointed, tired, numb - confused,
hopeful, peaceful, proud - `other` and `not_sure`

Do not force a positive/negative classification into analytics. If a
grouping is used, document it and allow neutral/mixed states.

### 4.3 `mood_entry_emotions`

  Column            Type          Notes
  ----------------- ------------- -----------------
  `mood_entry_id`   UUID          FK mood_entries
  `emotion_id`      UUID          FK emotions
  `created_at`      TIMESTAMPTZ   Optional

Primary key: `(mood_entry_id, emotion_id)`.

### 4.4 `triggers`

Controlled vocabulary of possible influences, not asserted causes.

  -----------------------------------------------------------------------
  Column                  Type                    Notes
  ----------------------- ----------------------- -----------------------
  `id`                    UUID                    PK

  `slug`                  TEXT                    Unique

  `label`                 TEXT                    Display label

  `category`              TEXT                    `work`, `study`,
                                                  `relationships`,
                                                  `sleep`, `health`,
                                                  `finance`,
                                                  `environment`, `other`

  `is_active`             BOOLEAN                 Not null default true

  `sort_order`            INTEGER                 UI ordering
  -----------------------------------------------------------------------

Include `not_sure` and `prefer_not_to_say`. UI language must say
"possible influence" or "what might be connected?" rather than "cause".

### 4.5 `mood_entry_triggers`

-   `mood_entry_id UUID` FK.
-   `trigger_id UUID` FK.
-   Composite primary key `(mood_entry_id, trigger_id)`.

Optional custom trigger text should be stored separately on the mood
entry only if product design requires it; apply length limits and
privacy rules.

------------------------------------------------------------------------

## 5. Journaling tables

### 5.1 `journal_entries`

  -----------------------------------------------------------------------
  Column                  Type                    Notes
  ----------------------- ----------------------- -----------------------
  `id`                    UUID                    PK

  `user_id`               UUID                    FK users

  `title`                 TEXT                    Optional

  `body`                  TEXT                    Not null; define
                                                  rich-text serialization
                                                  if needed

  `status`                TEXT                    `draft`, `saved`

  `mood_entry_id`         UUID                    Nullable FK
                                                  mood_entries

  `prompt_id`             UUID                    Nullable FK
                                                  journal_prompts

  `allow_ai_context`      BOOLEAN                 Default false; must
                                                  also check current
                                                  consent

  `word_count`            INTEGER                 Optional derived field;
                                                  validate/update
                                                  transactionally

  `created_at`            TIMESTAMPTZ             Not null

  `updated_at`            TIMESTAMPTZ             Not null
  -----------------------------------------------------------------------

Indexes: - `(user_id, updated_at DESC)`. -
`(user_id, created_at DESC)`. - Search index scoped by user; PostgreSQL
FTS initially.

Important: - `allow_ai_context` is an entry-level choice, not a
replacement for global consent. - AI may use the entry only if both the
global purpose consent and entry-level setting allow it. - Do not
include journal content in logs. - Consider storing sanitized plain text
alongside rich-text JSON only if search requires it.

### 5.2 `journal_prompts`

Curated prompts, not private user content.

  Column          Type          Notes
  --------------- ------------- ----------
  `id`            UUID          PK
  `prompt_text`   TEXT          Not null
  `topic`         TEXT          Optional
  `is_active`     BOOLEAN       Not null
  `created_at`    TIMESTAMPTZ   Not null

### 5.3 `journal_attachments`

  Column                Type          Notes
  --------------------- ------------- ------------------------------------------
  `id`                  UUID          PK
  `journal_entry_id`    UUID          FK journal_entries
  `storage_key`         TEXT          Private object key, not public URL
  `original_filename`   TEXT          Sanitized
  `content_type`        TEXT          Server-detected/validated
  `size_bytes`          BIGINT        Positive and bounded
  `scan_status`         TEXT          `pending`, `clean`, `rejected`, `failed`
  `created_at`          TIMESTAMPTZ   Not null

The API verifies journal ownership before issuing signed download URLs.
Delete object data when the journal/attachment is deleted, subject to
backup lifecycle.

------------------------------------------------------------------------

## 6. AI conversation tables

### 6.1 `chat_sessions`

  Column              Type          Notes
  ------------------- ------------- ------------------------------------------------
  `id`                UUID          PK
  `user_id`           UUID          FK users
  `title`             TEXT          Optional, user-editable or generated carefully
  `status`            TEXT          `active`, `archived`, `deleted`
  `created_at`        TIMESTAMPTZ   Not null
  `updated_at`        TIMESTAMPTZ   Not null
  `last_message_at`   TIMESTAMPTZ   Optional

Index `(user_id, last_message_at DESC)`.

### 6.2 `chat_messages`

  Column         Type          Notes
  -------------- ------------- --------------------------------------------
  `id`           UUID          PK
  `session_id`   UUID          FK chat_sessions
  `role`         TEXT          `user`, `assistant`, `system_event`
  `content`      TEXT          Message body
  `provider`     TEXT          Optional provider name
  `model`        TEXT          Optional model identifier
  `status`       TEXT          `complete`, `failed`, `interrupted`
  `created_at`   TIMESTAMPTZ   Not null
  `metadata`     JSONB         Minimal non-sensitive operational metadata

Do not expose internal system/developer prompts to the browser. Consider
separating operational events from user-visible messages.

### 6.3 `ai_memory_summaries` (later / only if needed)

  Column                 Type          Notes
  ---------------------- ------------- ------------------------------------
  `id`                   UUID          PK
  `user_id`              UUID          FK users
  `summary`              TEXT          Derived, sensitive
  `source_range_start`   TIMESTAMPTZ   Optional
  `source_range_end`     TIMESTAMPTZ   Optional
  `source_version`       TEXT          Prompt/model or summarizer version
  `created_at`           TIMESTAMPTZ   Not null
  `expires_at`           TIMESTAMPTZ   Optional

Only create if the product needs persistent summaries. Store source
references where practical. Summary must be deleted/rebuilt when
underlying source data is deleted or consent is revoked. Never treat an
AI summary as an authoritative fact.

### 6.4 AI context audit (optional, privacy-reviewed)

If needed, store a minimal record of context categories used for a
response, not full copies of the content: - message ID - context
category - source record IDs - consent version - timestamp

Avoid retaining detailed sensitive prompt payloads.

------------------------------------------------------------------------

## 7. Calendar integration tables

### 7.1 `calendar_connections`

  ---------------------------------------------------------------------------
  Column                      Type                    Notes
  --------------------------- ----------------------- -----------------------
  `id`                        UUID                    PK

  `user_id`                   UUID                    FK users

  `provider`                  TEXT                    `google`

  `provider_account_ref`      TEXT                    Minimal provider
                                                      identifier

  `encrypted_refresh_token`   BYTEA or secret         Encrypted server-side
                              reference               

  `scopes`                    TEXT\[\]                Granted scopes

  `status`                    TEXT                    `active`, `revoked`,
                                                      `expired`, `error`

  `connected_at`              TIMESTAMPTZ             Not null

  `last_synced_at`            TIMESTAMPTZ             Optional

  `created_at`                TIMESTAMPTZ             Not null

  `updated_at`                TIMESTAMPTZ             Not null
  ---------------------------------------------------------------------------

Unique key should prevent duplicate active connections according to
product policy.

Do not store access tokens long-term unless necessary. If encryption
keys are externalized, use KMS/Secrets Manager.

### 7.2 `calendar_selections`

-   `id UUID` PK.
-   `connection_id UUID` FK.
-   `provider_calendar_id TEXT`.
-   `display_name TEXT` optional.
-   `is_selected BOOLEAN`.
-   Unique `(connection_id, provider_calendar_id)`.

### 7.3 `calendar_events` (optional cache)

  Column                   Type          Notes
  ------------------------ ------------- --------------------------
  `id`                     UUID          PK
  `user_id`                UUID          FK users
  `connection_id`          UUID          FK calendar_connections
  `provider_event_id`      TEXT          External ID
  `provider_calendar_id`   TEXT          External calendar ID
  `title`                  TEXT          Sensitive event metadata
  `start_at`               TIMESTAMPTZ   Not null
  `end_at`                 TIMESTAMPTZ   Optional
  `is_all_day`             BOOLEAN       Not null default false
  `status`                 TEXT          `active`, `cancelled`
  `last_synced_at`         TIMESTAMPTZ   Not null

Unique `(connection_id, provider_calendar_id, provider_event_id)`.

Consider storing only minimum data or fetching events on demand. Event
titles/details are not available to AI unless separate AI calendar
consent is active.

------------------------------------------------------------------------

## 8. Cycle tracking tables (deferred and separately permissioned)

### 8.1 `cycle_logs`

  Column                Type          Notes
  --------------------- ------------- ------------------------------
  `id`                  UUID          PK
  `user_id`             UUID          FK users
  `period_start_date`   DATE          User-entered
  `period_end_date`     DATE          Optional user-entered
  `flow_level`          TEXT          Optional self-reported value
  `notes`               TEXT          Optional sensitive note
  `created_at`          TIMESTAMPTZ   Not null
  `updated_at`          TIMESTAMPTZ   Not null

### 8.2 `cycle_symptom_entries`

-   `id UUID` PK.
-   `user_id UUID` FK.
-   `cycle_log_id UUID` nullable FK.
-   `symptom_code TEXT`.
-   `severity SMALLINT` with documented range and check.
-   `recorded_at TIMESTAMPTZ`.
-   `notes TEXT` optional.

Use a controlled symptom vocabulary. Do not use this data to make
diagnosis or causal claims. Restrict API access and logging. Require
explicit opt-in and independent deletion.

------------------------------------------------------------------------

## 9. Learning library tables

### 9.1 `articles`

  Column              Type          Notes
  ------------------- ------------- --------------------------------------------
  `id`                UUID          PK
  `slug`              TEXT          Unique
  `title`             TEXT          Not null
  `summary`           TEXT          Not null
  `body`              TEXT          Reviewed content
  `topic`             TEXT          Category
  `reading_minutes`   SMALLINT      Optional
  `status`            TEXT          `draft`, `review`, `published`, `archived`
  `author_name`       TEXT          Optional
  `reviewer_name`     TEXT          Optional
  `published_at`      TIMESTAMPTZ   Optional
  `reviewed_at`       TIMESTAMPTZ   Optional
  `created_at`        TIMESTAMPTZ   Not null
  `updated_at`        TIMESTAMPTZ   Not null

### 9.2 `article_sources`

-   `id UUID` PK.
-   `article_id UUID` FK.
-   `citation_title TEXT`.
-   `source_url TEXT`.
-   `publisher TEXT`.
-   `published_date DATE` optional.
-   `accessed_at TIMESTAMPTZ`.
-   `source_type TEXT` (research, public-health guidance, editorial,
    etc.).

Validate source URLs and review citations before publication.

### 9.3 `article_bookmarks`

-   `user_id UUID` FK.
-   `article_id UUID` FK.
-   `created_at TIMESTAMPTZ`.
-   Composite PK `(user_id, article_id)`.

### 9.4 `article_progress` (optional)

-   `user_id UUID`.
-   `article_id UUID`.
-   `progress_percent SMALLINT` check 0--100.
-   `last_opened_at TIMESTAMPTZ`.
-   Composite PK `(user_id, article_id)`.

------------------------------------------------------------------------

## 10. Therapist/provider discovery tables (deferred)

### 10.1 `providers`

-   `id UUID` PK.
-   `name TEXT`.
-   `provider_type TEXT`.
-   `credentials_text TEXT`.
-   `verification_status TEXT`.
-   `verification_source TEXT`.
-   `specialties TEXT[]` or normalized relation.
-   `languages TEXT[]`.
-   `service_modes TEXT[]`.
-   `address TEXT`.
-   `latitude NUMERIC` and `longitude NUMERIC` if justified.
-   `phone TEXT`, `website_url TEXT`.
-   `source_url TEXT`.
-   `last_verified_at TIMESTAMPTZ`.
-   `status TEXT`.
-   timestamps.

Do not claim verification unless the team has a repeatable verification
process. Consider a separate `provider_verification_events` table to
retain evidence and history.

### 10.2 `provider_reports`

-   `id UUID` PK.
-   `provider_id UUID` FK.
-   `reporter_user_id UUID` nullable FK.
-   `reason TEXT`.
-   `details TEXT` with length limit.
-   `status TEXT`.
-   timestamps.

Keep reporter details private and limit admin access.

------------------------------------------------------------------------

## 11. Notifications and asynchronous work

### 11.1 `notifications`

-   `id UUID` PK.
-   `user_id UUID` FK.
-   `category TEXT`.
-   `title TEXT`.
-   `body TEXT`---must not contain sensitive details by default.
-   `channel TEXT` (`in_app`, `email`, `push`).
-   `status TEXT` (`pending`, `sent`, `read`, `failed`, `cancelled`).
-   `scheduled_at TIMESTAMPTZ`.
-   `sent_at TIMESTAMPTZ`.
-   `read_at TIMESTAMPTZ`.
-   timestamps.

### 11.2 `notification_preferences`

Can be stored in `user_preferences` if simple. Use a separate table if
preferences require per-category/channel/quiet-hour rules.

### 11.3 `background_jobs` (only if not using a managed queue)

-   `id UUID` PK.
-   `job_type TEXT`.
-   `status TEXT`.
-   `attempt_count INTEGER`.
-   `run_after TIMESTAMPTZ`.
-   `locked_at TIMESTAMPTZ`.
-   `last_error_code TEXT` (no sensitive payload).
-   `created_at TIMESTAMPTZ`.
-   `updated_at TIMESTAMPTZ`.

Payload should contain identifiers, not raw journal/chat/cycle content.
Jobs must be idempotent.

------------------------------------------------------------------------

## 12. Account export and deletion

### 12.1 `data_export_jobs`

-   `id UUID` PK.
-   `user_id UUID` FK.
-   `status TEXT` (`requested`, `processing`, `ready`, `failed`,
    `expired`).
-   `storage_key TEXT` private.
-   `requested_at TIMESTAMPTZ`.
-   `expires_at TIMESTAMPTZ`.
-   `completed_at TIMESTAMPTZ`.

Export links must be signed, short-lived and user-authorized. Export
should include a documented format and data dictionary.

### 12.2 `account_deletion_requests`

-   `id UUID` PK.
-   `user_id UUID` FK.
-   `status TEXT` (`requested`, `pending`, `processing`, `completed`,
    `failed`).
-   `requested_at TIMESTAMPTZ`.
-   `completed_at TIMESTAMPTZ`.
-   `failure_code TEXT` (non-sensitive).

Deletion workflow must cover: - Primary PostgreSQL records. -
Attachments and object versions. - Redis cache. - Search indexes. - AI
memory summaries. - Provider tokens. - Background jobs and notification
queues. - Backups according to documented expiry/retention policy. -
External provider data where deletion is supported/required.

Do not claim immediate deletion from backups if the backup lifecycle
does not provide it; disclose the actual timeline.

------------------------------------------------------------------------

## 13. Indexing strategy

Initial indexes: - `users(oidc_issuer, oidc_subject)` unique. -
`mood_entries(user_id, recorded_at DESC)`. -
`mood_entries(user_id, local_date DESC)`. -
`mood_entry_emotions(emotion_id, mood_entry_id)` if querying by
emotion. - `mood_entry_triggers(trigger_id, mood_entry_id)` if querying
by trigger. - `journal_entries(user_id, updated_at DESC)`. -
`chat_sessions(user_id, last_message_at DESC)`. -
`chat_messages(session_id, created_at)`. -
`user_consents(user_id, purpose, created_at DESC)`. -
`calendar_events(user_id, start_at)` if event cache is enabled. -
`article_bookmarks(user_id, created_at DESC)`.

For journal full-text search: - Start with PostgreSQL `tsvector`/GIN or
an indexed generated/search column. - Always include owner scope in
query. - Avoid indexing sensitive data into an external engine until the
privacy and deletion model is approved.

Add indexes only after inspecting query plans and representative data
volume. Indexes add write and storage cost.

------------------------------------------------------------------------

## 14. Row-level security (RLS) consideration

RLS can provide defence in depth, but it must be implemented correctly
with connection pooling.

If adopted: - Set authenticated user context transaction-locally. -
Ensure pooled connections cannot leak a prior user's session variable. -
Use transaction-scoped settings such as `SET LOCAL`. - Test with the
same database role used by the application. - Do not assume RLS replaces
service-layer authorization. - Keep migration/administrative roles
separate from runtime roles.

If not adopted initially, every repository method must require a trusted
internal user ID and every private query must filter by it. Add
automated cross-user tests.

------------------------------------------------------------------------

## 15. Example migration outline

Create migrations in this order:

1.  Enable required extensions (e.g. `pgcrypto`; `citext` only if
    selected).
2.  Create `users`.
3.  Create `user_preferences`.
4.  Create `user_consents`.
5.  Create `emotions` and `triggers`.
6.  Create `mood_entries`.
7.  Create mood join tables.
8.  Create `journal_prompts` and `journal_entries`.
9.  Create `journal_attachments`.
10. Create `chat_sessions` and `chat_messages`.
11. Add indexes and constraints.
12. Seed controlled vocabularies with stable slugs.

Do not create deferred tables for cycle, providers and advanced
notifications until their product scope and consent requirements are
accepted.

### Example SQL (illustrative baseline)

``` sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    oidc_issuer TEXT NOT NULL,
    oidc_subject TEXT NOT NULL,
    email TEXT,
    email_verified BOOLEAN NOT NULL DEFAULT FALSE,
    display_name TEXT,
    timezone TEXT NOT NULL DEFAULT 'Asia/Kolkata',
    locale TEXT NOT NULL DEFAULT 'en-IN',
    status TEXT NOT NULL DEFAULT 'active'
        CHECK (status IN ('active', 'deletion_pending', 'deleted', 'suspended')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_login_at TIMESTAMPTZ,
    UNIQUE (oidc_issuer, oidc_subject)
);

CREATE TABLE mood_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    period TEXT NOT NULL CHECK (period IN ('current', 'daily_reflection')),
    mood_score SMALLINT NOT NULL CHECK (mood_score BETWEEN 1 AND 10),
    energy_score SMALLINT CHECK (energy_score BETWEEN 1 AND 10),
    stress_score SMALLINT CHECK (stress_score BETWEEN 1 AND 10),
    description TEXT,
    local_date DATE NOT NULL,
    timezone TEXT NOT NULL,
    recorded_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_mood_entries_user_recorded
    ON mood_entries (user_id, recorded_at DESC);

CREATE INDEX idx_mood_entries_user_local_date
    ON mood_entries (user_id, local_date DESC);
```

This SQL is a starting example, not a complete migration set. Add the
remaining tables, constraints, deletion behavior and tests before using
it outside local development.

------------------------------------------------------------------------

## 16. Data lifecycle and retention matrix

  --------------------------------------------------------------------------
  Data              Collection        Access            Retention/deletion
  ----------------- ----------------- ----------------- --------------------
  Account identity  Sign-in           User, limited     Account lifecycle
                                      operations        

  Mood entries      User-entered      User; AI only     User-controlled
                                      with consent      deletion

  Journal entries   User-entered      User; AI only     User-controlled
                                      with both         deletion
                                      permissions       

  Chat messages     User/AI           User; limited     Configurable
                                      service           retention
                                      processing        

  AI summaries      Derived           AI context        Delete/rebuild with
                                      builder only if   source
                                      allowed           

  Calendar tokens   OAuth             Backend           Revoke/disconnect
                                      integration only  

  Calendar event    Provider sync     User; AI only     Sync
  cache                               with separate     expiry/disconnect
                                      consent           

  Cycle data        Explicit opt-in   User; restricted  Independent deletion
                                      services          

  Attachments       User upload       Owner via signed  Delete object and
                                      access            derived copies

  Logs              Operational       Authorized        Short documented
                                      operators         retention; redact

  Backups           System            Restricted        Documented expiry
                                      operations        and restore process
  --------------------------------------------------------------------------

Set actual retention periods after legal, security and operational
review. Do not invent a retention promise that the infrastructure cannot
meet.

------------------------------------------------------------------------

## 17. Query and transaction rules

-   Always parameterize SQL.
-   Pass `context.Context` into repository methods.
-   Bound list queries with pagination.
-   Use transactions for mood entry plus emotion/trigger links.
-   Verify that referenced emotion/trigger IDs are active.
-   Check ownership in the same operation where practical.
-   Avoid N+1 queries for dashboard summaries.
-   Do not return raw database models as API responses.
-   Keep timestamps in UTC; preserve local date/timezone snapshots where
    user experience depends on them.
-   Use optimistic concurrency (`updated_at` or version column) if
    concurrent edits become possible.
-   Avoid unbounded free-text queries.
-   Add statement timeouts for expensive operations.

------------------------------------------------------------------------

## 18. Test data and database testing

Use synthetic seed data: - Multiple users. - Several mood entries across
dates and timezones. - Multiple entries on one date. - Missing dates. -
Multiple emotions and triggers. - Draft and saved journal entries. - Two
chat sessions. - Revoked and granted consent states.

Required tests: 1. User A cannot select User B's mood. 2. User A cannot
update/delete User B's journal. 3. User A cannot read User B's chat
messages. 4. Consent revoked means context builder excludes that source.
5. Entry-level AI permission off excludes that journal entry. 6.
Multiple moods on one local date are allowed. 7. Date range respects
user timezone. 8. Deleting a journal invalidates search and derived
summary. 9. Deleting/disconnecting calendar removes credentials and
event cache as designed. 10. Migrations work from an empty database and
upgrade from previous migration. 11. Foreign keys reject orphan join
records. 12. Invalid mood scores are rejected by database constraints.

------------------------------------------------------------------------

## 19. Implementation order

For the MVP, create only: - `users` - `user_preferences` -
`user_consents` - `emotions` - `triggers` - `mood_entries` -
`mood_entry_emotions` - `mood_entry_triggers` - `journal_prompts` -
`journal_entries` - `chat_sessions` - `chat_messages`

Add `journal_attachments` when attachments are implemented. Defer cycle,
provider directory, calendar cache, notifications, article progress and
advanced AI memory until the corresponding feature is approved.

------------------------------------------------------------------------

## 20. Database Definition of Done

-   Schema is represented by migrations.
-   Foreign keys and check constraints exist.
-   Indexes support actual MVP queries.
-   No private table is accessed without owner scoping.
-   Cross-user access tests pass.
-   Transactions protect multi-table writes.
-   Timestamps and timezone rules are documented.
-   Consent history is auditable.
-   Sensitive data is absent from logs.
-   Export/deletion design includes derived stores and backups.
-   Synthetic seeds are available.
-   Empty-database migration test passes.
-   A reviewer other than the migration author approves schema changes.
