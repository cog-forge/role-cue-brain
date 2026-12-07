---
title: Conceptual Domain Model
tags:
  - system
  - domain-model
  - entities
  - relationships
aliases:
  - Domain Model
  - Conceptual Model
---

# Conceptual Domain Model

This document maps the primary business entities of the RoleCue platform and illustrates their conceptual relationships, multiplicities, and boundaries.

> [!note] Conceptual model and applied schema
> The main diagram shows core entities and selected fields. Sections 3–7 describe the applied rubric, Roadmap, Marketplace, guideline and saved setup relationships. For physical columns and constraints, use the [application migrations](https://github.com/cog-forge/rolecue/tree/31903339b2be06a64299b3e4e0ac8e74b893f70a/api/migrations). The frozen academic ERD and Use Case Diagram are reference artifacts for the report.

---

## 1. Conceptual Entity-Relationship Model

```mermaid
classDiagram
    class User {
        +UUID id
        +String name
        +String email
        +Boolean email_verified
        +String image
        +String username
        +String display_username
        +String role
        +Boolean is_locked
        +String lock_reason
        +Timestamp lock_expires_at
        +Boolean two_factor_enabled
        +String company_name
        +String company_website
        +OnboardingStatus onboarding_status
        +Timestamp created_at
        +Timestamp updated_at
    }

    class Account {
        +UUID id
        +UUID user_id
        +String account_id
        +String provider_id
        +String password
        +String access_token
        +String refresh_token
        +String id_token
        +String scope
    }

    class Session {
        +UUID id
        +UUID user_id
        +String token
        +Timestamp expires_at
        +String ip_address
        +String user_agent
        +String impersonated_by
    }

    class Verification {
        +UUID id
        +String identifier
        +String value
        +Timestamp expires_at
        +UUID user_id
    }

    class TwoFactor {
        +UUID id
        +UUID user_id
        +String secret
        +String backup_codes
        +Boolean verified
        +Integer failed_verification_count
        +Timestamp locked_until
    }

    class Wallet {
        +UUID id
        +UUID user_id
        +Integer balance
    }

    class CoinPackage {
        +UUID id
        +String name
        +Integer price
        +Integer amount
        +String currency
        +String description
    }

    class Transaction {
        +UUID id
        +String from
        +String to
        +Integer amount
        +String currency
        +String description
        +TransactionStatus status
        +String payos_order_code
        +Timestamp created_at
    }

    class Level {
        +UUID id
        +String name
        +String description
    }

    class JobDescription {
        +UUID id
        +String raw_text
        +String refinement_note
        +String content_path
        +UUID level_id
    }

    class Requirement {
        +UUID id
        +UUID jd_id
        +String name
        +String target
        +RequirementType type
        +String kind
        +String category
        +String evidence_text
    }

    class RoleProfile {
        +UUID id
        +UUID jd_id
        +UUID candidate_id
        +String title
        +String status
        +Timestamp created_at
    }

    class CoreQuestion {
        +UUID id
        +UUID jd_id
        +String content
    }

    class Inventory {
        +UUID id
        +UUID user_id
        +Integer slot
    }

    class Avatar {
        +UUID id
        +UUID inventory_id
        +String name
        +UUID asset_id
        +String personality
        +Timestamp created_at
        +Timestamp updated_at
    }

    class Voice {
        +UUID id
        +String name
        +Boolean is_active
    }

    class Metric {
        +UUID id
        +String name
    }

    class MetricPercentage {
        +UUID job_posting_id
        +UUID metric_id
        +Float percentage
    }

    class JobPosting {
        +UUID id
        +UUID jd_id
        +UUID recruiter_id
        +String title
        +JobPostingStatus status
        +Boolean review_submitted
        +String reject_reason
        +Integer interview_slot
        +UUID required_avatar_id
        +UUID required_voice_id
        +String location
        +String employment_type
        +Integer salary_min
        +Integer salary_max
        +Integer interview_duration
        +Timestamp created_at
    }

    class Application {
        +UUID id
        +UUID job_posting_id
        +UUID candidate_id
        +String cv_path
        +Timestamp interview_deadline
        +Timestamp decided_at
        +ApplicationStatus status
        +String reject_reason
        +Timestamp created_at
        +Timestamp updated_at
    }

    class Interview {
        +UUID id
        +InterviewType type
        +UUID role_profile_id
        +UUID application_id
        +UUID avatar_id
        +UUID voice_id
        +Decimal score
        +String feedback
        +String record_path
        +String record_status
        +Timestamp started_at
        +Timestamp completed_at
        +String evaluation_status
        +Timestamp evaluation_claimed_at
        +String start_key
    }

    class InterviewQuestion {
        +UUID interview_id
        +Integer position
        +UUID core_question_id
    }

    class ConversationTurn {
        +UUID id
        +UUID interview_id
        +Integer position
        +String question
        +String answer
        +String feedback
    }

    class ScoreDetail {
        +UUID id
        +UUID interview_id
        +UUID metric_id
        +Decimal score
    }

    %% Relationships
    User "1" -- "0..*" Account : credentials
    User "1" -- "0..*" Session : sessions (several concurrent)
    User "1" -- "0..*" Verification : verifications
    User "1" -- "0..*" TwoFactor : two-factor
    User "1" -- "0..1" Wallet : owns (Candidate or Recruiter)
    User "1" -- "0..1" Inventory : owns (Candidate or Recruiter)
    Inventory "1" -- "0..*" Avatar : contains
    User "1" -- "0..*" Transaction : logs (from/to by user id or system, no FK)
    CoinPackage "1" -- "0..*" Transaction : purchased via PayOS (no FK)

    Level "0..1" -- "0..*" JobDescription : categorizes
    JobDescription "1" -- "0..*" Requirement : extracted
    JobDescription "1" -- "0..*" CoreQuestion : generates
    JobDescription "1" -- "0..1" JobPosting : defines requirements
    JobDescription "1" -- "0..1" RoleProfile : targets
    User "1" -- "0..*" RoleProfile : owns (Candidate)
    User "1" -- "0..*" JobPosting : authors (Recruiter)

    JobPosting "1" -- "0..*" MetricPercentage : weights
    Metric "1" -- "0..*" MetricPercentage : weighted in
    JobPosting "0..*" -- "0..1" Avatar : required avatar
    JobPosting "0..*" -- "0..1" Voice : required voice
    JobPosting "1" -- "0..*" Application : receives
    User "1" -- "0..*" Application : submits (Candidate)

    RoleProfile "0..1" -- "0..*" Interview : guides (practice only)
    Application "1" <-- "0..1" Interview : fulfills recruitment interview (via application_id)
    Interview "1" -- "0..*" InterviewQuestion : instantiates
    CoreQuestion "1" -- "0..*" InterviewQuestion : referenced by
    Interview "1" -- "0..*" ConversationTurn : records
    Interview "1" -- "0..*" ScoreDetail : evaluates
    Metric "1" -- "0..*" ScoreDetail : metric score
    Avatar "0..1" -- "0..*" Interview : presents
    Voice "0..1" -- "0..*" Interview : speaks
```

---

## 2. Entity Descriptions & Invariants

### 2.1. Identity, Wallets & Financials
* **`User` (`users`):** Root authentication and identity record managed via Better Auth runtime. Stores basic profile (`name`, `email`, `email_verified`, `image`, `profile_photo_key`), role (`candidate`, `recruiter`, `admin`, text with a CHECK constraint), lock state (`is_locked`, `lock_reason`, `lock_expires_at`), 2FA configuration (`two_factor_enabled`), onboarding status (`onboarding_status`: `pending`, `role_selected`, `completed`), company information (`company_name`, `company_website`), and timestamps directly on the user record. `username`/`display_username` are reserved nullable columns with no login behavior. There are no separate candidate or recruiter profile tables. A profile photo is uploaded through a presigned `profile_photo` upload grant (`POST /profile/photo-uploads`); the profile update attaches it, stores the object key in `profile_photo_key` and serves it from `GET /profile/photos/{owner}/{key}`. An HTTPS `image` URL on an allowed host remains the alternative (migration 000038, PR #176).
* **`Verification` (`verifications`) & `TwoFactor` (`two_factors`):** Better Auth email verification tokens and TOTP two-factor records (secret, encrypted backup codes, verification state, lockout).
* **`Account` (`accounts`) & `Session` (`sessions`):** Better Auth credential tables. `accounts` stores third-party OAuth provider links and hashed local passwords. `sessions` stores active Better Auth session cookie records; a user may hold several concurrent sessions. RoleCue uses session cookies with `/api/auth/get-session` runtime validation; there is no custom JWT/refresh-token rotation layer.
* **`Wallet` (`wallets`):** Personal coin ledger owned individually by an authenticated **Candidate** or **Recruiter** (`user_id UNIQUE`). Holds an integer `balance`. Administrators do **NOT** have a wallet.
* **`CoinPackage` (`coin_packages`):** Fixed coin purchasing tiers available for purchase via PayOS (`name`, integer `price`, integer coin `amount`, `currency`, `description`).
* **`Transaction` (`transactions`):** The unified financial ledger table. Records both real-money PayOS checkout orders (via `payos_order_code`, `currency = VND`) and internal coin balance transfers/refunds (`currency = COIN`) using `from`, `to`, integer `amount`, `currency`, `description`, `status` (`pending`, `success`, `failed`, `cancelled`), and `created_at timestamptz` (indexed, database default). `from` and `to` are text holding a user identifier or the literal `system` counterparty; there are no foreign keys to wallets or coin packages. `created_at` was added in migration 000014 (KAN-191/192/206) and drives date-range reporting (Decision 15).
  * *Accepted Technical Debt Note:* The team explicitly rejected the proposed payment architecture redesign (`payment_orders` + `coin_transactions`). The single unified `transactions` table is the authoritative model for this capstone.

### 2.2. Practice & Simulation Pipeline
* **`Level` (`levels`):** Seniority classification tier (`intern`, `junior`, `mid`, `senior`, `lead`) with a `description`.
* **`JobDescription` (`job_descriptions`):** Persistent job description record storing `raw_text` (pasted text), natural-language `refinement_note`, optional `content_path` (for PDF documents), and optional `level_id REFERENCES levels(id)`. Serves as the requirements foundation for both candidate practice role profiles and recruiter job postings.
* **`Requirement` (`requirements`):** One extracted requirement of a JD (`jd_id`, `name`, `target`, `evidence_text`). Classified by `kind` (`skill`, `technology`, `domain_knowledge`), optional `category` (`programming_language`, `framework`, `database`, `tool`, `technology`, `other`), and optional `type` (`required`, `preferred`). Confirmed requirements are the input to question-bank generation.
* **`RoleProfile` (`role_profiles`):** Candidate practice profile instance linking a candidate (`candidate_id REFERENCES users(id)`) to exactly one target job description (`jd_id UNIQUE REFERENCES job_descriptions(id)`), with a `title` and workflow `status` (`draft`, `analyzing`, `review`, `confirmed`). A Role Profile exists only for Candidate self-practice; Recruiters have no Role Profile.
* **`CoreQuestion` (`core_questions`):** The persistent question bank. "Interview Blueprint" is a conceptual product term only; there is no Blueprint database table. Stores core questions linked to `job_descriptions.id` (`jd_id REFERENCES job_descriptions(id)`).
* **`Interview` (`interviews`):** Concrete interview execution (practice or recruitment). Captures `type` (`practice` or `recruitment`), nullable `role_profile_id REFERENCES role_profiles(id)`, `record_path`, numeric `score`, `feedback`, `avatar_id REFERENCES avatars(id)`, and `voice_id REFERENCES voices(id)`. The live runtime adds nullable `provider_voice_id`, frozen at the first delivered turn (the session's voice, or the default `en-US-JennyNeural`), so a later voice change never alters a past session (migration `000018`).
  * *Role Profile Link:* `role_profile_id` is set for practice and `NULL` for recruitment, enforced by CHECK `type <> 'practice' OR role_profile_id IS NOT NULL`. A recruitment interview belongs to exactly one Job Posting through its Application; its owner is `applications.candidate_id`, and it is presented under the Posting's title rather than a Role Profile name.
  * *Session State:* `started_at`, `completed_at` (null while unfinished), `evaluation_status` (`pending`, `completed`, `failed`) with `evaluation_claimed_at` for the run that owns the evaluation, `record_status` (`none`, `uploading`, `processing`, `ready`, `failed`, `deleted`) for recruitment recordings: `failed` also covers a Candidate who gave up the upload or a recording still `none` 5 minutes or `uploading` 15 minutes after completion; `deleted` means purged 90 days after the final decision. Also `end_reason` (`completed`, `left`, `abandoned`; nullable for sessions ended before migration `000019`, KAN-215). and an optional unique `start_key` (practice start idempotency key).
  * *Recruitment Application Link:* For recruitment interviews, `application_id uuid UNIQUE REFERENCES applications(id)` links the interview to the candidate's application. Enforced via database CHECK constraint: practice $\rightarrow$ `application_id IS NULL`; recruitment $\rightarrow$ `application_id IS NOT NULL`.
  * *Recruitment Slot Invariant:* For recruitment interviews, slot capacity is consumed upon the Candidate's **first successful interview start**, when the Application's single recruitment session is created (`UNIQUE(application_id)`). Reconnects or resumes do not consume additional capacity. Candidates are never charged.
  * *Practice Start Invariant:* A practice start debits 5 coins. Starting again while an unfinished practice session (`completed_at IS NULL`) exists for the same Role Profile returns that session free; a retried start with the same idempotency key (`start_key`) returns the session it created.
* **`InterviewQuestion` (`interview_questions`):** Relational question assignment table mapping each session turn position (`(interview_id, position)`) to its source `core_question_id REFERENCES core_questions(id)`. Replaces unnormalized `blueprint_snapshot` column while ensuring historical interview reproducibility. Since migration `000018_interview_live_turns` (KAN-52, 2026-11-02) it also stores `spoken_text` (the question text actually spoken) and `asked_at`, frozen when the question is first delivered, so a later question-bank edit never rewrites history.
* **`ConversationTurn` (`conversation_turns`):** Granular dialogue unit within an interview session. Captures `interview_id`, `position`, `question`, `answer`, and turn-level `feedback`; since migration `000018` also `kind` (`core` or `follow_up`), `asked_at` and `answered_at`, with `UNIQUE(interview_id, position)` so a retried answer is never stored twice. Rows created before the live runtime keep these timestamps `NULL`. Since KAN-56 (2026-11-03, no new table or migration) the engine writes `follow_up` turns, each stored only once answered and always directly after its core turn. The core question a turn belongs to (`question_number`) is derived from turn order; if turns can ever be inserted out of order, it must become a real column. REST progress counts core questions, while the WebSocket `answered_count` counts every stored turn.
* **`ScoreDetail` (`score_details`):** Integer score per metric for one interview (`UNIQUE(interview_id, metric_id)`).
* **Evaluation & Scoring:** RoleCue persists evaluation outcomes directly in `interviews.score`, `interviews.feedback`, `score_details (interview_id, metric_id, score)`, and `conversation_turns.feedback`. There is no separate `performance_reports` table.

### 2.3. Recruitment Board
* **`JobPosting` (`job_postings`):** The company's Job Description authored by a Recruiter. References `jd_id UNIQUE REFERENCES job_descriptions(id)`, `recruiter_id REFERENCES users(id)`, `required_avatar_id REFERENCES avatars(id)`, `required_voice_id REFERENCES voices(id)` (nullable in the schema while the Posting is prepared; required by the business rule before submission), `title`, and `status` (`pending`, `open`, `intake_closed`, `closed`, `rejected`). Also stores `review_submitted` (whether a `pending` Posting is in the Admin queue), Admin `reject_reason`, descriptive `location`, `employment_type`, `salary_min`/`salary_max`, `interview_duration`, and `created_at`. `interview_duration` is a legacy nullable column: there is no duration setting (Decision 6), and only the Admin moderation view still reads it.
  * **`interview_slot` Field:** Singular integer field representing maximum recruitment interview capacity (maximum number of Candidates that may be approved to proceed into the interview stage). It does **NOT** limit total CV submissions and does **NOT** represent company hiring headcount or final hires. RoleCue does NOT persist or enforce company hiring headcount.
  * **Evaluation Weights (`metrics` & `metrics_percentage`):** Separate from the core-question bank. `metrics` holds `id` and a case-insensitively unique `name` (seeded with the five baseline metrics); `metrics_percentage` is keyed by `(job_posting_id, metric_id)` with a floating-point `percentage`. Recruiters may save a subset of metrics with percentages totaling 100% via `metrics_percentage (job_posting_id, metric_id, percentage)`. Without custom rows, compute effective equal-split defaults on read (currently five active metrics at 20% each); do not persist default rows. `configured=false` and `using_defaults=true` are valid, and Admin approval must not require customization. Editing is allowed in `pending`/`rejected`, locked in `open`/`intake_closed`/`closed`, subject to the finalized technical state mapping (Decision 13a).
  * **Intake Lifecycle:**
    * **Preparation & Submit for Review:** A new Posting is `pending` with `review_submitted = false`. The Recruiter generates the core-question bank once, edits it while `pending` or `rejected`, and explicitly submits the Posting for review (`review_submitted = true`), which requires a non-empty bank. Only submitted Postings are in the Admin queue; deleting the last question withdraws the submission. A `rejected` Posting is corrected and resubmitted.
    * **Ratified Publication Gate (2026-10-20):** Recruiter prepares and submits the Posting for moderation; Admin approves; Recruiter funds `interview_slot` with wallet coins, and successful funding is the Recruiter's Open Intake action (intake opens in the same step). Coin debit, unified `transactions` ledger entry, and `job_postings.interview_slot` update must be atomic and idempotent, with no partial effects or duplicate charges/capacity and no PayOS call. Funding happens exactly once per Posting at 1 coin per slot; there are no top-ups (same-count repeats charge nothing, a different count is refused).
    * **Intake Open:** Public discovery and applications require moderation approval and successful funding. Intake is open exactly when `status = 'open' AND interview_slot IS NOT NULL`; `status = 'open'` alone means approved (see the mapping below). Decision 13b's account-lock visibility restrictions also apply. Candidates may submit an unlimited number of Applications/CVs, immediately visible to the Recruiter in **View Application Detail**.
    * **Schema & Persistence Mapping (Settled 2026-10-29):** The enum contains only `pending`, `open`, `intake_closed`, `closed`, and `rejected`; no `approved` value or independent `intake_status` column is added. Admin approval sets `status = 'open'`. A Posting with `status = 'open' AND interview_slot IS NULL` is **approved but not yet open**: not listed on the job board, public detail not reachable, applications refused (`INTAKE_NOT_OPEN`); the owning Recruiter and Admin still see it as approved, awaiting funding. Successful funding is the Recruiter's Open Intake action: setting `interview_slot` opens intake in the same step, with no separate Open Intake endpoint or button (Decisions 13/16).
    * **Implementation:** Admin approval sets `open` with `interview_slot` unset. Successful funding opens intake in the same operation. Candidate discovery and submission require `status = 'open' AND interview_slot IS NOT NULL`, subject to the Recruiter's effective lock. The API checks funding before CV upload and again under the Posting lock at insert (Decisions 13/13b, PR #73).
    * **Close Intake:** Manual Recruiter action (`Close Job Posting Intake`) or automated System Handler action (`Close Job Posting When Meet Configured Limitation` when approved count reaches `interview_slot`). Transitions posting to `intake_closed` and automatically sets all unscreened/unapproved applications (`pending`) to terminal `rejected`. Already-approved candidates retain interview eligibility within their 24-hour deadline. Closing intake itself refunds nothing; it then evaluates terminal close in the same transaction, so a Posting with no Application still in progress (including one with zero Applications) closes at once and the refund comes from that terminal-close step. Closing an `intake_closed` or `closed` Posting again succeeds without change. There is **NO Reopen Intake** flow.
    * **Terminal Job Posting Close:** Automatically reached from `intake_closed` when no application is still `pending`, `interview_eligible`, or `interviewed` (every application in scope is `approved` or `rejected`, or there are none). Transitions posting to `closed`. Automatically triggers `Refund unused JP Candidate Slot`, crediting `interview_slot` minus consumed recruitment sessions (1 coin per slot) to the Recruiter's wallet as internal coins, exactly once on that transition; an unfunded Posting refunds nothing. There is **NO manual End Recruitment** command.
* **`Application` (`applications`):** The Candidate's application to a `JobPosting`.
  * **Fields:** `job_posting_id`, `candidate_id`, `cv_path`, `interview_deadline`, `status` (`pending`, `interview_eligible`, `interviewed`, `approved`, `rejected`), `reject_reason`, `created_at`, `updated_at` and `decided_at` (the terminal decision timestamp). Note that `applications` exists before the interview occurs and does **NOT** hold an `interview_id`; recruitment interviews link back to applications via `interviews.application_id`.
  * **Intake Submission:** Candidates submit CV/resume while intake is `open`; unlimited submissions permitted.
  * **CV Screening:** Recruiter reviews CV in **View Application Detail** and approves at most `interview_slot` Candidates (`interview_eligible`). CV approval grants eligibility without consuming a prepaid slot. Approval calculates and persists `interview_deadline = approval_time + 24 hours` (`approval_time` is conceptual/event-time only; only `applications.interview_deadline` is persisted).
  * **Interview Deadline Enforcement:** A Candidate must complete the recruitment interview before `interview_deadline`. Merely starting the interview before the deadline is insufficient. Once the deadline passes, further answers and completion are refused. If a Candidate fails to complete their interview before `interview_deadline`, the System Handler automatically marks the application as terminal `rejected`.
  * **Hard-Gated Final Decisions:** Recruiter final Approve/Reject decisions are **HARD-GATED until MAX(interview_deadline)** across all interview-eligible applications for that posting, evaluated on the database clock; only an `interviewed` application can receive one. After the gate, the Recruiter renders final **Approve / Reject Application** decisions (`approved` or `rejected`) consolidated directly inside **View Application Detail**.

### 2.4. Audio-Visual Presentation & Avatar Inventory
* **`Inventory` (`inventories`):** Personal avatar inventory record owned by a **Candidate or Recruiter** (`user_id UNIQUE REFERENCES users(id)`), tracking allocated storage capacity `slot` (CHECK `slot >= 0`). Ratified on **2026-10-20**: every Candidate and Recruiter starts with **3 storage slots**; Admin has no personal inventory. This is a product allocation requirement, not a claim about a database default. Each saved avatar occupies one slot; avatar creation only checks capacity (refused with `INVENTORY_FULL` when full) and is not charged, as there is no separate generation fee (settled 2026-10-27, Decision 7). Users can purchase additional capacity using wallet coins at 1 coin per slot (1–10 per purchase, debited atomically through the shared ledger); purchased slots are permanent and deleting an avatar frees its slot. The frontend reads actual capacity from the authoritative API.
* **`Avatar` (`avatars`):** Inventory-owned interviewer model selection, with `inventory_id`, `asset_id`, name and personality. The VRM object key is stored on the referenced `avatar_assets` row and can be shared by other owned copies (migration 000036).
* **`Voice` (`voices`):** Voice configuration sourced from external TTS providers (`name`, `is_active`, nullable `provider`, `provider_voice_id`, `locale`, `gender`; migration `000017_voice_provider`, 2026-10-30). `provider` and `provider_voice_id` are set together (CHECK), and `(provider, provider_voice_id)` is unique when present; for Azure AI Speech, `provider_voice_id` is the voice `ShortName` (e.g. `en-US-AvaNeural`). Voices created before the provider sync keep these columns `NULL` and remain valid. Curated and managed by Administrators.


---

## 3. Rubric Extension — Decision 24 (Applied: migrations 000032 and 000034)

Two configuration tables are applied by migration 000032: rubrics and rubric_criteria. core_questions adds rubric_id and expected_answer TEXT. Metrics and metrics_percentage remain. Per-criterion results are stored by migration 000034 (applied 2026-11-12): the interview_criterion_scores table plus the result columns listed below; they are engineering additions, not snapshot/configuration tables. Status note (2026-11-14): the implemented shape follows; the original proposals that differ are called out inline.

```mermaid
erDiagram
    USERS o|--o{ RUBRICS : "owns private templates"
    RUBRICS ||--|{ RUBRIC_CRITERIA : contains
    METRICS ||--o{ RUBRIC_CRITERIA : classifies
    RUBRICS o|--o{ CORE_QUESTIONS : "assigned while drafting"
    CORE_QUESTIONS ||--o{ INTERVIEW_QUESTIONS : assigned
    INTERVIEW_QUESTIONS ||--o{ INTERVIEW_CRITERION_SCORES : "criterion results"
    RUBRIC_CRITERIA ||--o{ INTERVIEW_CRITERION_SCORES : assessed
    INTERVIEWS ||--o{ SCORE_DETAILS : "session metric scores"
    METRICS ||--o{ SCORE_DETAILS : dimension
```

- rubrics: id, name, question_type, scope(system/recruiter), owner_id, is_active; optional description/timestamps follow normal conventions. Admin manages system scope; Recruiter owns private scope.
- rubric_criteria: id, rubric_id, metric_id, name, max_points, scoring_guide and ordering. Exactly one metric per criterion.
- core_questions: expected_answer is private reference content; rubric_id links a reusable guide. Neither is candidate-editable or a new Blueprint table.
- interview_criterion_scores (000034): primary key (interview_id, question_position, rubric_criterion_id); points (0..max_points, CHECK >= 0; the service checks the maximum), evidence (verbatim quote) with evidence_turn_position, and feedback. Composite FK to interview_questions(interview_id, position) ON DELETE CASCADE and to conversation_turns for the evidence turn; FK to rubric_criteria is RESTRICT. A follow-up turn position is not assumed to equal its core assignment position. Evidence is required unless the points are 0.
- interview_questions.score: numeric(5,2), explanatory normalized whole-question total (100 x earned / max over the question's criteria); NULL for a question that was not graded.
- score_details.score: numeric(5,2), session metric aggregate, not criterion score; NULL for a weighted metric no graded question assessed (listed, never counted as 0). 000034 also adds score_details.weight (the weight the overall used, including the equal-split defaults that are stored nowhere else) and question_count (graded questions that assessed the metric).
- interviews.score: numeric(5,2), weighted overall of session metrics, not mean of whole-question totals; NULL when withheld. interviews.score_outcome is complete, partial or withheld (NULL for evaluations made before rubric grading); interviews.score_withheld_reason is one of missing_metric_coverage, partial_session, no_answers, no_gradable_questions, set exactly when the outcome is withheld (CHECK constraints keep outcome, score and reason consistent).
- Seed (000032 + 000034): 4 system rubrics with 14 + 5 = 19 criteria. 000034 added cross-cutting criteria (Answer Relevance and Communication Clarity) to the system templates so a practice session weighted equally over the catalog is not withheld only for those two metrics; template totals are now 14 / 14 / 12 / 10 points, so the first rubric no longer equals the worked example R01 of the spec.

No snapshot/version tables or separate expected-points table. Lock referenced definitions/question metadata at approval/start; archive prevents new use and preserves valid existing references. Expected-answer/criteria points are never backfilled into historical sessions. Disposable dev DB reset is allowed at implementation time, not executed by this document.

For formulas, worked rows and the implementation notes, use [[01_Domains/Evaluation/Scoring-Rubrics-Spec|the rubric spec]] (section 13) instead of inferring behavior from this diagram. The formal ERD/report still needs owner reconciliation; this diagram does not claim its source artifact has been changed.

## 4. Learning Roadmap Extension — Decision 25 (Applied by migration 000035, 2026-11-13)

> [!note] Status 2026-11-14
> Backend and UI are on `main` (PRs #152 and #159). KAN-357 has API acceptance evidence and still needs a manual browser end-to-end run. The structure below is what migration 000035 applied. Details and decisions: [[01_Domains/Learning-Roadmap/Learning-Roadmaps-Spec|spec section 13]].

One role_profiles row owns one roadmaps row; ordered roadmap_items hold topics; roadmap_assessments links a topic to a graded interview_questions assignment. core_questions.roadmap_item_id (FK, ON DELETE SET NULL) and interviews.focus_item_id (FK RESTRICT; CHECK: only practice sessions may have a focus) are the two nullable columns added. Ownership is through the Role Profile; no independent user/goal linkage or snapshot/version tables. generation_status is stored, learning_status/topic score/progress are derived. No archived_at or topic editor in MVP.

```mermaid
erDiagram
    ROLE_PROFILES ||--|| ROADMAPS : owns
    ROADMAPS ||--o{ ROADMAP_ITEMS : ordered_topics
    ROADMAP_ITEMS ||--o{ CORE_QUESTIONS : primary_topic
    ROADMAP_ITEMS ||--o{ ROADMAP_ASSESSMENTS : evidence
    INTERVIEW_QUESTIONS ||--o| ROADMAP_ASSESSMENTS : graded_assignment
    ROADMAP_ITEMS o|--o{ INTERVIEWS : practice_focus
```

Cross-profile/recruitment mappings are forbidden: the database enforces it with two plpgsql triggers (a question's topic must belong to the profile of the question's JD; a session's focus must belong to the session's Role Profile) and a CHECK that only practice sessions carry a focus. roadmap_assessments has UNIQUE(interview_id, question_position), composite FK to interview_questions ON DELETE CASCADE and RESTRICT FK to the topic. Existing Role Profiles got a pending Roadmap row from the migration. A generation is fenced by roadmaps.updated_at. Regeneration before any practice session replaces topic/bank mapping together; used structure is preserved. The new job roadmap.catchup (System Handler) links evaluated practice results that the evaluation hook missed; Roadmap generation is a new use of the question-bank AI route, with no new AI task. See [[01_Domains/Learning-Roadmap/Learning-Roadmaps-Spec|the detailed approved spec]] for all fields, five-question/80 threshold, examples, resume/charge, and privacy behavior. Formal SRS/ERD/UC reconciliation is a documentation-owner task and does not silently renumber frozen artifacts.

## 5. Minimal Avatar Marketplace — Decision 26

Migration 000036 adds `avatar_assets` (file, creator, status) and `avatar_listings` (seller, asset, content, price, moderation). `avatars.asset_id` references the asset, which now holds `model_path`. Marketplace purchases use existing wallet and ledger records.

```mermaid
erDiagram
    USERS o|--o{ AVATAR_ASSETS : created_by
    AVATAR_ASSETS ||--o{ AVATARS : shared_model
    INVENTORIES ||--o{ AVATARS : owns_copy
    AVATAR_ASSETS ||--o| AVATAR_LISTINGS : listed_as
    USERS ||--o{ AVATAR_LISTINGS : sells
```

Marketplace API and UI are on `main` (PRs #155–158, #160 and #163). KAN-375 tracks end-to-end acceptance. Delisting stops new purchases and existing copies stay usable. Shared assets are kept while an avatar or listing references them. See [[01_Domains/Avatar-Marketplace/Avatar-Marketplace-Spec|the Marketplace spec]].

## 6. Interview Behavior Guidelines — Decision 27 (Implemented 2026-11-11)

```mermaid
erDiagram
    USERS ||--o{ INTERVIEW_BEHAVIOR_GUIDELINES : "saved by (audit, no FK)"
    INTERVIEW_BEHAVIOR_GUIDELINES o|--o{ INTERVIEWS : "snapshot at session start"
```

- interview_behavior_guidelines: append-only versions (version, tone, question_length, follow_up_max nullable, follow_up_focus, avoid_topics array, updated_by, created_at). The highest version is current; no row means defaults. `updated_by` is a plain column so the audit row outlives the account.
- interviews.behavior_guideline_id: nullable reference set when a session starts; NULL means the defaults the session ran under. Completed interviews are never rewritten.

## 8. Tables Added After the Roadmap and Guideline Work (migrations 000040 to 000044, 2026-12-06 to 2026-12-07)

The schema now has 41 application tables and 58 foreign keys (migration 000044). Six enum types are unchanged.

- application_ai_advice (000040): one row per Application (PK = `application_id`, CASCADE): `verdict` (`hire`/`no_hire`), `confidence`, `summary`, `strengths[]`, `concerns[]`, `explanation_source` (`model`/`scores`), `decision_model`, `created_at`. Advice only.
- business_settings (000041): append-only versions holding the 11 Admin-editable values and `updated_by` (no FK). `job_postings.interview_slot_price` (nullable) stores the price paid at funding so refunds use it.
- applications.interview_reminder_sent_at (000042): when the deadline reminder mail was sent; NULL = not reminded.
- interviews.end_reason (000043): the check now also allows `timed_out`. `job_postings.interview_duration` is the interview time limit (1–120 minutes).
- application_video_analyses (000044): one row per Application (PK = `application_id`, CASCADE; `interview_id` CASCADE): `status` (`queued`, `running`, `succeeded`, `failed`), `requested_by`, `attempts` 1–3, `operation_url`, `summary`, `events` jsonb, `usage` jsonb, `failure_reason`, timestamps. `recruiter_access_audit.action` also allows `video_analysis_view`.
