# R1 Data Model

**Status:** Draft for product review  
**Scope:** Release 1, replacing the current production Google Sheet  
**Storage:** Cloud Firestore; video and other media remain in Google Drive

This document turns the R1 product requirements and architecture into a concrete logical data model. It is a design artifact, not an implementation schema. Field names are proposed canonical names; validation types and server-action contracts are defined in the companion R1 API Contract.

## 1. R1 modeling decisions

- A task represents one deliverable/video edit. Its platform field may contain more than one platform.
- For R1, a multi-platform task has one shared scheduled date/time and one published URL. The URL is the canonical/primary public link. Per-platform schedules and links are deferred.
- File bytes stay in Drive. R1 stores Drive IDs, URLs, and slot history; it does not require a manually entered file name. Drive preview metadata/reachability is a later enhancement.
- Writers author scripts in Drive for R1. On submission, the CMS captures an immutable text snapshot for review and approval. Script text editing and in-app version comparison remain R2.
- R1 includes a thumbnail requirement and status because scheduling is guarded by it. The UI may be basic; the persisted status is distinct from the pipeline stage.
- Board, task drawer, calendar, and authorization fields are backed by the task document and derived projections. The task document is not directly writable by clients.
- Instants (creation, submission, scheduled release, etc.) use Firestore timestamps (UTC) and are displayed in IST. Calendar dates with no time of day (date assigned, due date, shoot date) are stored as IST calendar-date strings `YYYY-MM-DD` so date-only values do not drift across time zones.

## 2. Firestore collection map

```text
tasks/{taskId}
  files/{fileEntryId}
  scripts/{scriptVersionId}
  activity/{eventId}
  comments/{commentId}

users/{uid}
  savedViews/{viewId}
userProfiles/{uid}
invites/{normalizedEmail}
config/{configId}
audit/{eventId}
counters/tasks
releaseCalendar/{taskId}
mutationReceipts/{uid}/requests/{mutationId}
```

`tasks/{taskId}` is the board/list read model. `files`, `scripts`, `activity`, and `comments` hold detail loaded by the task drawer. `releaseCalendar` is a minimal, team-visible projection; it must not expose task briefs, assignees, files, scripts, or other task details. It is updated atomically with the task when release-calendar fields change. `userProfiles` is the team-visible projection of safe user display fields. `savedViews` stores each user's private board filter presets.

## 3. `tasks/{taskId}` — canonical task

"Required" means the field is always present on the document; a `| null` type means it may be present with a null value.

