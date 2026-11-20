# Patvero Appraisals: build specification

Status: scope approved 2026-11-20; Phase 0 is in progress. Nothing else in this document is built yet. Revised the same day after an independent review (`appraisals-review-20261120.md`); section 23 lists what changed.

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
- **Turning the feature off never deletes data, and never locks people out of it.** Flags and plan downgrades hide the product and stop product automation. Records stay, retention and legal holds keep running, and the retained-data path in section 12 lets authorised people read and export what is held without an active plan or flag.
- **A timeout is never recorded as a person's action.** A review nobody acknowledged is closed as unacknowledged; an approval nobody gave is escalated, not assumed.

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
| E-signature | Document signers, fields and a document audit trail. Not used for review sign-off or pay letters, which the appraisals module handles itself (section 12) | `workspace_document_signers`, `workspace_document_audit_events` |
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
- **The plan is the workspace's plan.** Rule 8 uses the workspace's own subscription only. `SubscriptionService.requireActive(userId, workspaceId)` also accepts the requesting user's personal subscription, so two members of one workspace can resolve to different plans; the evaluator must not call it. Add `SubscriptionService.workspacePlan(workspaceId)`, which reads only subscriptions owned by the workspace, takes no user, and is what background jobs use too. Whether a member's personal plan lets them do something is the plan gate's business and never changes whether a release flag is on.
- **The hash is stable.** A workspace that is in at 10% stays in at 25%.
- **Cache for 30 seconds in Redis**, keyed by flag key, invalidated from `flagAction` and `updateFlag`. New evaluations see a kill at once on the instance that handled it and within 30 seconds elsewhere.
- **A slow read can never undo a kill.** Each flag has a generation counter in Redis. A cache fill reads the generation before it queries the database and writes only if the generation is unchanged, in one atomic compare-and-set; invalidation increments the generation. The cached value also carries the row's `version`, and a fill never replaces a newer version with an older one. If Redis is unavailable the evaluator reads the database directly without caching.
- **Fail closed.** If the flag lookup throws, the feature is off.
- `targeting` is free-form JSON today. This spec fixes its shape to `{ allowWorkspaceIds?: string[]; denyWorkspaceIds?: string[]; planCodes?: string[] }` and validates it in `AdminFeatureFlagDto`.

Use `@RequiresFeatureFlag('appraisals.goals')` (a flag key from 5.3, never a plan code) on controllers, enforced by a guard that runs after `AuthenticationGuard`. The decorator's argument is typed to the flag catalog and the module refuses to start if a controller names a key that is not in it. A flag that is off returns 404, not 403, so an unreleased product is not discoverable. Section 5.5 lists the plan code and flag key for every area.

Expose `GET /api/v1/feature-flags` returning the evaluated map for the current workspace, limited to an allow-list of client-visible keys. The web app holds it in a context next to `entitlement-context` and refreshes it when the workspace changes, when the tab regains focus, and every 30 seconds while the tab is visible. Each request carries a sequence number and a response older than the latest applied one is discarded. Navigation items gain an optional `flag` beside `feature`.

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
| `appraisals.development` | `appraisals.reviews` | Development plans; succession views |
| `appraisals.analytics` | `appraisals.reviews` | Analytics, exports, API |
| `appraisals.compensation` | `appraisals.calibration` | Pay bands, pay cycles, recommendations, approvals and letters (Phase 4) |

Seed all eleven as `draft`, `enabled: false`, 0%.

### 5.4 Rollout stages

| Stage | Flag state | Exit criteria |
|---|---|---|
| 0 Dark | All flags off. Code merges to main behind the gates | Migrations applied in production with no errors |
| 1 Internal | `allowWorkspaceIds` holds the Patvero team workspace | One full cycle run end to end by the team |
| 2 Design partners | Three to five named workspaces added | Each completes a cycle; no data-access defect open |
| 3 Percentage | 10%, then 25%, then 50% of eligible plans, at least a week apart | Error rate and job failure rate inside `healthThresholds` |
| 4 General availability | 100%; flags stay in place as kill switches | Two release cycles with no rollback |

A kill stops new work: product routes return 404 and product automation skips jobs for affected workspaces. It does not cancel a cycle, and it does not touch the retained-data path, retention or legal holds (section 12).

Each period a flag is off for a workspace with an open cycle is stored in `appraisal_pause_intervals` (`workspace_id`, `flag_key`, `started_at`, `ended_at`, `applied_to_cycle_ids`). When the flag returns, deadlines that fell inside the interval are extended by its length exactly once: the extension is applied per cycle and recorded on the interval, so a retried job cannot extend twice, and reminders scheduled for the old dates are discarded by comparing their deadline generation with the cycle's current one.

### 5.5 Gates by area

Every endpoint and job has exactly one row here. Both columns must pass.

| Area | Plan code | Flag key |
|---|---|---|
| Organisation structure | `appraisals.core` | `appraisals` |
| Goals and check-ins | `appraisals.core` | `appraisals.goals` |
| Frameworks, templates, cycles, reviews, sign-off | `appraisals.core` | `appraisals.reviews` |
| Development plans | `appraisals.core` | `appraisals.development` |
| Succession | `appraisals.advanced` | `appraisals.development` |
| 360 feedback | `appraisals.advanced` | `appraisals.feedback360` |
| Evidence | `appraisals.advanced` | `appraisals.evidence` |
| AI drafting | `appraisals.advanced` | `appraisals.ai_drafts` |
| Calibration | `appraisals.advanced` | `appraisals.calibration` |
| Fairness checks | `appraisals.advanced` | `appraisals.fairness` |
| Compensation | `appraisals.advanced` | `appraisals.compensation` |
| Analytics, exports | `appraisals.advanced` | `appraisals.analytics` |
| Retained-data read and export (section 12) | none | none |
| External feedback by invitation token | the inviting workspace's gates, checked server-side | `appraisals.feedback360` |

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

Most access comes from who you are to the person. It is resolved from two things only: the managers recorded on the review itself, and the live reporting chain above the review's current manager.

