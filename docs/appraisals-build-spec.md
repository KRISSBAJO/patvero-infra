# Patvero Appraisals: build specification

Status: scope approved 2026-11-20; Phase 0 is in progress. Nothing else in this document is built yet.

Appraisals is a staff performance product inside Patvero: goals, review cycles, 360 feedback, calibration, development plans and signed records. Its distinguishing feature is that a review starts from evidence Patvero already holds (tasks, meeting commitments, notes, training, attendance) instead of a blank form.

This spec covers the backend (`liveKit-be`), the web app (`liveKit-video-fe`), the rollout behind feature flags, and the build order. Mobile (`liveKit-video-mobile`) is out of scope for the first release.

## 1. Decisions

All seven were confirmed by the product owner on 2026-11-20. The last column records what would change if one is revisited.

| # | Decision | Confirmed | Effect if changed |
|---|---|---|---|
| D1 | Meaning of "appraisal" | Staff performance appraisal | Whole spec is redone |
| D2 | Plans | Core on Business, advanced modules on Enterprise | Changes plan seeding and the upgrade prompts only |
| D3 | Compensation | In the first release, built in Phase 4 (changed from "later" on 2026-11-20) | Deferring it removes section 14, its tables and its flag, and shortens Phase 4 |
| D4 | Evidence collection | Off by default; each workspace opts in | If on by default, section 9 needs a notice flow before first collection |
| D5 | AI provider | The OpenAI integration already used by meeting memory and document intelligence | A second provider means a small adapter in section 10 |
| D6 | Manager sight of pay | Off until the workspace turns it on (confirmed 2026-11-20) | On by default would need a notice to employees before the first cycle |
| D7 | Pay approvals | The workspace sets the number of steps and the person, group or authority at each (confirmed 2026-11-20) | A fixed chain would remove section 14.5 and its four tables |

## 2. Invariants

These hold in every phase. Code review should reject a change that breaks one.

- **A named human makes every rating decision.** AI produces drafts and warnings. It never sets, changes or publishes a rating, and no automated job does either.
- **Every AI statement cites evidence.** A drafted sentence without at least one linked evidence item is dropped before the manager sees it.
- **The employee can see every evidence item used about them**, and who added it. There is no hidden evidence.
- **Evidence is work artefacts only.** Tasks, meeting action items, signed documents, training records, shift attendance. Never chat message content, call audio, screen activity, presence or idle time.
- **Reviews are private by relationship, not by role.** A workspace owner or admin cannot read a review unless they are in its reporting chain or hold an explicit appraisal permission. Section 6 defines this.
- **Published reviews are append-only.** After sign-off, text and ratings change only through an amendment record that keeps the original.
- **Every read of another person's review is audited**, as well as every write.
- **Calibration changes carry a reason.** A rating cannot change in calibration without a non-empty reason and the acting user.
- **Anonymous feedback stays anonymous.** Reviewer identity for anonymous feedback is stored encrypted and is never returned by any API, including to appraisal admins. Results are withheld when fewer than three anonymous responses exist.
- **The system never sets pay.** Compensation guidelines suggest a range; a named person enters every figure and a named person approves it. Pay figures are never sent to an AI model.
- **Turning the feature off never deletes data.** Flags and plan downgrades hide the product and stop automation; records stay and remain exportable.

## 3. What already exists

Verified in the code on 2026-11-20.

| Need | What exists | Where |
|---|---|---|
| Plan gating | `PLAN_FEATURE_CODES`, `@RequiresPlanFeature()`, `SubscriptionService.requireFeature()`. Enterprise automatically includes every code in the catalog | `src/subscriptions/plan-features.ts`, `subscription.service.ts` |
| Feature flags (data) | `admin_feature_flags` with rollout percentage, targeting, prerequisites, kill switch, versions, approval workflow (`draft`, `pending_approval`, `approved`, `active`, `killed`, `rolled_back`) | `src/database/schema.ts`, `src/admin/admin-control-plane.service.ts` |
| Feature flags (runtime) | **Missing.** The table is only read and written by the admin console. No product code evaluates a flag | Section 5 builds it |
| Organisation structure | **Missing.** `workspace_memberships` holds role (`owner`, `admin`, `member`, `viewer`), status and a permissions array. There is no manager, department or job title. `department_id` in bookings and documents is a free-text column with no table behind it | Section 7.1 builds it |
| Permission pattern | String permissions in a constants file plus an access service | `src/care/care-permissions.ts`, `care-access.service.ts` |
| Tamper-evident audit | SHA-256 hash chain per workspace | `src/care/care-audit.service.ts`, `care_audit_events` |
| Field encryption | AES envelope with a versioned format | `src/care/care-field-encryption.service.ts` |
| Background jobs | BullMQ queues, a notification processor, an outbox publisher, `@nestjs/schedule` | `src/jobs/` |
| Notifications | In-app, email delivery, preferences, dead letters | `in_app_notifications`, `notification_deliveries`, `notification_preferences` |
| E-signature | Document signers, fields and a document audit trail | `workspace_document_signers`, `workspace_document_audit_events` |
| AI calls | Direct OpenAI Responses API calls with a per-feature model setting and a runs table | `src/documents/document-intelligence.service.ts`, `src/meeting-memory/` |
| Evidence sources | `project_tasks` with `project_task_assignees`, `workspace_action_items`, `note_action_items`, `workspace_document_signers`, `care_training_records`, `care_certifications`, `care_shifts` | `src/database/schema.ts` |
| Web gating | `feature` on each navigation item, `FeatureUpgrade`, `PlanAccessNotice`, `entitlement-context` | `src/components/app/` |

## 4. Module layout

Backend, following the Care module's shape:

```
src/org/                      organisation structure (used by appraisals, reusable by others)
  org.module.ts  org.controller.ts  org.service.ts  dto/
src/feature-flags/            runtime flag evaluation
  feature-flags.module.ts  feature-flags.service.ts  requires-feature-flag.decorator.ts  feature-flag.guard.ts
src/appraisals/
  appraisals.module.ts
  appraisal-permissions.ts            permission constants and relationship checks
  appraisal-access.service.ts
  appraisal-audit.service.ts          hash-chained ledger, same design as care-audit
  goals.controller.ts / goals.service.ts
  cycles.controller.ts / cycles.service.ts
  reviews.controller.ts / reviews.service.ts
  feedback.controller.ts / feedback.service.ts
  evidence.service.ts / evidence-collectors/
  appraisal-ai.service.ts
  calibration.controller.ts / calibration.service.ts
  compensation.controller.ts / compensation.service.ts / pay-letters.service.ts
  fairness.service.ts
  development.controller.ts / development.service.ts
  appraisal-analytics.service.ts
  appraisal-automation.processor.ts   BullMQ worker
  appraisal-scheduler.service.ts      cron entry points
  dto/
```

