# WellMind Product Requirements Document (PRD)

**Document status:** Baseline v1.0 --- implementation-ready draft\
**Product:** WellMind\
**Team size:** 3 developers\
**Primary clients:** Responsive web application (desktop and mobile
browser)\
**Backend:** Go + Gin\
**Frontend:** React + TypeScript\
**Database:** PostgreSQL\
**Last updated:** 20 December 2026

------------------------------------------------------------------------

## 1. Product summary

WellMind is a privacy-first personal mental-wellness platform. It helps
people record how they feel, reflect on possible influences, recognize
patterns in their own data, journal, learn about emotional well-being,
and access appropriate human support.

WellMind is a wellness and self-reflection product. It is **not** a
medical device, diagnostic system, therapist replacement, emergency
service, or a promise to improve or cure a condition.

### 1.1 Product vision

Help a person move through a simple loop:

1.  **Notice:** Record their current mood or their overall mood for the
    day.
2.  **Describe:** Name emotions, intensity, energy/stress and optional
    context.
3.  **Reflect:** Explore what may have influenced the feeling without
    assuming causation.
4.  **Understand:** Review personal trends over time.
5.  **Act:** Choose a small, user-approved action, learning resource, or
    human support option.
6.  **Review:** Return later and see what they recorded and what they
    learned.

### 1.2 Product principles

-   User agency: the user controls what they record, share, connect and
    delete.
-   Privacy by default: private journal and health-related data are not
    public.
-   No diagnosis: do not label users with disorders or infer a diagnosis
    from mood patterns.
-   No causal overclaiming: correlations are observations, not proof of
    cause.
-   Empathy without manipulation: never shame, guilt, pressure or create
    dependency.
-   Explainability: distinguish user-entered facts, computed trends,
    AI-generated suggestions and verified professional information.
-   Accessibility: keyboard support, screen-reader labels, contrast,
    reduced motion and non-colour cues.
-   Evidence-aware education: cite reputable sources and show
    publication/review dates.
-   Safe failure: if AI, calendar, maps or notifications fail, core mood
    and journal functions still work.

------------------------------------------------------------------------

## 2. Goals, non-goals and success measures

### 2.1 MVP goals

The first release must let a user:

-   Create an account and securely sign in.
-   Complete a short, optional onboarding flow.
-   Record a current mood or overall-day mood.
-   Select one or more emotions and optional triggers.
-   Add an optional description and save the check-in.
-   Create, edit, view and delete private journal entries.
-   View a dashboard with personal mood history and basic summaries.
-   Chat with an AI companion that uses only explicitly permitted
    context.
-   See clear privacy controls, data export/deletion pathways and safety
    messaging.
-   Use the product on common desktop and mobile viewport sizes.

### 2.2 Later goals

-   Google Calendar read integration and event-aware prompts.
-   Calendar visualized with user-recorded moods.
-   Research/learning library with reviewed content and bookmarks.
-   Cycle and PMS symptom logging as a separate opt-in module.
-   Therapist/counsellor discovery with verified listing information.
-   Push/email/in-app notifications with granular controls.
-   Advanced personalized recommendations.
-   Search indexing, richer analytics and production AWS infrastructure.

### 2.3 Non-goals for the first release

-   Clinical diagnosis, treatment plans, risk scoring or medication
    advice.
-   Emergency dispatch, crisis monitoring or guaranteed human response.
-   Social feed, public profiles, follower system or public sharing of
    journals.
-   Therapist booking/payment marketplace.
-   Predictive menstrual or ovulation claims.
-   AI-generated medical/research articles presented as authoritative.
-   Microservices, Kubernetes, event streaming platform or multi-region
    deployment.
-   Full offline synchronization.
-   Native iOS/Android applications.
-   Unreviewed user-generated therapist listings.

### 2.4 Product success metrics