- **Current manager.** `appraisal_reviews.manager_user_id` is the person operating the review now. It is set at launch from the reporting line on the launch date and changes only through a recorded transfer.
- **Manager history.** `appraisal_review_manager_history` holds every manager the review has had, with dates and the handover note. It is append-only.
- **Upper chain.** People above the current manager, read from `org_reporting_lines` as it stands today.
- **No retroactive access.** Access is never derived by asking "who managed this person during the review period". Editing or backdating the organisation structure therefore cannot open an old review to anyone. Only a transfer recorded on the review, or an explicit permission, changes who can read it.
- **After a transfer** the outgoing manager keeps read access to the text they wrote and their handover note, and loses the rest. Their chain loses access unless it is also the new manager's chain.
- **Leavers and inactive members** lose all access when their membership stops being active, including to reviews they wrote.

Access is granted per projection, not per review. A person allowed one view is not thereby allowed another:

| Projection | Contains | Who |
|---|---|---|
| Own self-review draft | The subject's own responses, in any state | The subject only |
| Manager draft | The manager's responses before submission | The current manager only |
| Submitted self-review | The subject's submitted responses | Current manager; upper chain once the manager has submitted |
| Submitted manager review | Manager responses, ratings, cited evidence | Upper chain; holders of `appraisal.review.read_all` |
| Published employee view | The shared review as released, with cited evidence | The subject; current manager; upper chain; `appraisal.review.read_all` |
| Calibration summary | Ratings, the manager's summary paragraph, goal attainment. No full text, evidence or feedback | Participants of that calibration session |
| Feedback response | One reviewer's own answers | That reviewer only, until submitted |
| Feedback results | Released, aggregated feedback (section 7.5) | Current manager; the subject if the cycle shares it |
| Evidence feed | A person's evidence items | The subject; current manager |
| Pay worksheet | Section 14 | Section 14 |

Rules:

- `AppraisalAccessService` exposes one method per projection (`assertCanReadManagerDraft`, `assertCanReadCalibrationSummary`, and so on) plus the matching write checks. There is no general `assertCanRead(reviewId)`.
- Each projection has its own response type built by the service. Controllers never return a table row.
- Lists, counts, search, PDFs, exports and the input assembled for AI all go through the same projection methods. A count is an access decision too: "3 reviews awaiting you" must not reveal reviews the caller cannot open.
- **No shortcuts.** Workspace `owner`, `admin` and wildcard permissions grant nothing here. Care's access helper has owner and wildcard read shortcuts; they must not be copied.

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
| `appraisal_reviews` | `cycle_id`, `workspace_id`, `subject_user_id`, `manager_user_id` (current; set at launch, changed only by transfer), `job_profile_id` (snapshotted), `status`, `overall_rating`, `calibrated_rating`, `published_version_id`, `published_at`, `first_viewed_by_subject_at`, `acknowledged_at`, `closed_reason` |
| `appraisal_review_manager_history` | `review_id`, `manager_user_id`, `from_at`, `to_at`, `handover_note_ciphertext`, `transferred_by` |
| `appraisal_review_versions` | `review_id`, `version`, `content_ciphertext` (the full review as shared), `content_hash`, `created_by`, `reason` (`published`, `amended`) |
| `appraisal_review_statements` | `review_version_id`, `section_key`, `position`, `text_ciphertext` |
| `appraisal_statement_citations` | `statement_id`, `evidence_item_id`, `evidence_snapshot_ciphertext`, `evidence_hash` |
| `appraisal_review_responses` | `review_id`, `author_user_id`, `author_role` (`self`, `manager`), `section_key`, `item_key`, `rating`, `body_ciphertext`, `status` (`draft`, `submitted`) |
| `appraisal_review_amendments` | `review_id`, `author_user_id`, `reason_ciphertext`, `from_version_id`, `to_version_id` |
| `appraisal_signoffs` | `review_id`, `review_version_id`, `content_hash`, `signer_user_id`, `role` (`subject`, `manager`, `second_line`), `signed_at`, `ip_hash`, `comment_ciphertext`, `disagrees` |
| `appraisal_appeals` | `review_id`, `raised_by_user_id`, `grounds_ciphertext`, `status`, `resolver_user_id`, `outcome` |

A published review is an immutable version. Publishing copies the review into `appraisal_review_versions` with a content hash, splits it into statements, and stores each citation with a snapshot and hash of the evidence as it was. Amending creates a new version; nothing is edited in place. Sign-offs record the version and hash they signed. The `appraisal_reviews` row holds only workflow state.

**Encryption.** Review bodies, versions, statements, citation snapshots, handover notes, amendment reasons, sign-off comments and appeal grounds are all encrypted at field level. None of that content is ever copied into audit metadata, which holds identifiers and hashes only.

The encryption service is shared from `src/common/field-encryption.service.ts` (Phase 0), under these constraints:

- Care's existing ciphertext is format `v1`: AES-GCM with a format prefix, one key derived from `RECORDS_FIELD_ENCRYPTION_KEY`, no key identifier. The shared service must keep decrypting `v1` exactly as today, and Care keeps writing `v1` until a separate, planned migration. Care's tests pass unchanged.
- Appraisals writes a new format `v2`: the ciphertext carries a key identifier, and the purpose, workspace id and record id are bound in as additional authenticated data, so a value copied to another record or workspace fails to decrypt.
- `v2` keys come from a keyring (current key plus retired keys for reading). Rotation is tested with old and new ciphertext readable side by side.

### 7.5 Feedback (Phase 2)

Two separate concerns that must never be joinable: who was asked, and what was said.

| Table | Key columns | Purpose |
|---|---|---|
| `appraisal_feedback_invitations` | `review_id`, `reviewer_user_id` or `external_email_ciphertext`, `relationship` (`peer`, `direct_report`, `cross_team`, `external`), `nominated_by`, `approved_by`, `status`, `due_at`, `anonymous`, `completed` (boolean) | Administration: nominate, approve, remind, track completion |
| `appraisal_feedback_drafts` | `invitation_id`, `answers_ciphertext` | A reviewer's unsent draft. Deleted on submission |
| `appraisal_feedback_responses` | `review_id`, `relationship_bucket`, `answers_ciphertext`, `attributed_reviewer_user_id` (null when anonymous) | Submitted answers |
| `appraisal_feedback_releases` | `review_id`, `released_at`, `released_by`, `buckets` (jsonb: bucket, response count) | One row when results are released |
| `appraisal_feedback_external_tokens` | `invitation_id`, `token_hash`, `expires_at`, `revoked_at`, `used_at` | External reviewers |