Web:

```
app/appraisals/                 overview (my reviews, my goals, what is due)
app/appraisals/goals/
app/appraisals/reviews/[reviewId]/
app/appraisals/feedback/
app/appraisals/team/            manager view
app/appraisals/cycles/          admin: cycles and templates
app/appraisals/calibration/[sessionId]/
app/appraisals/compensation/    pay cycles, bands, manager worksheet, my pay
app/appraisals/analytics/
app/appraisals/settings/        organisation structure, frameworks, evidence consent
app/appraisals/appraisals.module.css
```

## 5. Feature flags and entitlements

Two independent gates. Both must pass.

1. **Plan gate** answers "has this workspace paid for it?" It uses the existing plan catalog.
2. **Flag gate** answers "have we released it to this workspace yet?" It uses `admin_feature_flags`, which needs a runtime evaluator.

### 5.1 Plan feature codes

Add to `PLAN_FEATURE_CODES` and `PLAN_FEATURES` under a new category `People`:

| Code | Name | Plans |
|---|---|---|
| `appraisals.core` | Goals and performance reviews | Business, Enterprise |
| `appraisals.advanced` | 360 feedback, evidence, AI drafting, calibration, fairness checks, compensation, analytics | Enterprise |

Enterprise picks up new codes automatically through the existing rule in `SubscriptionService`. Business needs `appraisals.core` added in the plan seed and a one-off data migration for existing Business subscription snapshots, because their `featureFlags` array was copied at purchase time.

The web `PlanFeatureCode` type is a hand-written union in `src/lib/entitlement-context.tsx`, not generated, so add both codes there in the same change.

### 5.2 Runtime flag evaluator

New `FeatureFlagsService`:

```ts
isEnabled(key: string, ctx: { workspaceId: string; userId?: string; planCode?: string }): Promise<boolean>
evaluateMany(keys: string[], ctx): Promise<Record<string, boolean>>
```

Evaluation order, first match wins:

1. No row for the key: off.
2. `killSwitch` is true, or `status` is not `active`: off.
3. `enabled` is false: off.
4. `scheduledAt` is in the future: off.
5. Any key in `prerequisites` evaluates off for the same context: off.
6. `targeting.denyWorkspaceIds` contains the workspace: off.
7. `targeting.allowWorkspaceIds` contains the workspace: on.
8. `targeting.planCodes` is set and does not contain the workspace's plan: off.
9. Otherwise on when `hash(key + ":" + workspaceId) mod 100 < rolloutPercentage`.

Rules:

- **Bucket by workspace, never by user.** Everyone in a workspace sees the same product; an appraisal cycle cannot half-exist.
- **The hash is stable.** A workspace that is in at 10% stays in at 25%.
- **Cache for 30 seconds in Redis**, keyed by flag key, and delete the cache entry from `flagAction` and `updateFlag` so a kill takes effect at once on the instance that handled it and within 30 seconds elsewhere.
- **Fail closed.** If the flag lookup throws, the feature is off.
- `targeting` is free-form JSON today. This spec fixes its shape to `{ allowWorkspaceIds?: string[]; denyWorkspaceIds?: string[]; planCodes?: string[] }` and validates it in `AdminFeatureFlagDto`.

Use `@RequiresFeatureFlag('appraisals.core')` on controllers, enforced by a guard that runs after `AuthenticationGuard`. A flag that is off returns 404, not 403, so an unreleased product is not discoverable.

Expose `GET /api/v1/feature-flags` returning the evaluated map for the current workspace, limited to an allow-list of client-visible keys. The web app reads it once per session into a context next to `entitlement-context`, and navigation items gain an optional `flag` beside `feature`.

### 5.3 Flag keys

| Key | Prerequisite | Gates |
|---|---|---|
| `appraisals` | none | Master switch. Navigation entry, every route, every job |
| `appraisals.goals` | `appraisals` | Goals and check-ins |
| `appraisals.reviews` | `appraisals` | Cycles, templates, self and manager reviews, sign-off |
| `appraisals.feedback360` | `appraisals.reviews` | Peer, upward and external feedback |
| `appraisals.evidence` | `appraisals.reviews` | Evidence collection and the evidence panel |
| `appraisals.ai_drafts` | `appraisals.evidence` | AI drafting |
| `appraisals.calibration` | `appraisals.reviews` | Calibration sessions, 9-box |
| `appraisals.fairness` | `appraisals.reviews` | Fairness checks |
| `appraisals.analytics` | `appraisals.reviews` | Analytics, exports, API |
| `appraisals.compensation` | `appraisals.calibration` | Pay bands, pay cycles, recommendations, approvals and letters (Phase 4) |

Seed all ten as `draft`, `enabled: false`, 0%.

### 5.4 Rollout stages

| Stage | Flag state | Exit criteria |
|---|---|---|
| 0 Dark | All flags off. Code merges to main behind the gates | Migrations applied in production with no errors |
| 1 Internal | `allowWorkspaceIds` holds the Patvero team workspace | One full cycle run end to end by the team |
| 2 Design partners | Three to five named workspaces added | Each completes a cycle; no data-access defect open |
| 3 Percentage | 10%, then 25%, then 50% of eligible plans, at least a week apart | Error rate and job failure rate inside `healthThresholds` |
| 4 General availability | 100%; flags stay in place as kill switches | Two release cycles with no rollback |

A kill stops new work: routes return 404 and the automation worker skips jobs for affected workspaces. It does not cancel a cycle. When the flag returns, deadlines that passed while it was off are extended by the length of the outage.

## 6. Permissions

### 6.1 Permission strings

`APPRAISAL_PERMISSIONS` in `appraisal-permissions.ts`, stored in the existing `workspace_memberships.permissions` array:

| Permission | Grants |
|---|---|
| `appraisal.admin` | Configure cycles, templates, frameworks and organisation structure. Does **not** grant reading review content |
| `appraisal.review.read_all` | Read any review in the workspace. For HR. Every use is audited |
| `appraisal.calibrate` | Take part in calibration for the units they are assigned to |
| `appraisal.analytics.view` | Aggregated analytics only |
| `appraisal.compensation.view` | Read pay data for anyone in the workspace. Every use is audited |
| `appraisal.compensation.manage` | Configure bands, pay cycles, budgets and guidelines; import pay; release letters. Includes view |
| `appraisal.compensation.approve` | Can be named as an approving authority in an approval policy (section 14.5). Holding it does not by itself put someone in an approval chain; the workspace's policy does |

Workspace `owner` gets `appraisal.admin` by default and nothing else. The owner can grant `appraisal.review.read_all` or any compensation permission to themselves, and that grant is itself an audited event visible to appraisal admins.

### 6.2 Relationship access