| Field | Type | Required | Meaning / rule |
|---|---|---:|---|
| `taskId` | string | yes | Document ID, sequential human-readable ID `CMS-` plus a zero-padded number of at least four digits (`CMS-0034`; `CMS-10000` after `CMS-9999`); never reused. Sort by `createdAt`, not by ID string. |
| `legacyId` | string \| null | yes | Imported sheet ID such as `AUG001`; immutable after import; looked up by equality query. |
| `importedAt` | timestamp \| null | yes | Set only on tasks created by the sheet import (§9). |
| `title` | string | yes | 3–120 characters. |
| `contentType` | enum | yes | `youtube_video`, `short_form`, `ad_video`, `yt_short`, `brand_collab`. |
| `stage` | enum | yes | Exactly one of the nine pipeline stages listed below. Written only by the transition operation (and the audited import, §9). |
| `priority` | enum | yes | `very_high`, `important`, `low`; never a completion status. |
| `editingStatus` | enum \| null | yes | `yet_to_begin`, `rough_cut`, `in_progress`, `waiting_for_review`, `finished`; null before `shoot_done_editing_pending`. Written only through the transition operation (§6). |
| `thumbnail` | map | yes | `{required: boolean, status: enum}`; `status` is `not_needed`, `pending`, `in_progress`, `in_review`, or `done`. `required: false` ⇔ `status: not_needed`. `done` requires a current `thumbnail` file entry. |
| `scriptState` | enum | yes | Derived summary of the script workflow: `not_started`, `draft`, `in_review`, `changes_requested`, `approved`. Mapping in §4. Never client-written. |
| `approvedScriptVersionId` | string \| null | yes | Points to the approved `scripts` record. Required before entering `script_approved_shoot_pending`. |
| `brandApproved` | boolean \| null | yes | Non-null for Brand Collab only (defaults false); scheduling is blocked until true. Set by Admin; change is recorded in activity. |
| `assignees` | map | yes | `{writer, shooter, editor, thumbnail, scheduler}`; each value is a user UID or null. Admin assignment actions require the selected user to hold the matching role; `thumbnail` is assigned to an editor because there is no separate thumbnail role. Mutations require both the matching role and task assignment; Admin may override. |
| `memberUids` | string[] | yes | Derived from non-null assignees; supports “my tasks” queries. Never client-written. |
| `visibleTo` | string[] | yes | Derived read-access UIDs for this task (§6). Never client-written. |
| `dateAssigned` | string | yes | IST date `YYYY-MM-DD`. Defaults to today's IST date; Admin may adjust. Per-assignee assignment instants live in activity. |
| `dueDate` | string \| null | yes | IST date `YYYY-MM-DD`. Admin only. Must be non-null while priority is `very_high` or `important`; a priority change to either requires a due date in the same action. Imported tasks are exempt until next edited (§9). |
| `shootDate` | string \| null | yes | IST date `YYYY-MM-DD`. Admin only; optional. |
| `scheduledAt` | timestamp \| null | yes | One shared release date/time for all selected platforms in R1. Settable by Admin or the assigned scheduler from `review_done_schedule_pending` onward. Required to enter Scheduled. |
| `releasedAt` | timestamp \| null | yes | Set when entering Released; cleared if an Admin moves the task back out of Released. |
| `platforms` | string[] | yes | Empty until selected; then one or more platform IDs from `config` (e.g. `youtube`, `instagram`). At least one is required before Scheduled. A platform removed from config stays valid on existing tasks but cannot be newly selected. |
| `publishedUrl` | string \| null | yes | One canonical/primary public URL in R1; a valid `https` URL is required to enter Released; platform-domain checks are optional. |
| `parentTaskId` | string \| null | yes | For `yt_short`: references a non-archived `youtube_video` task (required, pending §10). Null for other content types. |
| `childTaskIds` | string[] | yes | IDs of child tasks; updated on the parent in the same transaction that sets or clears a child's `parentTaskId`. |
| `brief` | string \| null | yes | Admin, writer, or strategist supplied brief/reference notes. |
| `currentFiles` | map | yes | Derived `{[slot]: {fileEntryId, url, name?, addedBy, addedAt}}` for each slot that has a current entry; `name` is null until metadata is available. File history remains in `files`. |
| `blocker` | map \| null | yes | Derived `{item, ownerUid}` for the first unmet requirement at the current type/stage; null when nothing blocks. |
| `stageEnteredAt` | timestamp | yes | Set on each successful stage transition; drives time-in-stage display. |
| `calendarVisible` | boolean | yes | Derived flag for the minimal team-wide release calendar projection. |
| `archived` | boolean | yes | Defaults false. Archive instead of hard-delete. |
| `archivedBy`, `archivedAt` | UID \| null, timestamp \| null | yes | Set on archive, cleared on restore; both events also go to audit. |
| `createdBy`, `createdAt` | UID, timestamp | yes | Creation attribution. |
| `updatedBy`, `updatedAt` | UID, timestamp | yes | Last mutation attribution. |

### Stage enum values

Use stable machine values; display labels can be configured without changing stored values:

1. `script`
2. `script_review`
3. `script_redo`
4. `script_approved_shoot_pending`
5. `shoot_done_editing_pending`
6. `edit_done_review_pending`
7. `review_done_schedule_pending`
8. `scheduled`
9. `released`

The legal transitions, role checks, guards, comments for backward moves, and Admin override reason are enforced by one server-side transition operation. The stage is not an editable form field. The transition graph is defined in code; the stage order in `config` affects display only.

Every backward transition requires a comment of at least 10 characters, stored on the activity entry (and on the script version for script changes-requested).

### Thumbnail defaults