Measure product quality without optimizing for addictive engagement.

  -----------------------------------------------------------------------
  Area                    Metric                  Initial measurement
  ----------------------- ----------------------- -----------------------
  Activation              Users completing first  Percentage of
                          check-in                registered users

  Core utility            Successful mood saves   Successful saves /
                                                  attempted saves

  Reliability             API availability and    Server-side metrics
                          error rate              

  Performance             API latency             p50/p95 by endpoint

  Retention               Voluntary return rate   D1/D7/D30, interpreted
                                                  carefully

  Reflection              Journal/check-in use    Counts and
                                                  user-controlled trends

  AI quality              User-rated helpfulness  Optional thumbs up/down

  AI safety               Safety test pass rate   Versioned test suite

  Privacy                 Unauthorized access     Must be zero successful
                          tests                   cross-user reads

  Accessibility           Critical accessibility  Must be zero at release
                          defects                 

  User trust              Consent comprehension / Optional survey
                          privacy feedback        
  -----------------------------------------------------------------------

Do not use time-in-app, message count or notification click-through as
the primary definition of success.

------------------------------------------------------------------------

## 3. Target users and user needs

### 3.1 Primary user groups

1.  People who want a lightweight daily emotional check-in.
2.  Students and early-career professionals managing everyday pressure
    and transitions.
3.  People who want to journal but benefit from guided prompts.
4.  People who want to understand their own emotional patterns without
    being diagnosed.
5.  People seeking reliable educational material or a route to
    professional support.

These are product audiences, not clinical categories. Do not assume a
user belongs to a group based on gender, age, writing style or mood.

### 3.2 Core user stories

**Account and onboarding** - As a user, I can create an account and sign
in securely. - As a user, I can skip optional onboarding questions. - As
a user, I can choose my name, timezone, language and preferences. - As a
user, I can see and change what data features may access.

**Mood check-in** - As a user, I can say how I feel right now or how I
felt overall today. - As a user, I can select multiple emotions. - As a
user, I can select a possible trigger or choose "not sure". - As a user,
I can write a free-text note or save without one. - As a user, I can
edit or delete my entry. - As a user, I can make more than one "current"
check-in in a day without overwriting another.

**Journal** - As a user, I can create a private entry. - As a user, I
can save a draft and return later. - As a user, I can add a title, body
and optional mood association. - As a user, I can search my own
entries. - As a user, I can delete an entry permanently through a clear
flow. - As a user, I can decide separately whether an entry may be used
as AI context.

**Dashboard** - As a user, I can see my mood history over 7, 30 and 90
days. - As a user, I can distinguish missing data from neutral mood. -
As a user, I can see emotion frequency and user-reported triggers. - As
a user, I can understand how a chart was calculated. - As a user, I can
correct or delete source entries and see derived summaries update.

**AI companion** - As a user, I can start a conversation without sharing
my journal. - As a user, I can enable/disable specific context
sources. - As a user, I can ask the AI to explain what context it
used. - As a user, I can clear a conversation and manage stored
conversation history. - As a user, I receive supportive, non-judgmental
responses that do not diagnose me. - As a user, I am directed to
appropriate human or emergency support when needed.

**Calendar** - As a user, I can connect Google Calendar using a clear
consent screen. - As a user, I can disconnect it and revoke access. - As
a user, I can choose which calendars are included. - As a user, I can
view upcoming events and recorded moods. - As a user, I can keep event
titles/details out of AI context.

**Cycle tracking** - As a user, I can opt in or not use the feature at
all. - As a user, I can record dates and symptoms manually. - As a user,
I can delete cycle data independently. - As a user, I see that estimates
are uncertain and not medical advice.

**Professional support** - As a user, I can find nearby support
options. - As a user, I can filter by location, language, speciality and
online/offline availability where reliable data exists. - As a user, I
can see the source and last verification date for listing information. -
As a user, I can report inaccurate information.

------------------------------------------------------------------------

## 4. Information architecture and navigation

### 4.1 Primary navigation