Most access comes from who you are to the person, resolved from `org_reporting_lines` as of the review's period:

| Relationship to the subject | Can |
|---|---|
| Self | Read own published review, own goals, own evidence, own development plan. Write own self-review and acknowledgement |
| Direct manager | Read and write the manager review. Read the subject's goals, evidence and non-anonymous feedback |
| Manager's manager and above | Read the review after the manager submits it |
| Feedback reviewer | Write their own feedback response only. Cannot read anything else |
| Calibration participant | Read ratings and summaries for people in the session |

`AppraisalAccessService.assertCanRead(principal, reviewId)` is the single entry point. Every controller method calls it or its write equivalent; there is no direct table read in a controller.

## 7. Data model

Conventions from the existing schema: `uuid` primary keys with `defaultRandom()`, `workspace_id varchar(128)` referencing `workspaces.id` with cascade delete, user columns as `varchar(128)` referencing `video_users.mohuddle_user_id`, the shared `timestamps` helper, and a `check` constraint for every enumerated column. One generated migration per phase.

### 7.1 Organisation (Phase 0)

| Table | Key columns | Notes |
|---|---|---|
| `org_units` | `workspace_id`, `parent_unit_id`, `name`, `kind` (`company`, `division`, `department`, `team`), `lead_user_id`, `archived_at` | A tree. A trigger rejects cycles |
| `org_job_profiles` | `workspace_id`, `title`, `level`, `family`, `competency_framework_id` | "Senior Support Worker, level 3" |
| `org_positions` | `workspace_id`, `user_id`, `unit_id`, `job_profile_id`, `employment_type`, `started_on`, `ended_on` | Effective-dated. One open row per user |
| `org_reporting_lines` | `workspace_id`, `user_id`, `manager_user_id`, `kind` (`line`, `dotted`), `started_on`, `ended_on` | Effective-dated. One open `line` row per user. A trigger rejects cycles |

Reporting lines are effective-dated so a review for January to June resolves the manager who held that role then.

Importing: CSV upload (email, manager email, unit, title, start date) with a dry-run preview, plus a manual editor. HRIS sync is Phase 5.

### 7.2 Frameworks and templates (Phase 1)

| Table | Key columns |
|---|---|
| `appraisal_competency_frameworks` | `workspace_id`, `name`, `version`, `status` (`draft`, `published`, `retired`) |
| `appraisal_competencies` | `framework_id`, `name`, `description`, `position` |
| `appraisal_competency_levels` | `competency_id`, `level`, `descriptor` (the behaviour expected at that level) |
| `appraisal_rating_scales` | `workspace_id`, `name`, `points` (jsonb: value, label, description), `allow_no_rating` |
| `appraisal_templates` | `workspace_id`, `name`, `version`, `status`, `sections` (jsonb), `rating_scale_id` |

A template section is one of: `competencies`, `goals`, `open_question`, `overall_rating`, `development`. Templates are versioned and a cycle pins the version it started with, so editing a template never changes a cycle in flight.

### 7.3 Goals (Phase 1)

| Table | Key columns |
|---|---|
| `appraisal_goals` | `workspace_id`, `owner_user_id`, `owner_unit_id`, `parent_goal_id`, `title`, `description`, `kind` (`company`, `unit`, `personal`), `status`, `weight`, `period_start`, `period_end`, `visibility` (`private`, `chain`, `workspace`) |
| `appraisal_key_results` | `goal_id`, `title`, `metric_kind` (`number`, `percent`, `currency`, `boolean`, `milestone`), `start_value`, `target_value`, `current_value` |
| `appraisal_goal_checkins` | `goal_id`, `author_user_id`, `progress`, `confidence` (`on_track`, `at_risk`, `off_track`), `note`, `created_at` |
| `appraisal_goal_links` | `goal_id`, `entity_type` (`project`, `project_task`, `project_milestone`), `entity_id` |

Goal progress is the weighted mean of its key results, recomputed on check-in. A goal linked to a project can take progress from completed tasks; that is a setting per goal, off by default.

### 7.4 Cycles and reviews (Phase 1)

| Table | Key columns |
|---|---|
| `appraisal_cycles` | `workspace_id`, `name`, `kind` (`annual`, `mid_year`, `quarterly`, `probation`, `project_end`, `ad_hoc`), `template_id`, `template_version`, `period_start`, `period_end`, `status`, `stages` (jsonb: stage key, opens, closes), `population` (jsonb: unit ids, exclusions, minimum tenure), `settings` |
| `appraisal_reviews` | `cycle_id`, `workspace_id`, `subject_user_id`, `manager_user_id` (snapshotted at launch), `job_profile_id` (snapshotted), `status`, `overall_rating`, `calibrated_rating`, `published_at`, `acknowledged_at` |
| `appraisal_review_responses` | `review_id`, `author_user_id`, `author_role` (`self`, `manager`), `section_key`, `item_key`, `rating`, `body_ciphertext`, `status` (`draft`, `submitted`) |
| `appraisal_review_amendments` | `review_id`, `author_user_id`, `reason`, `before_state`, `after_state` |
| `appraisal_signoffs` | `review_id`, `signer_user_id`, `role` (`subject`, `manager`, `second_line`), `signed_at`, `ip_hash`, `comment_ciphertext`, `disagrees` |
| `appraisal_appeals` | `review_id`, `raised_by_user_id`, `grounds_ciphertext`, `status`, `resolver_user_id`, `outcome` |

Free-text review bodies, sign-off comments and appeal grounds are encrypted with the same envelope design as `CareFieldEncryptionService`, extracted to a shared `src/common/field-encryption.service.ts` in Phase 0 so both modules use one implementation.

### 7.5 Feedback (Phase 2)

| Table | Key columns |
|---|---|
| `appraisal_feedback_requests` | `review_id`, `reviewer_user_id` or `external_email`, `relationship` (`peer`, `direct_report`, `cross_team`, `external`), `nominated_by`, `approved_by`, `status`, `due_at`, `anonymous` |
| `appraisal_feedback_responses` | `request_id`, `reviewer_identity_ciphertext`, `answers_ciphertext`, `submitted_at` |
| `appraisal_feedback_external_tokens` | `request_id`, `token_hash`, `expires_at`, `used_at` |

For anonymous requests, the response row carries no reviewer column in the clear, and `submitted_at` is rounded to the day so timing cannot identify the author.

### 7.6 Evidence (Phase 2)

| Table | Key columns |
|---|---|
| `appraisal_evidence_settings` | `workspace_id`, `enabled`, `sources` (jsonb per source: on or off), `enabled_by`, `enabled_at`, `employee_notice_sent_at` |
| `appraisal_evidence_items` | `workspace_id`, `subject_user_id`, `source` , `source_entity_type`, `source_entity_id`, `occurred_at`, `title`, `summary`, `metrics` (jsonb), `added_by` (`system` or a user id), `hidden_by_subject_request_at` |
| `appraisal_review_evidence` | `review_id`, `evidence_item_id`, `pinned_by_user_id`, `section_key` |