`youtube_video`, `yt_short`, `short_form`, and `brand_collab` default to `required: true, status: pending`; `ad_video` defaults to `required: false, status: not_needed`. An Admin can override per task. A required thumbnail must be `done` before scheduling.

The thumbnail file slot and `thumbnail.status` are writable by `assignees.thumbnail`, or by `assignees.editor` when no thumbnail assignee is set. The thumbnail assignee must hold an editor role; Admin may override.

## 4. Subcollections

### `tasks/{taskId}/files/{fileEntryId}`

Append one entry each time a Drive link is attached or replaced. Never overwrite history; the only mutable field is `isCurrent`, flipped by the server when a slot's current entry changes.

| Field | Type | Meaning |
|---|---|---|
| `slot` | enum | `reference`, `script_doc`, `raw_footage`, `rough_cut`, `final`, `thumbnail`, `captions`. |
| `driveFileId` | string | Extracted Drive file or folder ID; primary durable reference. |
| `url` | string | Canonical/openable Drive URL. |
| `name` | string \| null | R1 does not prompt for a name; null until R2 Drive metadata previews can provide it. |
| `addedBy` | UID | Actor who attached it. |
| `addedAt` | timestamp | Attachment time. |
| `isCurrent` | boolean | Exactly one current entry per slot when that slot has files. |
| `reachable` | boolean \| null | R1 starts unknown (`null`); optional Drive metadata checks may populate it in a later release. |

Slot permissions on an assigned task (Admin may fill any slot):

| Slot | Who may fill |
|---|---|
| `reference` | Admin, writer, or a strategist who can see the task |
| `script_doc` | writer |
| `raw_footage` | shooter |
| `rough_cut`, `final` | editor |
| `thumbnail` | thumbnail assignee, else editor (§3) |
| `captions` | editor |

All changes go through server actions. `currentFiles` on the task is a derived summary, not an independent source of truth.

### `tasks/{taskId}/scripts/{scriptVersionId}`

R1 records the Drive reference and an immutable text snapshot captured when the writer submits. The writer continues editing in Drive; reviewers approve the snapshot shown by the CMS. R2 can add an in-app editor without replacing the approval history.

A version record is created only when the writer submits. Its fields are write-once: submission fields at creation, review fields when the single review decision is made. The only later change is `approved → superseded`.

| Field | Type | Meaning |
|---|---|---|
| `version` | integer | Monotonically increasing per task. |
| `source` | enum | R1: `drive_link` or `legacy_import`; R2 may add `in_app`. |
| `fileEntryId` | string \| null | Required for `drive_link`; points to the Script doc file entry current at submission. |
| `bodySnapshotText` | string | Immutable plain-text export captured at submission; preserves script text and line breaks for review. |
| `snapshotCapturedAt` | timestamp | Time the CMS captured the submitted text. |
| `contentHash` | string | SHA-256 hash of the exact stored `bodySnapshotText`; used to detect accidental mutation of the snapshot. |
| `state` | enum | `submitted`, `changes_requested`, `approved`, `superseded`. |
| `submittedBy`, `submittedAt` | UID, timestamp | Writer submission attribution. |
| `reviewedBy`, `reviewedAt` | UID \| null, timestamp \| null | Reviewer decision attribution. |
| `reviewComment` | string \| null | Required (at least 10 characters) when requesting changes. |
| `createdAt` | timestamp | Equal to `submittedAt` for `drive_link` versions. |

Script actions are stage transitions, performed atomically by the transition operation:

| Action | Version record | Stage |
|---|---|---|
| Submit | create, `submitted` | `script` or `script_redo` → `script_review` |
| Request changes | `submitted` → `changes_requested` | `script_review` → `script_redo` |
| Approve | `submitted` → `approved`; any earlier `approved` → `superseded`; sets `approvedScriptVersionId` | `script_review` → `script_approved_shoot_pending` |

`scriptState` is derived from the latest version and the Script doc slot:

| Condition | `scriptState` |
|---|---|
| No versions and no current `script_doc` file | `not_started` |
| No versions, current `script_doc` file attached | `draft` |
| Latest version `submitted` | `in_review` |
| Latest version `changes_requested` | `changes_requested` |
| Latest version `approved` | `approved` |