-   Home: dashboard and daily overview.
-   Check-in: mood capture flow.
-   Journal: entries and guided prompts.
-   Companion: AI conversation.
-   Explore: learning library and recommendations.
-   Calendar: mood calendar and connected events.
-   Profile / Settings: account, consent, integrations, notifications,
    privacy and accessibility.

On small screens use a compact bottom navigation for the most-used
destinations and a secondary menu for less frequent settings. Do not
hide privacy controls.

### 4.2 Onboarding flow

1.  Welcome and plain-language product explanation.
2.  Account registration/sign-in.
3.  Display name and timezone (timezone can be inferred then confirmed).
4.  Optional goals: "understand my moods", "build a journaling habit",
    "learn", "find support", "not sure".
5.  Optional notification preferences; default non-essential
    notifications off.
6.  Separate consent choices for AI context, journal context, calendar,
    cycle tracking and analytics where applicable.
7.  Land on dashboard with a clear first-check-in action.

Do not make sensitive questions mandatory. Do not require a user to
disclose a diagnosis, gender, sexuality, trauma, medication or
reproductive status.

------------------------------------------------------------------------

## 5. Functional requirements

### 5.1 Authentication and account

-   Support OIDC-based sign-in through a trusted identity provider.
-   Validate issuer, audience, signature, expiry, nonce and state.
-   Use secure session/token handling; do not store long-lived secrets
    in browser local storage.
-   Support logout, session revocation and account deletion.
-   Provide verified email handling if email/password is supported.
-   Apply rate limits and abuse protection to authentication endpoints.
-   Store only identity attributes needed by the product.
-   Provide a user data export process.
-   Record consent version, purpose, timestamp and revocation.

### 5.2 Mood check-in

**Fields** - Entry ID and user ID. - Mood score (recommended 1--10;
define anchors in UI). - Entry period/type: `current` or
`daily_reflection`. - Recorded timestamp and user's local
date/timezone. - One or more emotion IDs. - Zero or more trigger IDs. -
Optional free-text description. - Optional energy and stress scores
(define consistent scale). - Optional context tags such as sleep, study,
work, relationships or health; user-selected only. - Created/updated
timestamps and deletion state if soft-delete is used.

**Interaction** - Step 1: choose "right now" or "overall today". - Step
2: choose intensity using accessible slider with visible numeric/word
label. - Step 3: choose emotions; multi-select and searchable list. -
Step 4: optionally select "what may have influenced this?" including
"not sure", "prefer not to say" and custom note. - Step 5: optional
description. - Step 6: save; optionally continue to journal. - Allow
skipping optional steps. - Show confirmation and an edit action. - Do
not force positive language or imply a score is good/bad.

**Validation** - Score within defined scale. - Emotion and trigger IDs
must exist and be selectable. - Text length limits and safe rendering. -
Server derives user ID from authenticated identity, never trusts a
client-supplied owner ID. - Duplicate submissions should be handled
safely using idempotency keys where needed.

### 5.3 Journal

-   CRUD operations for private journal entries.
-   Draft and published/saved states.
-   Optional title, rich/plain text body, mood link and prompt source.
-   Attachment metadata stored in PostgreSQL; binary files stored in
    private object storage such as S3.
-   Validate attachment type and size; scan files where appropriate.
-   Signed, short-lived download URLs; never expose public bucket
    objects.
-   Search only within the authenticated user's entries.
-   Explicit separate consent to use journal content as AI context.
-   Deletion must also invalidate derived AI summaries, search indexes
    and caches according to the retention/deletion policy.
-   Autosave should show save state and handle network failures without
    silently losing text.

### 5.4 Dashboard and analytics

Initial charts: - Mood score timeline with date range selection. -
Emotion distribution. - User-selected trigger frequency. - Check-in
count and missing-data indicators. - Optional energy/stress trends if
enabled.

Rules: - Never fill missing days with zero or infer mood. - Clearly
state the number of entries behind a statistic. - Use user-local dates
and timezone. - Explain aggregation (e.g. average of recorded scores). -
Avoid diagnostic labels and predictions. - Recompute or invalidate
derived aggregates when entries change. - Charts must have text
alternatives and accessible data summaries. - Avoid showing correlations
unless sample size and limitations are explained.