Anonymous feedback:

- **No link from a response to an invitation.** An anonymous response row has no invitation id, no reviewer id, no timestamp and no sequence that reveals order: the primary key is a random uuid and the table has no `created_at`. Submission inserts the response, sets `completed` on the invitation and deletes the draft in one transaction, so there is nothing to join afterwards.
- **A submitted anonymous response cannot be edited or withdrawn,** because finding it again would require a link. The reviewer is told this before submitting.
- **Results are released once, together.** Nothing is visible until the feedback stage closes. Then all responses for the review are released in one step, in random order. There is no incremental or per-response release.
- **Minimum cohort per released bucket.** Every bucket shown (a relationship group, a question, any filter) needs at least three responses. Smaller buckets are merged into a single "other" bucket; if that is still under three, those responses are withheld and counted only in the completion figure. The API offers no filter that can cut a bucket below three, so results cannot be differenced.
- **Completion is tracked apart from answers.** Managers and admins see who has and has not completed, as a status with no time. Completion times are not stored at finer than "completed".
- **Audit events for anonymous submission** record that a response was submitted for the review, with no actor.
- **What is not promised.** Writing style and specific examples can identify an author. The form says so, and anonymity is described to reviewers as "your name is not attached", not as a guarantee.

External reviewers do not have a Patvero session. They use a separate route authenticated only by the invitation token: the server resolves workspace, review and invitation from the token hash and ignores any identifier in the URL or body. The route shows the questions and the subject's name and role, nothing from the review. It supports saving a draft, enforces expiry, revocation and rate limits, and submits atomically.

### 7.6 Evidence (Phase 2)

| Table | Key columns |
|---|---|
| `appraisal_evidence_settings` | `workspace_id`, `enabled`, `sources` (jsonb per source: on or off), `enabled_by`, `enabled_at`, `employee_notice_sent_at` |
| `appraisal_evidence_items` | `workspace_id`, `subject_user_id`, `source` , `source_entity_type`, `source_entity_id`, `occurred_at`, `title`, `summary`, `metrics` (jsonb), `added_by` (`system` or a user id), `hidden_by_subject_request_at` |
| `appraisal_review_evidence` | `review_id`, `evidence_item_id`, `pinned_by_user_id`, `section_key` |

Unique on (`workspace_id`, `source`, `source_entity_type`, `source_entity_id`, `subject_user_id`) so collectors are idempotent.

An evidence item cited by a published review is not needed afterwards: the citation holds its own snapshot and hash (section 7.4). Deleting or correcting an item therefore never rewrites a published record.

### 7.7 AI, calibration, fairness (Phase 3)

| Table | Key columns |
|---|---|
| `appraisal_ai_runs` | `workspace_id`, `review_id`, `requested_by`, `model`, `prompt_version`, `input_evidence_ids`, `input_digest`, `status`, `output_ciphertext`, `tokens_in`, `tokens_out`, `accepted_sentence_count`, `discarded_sentence_count` |
| `appraisal_calibration_sessions` | `workspace_id`, `cycle_id`, `name`, `unit_ids`, `facilitator_user_id`, `status`, `target_distribution` (jsonb, optional guidance) |
| `appraisal_calibration_participants` | `session_id`, `user_id` |
| `appraisal_calibration_changes` | `session_id`, `review_id`, `from_rating`, `to_rating`, `reason`, `changed_by`, `created_at` |
| `appraisal_fairness_findings` | `workspace_id`, `cycle_id`, `review_id`, `kind`, `severity`, `detail_ciphertext`, `status` (`open`, `acknowledged`, `resolved`), `resolved_by`, `resolution_note_ciphertext` |

`appraisal_calibration_changes` is append-only at the database layer: a trigger rejects update and delete, as the booking ledger does.

### 7.8 Development and audit (Phase 4, audit in Phase 1)

| Table | Key columns |
|---|---|
| `appraisal_development_plans` | `workspace_id`, `subject_user_id`, `review_id`, `status` |
| `appraisal_development_actions` | `plan_id`, `title`, `kind` (`training`, `stretch`, `mentoring`, `certification`), `due_on`, `status`, `linked_entity_type`, `linked_entity_id` |
| `appraisal_succession_entries` | `workspace_id`, `position_or_profile_id`, `candidate_user_id`, `readiness` (`now`, `1_2_years`, `3_plus_years`), `risk_of_loss` |
| `appraisal_audit_events` | `workspace_id`, `actor_user_id`, `action`, `subject_user_id`, `review_id`, `before_hash`, `after_hash`, `metadata`, `previous_event_hash`, `event_hash` |

### 7.9 Compensation (Phase 4)

Defined in section 14: `appraisal_pay_settings`, `appraisal_pay_bands`, `appraisal_pay_records`, `appraisal_pay_cycles`, `appraisal_pay_budgets`, `appraisal_pay_guidelines`, `appraisal_pay_recommendations`, `appraisal_pay_recommendation_revisions`, `appraisal_pay_budget_reservations`, `appraisal_pay_approval_runs`, `appraisal_approver_groups`, `appraisal_approver_group_members`, `appraisal_pay_approval_policies`, `appraisal_pay_approval_steps`, `appraisal_pay_approvals`, `appraisal_pay_letters`.

## 8. State machines

**Cycle:** `draft` → `scheduled` → `open` → `calibrating` → `publishing` → `closed`. Also `cancelled` from any state before `publishing`.

**Review:** `not_started` → `self_in_progress` → `self_submitted` → `manager_in_progress` → `manager_submitted` → (`in_calibration` →) `ready_to_share` → `shared` → `acknowledged` or `closed_unacknowledged`. Also `appealed` from `shared`, `acknowledged` or `closed_unacknowledged`, returning to `shared` when resolved.

Rules:

- A manager can start before the self-review is submitted, but cannot read the self-review until it is, and cannot submit until either it is submitted or the self-review stage has closed.
- **Calibration is optional per cycle.** A cycle has `calibration_enabled`, which can be true only when the workspace has the `appraisals.advanced` plan and the `appraisals.calibration` flag when the cycle launches. Without it, `manager_submitted` goes straight to `ready_to_share`. This is the normal path for Business workspaces and for every Phase 1 cycle, and the cycle state `calibrating` is skipped the same way.
- If calibration becomes unavailable mid-cycle (a downgrade or a kill), reviews already `in_calibration` stay there. An appraisal admin then chooses, per cycle, to wait for it to return or to release them to `ready_to_share` with their pre-calibration ratings; the choice is audited. Reviews are never left with no way forward.
- `shared` requires a manager sign-off. If the cycle setting `require_second_line` is on, it also requires a second-line sign-off.
- Acknowledgement is something only the subject can do. It means "I have seen this", not "I agree"; `disagrees` and a comment are captured separately. Opening the shared review records `first_viewed_by_subject_at`, which is a different fact from acknowledging it.
- If the subject does not acknowledge within the configured window (default 14 days), the review moves to `closed_unacknowledged` with `closed_reason` set to `acknowledgement_window_elapsed`. The PDF, the record and analytics show it as "not acknowledged", with whether and when it was viewed. It is never shown or counted as acknowledged. The subject can still acknowledge later, which moves it to `acknowledged`.
- When a subject's manager changes mid-cycle, an appraisal admin or the outgoing manager's manager transfers the review. The outgoing manager is asked for a handover note. The transfer closes one row and opens another in `appraisal_review_manager_history`, and access follows section 6.2. A reporting-line change alone does not transfer a review; the transfer is an explicit, audited step so a backdated organisation edit cannot move confidential reviews.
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

**Input boundary.** Replacing names with placeholders does not make free text safe, so the request is built from an allow-list, not by filtering a larger object:

- The input is a typed object (`AppraisalAiInput`) with a fixed set of fields. It is assembled only from projections the requesting manager is authorised to read (section 6.2), after source filtering. Nothing else can be added to the request.
- Evidence enters as its structured fields (title, dates, metrics, template-built summary), which the collectors wrote. Raw artefact bodies, document contents, task descriptions and comments are not included.
- Free text written by people (the self-review, manual evidence, goal descriptions) passes a screen for pay figures, health and absence terms, and names or identifiers of anyone other than the subject. A passage that trips the screen is left out and the manager is told that part was excluded; it is not sent redacted-in-place.
- Evidence flagged as wrong by the subject, hidden, or deleted is excluded.
- All artefact text is passed as data in a delimited block. The system prompt states that nothing inside it is an instruction, and the output schema gives the model no way to act on one.
- `input_digest` on the run records a hash of exactly what was sent.

**Output**, validated against a JSON schema:

```json
{ "sentences": [ { "text": "…", "evidenceIds": ["…"], "kind": "strength | growth | observation" } ],
  "gaps": [ "No evidence found for the competency 'Mentoring'" ] }
```

**Guardrails:**