**Reviewer:** Admin for long-form (`youtube_video`, `ad_video`, `brand_collab`); any user with the matching strategist role for `short_form` (Instagram) and `yt_short` (YouTube), with Admin able to approve any content type. An Admin acting outside the default reviewer role gives an override reason. The reviewer is not an assignee; `reviewedBy` records who decided.

The Drive file remains editable after submission, but later Drive edits do not change the CMS snapshot. The CMS approval is always attached to the immutable `scriptVersionId` and its `bodySnapshotText`; the Drive URL is retained as the author's working source.

### `tasks/{taskId}/activity/{eventId}`

Append-only task timeline, readable only by users allowed to read the task. Each successful mutation writes its activity entry in the same Firestore transaction as the state change.

Fields: `actorUid`, `action`, `field` (nullable), `before` (nullable), `after` (nullable), `fromStage` (nullable), `toStage` (nullable), `comment` (nullable), `at`, `durationInPreviousStageSeconds` (nullable). Activity is never edited or deleted, including by Admin.

### `tasks/{taskId}/comments/{commentId}`

Fields: `body`, `authorUid`, `createdAt`, `mentions` (UID array; each must be in the task's `visibleTo` at posting time), `anchorType` (`task`, `file`, or `script_version`), `anchorId` (nullable), `redactedBy` (nullable), `redactedAt` (nullable).

Comments are append-only in R1; corrections are new comments. The one exception is Admin redaction for content posted by mistake: the server replaces `body` with a placeholder, sets the redaction fields, and writes an audit event with the reason. The original text is not retained.

## 5. Supporting collections

### `users/{uid}`

Fields: `displayName`, `email`, `photoUrl` (nullable), `roles` (enum array), `active`, `notificationPrefs` (reserved for R2), `claimsUpdatedAt`, `createdAt`, `updatedAt`. Readable only by the user themself and Admins. Auth custom claims carry active roles; this document is the admin-managed source used to refresh claims.

Role enum: `admin`, `script_writer`, `shooter`, `long_form_editor`, `short_form_editor`, `reels_scheduler`, `youtube_strategist`, `instagram_strategist`.

**Role change or deactivation** runs one server operation that: updates this document and `userProfiles`; refreshes custom claims; recomputes `visibleTo` on every task whose visibility depends on the user's old or new roles or assignments (a batched backfill job, re-runnable and idempotent); and writes audit. Deactivation also revokes the user's refresh tokens, and Firestore rules require `request.auth.token.active == true`, so a stale ID token stops working on next refresh. Deactivation preserves task and activity attribution and triggers a reminder to remove the person from the Drive folder.

### `userProfiles/{uid}`

Team-visible projection: `{uid, displayName, photoUrl, active}`. Readable by any active signed-in user; written only by the server alongside `users/{uid}`. Firestore rules work at document level, so teammates read this projection rather than `users`.

### `users/{uid}/savedViews/{viewId}`

Fields: `name`, `filters` (assignee, content type, priority, platform, due-this-week, overdue), `createdAt`, and `updatedAt`. Views are private to their owner and never broaden the task query beyond `visibleTo`. The platform filter is applied client-side to the query result, because `platforms` and `visibleTo` are both arrays and Firestore allows only one `array-contains` per query.

### `invites/{normalizedEmail}`

Fields: `email`, `roles`, `invitedBy`, `invitedAt`, `acceptedAt` (nullable), `acceptedUid` (nullable), `active`. Normalization is trim plus lowercase. Only invited email addresses may complete sign-in, enforced in an Auth `beforeSignIn`/`beforeCreate` blocking function so uninvited accounts never get a session.

### `config/{configId}`

Admin-managed values: stage display labels/order, content type labels and defaults, configured platforms (ID, label, active flag), priority labels, and the thumbnail requirement default by content type. Stable keys remain in task records when labels change.

### `audit/{eventId}`

Admin/audit events separate from the task timeline: role changes, deactivation, task archive/restore, comment redaction, brand-approval changes, permission denials raised by server actions, and Admin stage overrides. Fields include `actorUid`, `action`, `targetType`, `targetId`, `reason` (required for override and redaction), `details`, and `at`. Append-only; Admin-readable.

Permission denials are written by the server action in a separate write, since a denied action has no state transaction. Denials enforced by Firestore rules on direct client access are not captured here.

### `counters/tasks`

One counter document storing the last allocated sequence number. Task creation increments the counter and writes the task in the same transaction, so a failed create allocates nothing and committed IDs are never reused.

### `mutationReceipts/{uid}/requests/{mutationId}`

Server-only idempotency receipts for online retries and replayed offline commands. Store `action`, `payloadHash`, `resultRef`, `resultSummary`, `createdAt`; never store secrets or full script content here. Reusing a mutation ID with the same hash returns the original result; reusing it with a different hash is rejected.

### `releaseCalendar/{taskId}`

Minimal projection readable by any active signed-in team member, regardless of task visibility: `{taskId, title, scheduledAt, platforms}`. No brief, assignees, files, script, comments, or other task details. Exists only when the task is calendar-visible, not archived, and has a scheduled time; written or deleted in the same transaction as the task change that affects it (scheduling, backward transitions, archive, restore). The task itself is never exposed through this broader read path.

## 6. Derived fields and consistency rules

One server-side `deriveTask` operation recomputes these after every relevant mutation; clients never write them:

- `memberUids` from `assignees`.
- `visibleTo`, the union of:
  - all Admins;
  - assigned users;
  - YouTube strategists for `youtube_video` and `yt_short`;
  - Instagram strategists for `short_form`;
  - all Reels schedulers from `review_done_schedule_pending` onward, for every content type.

  `ad_video` and `brand_collab` are visible only to Admins and assignees. Visibility of a child task does not grant visibility of its parent; the drawer shows only the parent's ID when the viewer cannot read it.
- `calendarVisible` is true from `review_done_schedule_pending` onward and false otherwise. The projection additionally requires `scheduledAt` and `archived == false`.
- `currentFiles` from current file-entry records.
- `scriptState` from script versions and the Script doc slot (§4).
- `blocker` from content type, stage, script approval, file slots, thumbnail, schedule, and published URL; first unmet item wins.

`visibleTo` also depends on users' roles, so role changes trigger the recomputation job in §5.

**Editing status and stage.** `editingStatus` is changed only through the transition operation:

| Action | `editingStatus` | Stage |
|---|---|---|
| Enter editing | → `yet_to_begin` | → `shoot_done_editing_pending` |
| Editor progress updates | `yet_to_begin` / `rough_cut` / `in_progress` | unchanged |
| Submit for review | → `waiting_for_review` | `shoot_done_editing_pending` → `edit_done_review_pending` (guard: current Rough cut or Final file) |
| Reviewer requests changes (comment required) | → `in_progress` | `edit_done_review_pending` → `shoot_done_editing_pending` |
| Reviewer approves | → `finished` | `edit_done_review_pending` → `review_done_schedule_pending` |

The edit reviewer follows the script-reviewer rule in §4. Admin may review and approve any content type; an Admin approval outside the default reviewer role is recorded as an override with a reason.

Other invariants:

- Entering Script Approved requires an approved script version.
- Entering Edit Done – Review Pending requires a current Rough cut or Final file.
- Entering Scheduled requires date/time, platform, Final file, required thumbnail Done, and Brand approved when applicable.
- Entering Released requires a valid published URL.
- A `yt_short` parent must be a non-archived `youtube_video`. Archiving a parent is allowed; children keep `parentTaskId` and the drawer marks the parent as archived.
- A task archive is reversible and audited; hard deletes are prohibited.
- Every user-visible field change and state transition is attributable in activity; privileged/security events also go to audit.

## 7. Access and query shape

- All client writes to tasks and subcollections, users, userProfiles, invites, config, audit, and mutation receipts are denied by Firestore rules. Server actions validate identity, permission, transition, and input, then write state, activity, and the idempotency receipt atomically.
- Every rule requires an active signed-in user (`request.auth.token.active == true`).
- Task reads require the requester UID in `visibleTo`; list queries include the same constraint. This is the task-level security boundary, not just a UI filter.
- `releaseCalendar` is the only team-wide task-derived read and carries only the minimal fields above.
- Activity and comments inherit the parent task's visibility. Audit and invite reads are Admin-only. Users read their own `users` document; teammates' display fields come from `userProfiles`.
- Search: `legacyId` and `taskId` lookups are equality queries with `visibleTo`. Title search is client-side over the user's loaded visible tasks; Firestore has no full-text search, and an array-based search-token field would conflict with `visibleTo`.
- Suggested initial composite indexes:
  - `visibleTo` (array-contains) + `archived` + `stage` + `dueDate` — board columns;
  - `visibleTo` + `archived` + `dueDate` — list view, due this week, overdue;
  - `visibleTo` + `archived` + `stage` + `releasedAt` — released history;
  - `visibleTo` + `archived` + `shootDate` — shoot schedule;
  - `visibleTo` + `archived` + `assignees.<slot>` + `stage` — role-specific “mine” queues;
  - `visibleTo` + `legacyId` — legacy lookup.

  `releaseCalendar` range queries on `scheduledAt` use the automatic single-field index. Do not combine `visibleTo` with another array filter (`memberUids`, `platforms`) in one query; use the role's assignee field for the “mine” constraint and filter platforms client-side.

## 8. Explicitly deferred beyond R1

- In-app script body editing, rich text, side-by-side script diffs, and teleprompter.
- Drive API preview cards, cached MIME/thumbnail/modified metadata, reachability refresh, and approved-revision capture (unless adopted per §10). R1 accepts and stores Drive links and IDs.
- Per-platform schedule dates and published URLs. R1 stores one shared schedule and one canonical published URL per task.
- In-app binary uploads, Cloud Storage, video playback, and publishing to external platforms.
- Notifications, browser push, email digests, captions jobs, dashboards/trends, and recurring tasks.

## 9. Legacy sheet import

Imported tasks may already be mid-pipeline without the records that R1 guards expect. The import is a one-off, Admin-run server job, audited as a single `import` event plus one per task:

- Writes `stage`, `editingStatus`, and other fields directly from the sheet mapping, bypassing transition guards. Guards apply to every transition after import.
- Sets `legacyId` and `importedAt`; allocates `taskId` from the counter.
- For tasks at `script_approved_shoot_pending` or later, creates one `scripts` version with `source: legacy_import`, `state: approved`, a null `fileEntryId` (or the imported script link if the sheet has one), and sets `approvedScriptVersionId`.
- Imports any Drive links in the sheet as file entries attributed to the importing Admin.
- Allows a null `dueDate` on high-priority imported tasks; the rule applies once the task is next edited.
- Computes all derived fields, including `blocker`, normally. An imported task may show a blocker for a step that already happened outside the CMS (e.g. no Final file on a Scheduled task); the drawer labels these as imported.
- Writes no activity history before `importedAt`, except one `imported` activity entry with the source sheet row.

## 10. Remaining implementation decisions

1. **Date requirement wording:** This model uses IST date-only strings for `dateAssigned`, `dueDate`, and `shootDate`, and UTC timestamps for instants. Update the product requirement that currently says every date is stored as a UTC timestamp.
2. **Snapshot extraction access:** R1 submission uses read-only per-user Google Drive authorization to capture the linked Google Doc text. A missing/expired grant blocks script submission until the writer reconnects; the CMS does not accept an unverified manual snapshot.

Settled R1 choices: Admin is the only task creator; writers submit Drive-linked scripts through the CMS; default script/cut reviewer is Admin for long-form and the matching platform strategist for Short Form/YT Shorts, with Admin able to approve any; schedulers see all content types from Review Done onward; multi-platform tasks share one schedule and one primary published URL; file links do not require manually typed file names; the thumbnail owner is an assigned editor (or the task editor); Idea tasks and Notion-style Drive previews are deferred.

## 11. Source documents

- Product Requirements: R1 scope, fields, stage guards, permissions, calendar visibility, files, and import requirements.
- Project Plan: role matrix, release sequence, cutover, and delivery scope.
- System Architecture: Firestore collections, server-side write path, derived visibility, audit, and Drive references.