### 5.5 AI companion

**Scope** - Supportive reflection, guided journaling, general wellness
education and practical coping ideas. - Help users explore possibilities
through questions rather than assert why they feel something. - Offer
choices, not commands. - Use user-selected tone (e.g. calm, direct,
gentle) without stereotyping by age/gender. - Clearly identify
AI-generated content.

**Context permissions** - Conversation history: user controls
retention. - Mood entries: separate permission. - Journal entries:
separate permission, default off. - Calendar event data: separate
permission; allow titles/details to remain excluded. - Cycle data:
separate explicit permission and excluded by default. - User
profile/preferences: only necessary fields. - Provide "what was shared"
or context transparency UI.

**Technical behavior** - Backend calls AI provider; API keys never reach
browser. - Minimize context sent; retrieve only relevant entries and a
bounded time window. - Redact unnecessary identifiers. - Use structured
internal context with source IDs for traceability. - Apply request
timeout, retry limits, rate limits and usage budgets. - Stream response
safely if using SSE. - Persist conversation messages only according to
user settings and retention policy. - Do not execute arbitrary
model-generated SQL, shell commands or URLs. - Tool calls must be
allowlisted, validated and permission-checked. - Do not let AI change
user data without an explicit confirmation step.

**Safety** - No diagnosis, treatment or medication advice. - No claim
that AI is a human, therapist or always available. - Detect
crisis/self-harm signals using a tested safety workflow. - Respond with
supportive language, encourage immediate contact with local emergency
services/trusted people and show location-appropriate verified resources
where possible. - Do not promise monitoring or intervention. - Avoid
storing detailed crisis inferences beyond what is operationally
necessary. - Provide a clear way to report an unsafe response. -
Human-reviewed safety test cases are required before launch.

### 5.6 Calendar integration

-   Google Calendar integration is optional.
-   Request the minimum OAuth scopes needed; begin with read-only event
    access.
-   Store encrypted refresh tokens server-side, never in frontend
    storage.
-   Allow choosing calendars and disconnecting.
-   Respect revoked/expired grants.
-   Do not assume an event causes a mood.
-   Display events only where the user expects them.
-   AI use of event titles/details must be separately configurable.
-   Use Google event IDs as external references; do not duplicate full
    event data unnecessarily.
-   Handle pagination, sync tokens, token refresh, API quota and
    deleted/changed events.
-   Do not create, edit or delete user events in MVP.

### 5.7 Emotional calendar

-   Display mood entries by the user's local date.
-   Support multiple entries on one day.
-   Use colour plus icon/label/pattern; colour must not be the only
    encoding.
-   Selecting a day opens its entries.
-   Missing check-in is shown as "not recorded", not "bad".
-   Calendar event overlay can be toggled separately from mood history.

### 5.8 Learning / research library

-   Admin-curated content only for initial release.
-   Store title, summary, body, topic, source citations,
    author/reviewer, publication date, review date, reading time and
    content status.
-   Show source links and distinguish peer-reviewed research,
    public-health guidance and editorial explainers.
-   Use editorial review before publication.
-   Avoid AI hallucinated citations; validate every source.
-   Bookmark and track reading progress only if the user opts in.
-   Search can start with PostgreSQL full-text search; introduce
    OpenSearch only when scale/use cases justify it.

### 5.9 Cycle and PMS tracking

-   Entirely optional and separately consented.
-   Do not infer gender or assume all users who menstruate are women.
-   Manual period date and symptom entry.
-   Predictions must be labelled estimates with uncertainty and should
    not be treated as contraception or diagnosis.
-   Do not infer mood causation from cycle timing.
-   Restrict access, logging and analytics; never expose cycle details
    in notifications by default.
-   Provide independent export and deletion.
-   Obtain appropriate legal/privacy review before production.

### 5.10 Therapist / professional discovery

