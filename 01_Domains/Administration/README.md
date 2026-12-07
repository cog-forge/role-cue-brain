---
title: Administration and Governance Domain
tags:
  - domain
  - administration
  - governance
  - voice-profiles
  - oversight
  - audit
aliases:
  - Administration Domain
  - Admin Domain
---

# Administration & Governance Domain

The **Administration & Governance Domain** provides the operational, supervisory, and configuration controls required to manage user accounts, review submitted job postings, inspect operational interview sessions, configure interviewer behavior guidelines, curate TTS voice profiles, and audit platform financial transactions.

---

## 1. Purpose

Empower platform administrators with centralized governance tools to enforce account security, maintain job posting quality, oversee operational interview sessions, configure the intended behavior of the AI interviewer through guidelines, curate voice synthesis options, and audit financial revenue records.

---

## 2. Core Concepts

* **Account Governance:**
  Administrative oversight of Candidate and Recruiter accounts. Supports account search and filtering, along with security locking and unlocking.
* **Job Posting Moderation:**
  Supervisory review of Job Postings submitted by Recruiters. Supports viewing, filtering, and approving or rejecting Job Postings. Only Postings the Recruiter has explicitly submitted for review (with a grading-ready bank and sufficient metric coverage) enter the moderation queue; a `pending` Posting still in preparation does not. Approval is a moderation decision that sets `open`; public availability and applications additionally require successful wallet-coin funding, which opens intake. Admin still sees an approved, unfunded Posting as approved, awaiting funding.