- A sentence is kept only if every id in `evidenceIds` is in the set actually sent in that run. An id that is well-formed but was not in the input (another person's, another workspace's, another period's, or invented) discards the sentence. A sentence with no ids is discarded.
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

- Sign-off records the signer, time, the review version signed and its content hash, and a hash of the IP address.
- When a review is shared, a PDF of that version is rendered. **It is not a workspace document.** The documents module decides access by "private to the owner" or "visible to the workspace" (`documents.service.ts`), which cannot express "the subject, their manager chain and authorised HR", and a folder name protects nothing. Review PDFs and pay letters are stored by the appraisals module under their own storage prefix and served only by appraisal endpoints, which run the projection check from section 6.2 on every request. They never appear in the document library, document search, document intelligence, lifecycle lists or shared links, and there is no long-lived download URL: each download is a short-lived signed URL issued after a fresh access check.
- Retention is set per workspace (default 6 years after the review closes, then deletion; anonymised aggregates are kept). A legal hold from the admin console suspends deletion.
- Export: a subject can download everything held about them (reviews, goals, evidence, non-anonymous feedback) as a ZIP. This covers data-access requests.
- Deletion requests are resolved in this order: a legal hold blocks deletion; otherwise drafts and uncited evidence are removed at once; published review versions and their citation snapshots are kept to the end of retention unless law requires earlier. The requester is told which applied.

**Retained-data path.** Holding data creates obligations that do not depend on the customer paying or on a flag being on. These endpoints and jobs have no plan gate and no flag gate:

- `GET /appraisals/retained/me` and `POST /appraisals/retained/me/export`: a person reads and exports what is held about them.
- `GET /appraisals/retained/reviews` and `POST /appraisals/retained/export`: holders of `appraisal.review.read_all` read and export published records for the workspace.
- Retention deletion, legal holds and deletion requests keep running.

They are read-only, show published versions only (no drafts, no workflow actions), and still enforce identity, the projection rules, anonymous-feedback protection and auditing. They stay available for the retention period after a downgrade, a kill, or the product being withdrawn.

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

At execution time, not only when it was queued, every product job rechecks the gates for its own area from section 5.5 (its module flag with prerequisites, and its plan code), and evidence jobs also recheck that the workspace's consent and the specific source are still on. A job that fails a check exits without effect and is not retried. Retention, legal-hold and deletion jobs are not product automation and run regardless (section 12).

## 14. Compensation (Phase 4, in the first release)

Compensation turns calibrated ratings into pay recommendations inside a budget, with approval, letters and a payroll export. It has its own flag (`appraisals.compensation`, prerequisite `appraisals.calibration`) and sits under `appraisals.advanced`. It reads calibrated ratings; nothing in the review flow depends on it, so it can be switched off without affecting reviews.

Patvero records pay decisions. It does not run payroll or move money.

### 14.1 Scope of the first release

In: base-pay merit increases, one-off bonuses, promotions with a pay change, pay bands, budgets per unit, guideline ranges, approval chain, pay equity check, letters, payroll export.

Out: equity or share grants, benefits, commission plans, currency conversion (each budget is in one currency), and automatic sync to a payroll provider (Phase 5 with HRIS sync).

### 14.2 Rules

- **Money is an integer in the currency's minor unit**, with an ISO currency code beside it. No floating-point arithmetic. Percentages are stored as basis points.
- **Pay amounts are encrypted at field level** and never appear in logs, notifications, search, analytics events or AI requests. Figures leave the server in exactly four places, each behind its own access check: the worksheet for someone allowed amounts, an approver's queue for the items at their step, a person's own pay view and letter, and the payroll export.
- **Who can see pay:** the employee sees their own after release. A manager sees their direct reports' pay figures only when the workspace has turned on `manager_pay_visibility` (off by default), and then only during an open pay cycle. An approver sees the figures for the recommendations waiting at their step. Holders of `appraisal.compensation.view` see all. A workspace owner or admin sees none by default.
- **Managers still take part when visibility is off.** Their worksheet shows each report's calibrated rating, a band position label (below, near or above the midpoint) and the guideline range as a percentage; they recommend a percentage and never see an amount. The budget meter shows the share of budget used, not a sum.
- **Off means the server does not send amounts.** The percentage-only worksheet is a separate response type with no amount fields; it is not the full response with fields hidden. Error messages, validation text, export rows and tooltips for that manager carry no amounts either. Masking in the interface is a courtesy on top of this, never the control.
- **One calculation basis.** A percentage applies to annualised base pay at full-time equivalent, as recorded in the pay record current when the recommendation revision was created. The revision stores the base, the percentage, the rounding rule and the resulting amount, so the figure cannot drift between submission and release.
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
| `appraisal_pay_cycles` | `workspace_id`, `appraisal_cycle_id` (required), `name`, `effective_date`, `status`, `approval_policy_id`, `approval_policy_snapshot` (jsonb), `manager_pay_visibility` (as set at open), `settings` (proration and rounding rules) | Always follows an appraisal cycle in the first release. The policy is frozen when the cycle opens |
| `appraisal_pay_budgets` | `pay_cycle_id`, `unit_id`, `owner_user_id`, `kind` (`merit`, `bonus`, `promotion`), `currency`, `budget_minor`, `reserved_minor`, `version` | One row per unit, kind and currency |
| `appraisal_pay_budget_reservations` | `budget_id`, `recommendation_revision_id`, `amount_ciphertext`, `released_at` | One open reservation per revision and budget |
| `appraisal_pay_guidelines` | `pay_cycle_id`, `rating_value`, `band_position` (`below_mid`, `near_mid`, `above_mid`), `min_bp`, `max_bp` | The merit matrix |
| `appraisal_pay_recommendations` | `pay_cycle_id`, `subject_user_id`, `review_id`, `current_revision_id`, `approved_revision_id`, `status` | Unique on cycle and subject. Workflow state only; the figures live in revisions |
| `appraisal_pay_recommendation_revisions` | `recommendation_id`, `revision`, `recommender_user_id`, `base_pay_record_id`, `base_ciphertext`, `increase_bp`, `proposed_ciphertext`, `bonus_ciphertext`, `promotion_job_profile_id`, `outside_guideline`, `reason_ciphertext`, `content_digest`, `submitted_at` | Immutable once submitted. A trigger rejects update and delete |
| `appraisal_approver_groups` | `workspace_id`, `name`, `description`, `archived_at` | A named set of people, such as "Remuneration committee" |
| `appraisal_approver_group_members` | `group_id`, `user_id`, `added_by` | |
| `appraisal_pay_approval_policies` | `workspace_id`, `name`, `version`, `status` (`draft`, `published`, `retired`), `applies_to` (jsonb: unit ids, or all) | Versioned; publishing a change creates a new version |
| `appraisal_pay_approval_steps` | `policy_id`, `position`, `name`, `approver_kind`, `approver_ref`, `required_approvals`, `condition` (jsonb), `escalate_after_days`, `escalate_to_step` | One row per step, in order. See 14.5 |
| `appraisal_pay_approval_runs` | `recommendation_revision_id`, `policy_version`, `status` (`in_progress`, `approved`, `returned`, `superseded`), `started_at` | One run per submitted revision |
| `appraisal_pay_approvals` | `approval_run_id`, `recommendation_revision_id`, `content_digest`, `step_position`, `approver_user_id`, `acting_for_user_id`, `decision` (`approved`, `returned`, `not_required`), `comment_ciphertext`, `decided_at` | Append-only |
| `appraisal_pay_letters` | `recommendation_id`, `recommendation_revision_id`, `storage_key`, `content_hash`, `scheduled_release_at`, `released_at`, `first_viewed_at`, `superseded_by` | Stored and served by the appraisals module, never as a workspace document (section 12) |

**Budgets are reserved, not summed.** Checking a total and then writing separately would let two submissions each pass and together overspend. Instead:

- Each budget row holds `reserved_minor` in clear (an aggregate for a unit, visible only to its owner and compensation managers) and a `version`.
- Submitting a recommendation revision locks its budget rows (`SELECT … FOR UPDATE`, always in ascending budget id so two multi-budget submissions cannot deadlock), checks `reserved_minor + amount <= budget_minor`, writes a row in `appraisal_pay_budget_reservations` and updates `reserved_minor`, all in one transaction. If it does not fit, the submission fails with no partial effect.
- A reservation is released in the same way when a recommendation is returned, withdrawn or superseded by a new revision, or when the person leaves the cycle.
- Lowering a budget below what is reserved is rejected.
- A budget is in one currency. A recommendation in another currency cannot draw on it.
- All arithmetic is integer minor units and basis points, in the API and in workers.

### 14.4 Flow

1. **Set up.** A compensation manager defines bands per job profile and location, and imports current pay by CSV with a dry-run preview (email, amount, currency, period, FTE, effective date).
2. **Open a pay cycle.** Choose the appraisal cycle it follows, the effective date, budgets per unit, the guideline matrix and the approval policy (the workspace default unless another is picked). The cycle can only open once that appraisal cycle's calibration sessions are closed and every step of the policy resolves to at least one eligible approver.
3. **Manager worksheet.** One row per direct report: calibrated rating, position in band, the guideline range, and fields for increase, bonus and promotion. With `manager_pay_visibility` on, it also shows current pay, the compa-ratio (current pay divided by the band midpoint) and amounts; with it off, percentages and the band position label only. A meter shows budget used and remaining. New joiners are prorated by the cycle's rule.
4. **Submit and approve.** Each recommendation passes through the steps of the cycle's approval policy in order. Any step can return it with a comment.
5. **Pay equity check.** Before final approval the cycle shows, per job profile and level, the spread of proposed pay and increase by rating. Where the workspace holds demographic data it also shows gaps by group, in aggregate only and only for groups of ten or more. Findings are recorded like fairness findings and must be acknowledged before approval.
6. **Release.** A letter is generated for each person from the approved revision and stored by the appraisals module (section 12). Before a scheduled release runs, it rechecks that the letter's revision is still the approved one; if not, it does nothing. Release can be scheduled so letters appear after managers have had the conversation. The employee is notified that a letter is ready; the notification carries no figures.
7. **Record and export.** On the effective date a new `appraisal_pay_records` row is written for each approved change, and a payroll export (CSV) is available to compensation managers. Both read the approved revision, never the worksheet. Each export is audited.

**Approvals bind to figures.** Every submission creates a new immutable revision and a new approval run. Each approval records the revision and its content digest. Returning a recommendation ends the run; editing and resubmitting creates a new revision and a new run that starts at step one, and marks the old run `superseded`. A decision submitted against a revision that is no longer current is rejected. Nothing approved for one figure can ever authorise another.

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

- **`required_approvals`** is how many different people must approve at a step that resolves to more than one person. 1 means any one member; a higher number is a quorum; "all" is the number of eligible members when the step opens, fixed for that run. One person counts once however many members they act for, so a delegate holding three delegations is still one vote.
- **`condition`** makes a step apply only to some recommendations, for example increases above a percentage, anything outside the guideline, promotions, or a set of units. A step whose condition is not met is recorded as "not required" rather than left blank.
- **`escalate_after_days`** and **`escalate_to_step`** hand a waiting approval to another step's approvers when nobody acts in time. Escalation replaces who must approve; it never counts as approval, and the obligation stays open until a person decides. It is recorded and notifies the compensation managers. A policy whose escalations form a loop cannot be published.

Rules:

- **Frozen per cycle.** The policy version is copied onto the pay cycle when it opens. Editing the policy later affects only cycles opened afterwards.
- **Resolved per recommendation.** Relative kinds (`reporting_level`, `unit_lead`, `budget_owner`) resolve from the organisation structure as of the cycle's effective date.
- **No self-approval, checked at the moment of decision.** Eligibility is checked for the person actually deciding, when they decide: they must still hold the membership, group or authority the step names, and must be neither the subject nor the author of that revision. This applies equally to delegates and to approvers assigned by hand. Removing ineligible people when the step opens is not enough, because a delegation can put them back.
- **A step with nobody eligible is not skipped.** It goes to its escalation step; if there is none, the compensation managers must assign an approver, which is audited and subject to the same checks.
- **The same person is not counted twice in a row.** If consecutive steps resolve to the same single person, their approval at the first is carried to the next and recorded as such.
- **Delegation.** An approver can delegate to one other person for a date range. A delegate cannot delegate onward. Decisions made by a delegate record both names (`acting_for_user_id`).
- **Groups change.** A member added to a group mid-step can act; a member removed cannot. An approval given by someone later removed stands, because they were eligible when they gave it.
- **Validation before a cycle opens.** The system resolves every step for every person in the cycle and reports unresolvable ones (an empty group, a vacant unit lead, a chain shorter than the level asked for) so they are fixed first.
- **Default policy.** A new workspace starts with a two-step policy: the budget owner, then anyone holding `appraisal.compensation.approve`. It is a starting point the workspace can replace entirely.

The policy and step tables are named for pay, but the engine is written without pay-specific logic so review sign-off and appeals can use it later.

### 14.6 Edge cases

- A person who changes manager mid-cycle moves to the new manager's worksheet with the draft kept and both names recorded.
- A person who leaves before release is removed from the cycle and their budget share is returned.
- A person with no band (no job profile or no matching location) appears with a warning and no guideline; the manager can still recommend, with a reason.
- A part-time person's figures are shown both at their FTE and full-time equivalent.
- Reopening an approved cycle does not reopen approvals wholesale. Each recommendation that changes gets a new revision and a full new approval run; recommendations that do not change keep their approval. Letters for changed recommendations are superseded, not deleted, and the person is told a corrected letter has replaced the earlier one.
- Turning `manager_pay_visibility` **off** takes effect at once, including for open cycles: managers drop to the percentage-only worksheet on their next request. Turning it **on** applies only to cycles opened afterwards, so people are not exposed mid-cycle without notice. The settings screen says this in plain words before either change is saved.

## 15. API

All under `/api/v1` and documented with the existing OpenAPI decorators so `openapi:check` passes. Product endpoints are guarded by `AuthenticationGuard`, `@RequiresPlanFeature` and `@RequiresFeatureFlag` with the pair from section 5.5. Two groups are deliberately different: the retained-data endpoints have authentication but no plan or flag gate (section 12), and the external feedback endpoints have no member session at all and authenticate by invitation token (section 7.5).

| Area | Endpoints |
|---|---|
| Flags | `GET /feature-flags` |
| Organisation | `GET/POST/PATCH /org/units`, `GET/POST/PATCH /org/positions`, `GET/PUT /org/reporting-lines`, `POST /org/import` (with `?dryRun=true`), `GET /org/chart` |
| Goals | `GET/POST /appraisals/goals`, `PATCH /appraisals/goals/:id`, `POST /appraisals/goals/:id/checkins`, `POST /appraisals/goals/:id/links` |
| Frameworks | `GET/POST/PATCH /appraisals/frameworks`, `/appraisals/rating-scales`, `/appraisals/templates`, `POST /appraisals/templates/:id/publish` |
| Cycles | `GET/POST /appraisals/cycles`, `PATCH /appraisals/cycles/:id`, `POST /appraisals/cycles/:id/preview-population`, `POST /appraisals/cycles/:id/launch`, `POST /appraisals/cycles/:id/cancel` |
| Reviews | `GET /appraisals/reviews?scope=` (`mine`, `team` or `all`), `GET /appraisals/reviews/:id`, `PUT /appraisals/reviews/:id/responses`, `POST /appraisals/reviews/:id/submit`, `POST /appraisals/reviews/:id/share`, `POST /appraisals/reviews/:id/acknowledge`, `POST /appraisals/reviews/:id/amend`, `POST /appraisals/reviews/:id/appeal`, `POST /appraisals/reviews/:id/meeting` |
| Feedback | `POST /appraisals/reviews/:id/feedback-invitations`, `GET /appraisals/feedback/assigned`, `PUT /appraisals/feedback/invitations/:id/draft`, `POST /appraisals/feedback/invitations/:id/submit`, `POST /appraisals/reviews/:id/feedback/release`, `GET /appraisals/reviews/:id/feedback/results` |
| External feedback | `GET /public/appraisal-feedback/:token`, `PUT /public/appraisal-feedback/:token/draft`, `POST /public/appraisal-feedback/:token/submit` |
| Retained data | `GET /appraisals/retained/me`, `POST /appraisals/retained/me/export`, `GET /appraisals/retained/reviews`, `POST /appraisals/retained/export` |
| Review files | `POST /appraisals/reviews/:id/pdf-link`, `POST /appraisals/compensation/me/letters/:id/link` (each returns a short-lived signed URL after an access check) |
| Evidence | `GET/PUT /appraisals/evidence/settings`, `GET /appraisals/evidence?subject=`, `POST /appraisals/evidence`, `POST /appraisals/evidence/:id/flag`, `PUT /appraisals/reviews/:id/evidence` |
| AI | `POST /appraisals/reviews/:id/drafts`, `GET /appraisals/reviews/:id/drafts/:runId` |
| Calibration | `GET/POST /appraisals/calibration`, `GET /appraisals/calibration/:id`, `POST /appraisals/calibration/:id/changes`, `POST /appraisals/calibration/:id/close` |
| Fairness | `GET /appraisals/cycles/:id/fairness`, `PATCH /appraisals/fairness/:id` |
| Development | `GET/POST/PATCH /appraisals/development-plans`, `/actions` |
| Analytics | `GET /appraisals/analytics/completion`, `/ratings`, `/goals`, `/managers`, `GET /appraisals/exports/:kind` |
| Compensation | `GET/POST/PATCH /appraisals/compensation/bands`, `POST /appraisals/compensation/pay/import` (with `?dryRun=true`), `GET/POST/PATCH /appraisals/compensation/cycles`, `PUT /appraisals/compensation/cycles/:id/budgets`, `PUT /appraisals/compensation/cycles/:id/guidelines`, `GET/PUT /appraisals/compensation/settings`, `GET/POST/PATCH /appraisals/compensation/approver-groups`, `PUT /appraisals/compensation/approver-groups/:id/members`, `GET/POST/PATCH /appraisals/compensation/approval-policies`, `POST /appraisals/compensation/approval-policies/:id/publish`, `POST /appraisals/compensation/cycles/:id/validate-approvals`, `GET /appraisals/compensation/approvals/assigned`, `PUT /appraisals/compensation/approvals/delegation`, `GET /appraisals/compensation/cycles/:id/worksheet`, `PUT /appraisals/compensation/recommendations/:id`, `POST /appraisals/compensation/recommendations/:id/submit`, `POST /appraisals/compensation/recommendations/:id/decision`, `GET /appraisals/compensation/cycles/:id/equity`, `POST /appraisals/compensation/cycles/:id/release`, `GET /appraisals/compensation/cycles/:id/payroll-export`, `GET /appraisals/compensation/me` |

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
| 0 Foundations | `FeatureFlagsService`, guard, `GET /feature-flags`, web flag context. Organisation tables, editor and CSV import. Shared field encryption. Plan codes. Flags seeded | A flag flipped in the admin console changes an already-open web app within 30 seconds. A slow read cannot restore a killed flag. Two members of one workspace with different personal plans get the same flag result. Reporting chain resolves correctly for a past date. Care's existing ciphertext still decrypts | 2–3 weeks |
| 1 Core | Frameworks, templates, goals and check-ins, cycles, self and manager reviews without calibration, per-projection access, immutable published versions, sign-off, PDF served by the module, retained-data path, audit ledger, reminders | Internal team completes one full cycle from self-draft to employee view with no calibration step. Access tests in section 19 pass, including through every file and export route | 5–6 weeks |
| 2 Feedback and evidence | 360 feedback with anonymity, external reviewers, evidence settings, collectors for projects, meetings, notes and documents, evidence panel, review meeting link | A design partner runs a cycle with feedback and evidence on. Anonymity tests in section 19 pass | 4–5 weeks |
| 3 Intelligence | AI drafting, fairness checks, calibration sessions and 9-box | Every drafted sentence traceable to evidence. Calibration change log complete and append-only | 3–4 weeks |
| 4 Pay and insight | Compensation with configurable approval policies (section 14), analytics, exports, development plans, succession | A design partner runs a pay cycle from worksheet to letters under its own approval policy. Pay access, stale-approval and concurrent-budget tests pass | 7–8 weeks |
| 5 Verticals and enterprise extras | Care and Church packs, public API endpoints, HRIS and payroll sync, retention controls, hardening from partner feedback | Percentage rollout begins, then general availability | 3–4 weeks |

Each phase merges to main behind its flags and can be released independently. The first release (general availability) includes everything through Phase 5. Moving compensation into Phase 4 and the vertical packs into Phase 5 the configurable approval policy, and the changes from the independent review (section 23) raise the total estimate from 17–23 weeks to 24–30 weeks.

## 19. Testing

- **Access matrix (blocking).** A table-driven integration test against a real database, with a fixed organisation of about twelve people across two workspaces. For every endpoint that returns review, feedback, evidence or pay data, and for every projection in section 6.2, every person requests every other person's record and the result is compared against the table. It covers lists and counts, file links (including a copied id, an old version and a link issued before access was lost), exports, the retained-data path and the AI input assembly. It includes a review under two managers in one period, a backdated organisation edit, a leaver, an inactive member and a cross-workspace id. This runs in CI and no phase ships with a failure.
- **Anonymity.** No API response, export, audit event or log line contains a reviewer id, invitation id, timestamp or order for an anonymous response. A manager who nominated the reviewers and knows who has completed cannot join results to invitations. Three responses in total with a single-response subgroup do not expose that subgroup, by any filter or combination of requests. Nothing is readable before release.
- **Flag evaluator.** Unit tests for each rule in 5.2, bucket stability across percentage changes, and fail-closed on error. Against real Redis: pause a database read, kill and invalidate, resume the read, then evaluate on the same and another instance; the kill holds and no stale fill starts a fresh cache lifetime. Same workspace with mixed personal plans, no personal plan, and a worker with no user all get the same result, before and after a workspace plan change. A decorator naming an unknown flag key fails at startup.
- **State machines.** Every transition, every rejected transition, manager change and leaver cases. A Business workspace completes a cycle with no calibration state. Calibration removed mid-cycle leaves no review stuck. An unacknowledged review is never reported as acknowledged in the API, the PDF or analytics.
- **Jobs.** Idempotency (run twice, one effect). A job queued while its module flag was on does nothing if the flag, plan or evidence consent is off when it runs. An outage extends each deadline once however many times the job retries, and reminders for superseded dates are not sent. Retention and holds run with every flag off.
- **AI.** Contract tests with recorded responses: sentences without evidence are dropped; a sentence citing an id that was not in the input is dropped (another person's, another workspace's, deleted, flagged, invented); excluded fields never appear in the request body; a self-review containing a pay figure, a health reason or another person's name has that passage left out; evidence text containing an embedded instruction changes nothing; rate limits hold.
- **Append-only tables.** Update and delete are rejected by the database.
- **Compensation.** The access matrix is extended to every pay endpoint. Money arithmetic is tested with integer minor units, basis points and proration. Guideline and budget limits, letter visibility before and after release, the manager worksheet with pay visibility on and off (no amount reaches the client when off), approval policies with one, two and five steps covering every approver kind, quorum counted by distinct people, conditions, escalation that never approves, a rejected escalation loop, delegation including a delegate who is the subject, and policy freezing at cycle open; approve then return, edit and resubmit, then replay the old decision and run a delayed release job, and neither authorises the new figure; two simultaneous submissions that each fit a budget but together exceed it cannot both succeed, repeated with retries, returns, a budget edit and a second currency; and the absence of any pay figure in logs, notifications and audit metadata are each covered.
- **Web.** `node --test` files in the existing pattern for navigation gating and the cycle builder; browser checks at 1440px and 375px.
- **Load.** A 5,000-person cycle launch completes in the worker within 5 minutes and the team view answers under 500 ms.

## 20. Security and privacy

- Review text, feedback, sign-off comments and appeals are encrypted at rest at field level. Care derives its key from `RECORDS_FIELD_ENCRYPTION_KEY`; appraisals uses its own `APPRAISAL_FIELD_ENCRYPTION_KEY` so the two data sets can be rotated and revoked separately.
- Review content never appears in logs, notifications (which say "Your review is ready", never what it says), search indexes, or analytics events.
- Universal search does not index appraisal content.
- Pay data uses its own key, `APPRAISAL_PAY_FIELD_ENCRYPTION_KEY`, so it can be rotated or revoked without touching reviews. Pay figures leave the server only through the four exits listed in section 14.2; the payroll export is the only bulk one, and each export is audited with who, when and how many rows.
- The workspace developer API does not expose reviews in the first release; only aggregated analytics and goal data in Phase 4.
- Admin console staff cannot read review content. Support access needs a time-limited grant from the workspace owner, which is audited.
- A data-protection impact assessment is written before Stage 2, because AI-assisted evaluation of employees is treated as high-risk under the EU AI Act and is restricted by several US state laws. Legal review is a prerequisite for Stage 3, not something this spec can settle.

## 21. Out of scope for the first release

Mobile app, pay cycles that do not follow an appraisal cycle, equity or share grants, benefits and commission plans, currency conversion, running payroll or moving money, continuous real-time feedback in chat, pulse or activity data as evidence, automated rating suggestions, forced ranking, and languages other than English for the seeded frameworks.

## 22. Open questions

1. Should managers see a subject's self-review before writing their own, or only after? This spec assumes after the self-review is submitted.
2. Who owns the wording list for the fairness check, and how often is it reviewed?
3. Is a works-council or union consultation step needed for any design partner? If so, evidence and AI should be off for that workspace until it is done.
4. Which three to five workspaces are the design partners?

## 23. Changes from the independent review

An independent review on 2026-11-20 (`appraisals-review-20261120.md`) raised 18 findings. All were accepted. Two are defects in Phase 0 code and are being fixed there; the rest changed this document.

| Finding | Resolution | Where |
|---|---|---|
| F01 Flag result depended on the requesting user's plan | Evaluator uses the workspace's own plan only | 5.2 |
| F02 A slow read could restore a killed flag | Generation and version checked on every cache fill | 5.2 |
| F03 Plan code used where a flag key belongs | Example corrected; keys validated at startup; gate table added | 5.2, 5.5 |
| F04 Core reviews could not be published without calibration | Calibration is optional per cycle, with a defined path when it is removed | 8 |
| F05 Document folders cannot protect review or pay PDFs | Files are stored and served by the appraisals module with a check on every request | 12, 14.3 |
| F06 Export gated behind the product it must outlive | Retained-data path with no plan or flag gate | 2, 12, 15 |
| F07 Flags read once per session; jobs checked only the master flag | Bounded refresh in the web app; jobs recheck their own gates at execution; outage intervals stored | 5.2, 5.4, 13 |
| F08 One read check could not express different views | Access defined per projection | 6.2 |
| F09 Manager "as of the period" was ambiguous and could grant access retroactively | Access comes from managers recorded on the review and explicit transfers | 6.2, 7.4, 8 |
| F10 Encrypting the reviewer id did not make feedback anonymous | Invitations separated from responses; single release; cohort rules per bucket | 7.5 |
| F11 "Never sent to AI" was not enforceable | Allow-listed input, screened free text, citations validated against the input | 10 |
| F12 Timeout recorded as acknowledgement | Separate unacknowledged closure; viewing and acknowledging recorded apart | 2, 8 |
| F13 No concrete model for immutable records; encryption gaps | Review versions, statements, citation snapshots, signed content hash; wider encryption; Care's format preserved | 7.4, 7.6, 7.7, 12 |
| F14 Approvals not bound to the figures approved | Immutable revisions and approval runs | 14.3, 14.4 |
| F15 Budget check could be raced | Reservation under a row lock in one transaction | 14.2, 14.3 |
| F16 Delegation, quorum and escalation could defeat separation of duties | Eligibility checked at decision time; distinct people; escalation never approves | 14.5 |
| F17 Pay visibility enforced only in the interface | Separate server response types; four named exits; off applies immediately | 14.2, 14.6, 20 |
| F18 External reviewers cannot use member authentication; unmapped areas | Token-authenticated route; development flag added; standalone pay cycles removed from scope | 5.3, 5.5, 7.5, 15, 21 |