Unique on (`workspace_id`, `source`, `source_entity_type`, `source_entity_id`, `subject_user_id`) so collectors are idempotent.

### 7.7 AI, calibration, fairness (Phase 3)

| Table | Key columns |
|---|---|
| `appraisal_ai_runs` | `workspace_id`, `review_id`, `requested_by`, `model`, `prompt_version`, `input_evidence_ids`, `status`, `output` (jsonb), `tokens_in`, `tokens_out`, `accepted_sentence_count`, `discarded_sentence_count` |
| `appraisal_calibration_sessions` | `workspace_id`, `cycle_id`, `name`, `unit_ids`, `facilitator_user_id`, `status`, `target_distribution` (jsonb, optional guidance) |
| `appraisal_calibration_participants` | `session_id`, `user_id` |
| `appraisal_calibration_changes` | `session_id`, `review_id`, `from_rating`, `to_rating`, `reason`, `changed_by`, `created_at` |
| `appraisal_fairness_findings` | `workspace_id`, `cycle_id`, `review_id`, `kind`, `severity`, `detail` (jsonb), `status` (`open`, `acknowledged`, `resolved`), `resolved_by`, `resolution_note` |

`appraisal_calibration_changes` is append-only at the database layer: a trigger rejects update and delete, as the booking ledger does.

### 7.8 Development and audit (Phase 4, audit in Phase 1)

| Table | Key columns |
|---|---|
| `appraisal_development_plans` | `workspace_id`, `subject_user_id`, `review_id`, `status` |
| `appraisal_development_actions` | `plan_id`, `title`, `kind` (`training`, `stretch`, `mentoring`, `certification`), `due_on`, `status`, `linked_entity_type`, `linked_entity_id` |
| `appraisal_succession_entries` | `workspace_id`, `position_or_profile_id`, `candidate_user_id`, `readiness` (`now`, `1_2_years`, `3_plus_years`), `risk_of_loss` |
| `appraisal_audit_events` | `workspace_id`, `actor_user_id`, `action`, `subject_user_id`, `review_id`, `before_hash`, `after_hash`, `metadata`, `previous_event_hash`, `event_hash` |

### 7.9 Compensation (Phase 4)

Defined in section 14: `appraisal_pay_settings`, `appraisal_pay_bands`, `appraisal_pay_records`, `appraisal_pay_cycles`, `appraisal_pay_budgets`, `appraisal_pay_guidelines`, `appraisal_pay_recommendations`, `appraisal_approver_groups`, `appraisal_approver_group_members`, `appraisal_pay_approval_policies`, `appraisal_pay_approval_steps`, `appraisal_pay_approvals`, `appraisal_pay_letters`.

## 8. State machines

**Cycle:** `draft` → `scheduled` → `open` → `calibrating` → `publishing` → `closed`. Also `cancelled` from any state before `publishing`.

**Review:** `not_started` → `self_in_progress` → `self_submitted` → `manager_in_progress` → `manager_submitted` → `in_calibration` → `ready_to_share` → `shared` → `acknowledged`. Also `appealed` from `shared` or `acknowledged`, returning to `shared` when resolved.

Rules:

- A manager can start before the self-review is submitted, but cannot read the self-review until it is, and cannot submit until either it is submitted or the self-review stage has closed.
- `shared` requires a manager sign-off. If the cycle setting `require_second_line` is on, it also requires a second-line sign-off.
- If the subject does not acknowledge within the configured window (default 14 days), the review moves to `acknowledged` with `acknowledged_by_timeout` set. Acknowledgement means "I have seen this", not "I agree"; `disagrees` and a comment are captured separately.
- When a subject's manager changes mid-cycle, the outgoing manager is asked for a handover note and the review transfers. Both names stay on the record.
- When a subject leaves the workspace, the review is frozen in its current state and kept under the retention rule.

**Feedback request:** `nominated` → `approved` → `sent` → `submitted`, or `declined`, or `expired`.

**Goal:** `draft` → `active` → `achieved`, `missed`, `dropped` or `carried_over`.

**Pay cycle:** `draft` → `open` → `approving` → `approved` → `released` → `closed`.