* **Admin Dashboard:**
  Read-only overview of accounts, posting and application status, interview activity and finance. It compares the current and previous 7-, 30- or 90-day windows (30 by default) for windowed counts. Status totals and failed evaluations are all-time. The overview returns aggregates only (PR #172).
* **Interview Session Operational Oversight:**
  Supervisory access to interview session records. Enables searching, filtering, and inspecting operational session metadata and diagnostics.
  * **Privacy Invariant:** Operational oversight does **not** grant Administrators access to recruitment audio/video recordings or conversational transcripts.
* **Configure Interview Behavior Guidelines:**
  Mandatory registered capability, ratified on **2026-10-20**: an authorized Admin configures guidelines that influence the intended behavior of the AI interviewer. Five bounded fields (tone, question length, follow-up maximum, follow-up focus, topics to avoid), append-only versions and application to new sessions only are settled by Decision 27 and implemented (KAN-276); the Admin screen is `/admin/interview-guidelines` (Decision 16.6, Decision 27).
* **Voice Profile Catalog Management:**
  Administrative management of Text-to-Speech (TTS) voice profiles made available during session configuration. Supports viewing voice profiles, fetching new voice profiles from TTS providers (sync), reactivating a voice (`PATCH /admin/voices/{id}/activate`) and deleting obsolete voice profiles.
* **Financial Audit & Reporting:**
  Administrative oversight of platform revenue. Supports viewing and filtering unified financial transactions (`transactions` table, recording real-money PayOS orders and internal coin movements) and generating revenue reports. Revenue is the sum of the `VND` amounts of successful PayOS top-ups; internal `COIN` movements (practice fees, slot funding, avatar storage, refunds) are not revenue. The transaction list, revenue summary and CSV export accept an optional `date_from`/`date_to` window on `transactions.created_at` (`[date_from, date_to)`, RFC 3339 with an offset; invalid, duplicate or reversed values return 400 `VALIDATION_ERROR`); the list sorts newest first. `/admin/billing` and `/admin/revenue` share a time-window selector (All time by default, Today, Last 7 days, Last 30 days, This month, Custom range) in Vietnam time (UTC+07:00); a custom range covers inclusive calendar days. Responses carry `created_at` in UTC; the CSV adds a `Created At (UTC+07:00)` column. Added in migration 000014 (KAN-191/192/206) (Decision 15).
* **Business Settings (Decision 28, 2026-12-06):**
  An Admin edits 11 bounded numbers without a deploy: practice, avatar-slot and interview-slot prices, Marketplace minimum and maximum listing prices, core questions, follow-ups per question, question bank size, minimum questions per Roadmap topic, abandoned-session minutes and stale-recording grace minutes. Append-only versions in `business_settings` with `expected_version` conflict control (`GET/PUT /admin/business-settings`). Fixed and not editable: evaluation weight total, LLM daily budget, avatar quota, retention periods, minimum JD length.
* **Capabilities Excluded from Frozen Scope:**
  * *Unrestricted Raw LLM System-Prompt Editing:* A general-purpose raw-prompt editor is not authorized by the ratified Interview Behavior Guidelines capability.
  * *LLM Provider Configuration Management:* Provider configuration controls are not included by the guideline decision.
  * *Evaluation Limits:* System rubric-template curation is newly ratified by Decision 24; unrestricted editing of posting weights, private recruiter rubrics and historical candidate scores remains excluded.
  * *Interview Feature Configuration / Runtime Toggles:* System-wide configuration of interview features and runtime toggles is excluded from current scope.
  * *Coin Package Pricing Administration:* Administrative editing of coin package (PayOS tier) pricing is excluded from current scope. (Practice, slot and Marketplace listing prices are editable since Decision 28.)

---

### System Scoring Rubric Catalog — new agreed scope

Decision 24 explicitly adds Admin curation of structured system rubrics/criteria and metric mappings, subject to reference/immutability rules. Recruiters manage their own private rubrics. This narrowly supersedes the old exclusion on system rubric templates; Admin still cannot edit posting weights, private recruiter templates or historical AI scores by inference. The Admin screens and API are implemented (2026-11-11); see [[01_Domains/Evaluation/Scoring-Rubrics-Spec|Barem/metric scoring spec]].


## 3. Actors Involved

* **Administrator:** Privileged platform operator exercising governance authority across platform domains.
  * Configures Interview Behavior Guidelines under Admin authorization; completed historical interview results remain unchanged.
  * **Boundary Restriction:** Administrators do **NOT** have a personal coin wallet or personal avatar inventory. Registered User inheritance does not confer wallet or inventory ownership to an Admin.

---

## 4. Main Domain Flow

```mermaid
flowchart TD
    ADMIN["Administrator"] --> CONSOLE["Admin Governance Console"]

    CONSOLE --> ACC["Account Governance<br/>(View/Filter Accounts, Lock/Unlock)"]
    CONSOLE --> JP["Job Posting Moderation<br/>(View/Filter Postings, Approve/Reject)"]
    CONSOLE --> SESS["Session Operational Oversight<br/>(Search/Filter Sessions, Inspect Metadata)"]
    CONSOLE --> GUIDE["Configure Interview Behavior Guidelines<br/>(Admin authorization required, Decision 27)"]
    GUIDE -.->|"Influences intended behavior"| INTERVIEW["AI Interviewer<br/>(fixed prompt sentences for follow-ups, Decision 27)"]
    CONSOLE --> RUBRIC["System Scoring Rubric Catalog<br/>(Decision 24, implemented 2026-11-11)"]
    CONSOLE --> VOICE["Voice Profile Management<br/>(View Profiles, Fetch from TTS Provider, Delete)"]
    CONSOLE --> FIN["Financial Audit<br/>(Inspect Transactions, Generate Revenue Report)"]
```

---

## 5. Business Rules & Invariants

1. **Admin Scope Boundaries (What Admin Manages vs. Does NOT Manage):**
   * **Admin DOES manage:** Interview Behavior Guidelines, business settings (Decision 28), provider-sourced Voice Profiles (viewing, fetching from provider APIs, deleting), account lock/unlock, job posting moderation, operational session metadata, and payment transaction audits.
   * **Admin does NOT manage:** 3D avatar meshes or 3D background presets (which are built-in platform presets).
   * **No Wallets or Avatar Inventories:** Administrators do not hold personal coin wallets or personal avatar inventories.
   * **No Recruitment Recording Access by Inference:** Session operational oversight does not grant Admin access to applicant recruitment audio/video recordings or transcripts, which are private to the owning Recruiter.
   * **No Dispute Queues:** The platform does not model refund dispute adjudication queues or cash refund forms. Unused slot refunds execute automatically as internal coin movements (`Refund unused JP Candidate Slot`) upon terminal Job Posting auto-close.
2. **Immediate Account Revocation & Notification:**
   * Locking a user account immediately invalidates active sessions and causes Go API middleware to deny subsequent authenticated actions.
   * **Lock/Unlock Notification:** Account lock/unlock operations should trigger transactional email notifications through the configured Email Provider.
   * **Decoupling Invariant:** Successful account state transitions in the database must **never** depend on successful email delivery; network timeouts or email dispatch errors do not roll back the lock/unlock state. The service attempts email dispatch after a successful state change; delivery depends on the configured provider.
3. **Candidate Session Privacy:**
   Administrative session oversight is focused on operational diagnostics and session status. Unrestricted administrative browsing of candidate practice content is bounded by privacy invariants.
4. **Historical Evaluation Integrity:**
   Configuring Interview Behavior Guidelines must **never** retroactively alter or recalculate completed interview results or historical Performance Reports. Decision 27 applies a saved guideline version to new interviews; structured system rubric curation is separately ratified by Decision 24.
5. **Two-Party Auditability:**
   The brain calls for immutable administrative audit coverage. The implemented recruiter access audit (`recruiter_access_audit`, migration 000029; Admin view `GET /admin/access-audit`) tracks access to recruitment evidence, and administrative operations emit logs. Since 2026-11-30 the Admin view names who read what: each row carries the Recruiter's name and email, the Candidate's name and the Job Posting title next to the ids. The audit ids are not foreign keys, so every name is looked up with a LEFT JOIN and is null once the account, Application or Posting has been erased; names only, never content. Admins see who accessed an Application, not its CV, answers, transcript or recording, so the recording and transcript privacy invariant above is unchanged. Treat broader immutable coverage as unverified.
6. **Job Posting Publication Gate:**
   Admin reviews submitted Postings with a grading-ready bank and sufficient metric coverage. Approval sets `open` with `interview_slot` unset; the Recruiter's successful funding opens intake. The job board and Apply enforce funding and Recruiter lock rules. Effective equal-split metric defaults remain valid (Decisions 13, 13a and 13b).
7. **Guideline Authorization & Implementation Boundary:**
   Only Admin may Configure Interview Behavior Guidelines. This does not grant raw LLM system-prompt editing, administrative overrides of posting weights or historical evaluation results, runtime feature toggles or provider configuration. Prices and sizes are governed separately by Decision 28; recruitment overall scores are never returned to Admin (PR #202). Decision 27 defines the bounded fields, versioning and application to new sessions. The Admin UI and API are implemented by PR #128. The registered capability is missing from the active Version 2 Use Case diagram; the formal 62-counted-UC model and IDs remain unchanged pending documentation-team reconciliation ([[00_Project/Actors-and-Capabilities|Actors and Capabilities]]).

---

## 6. Relationships to Other Domains

* **[[01_Domains/Auth/README|Auth Domain]]:**
  Executes account locking and unlocking operations.
* **[[01_Domains/Job-Posting-Application/README|Job-Posting-Application Domain]]:**
  Enables administrative review, filtering, and approval/rejection of submitted Job Postings.
* **[[01_Domains/Interview/README|Interview Domain]]:**
  Allows Administrators to search, filter, and inspect operational interview session metadata and diagnostics, and Configure Interview Behavior Guidelines influencing intended AI interviewer behavior. Guideline fields, versioning and prompt integration are settled by Decision 27; completed results remain unchanged.
* **[[01_Domains/Avatar-Voice/README|Avatar-Voice Domain]]:**
  Maintains the active catalog of Voice Profiles sourced from TTS providers.
* **[[01_Domains/Payment/README|Payment Domain]]:**
  Provides unified transaction (`transactions`) inspection and revenue report generation.

---

## 7. External Integrations

* **TTS Providers:** Fetches available voice profiles from provider APIs and manages active voice options.
* **Email Provider:** Dispatches administrative notices (e.g., account lock/unlock notifications).

## Marketplace Listing Moderation — Decision 26

Marketplace API and UI are on `main` (PRs #155–158, #160 and #163). KAN-375 tracks end-to-end acceptance. Admin views pending user listings, approves/rejects the exact payload with reason, and suspends a listing to stop new sales. Admin does not author/upload a mesh catalog and does not gain an inventory, wallet or seller payout account. Suspension does not remove buyer-owned avatar copies; individual revoke/refund is outside MVP. See [[01_Domains/Avatar-Marketplace/Avatar-Marketplace-Spec|Marketplace spec]]; formal UC IDs/count are reconciled separately.