-   Show only legitimate providers or reputable directory sources.
-   Record provider name, credentials as supplied/verified, speciality,
    languages, service mode, address/coordinates, contact, source and
    last verification.
-   Do not claim "verified" without a documented verification process.
-   Clearly state that listings are informational and not an
    endorsement.
-   User location sharing must be optional; offer manual city/postcode
    search.
-   Do not send precise location to third parties without consent.
-   Add report/correction workflow.
-   Crisis resources must be distinct from ordinary therapist discovery.

### 5.11 Recommendations and notifications

-   Recommendations should be optional, explain why they are suggested
    and allow "not useful".
-   Prefer small, low-risk actions such as a break, reflection prompt,
    breathing exercise or reading material.
-   Avoid claiming an activity will cure or treat a condition.
-   User controls channel, quiet hours, frequency and categories.
-   Default non-essential push/email notifications off.
-   No guilt-based copy ("you missed your streak", "we are
    disappointed").
-   Do not include sensitive mood, journal, cycle or event details in
    lock-screen notifications.
-   Support unsubscribe and notification deletion.

------------------------------------------------------------------------

## 6. UX, visual design and accessibility requirements

### 6.1 Visual direction

Aim for a premium, calm, modern and expressive product---not a hospital
portal and not a childish gamified app.

-   Editorial typography and clear hierarchy.
-   Restrained palette with emotion-specific accents.
-   Soft surfaces, considered spacing and consistent radii.
-   Light and dark themes.
-   Subtle transitions; respect `prefers-reduced-motion`.
-   Avoid excessive gradients, confetti, streak pressure and decorative
    clutter.
-   Use empty states that explain what to do next.
-   Loading, error, offline and success states must be designed, not
    left to defaults.

### 6.2 Accessibility

Target WCAG 2.2 AA as the design goal: - Keyboard navigation and visible
focus. - Semantic HTML and correct heading order. - Accessible names for
inputs, icons and controls. - Sufficient contrast. - Screen-reader
announcement for validation and async status. - Slider alternatives and
visible values. - Chart summaries/tables. - No colour-only meaning. -
Reduced motion. - Responsive zoom and text resizing. - Accessible
authentication and error recovery.

### 6.3 Tone and language

Use warm, clear, contemporary language. "Gen Z" should mean natural and
concise---not forced slang, memes or constant cheerfulness. Match the
user's chosen tone and context. Do not say "everything is fine" when it
may not be. Avoid overconfident reassurance.

------------------------------------------------------------------------

## 7. Privacy, security and trust requirements

Treat mood, journal, chat and cycle data as highly sensitive regardless
of the exact legal classification in a jurisdiction.

-   Data minimization and purpose limitation.
-   Explicit, granular consent for integrations and AI context.
-   Consent records with version and revocation.
-   Encryption in transit and at rest.
-   Secrets stored in a secrets manager.
-   Strict user ownership checks on every read/write.
-   Private object storage and short-lived signed URLs.
-   Redaction of personal data from logs.
-   No sensitive request/response bodies in standard logs.
-   Audit access to sensitive administrative functions.
-   Retention and deletion schedule documented.
-   Account export and deletion workflows.
-   Backup retention and deletion implications explained.
-   Vendor due diligence for AI, analytics, maps, email and hosting
    providers.
-   No sale of personal data or use for advertising.
-   No training of external models on private content unless separately
    and explicitly consented to and legally reviewed.
-   Incident response process and contact route.
-   Security review before production.

Legal obligations vary by the user's location and the markets served.
Obtain qualified legal/privacy review before public launch, especially
for health-related data, minors, cycle data, cross-border processing and
provider listings.

------------------------------------------------------------------------

## 8. Roles and permissions

### User

-   Access only their own data.
-   Manage their profile, entries, consent and integrations.
-   Export/delete their data.
-   Control AI context and notifications.

### Content administrator

-   Manage curated learning content.
-   Cannot read private journals or chats by default.
-   Administrative access is limited, audited and documented.

### Support/operations

-   Access operational metadata needed to resolve issues.
-   No routine access to sensitive user content.
-   Break-glass access, if ever necessary, requires authorization, audit
    and a defined incident process.

### Developer

-   Uses synthetic or anonymized development data.
-   Production access is least-privilege and time-limited.
-   Never copies real journals into local development or test fixtures.

------------------------------------------------------------------------

## 9. MVP acceptance criteria

The MVP is not complete until all of the following are true:

1.  A user can register/sign in and sign out.
2.  Authenticated routes reject unauthenticated requests.
3.  User A cannot read, update or delete User B's records by guessing
    IDs.
4.  A user can create, read, edit and delete mood entries.
5.  Multiple check-ins on the same day are supported.
6.  Current mood and daily reflection are distinguishable.
7.  A user can create, edit, search and delete journal entries.
8.  AI context sharing is off unless the user enables it.
9.  AI does not diagnose or claim causal certainty in safety tests.
10. Dashboard values match database fixtures and handle missing dates
    correctly.
11. Errors and loading states are present on core screens.
12. API documentation matches implemented endpoints.
13. Database migrations can create a clean environment.
14. Docker Compose starts the required local services.
15. Automated tests cover core business logic and authorization.
16. Accessibility review finds no release-blocking issue.
17. Privacy notice, consent controls and deletion/export plan are
    present.
18. No production secrets are committed to Git.
19. Backups and recovery expectations are documented before production.
20. Monitoring captures errors and latency without logging sensitive
    content.

------------------------------------------------------------------------

## 10. Risks and mitigations

  -----------------------------------------------------------------------
  Risk                                Mitigation
  ----------------------------------- -----------------------------------
  Scope grows too large               MVP gates and explicit deferred
                                      backlog

  AI gives unsafe advice              Safety policy, evaluations, human
                                      review, disclaimers and escalation

  Sensitive data leaks                Threat modelling, ownership checks,
                                      encryption, redacted logs

  Correlation is presented as cause   Careful wording and statistical
                                      limitations

  Google OAuth becomes complex        Start read-only, narrow scopes,
                                      test token revocation

  Search infrastructure adds overhead PostgreSQL search first; OpenSearch
                                      later

  Team merges conflict                Feature ownership, API contracts
                                      and short-lived branches

  Inconsistent UI                     Design tokens and shared component
                                      library

  Costs grow                          Budgets, rate limits, usage
                                      monitoring and staged AWS adoption

  Incorrect provider information      Source attribution and verification
                                      timestamps
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 11. Release strategy

### Internal alpha

-   Synthetic test accounts.
-   Core authentication, mood, journal and dashboard.
-   No real sensitive data.
-   Feature flags for AI and integrations.

### Closed beta

-   Small invited group.
-   Clear consent and feedback channel.
-   Limited AI usage and transparent data handling.
-   Monitor reliability and safety reports.
-   No claims of clinical effectiveness.

### Public release

-   Security/privacy review completed.
-   Incident response and support process ready.
-   Data export/deletion and backup procedures tested.
-   Provider and research content reviewed.
-   Operational monitoring and cost alerts active.

------------------------------------------------------------------------

## 12. Open decisions to record before implementation

The team must resolve and document: - Identity provider: AWS Cognito,
Auth0 or another OIDC provider. - Whether email/password is required in
MVP. - AI provider/model and data-retention configuration. - Whether
conversation history is retained by default. - Whether AI can access
mood history by default (recommended: no until opt-in). - Journal rich
text format and attachment limits. - Notification channels and default
settings. - Initial deployment environment and budget. - Supported
countries/regions and legal review. - Age eligibility and handling of
minors. - Crisis resource list and maintenance owner. - Whether the
first release is web-only. - Data retention, backup and deletion
timelines.

**Decision rule:** if an item changes data ownership, privacy, API
contracts or deployment architecture, record it in an Architecture
Decision Record (ADR) before implementation.