**Pay recommendation:** `draft` → `submitted` → `in_approval` (one pass per step of the cycle's approval policy) → `approved` → `released`. Any step can move it to `returned`, which sends it back to `draft` with a comment and restarts the chain when it is resubmitted.

## 9. Evidence pipeline

Evidence turns existing records into short, citable items. It runs only when the workspace has enabled it and only for the sources it chose.

| Source | Reads | Produces |
|---|---|---|
| Projects | `project_tasks` with `completed_at` in the period, joined through `project_task_assignees` | "Completed WEB-14 Draft homepage copy, 2 days before due". Monthly roll-up of count, on-time rate and story points |
| Meeting commitments | `workspace_action_items` by `assignee_user_id`, and `meeting_action_proposals` only once approved and linked to a task (a proposal holds a free-text `owner_hint`, not a user id, so it cannot be attributed on its own) | "Committed to X in the 3 March design review; completed 10 March" |
| Notes | `note_action_items` | Action items closed |
| Documents | `workspace_document_signers` | Policies read and signed on time |
| Care | `care_training_records`, `care_certifications`, `care_shifts` | Training completed, certifications current or lapsed, shifts worked and missed |
| Manual | Entered by the subject or manager | Achievements, praise, incidents, with an optional attachment |

Design:

- **Collectors** are one class per source implementing `collect(workspaceId, since)`. Today only bookings, calls, care, church, meetings and notifications write to `outbox_events`; projects, notes, documents and meeting memory do not. So the Care collector subscribes to outbox events, and the others run as a nightly sweep on `completed_at` and `updated_at`. Adding outbox events to projects and notes is optional later work, not a dependency.
- **Summaries are templates, not AI.** The item text is built from fields, so it is exact and cheap. AI reads evidence; it does not write it.
- **Subject controls.** The subject sees their evidence feed at any time, can add context to an item, and can flag an item as wrong. A flagged item is hidden from drafts until the manager resolves the flag.
- **Opt-in flow.** An appraisal admin enables evidence per source. Enabling sends every member a notice listing exactly what is collected. Collection starts 7 days later, or at once if the admin confirms notice was given another way. It never back-fills earlier than the date it was enabled unless the admin explicitly asks, and that request is audited.
- **Pulse is excluded.** `pulse_time_entries` and `office_activity_events` are activity monitoring. They are not an evidence source in this release, and adding them later requires a separate decision.

## 10. AI drafting

Uses the existing OpenAI integration pattern, with its own setting `APPRAISAL_AI_MODEL` and the shared `OPENAI_API_KEY`. If the key is absent, the "Draft with AI" control is hidden and nothing else changes.

**Input:** the template section being drafted, the competency descriptors for the subject's level, the subject's goals with progress, the evidence items the manager pinned or all items in the period (capped at 150, most recent first), and the self-review once submitted. Names are replaced with stable placeholders before the request and restored after.

**Never sent:** anonymous feedback, protected characteristics, compensation, health or absence reasons, anything from another person's review.

**Output**, validated against a JSON schema:

```json
{ "sentences": [ { "text": "…", "evidenceIds": ["…"], "kind": "strength | growth | observation" } ],
  "gaps": [ "No evidence found for the competency 'Mentoring'" ] }
```

**Guardrails:**

- A sentence with no valid `evidenceIds` is discarded.
- Sentences are checked against a list of loaded or personality-based wording (section 11) before display.
- The draft appears in a side panel. The manager inserts sentences individually; nothing is inserted automatically, and a review cannot be submitted with un-edited AI text unless the manager ticks "I have read and stand by this".
- The model never sees or proposes a rating.
- Each run is stored in `appraisal_ai_runs` with the evidence ids used, so any sentence can be traced.
- The published review shows the subject which evidence each manager statement cites, whether or not AI drafted it.

Limits: 20 runs per manager per day, 3 per review section, enforced server-side.

## 11. Fairness checks and calibration

**Fairness checks** run when a manager submits and again when a cycle enters `calibrating`. They create findings; they block nothing except where stated.

| Check | Rule |
|---|---|
| Rating skew by manager | A manager's mean rating differs from the workspace mean by more than one scale point across five or more reviews |
| Compression | A manager gave the same rating to every direct report, four or more reports |
| Recency | More than 70% of cited evidence falls in the last quarter of the period |
| Length gap | A review is under a third of the manager's median length |
| Wording | Personality or loaded terms in place of behaviours, from a maintained list |
| Missing evidence | A competency rated at either end of the scale with no evidence cited. **This one blocks submit** until evidence or an explanation is added |
| Group disparity | Only when the workspace has chosen to hold demographic data, only in aggregate, only for groups of ten or more, and only visible to `appraisal.analytics.view` |

**Calibration:**

- A session covers one or more units and their reviews in `manager_submitted`.
- Views: rating distribution by unit and manager, a 9-box grid (performance against potential, when the template includes potential), and a side-by-side comparison.
- A facilitator moves a rating; the dialog requires a reason. The change is written to `appraisal_calibration_changes` and the manager is notified.
- `target_distribution` is guidance shown as an overlay. The system never forces a curve.
- Closing the session moves its reviews to `ready_to_share`.

## 12. Sign-off, records and retention

- Sign-off records the signer, time, a hash of the review content at signing and a hash of the IP address.
- On `acknowledged`, a PDF is rendered and stored as a workspace document in a restricted "Appraisals" folder that inherits review permissions, with `workspace_document_audit_events` covering later access.
- Retention is set per workspace (default 6 years after the review closes, then deletion; anonymised aggregates are kept). A legal hold from the admin console suspends deletion.
- Export: a subject can download everything held about them (reviews, goals, evidence, non-anonymous feedback) as a ZIP. This covers data-access requests.
- Deletion requests remove evidence and drafts at once, and published reviews at the end of retention unless law requires earlier.

## 13. Automation

New queue `APPRAISAL_AUTOMATION_QUEUE = 'appraisal-automation'` registered in the appraisals module, with a processor modelled on `notification.processor.ts`. Jobs are idempotent and keyed by (`cycle_id`, `review_id`, `job_kind`, `scheduled_for`).

| Trigger | Job |
|---|---|
| Cycle reaches `scheduled` start | Resolve the population, snapshot managers and job profiles, create reviews, notify everyone |
| Stage opens or closes | Move eligible reviews, notify |
| 7, 3 and 1 day before a stage closes | Reminder to people who have not submitted; a digest to their manager |
| Stage closes with work outstanding | Escalate to the manager's manager; apply the cycle's late policy (extend, or proceed without) |
| Position `started_on` plus the probation length | Create a probation review |
| Project marked complete | Offer a project-end review for its members, when the workspace has that cycle kind enabled |
| Nightly | Evidence sweep, goal check-in nudges for goals with no check-in in 30 days, retention deletions |
| Review meeting ends | Convert agreed meeting action items into draft goals or development actions for the subject to confirm |

**Review meeting link.** "Schedule the conversation" on a review creates a normal Patvero meeting with both people, tagged with the review id. When meeting memory produces `meeting_action_proposals` for a tagged meeting, they appear on the review as proposed goals and development actions. They become real only when the subject or manager accepts each one.

Every job checks the master flag and plan gate for its workspace first and exits quietly when either is off.

## 14. Compensation (Phase 4, in the first release)

Compensation turns calibrated ratings into pay recommendations inside a budget, with approval, letters and a payroll export. It has its own flag (`appraisals.compensation`, prerequisite `appraisals.calibration`) and sits under `appraisals.advanced`. It reads calibrated ratings; nothing in the review flow depends on it, so it can be switched off without affecting reviews.

Patvero records pay decisions. It does not run payroll or move money.

### 14.1 Scope of the first release

In: base-pay merit increases, one-off bonuses, promotions with a pay change, pay bands, budgets per unit, guideline ranges, approval chain, pay equity check, letters, payroll export.

Out: equity or share grants, benefits, commission plans, currency conversion (each budget is in one currency), and automatic sync to a payroll provider (Phase 5 with HRIS sync).

### 14.2 Rules

- **Money is an integer in the currency's minor unit**, with an ISO currency code beside it. No floating-point arithmetic. Percentages are stored as basis points.
- **Pay amounts are encrypted at field level** and never appear in logs, notifications, search, analytics events, exports other than the payroll export, or AI requests.
- **Who can see pay:** the employee sees their own after release. A manager sees their direct reports' pay figures only when the workspace has turned on `manager_pay_visibility` (off by default), and then only during an open pay cycle. An approver sees the figures for the recommendations waiting at their step. Holders of `appraisal.compensation.view` see all. A workspace owner or admin sees none by default.
- **Managers still take part when visibility is off.** Their worksheet shows each report's calibrated rating, a band position label (below, near or above the midpoint) and the guideline range as a percentage; they recommend a percentage and never see an amount. The budget meter shows the share of budget used, not a sum.
- **Guidelines advise; people decide.** The worksheet shows a suggested range. The manager enters the figure.
- **Outside the guideline needs a written reason.** Over budget cannot be submitted; the budget owner must raise the budget or the manager must rebalance.
- **Approvals are append-only.** A trigger rejects update and delete on `appraisal_pay_approvals`.
- **The workspace decides who approves.** The number of approval steps and the person, group or authority at each step come from the workspace's approval policy (section 14.5). Nothing about the chain is fixed in code.
- **Separation of duties.** At every step, nobody can approve a recommendation about themselves or one they authored. If that leaves a step with no eligible approver, it escalates as section 14.5 describes; it is never skipped silently.
- **No AI.** Nothing in this module calls a model.

### 14.3 Tables

| Table | Key columns | Notes |
|---|---|---|
| `appraisal_pay_settings` | `workspace_id` (unique), `manager_pay_visibility` (boolean, default false), `default_approval_policy_id`, `updated_by` | Changing either setting is an audited event and notifies compensation managers |
| `appraisal_pay_bands` | `workspace_id`, `job_profile_id`, `location_key`, `currency`, `min_minor`, `mid_minor`, `max_minor`, `effective_from`, `effective_to` | Bands are not personal data and are stored in clear |
| `appraisal_pay_records` | `workspace_id`, `user_id`, `effective_from`, `pay_ciphertext` (amount, currency, period), `fte_bp`, `source` (`manual`, `import`, `pay_cycle`), `created_by` | Effective-dated pay history. One row is added, never edited |
| `appraisal_pay_cycles` | `workspace_id`, `appraisal_cycle_id`, `name`, `effective_date`, `status`, `approval_policy_id`, `approval_policy_snapshot` (jsonb), `manager_pay_visibility` (snapshotted at open), `settings` (proration rule) | Usually linked to a closed appraisal cycle; can stand alone. The policy and visibility are frozen when the cycle opens |
| `appraisal_pay_budgets` | `pay_cycle_id`, `unit_id`, `owner_user_id`, `kind` (`merit`, `bonus`, `promotion`), `currency`, `budget_minor` | One row per unit, kind and currency |
| `appraisal_pay_guidelines` | `pay_cycle_id`, `rating_value`, `band_position` (`below_mid`, `near_mid`, `above_mid`), `min_bp`, `max_bp` | The merit matrix |
| `appraisal_pay_recommendations` | `pay_cycle_id`, `subject_user_id`, `review_id`, `recommender_user_id`, `current_ciphertext`, `proposed_ciphertext`, `bonus_ciphertext`, `promotion_job_profile_id`, `outside_guideline`, `reason_ciphertext`, `status` | Unique on cycle and subject |
| `appraisal_approver_groups` | `workspace_id`, `name`, `description`, `archived_at` | A named set of people, such as "Remuneration committee" |
| `appraisal_approver_group_members` | `group_id`, `user_id`, `added_by` | |
| `appraisal_pay_approval_policies` | `workspace_id`, `name`, `version`, `status` (`draft`, `published`, `retired`), `applies_to` (jsonb: unit ids, or all) | Versioned; publishing a change creates a new version |
| `appraisal_pay_approval_steps` | `policy_id`, `position`, `name`, `approver_kind`, `approver_ref`, `required_approvals`, `condition` (jsonb), `escalate_after_days`, `escalate_to_step` | One row per step, in order. See 14.5 |
| `appraisal_pay_approvals` | `recommendation_id`, `step_position`, `approver_user_id`, `acting_for_user_id`, `decision` (`approved`, `returned`), `comment_ciphertext`, `decided_at` | Append-only |
| `appraisal_pay_letters` | `recommendation_id`, `document_id`, `released_at`, `first_viewed_at` | The letter is a restricted workspace document |

Budget totals are computed in the service after decryption, not in SQL, because proposed amounts are encrypted. A pay cycle of 5,000 people must total in under two seconds.

### 14.4 Flow

1. **Set up.** A compensation manager defines bands per job profile and location, and imports current pay by CSV with a dry-run preview (email, amount, currency, period, FTE, effective date).
2. **Open a pay cycle.** Choose the appraisal cycle it follows, the effective date, budgets per unit, the guideline matrix and the approval policy (the workspace default unless another is picked). The cycle can only open once that appraisal cycle's calibration sessions are closed and every step of the policy resolves to at least one eligible approver.
3. **Manager worksheet.** One row per direct report: calibrated rating, position in band, the guideline range, and fields for increase, bonus and promotion. With `manager_pay_visibility` on, it also shows current pay, the compa-ratio (current pay divided by the band midpoint) and amounts; with it off, percentages and the band position label only. A meter shows budget used and remaining. New joiners are prorated by the cycle's rule.
4. **Submit and approve.** Each recommendation passes through the steps of the cycle's approval policy in order. Any step can return it with a comment.
5. **Pay equity check.** Before final approval the cycle shows, per job profile and level, the spread of proposed pay and increase by rating. Where the workspace holds demographic data it also shows gaps by group, in aggregate only and only for groups of ten or more. Findings are recorded like fairness findings and must be acknowledged before approval.
6. **Release.** A letter is generated for each person as a restricted document. Release can be scheduled so letters appear after managers have had the conversation. The employee is notified that a letter is ready; the notification carries no figures.
7. **Record and export.** On the effective date a new `appraisal_pay_records` row is written for each approved change, and a payroll export (CSV) is available to compensation managers. Each export is audited.

### 14.5 Approval policy

The workspace decides how many approvals a pay recommendation needs and who gives each one. A compensation manager builds the policy as an ordered list of steps; there can be one step or many.

Each step names its approver in one of these ways (`approver_kind`):

| Kind | Who approves | `approver_ref` |
|---|---|---|
| `user` | One named person | The user id |
| `group` | Members of a named approver group | The group id |
| `reporting_level` | The subject's manager chain, a set number of levels up | 1 for the manager's manager, 2 for the level above, and so on |
| `unit_lead` | The lead of the subject's unit, or of an ancestor unit of a chosen kind | Unit kind, such as `department` or `division` |
| `budget_owner` | The owner of the budget the recommendation draws on | none |
| `permission` | Anyone holding `appraisal.compensation.approve` | none |

Step options:

- **`required_approvals`** is how many people must approve at a step that resolves to more than one person. 1 means any one member; a higher number is a quorum; "all" is the group size at the time the step opens.
- **`condition`** makes a step apply only to some recommendations, for example increases above a percentage, anything outside the guideline, promotions, or a set of units. A step whose condition is not met is recorded as "not required" rather than left blank.
- **`escalate_after_days`** and **`escalate_to_step`** move a waiting item on when nobody acts in time. Escalation is recorded and notifies the compensation managers.

Rules:

- **Frozen per cycle.** The policy version is copied onto the pay cycle when it opens. Editing the policy later affects only cycles opened afterwards.
- **Resolved per recommendation.** Relative kinds (`reporting_level`, `unit_lead`, `budget_owner`) resolve from the organisation structure as of the cycle's effective date.
- **No self-approval.** A person who is the subject or the author of a recommendation is removed from the eligible approvers at every step. If a step then has nobody eligible, it goes to the escalation step; if there is none, it goes to the compensation managers to assign an approver, and that assignment is audited.
- **The same person is not counted twice in a row.** If consecutive steps resolve to the same single person, their approval at the first is carried to the next and recorded as such.
- **Delegation.** An approver can delegate their step to another person for a date range. Decisions made by a delegate record both names (`acting_for_user_id`).
- **Groups change.** A member added to a group mid-step can act; a member removed cannot. Approvals already given stand.
- **Validation before a cycle opens.** The system resolves every step for every person in the cycle and reports unresolvable ones (an empty group, a vacant unit lead, a chain shorter than the level asked for) so they are fixed first.
- **Default policy.** A new workspace starts with a two-step policy: the budget owner, then anyone holding `appraisal.compensation.approve`. It is a starting point the workspace can replace entirely.

The policy and step tables are named for pay, but the engine is written without pay-specific logic so review sign-off and appeals can use it later.

### 14.6 Edge cases

- A person who changes manager mid-cycle moves to the new manager's worksheet with the draft kept and both names recorded.
- A person who leaves before release is removed from the cycle and their budget share is returned.
- A person with no band (no job profile or no matching location) appears with a warning and no guideline; the manager can still recommend, with a reason.
- A part-time person's figures are shown both at their FTE and full-time equivalent.
- Reopening an approved cycle requires a new pass through the last step of its approval policy and writes an amendment; letters already released are superseded, not deleted.
- Turning `manager_pay_visibility` off while a cycle is open does not affect that cycle, because visibility is snapshotted at open; it applies from the next one.

## 15. API

All under `/api/v1`, guarded by `AuthenticationGuard`, `@RequiresPlanFeature`, `@RequiresFeatureFlag`, and documented with the existing OpenAPI decorators so `openapi:check` passes.

| Area | Endpoints |
|---|---|
| Flags | `GET /feature-flags` |
| Organisation | `GET/POST/PATCH /org/units`, `GET/POST/PATCH /org/positions`, `GET/PUT /org/reporting-lines`, `POST /org/import` (with `?dryRun=true`), `GET /org/chart` |
| Goals | `GET/POST /appraisals/goals`, `PATCH /appraisals/goals/:id`, `POST /appraisals/goals/:id/checkins`, `POST /appraisals/goals/:id/links` |
| Frameworks | `GET/POST/PATCH /appraisals/frameworks`, `/appraisals/rating-scales`, `/appraisals/templates`, `POST /appraisals/templates/:id/publish` |
| Cycles | `GET/POST /appraisals/cycles`, `PATCH /appraisals/cycles/:id`, `POST /appraisals/cycles/:id/preview-population`, `POST /appraisals/cycles/:id/launch`, `POST /appraisals/cycles/:id/cancel` |
| Reviews | `GET /appraisals/reviews?scope=mine|team|all`, `GET /appraisals/reviews/:id`, `PUT /appraisals/reviews/:id/responses`, `POST /appraisals/reviews/:id/submit`, `POST /appraisals/reviews/:id/share`, `POST /appraisals/reviews/:id/acknowledge`, `POST /appraisals/reviews/:id/amend`, `POST /appraisals/reviews/:id/appeal`, `POST /appraisals/reviews/:id/meeting` |
| Feedback | `POST /appraisals/reviews/:id/feedback-requests`, `GET /appraisals/feedback/assigned`, `PUT /appraisals/feedback/:requestId`, `GET/PUT /public/appraisal-feedback/:token` |
| Evidence | `GET/PUT /appraisals/evidence/settings`, `GET /appraisals/evidence?subject=`, `POST /appraisals/evidence`, `POST /appraisals/evidence/:id/flag`, `PUT /appraisals/reviews/:id/evidence` |
| AI | `POST /appraisals/reviews/:id/drafts`, `GET /appraisals/reviews/:id/drafts/:runId` |
| Calibration | `GET/POST /appraisals/calibration`, `GET /appraisals/calibration/:id`, `POST /appraisals/calibration/:id/changes`, `POST /appraisals/calibration/:id/close` |
| Fairness | `GET /appraisals/cycles/:id/fairness`, `PATCH /appraisals/fairness/:id` |
| Development | `GET/POST/PATCH /appraisals/development-plans`, `/actions` |
| Analytics | `GET /appraisals/analytics/completion`, `/ratings`, `/goals`, `/managers`, `GET /appraisals/exports/:kind` |
| Compensation | `GET/POST/PATCH /appraisals/compensation/bands`, `POST /appraisals/compensation/pay/import` (with `?dryRun=true`), `GET/POST/PATCH /appraisals/compensation/cycles`, `PUT /appraisals/compensation/cycles/:id/budgets`, `PUT /appraisals/compensation/cycles/:id/guidelines`, `GET/PUT /appraisals/compensation/settings`, `GET/POST/PATCH /appraisals/compensation/approver-groups`, `PUT /appraisals/compensation/approver-groups/:id/members`, `GET/POST/PATCH /appraisals/compensation/approval-policies`, `POST /appraisals/compensation/approval-policies/:id/publish`, `POST /appraisals/compensation/cycles/:id/validate-approvals`, `GET /appraisals/compensation/approvals/assigned`, `PUT /appraisals/compensation/approvals/delegation`, `GET /appraisals/compensation/cycles/:id/worksheet`, `PUT /appraisals/compensation/recommendations/:id`, `POST /appraisals/compensation/recommendations/:id/submit`, `POST /appraisals/compensation/recommendations/:id/decision`, `GET /appraisals/compensation/cycles/:id/equity`, `POST /appraisals/compensation/cycles/:id/release`, `GET /appraisals/compensation/cycles/:id/payroll-export`, `GET /appraisals/compensation/me` |
| Self-service | `POST /appraisals/me/export` |

Error codes follow the existing envelope: `FEATURE_NOT_INCLUDED` for the plan gate, 404 for a flag that is off, `APPRAISAL_ACCESS_DENIED` for relationship failures (returned as 404 when the caller should not learn the review exists).

## 16. Web app

- **Navigation:** a new "Appraisals" item in the Work group of `AppShell.tsx`, with `feature: "appraisals.core"` and `flag: "appraisals"`.
- **Overview (`/appraisals`):** what is due from me, my active goals, my team's progress when I manage people. One primary action per card.
- **Review workspace:** two columns. Left, the form by section with autosave. Right, a panel that switches between Evidence, Goals, Self-review, Feedback and AI draft. Each manager statement can show the evidence it cites.
- **Goals:** tree and list views, alignment lines to parent goals, inline check-in.
- **Team view:** one row per direct report with stage, due date and a single next action.
- **Calibration:** distribution chart, 9-box with drag to move, a change log beside it.
- **Compensation:** a manager worksheet (a dense, keyboard-friendly table with the budget meter fixed at the top), cycle setup for compensation managers, an approval-policy builder (ordered steps, each with a who-approves picker and a preview of who that resolves to for a sample person), an approval queue, the equity view, and a "My pay" card for each employee showing their letter and pay history. Figures are masked until the user clicks to reveal them.
- **Cycle builder:** five steps (kind and period, template, population with a live head count, stages and dates, review and launch), with a dry-run summary before launch.
- **Settings:** organisation chart editor and CSV import, frameworks, rating scales, evidence consent with a plain list of what each source collects.
- **Design:** the existing system. One typeface, weights 400, 500 and 600, 11px minimum, ink `#0b2a2e`, accent `#0e5748`, light cards, no tinted icon chips, no decorative gradients. Charts use the same palette with amber and red reserved for status.
- **Accessibility:** every flow keyboard-operable, including the 9-box (arrow keys move a selected person); ratings are never conveyed by colour alone.
- **Empty states** explain the next step and never show sample people.

## 17. Vertical packs

Shipped as seeded, editable templates and frameworks, in Phase 4.

- **Care (`care.residential`):** a supervision record template, a competency framework for care workers and seniors, and evidence from training, certifications and shifts. A lapsed mandatory certification raises a development action automatically. This pack must not read resident records.
- **Church (`church.ministry`):** a volunteer review template (lighter, no ratings by default) and a staff ministry review, with evidence from service positions served when that source is enabled.

## 18. Phases

Estimates are rough and assume one full-time engineer with review; they are not commitments.

| Phase | Delivers | Exit criteria | Estimate |
|---|---|---|---|
| 0 Foundations | `FeatureFlagsService`, guard, `GET /feature-flags`, web flag context. Organisation tables, editor and CSV import. Shared field encryption. Plan codes. Flags seeded | A flag flipped in the admin console changes the web app within 30 seconds. Reporting chain resolves correctly for a past date | 2–3 weeks |
| 1 Core | Frameworks, templates, goals and check-ins, cycles, self and manager reviews, sign-off, PDF, audit ledger, reminders | Internal team completes one full cycle. Access tests in section 19 pass | 4–5 weeks |
| 2 Feedback and evidence | 360 feedback with anonymity, external reviewers, evidence settings, collectors for projects, meetings, notes and documents, evidence panel, review meeting link | A design partner runs a cycle with feedback and evidence on | 3–4 weeks |
| 3 Intelligence | AI drafting, fairness checks, calibration sessions and 9-box | Every drafted sentence traceable to evidence. Calibration change log complete and append-only | 3–4 weeks |
| 4 Pay and insight | Compensation with configurable approval policies (section 14), analytics, exports, development plans, succession | A design partner runs a pay cycle from worksheet to letters under its own approval policy. Pay access tests pass | 6–7 weeks |
| 5 Verticals and enterprise extras | Care and Church packs, public API endpoints, HRIS and payroll sync, retention controls, hardening from partner feedback | Percentage rollout begins, then general availability | 3–4 weeks |

Each phase merges to main behind its flags and can be released independently. The first release (general availability) includes everything through Phase 5. Moving compensation into Phase 4 and the vertical packs into Phase 5 and adding the configurable approval policy raise the total estimate from 17–23 weeks to 21–27 weeks.

## 19. Testing

- **Access matrix (blocking).** A table-driven integration test with a fixed organisation of about twelve people. For every endpoint that returns review, feedback or evidence data, every person requests every other person's record and the result is compared against section 6. This runs in CI and no phase ships with a failure.
- **Anonymity.** Tests that no API response, export, audit event or log line contains a reviewer id for an anonymous response, and that results are withheld under three responses.
- **Flag evaluator.** Unit tests for each rule in 5.2, bucket stability across percentage changes, kill propagation, and fail-closed on error.
- **State machines.** Every transition, every rejected transition, manager change and leaver cases.
- **Jobs.** Idempotency (run twice, one effect), flag off (no effect), outage extension.
- **AI.** Contract tests with recorded responses: sentences without evidence are dropped, excluded fields never appear in the request body, rate limits hold.
- **Append-only tables.** Update and delete are rejected by the database.
- **Compensation.** The access matrix is extended to every pay endpoint. Money arithmetic is tested with integer minor units, basis points and proration. Guideline and budget limits, letter visibility before and after release, the manager worksheet with pay visibility on and off (no amount reaches the client when off), approval policies with one, two and five steps covering every approver kind, quorum, conditions, escalation, delegation, self-approval removal and policy freezing at cycle open, and the absence of any pay figure in logs, notifications and audit metadata are each covered.
- **Web.** `node --test` files in the existing pattern for navigation gating and the cycle builder; browser checks at 1440px and 375px.
- **Load.** A 5,000-person cycle launch completes in the worker within 5 minutes and the team view answers under 500 ms.

## 20. Security and privacy

- Review text, feedback, sign-off comments and appeals are encrypted at rest at field level. Care derives its key from `RECORDS_FIELD_ENCRYPTION_KEY`; appraisals uses its own `APPRAISAL_FIELD_ENCRYPTION_KEY` so the two data sets can be rotated and revoked separately.
- Review content never appears in logs, notifications (which say "Your review is ready", never what it says), search indexes, or analytics events.
- Universal search does not index appraisal content.
- Pay data uses its own key, `APPRAISAL_PAY_FIELD_ENCRYPTION_KEY`, so it can be rotated or revoked without touching reviews. The payroll export is the only place pay leaves the system in clear, and each export is audited with who, when and how many rows.
- The workspace developer API does not expose reviews in the first release; only aggregated analytics and goal data in Phase 4.
- Admin console staff cannot read review content. Support access needs a time-limited grant from the workspace owner, which is audited.
- A data-protection impact assessment is written before Stage 2, because AI-assisted evaluation of employees is treated as high-risk under the EU AI Act and is restricted by several US state laws. Legal review is a prerequisite for Stage 3, not something this spec can settle.

## 21. Out of scope for the first release

Mobile app, equity or share grants, benefits and commission plans, currency conversion, running payroll or moving money, continuous real-time feedback in chat, pulse or activity data as evidence, automated rating suggestions, forced ranking, and languages other than English for the seeded frameworks.

## 22. Open questions

1. Should managers see a subject's self-review before writing their own, or only after? This spec assumes after the self-review is submitted.
2. Who owns the wording list for the fairness check, and how often is it reviewed?
3. Is a works-council or union consultation step needed for any design partner? If so, evidence and AI should be off for that workspace until it is done.
4. Which three to five workspaces are the design partners?
