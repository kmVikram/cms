# R1 API Contract

**Status:** Draft for implementation planning  
**Style:** Authenticated Next.js server actions for writes; direct, scoped Firestore listeners for live reads. This is an internal application contract, not a public REST API.  
**Data model:** [R1 Data Model](./r1-data-model.md)

## 1. Contract rules

- The verified Firebase session supplies caller UID and roles. Callers never pass an actor UID, role, or permission claim as trusted input.
- Every action parses its input on the server and returns a typed success or named failure. User-facing copy is mapped from the error code; Firebase or provider errors are never returned raw.
- Task writes run in a Firestore transaction that rereads current data, checks role plus assignment, applies the transition/policy function, recomputes derived fields, and appends activity in the same commit.
- Every mutation includes a `mutationId`. The server writes a receipt atomically with the mutation. Repeating the same ID and payload returns the original result; reusing the ID for a different payload returns `idempotency_key_reused`.
- Task mutations include `expectedUpdatedAt`. If the task changed since the caller read it, the action returns `stale_task` plus the current safe task summary; the client reconciles and asks the user to retry.
- Date-only inputs use `YYYY-MM-DD` in IST for `dateAssigned`, `dueDate`, and `shootDate`. Instants such as `scheduledAt` use RFC 3339 UTC strings at the action boundary and Firestore timestamps in storage.
- Admin can act on any task and can approve any content type. When Admin uses a permission or transition override outside the default role policy, `overrideReason` is required (10+ characters) and written to audit.
- Writes that arrive offline are queued locally with their original `mutationId` and replayed in order on reconnect. Before a queued task mutation is first sent, its `expectedUpdatedAt` is refreshed from the latest successful preceding mutation for that task. If a request may have committed but its response was lost, retry the exact same payload and mutation ID. The server revalidates each action. A rejected or stale action stops dependent queued actions and is shown to the user for resolution; it is not silently dropped. `submitScript` is online-only because the immutable snapshot must be fetched from Drive before the approval workflow can advance.

## 2. Shared types

```ts
type ContentType =
  | "youtube_video"
  | "short_form"
  | "ad_video"
  | "yt_short"
  | "brand_collab";

type Stage =
  | "script"
  | "script_review"
  | "script_redo"
  | "script_approved_shoot_pending"
  | "shoot_done_editing_pending"
  | "edit_done_review_pending"
  | "review_done_schedule_pending"
  | "scheduled"
  | "released";

type Priority = "very_high" | "important" | "low";
type Decision = "approve" | "request_changes";
type LocalDate = string; // validated YYYY-MM-DD in Asia/Kolkata
type UtcInstant = string; // validated RFC 3339 UTC instant
type FileSlot =
  | "reference"
  | "script_doc"
  | "raw_footage"
  | "rough_cut"
  | "final"
  | "thumbnail"
  | "captions";
type EditingStatus =
  | "yet_to_begin"
  | "rough_cut"
  | "in_progress"
  | "waiting_for_review"
  | "finished";
type ThumbnailStatus =
  | "not_needed"
  | "pending"
  | "in_progress"
  | "in_review"
  | "done";
type ApiErrorCode =
  | "unauthenticated" | "user_inactive" | "permission_denied" | "role_mismatch"
  | "not_assigned" | "slot_forbidden" | "due_date_admin_only" | "shoot_date_admin_only"
  | "assignees_admin_only" | "reviewer_only" | "scheduler_only" | "not_found"
  | "task_archived" | "validation_error" | "stale_task" | "invalid_transition"
  | "needs_comment" | "override_reason_required" | "missing_script"
  | "drive_authorization_required" | "drive_snapshot_failed" | "missing_raw_footage"
  | "missing_cut" | "missing_final" | "thumbnail_pending" | "brand_not_approved"
  | "missing_schedule" | "platform_required" | "published_url_invalid"
  | "parent_task_invalid" | "assignee_role_mismatch" | "idempotency_key_reused"
  | "import_row_needs_review";

type ActionResult<T> =
  | { ok: true; data: T }
  | {
      ok: false;
      error: {
        code: ApiErrorCode;
        message: string;
        field?: string;
        currentTask?: TaskSummary;
      };
    };

type MutationContext = {
  mutationId: string; // UUID generated once per user intent
};

type TaskMutationContext = MutationContext & {
  expectedUpdatedAt: string; // RFC 3339 UTC; required for task mutations
};

type TaskMutationData = {
  task: TaskSummary;
  activityEventId?: string;
  relatedId?: string; // e.g. fileEntryId, scriptVersionId, or commentId
  mutationId: string;
};

type Assignees = {
  writer: string | null;
  shooter: string | null;
  editor: string | null;
  thumbnail: string | null;
  scheduler: string | null;
};

type FileEntry = {
  fileEntryId: string;
  slot: FileSlot;
  driveFileId: string;
  url: string;
  name: string | null;
  addedBy: string;
  addedAt: UtcInstant;
  isCurrent: boolean;
  reachable: boolean | null;
};

type TaskSummary = {
  taskId: string;
  title: string;
  contentType: ContentType;
  stage: Stage;
  priority: Priority;
  editingStatus: EditingStatus | null;
  thumbnail: { required: boolean; status: ThumbnailStatus };
  scriptState: "not_started" | "draft" | "in_review" | "changes_requested" | "approved";
  dueDate: LocalDate | null;
  shootDate: LocalDate | null;
  scheduledAt: UtcInstant | null;
  releasedAt: UtcInstant | null;
  platforms: string[];
  assignees: Assignees;
  currentFiles: Partial<Record<FileSlot, { fileEntryId: string; url: string; name: string | null }>>;
  blocker: { item: string; ownerUid: string | null } | null;
  stageEnteredAt: UtcInstant;
  archived: boolean;
  updatedAt: UtcInstant;
};

type TaskDetail = TaskSummary & {
  legacyId: string | null;
  importedAt: UtcInstant | null;
  dateAssigned: LocalDate;
  brief: string | null;
  brandApproved: boolean | null;
  approvedScriptVersionId: string | null;
  parentTaskId: string | null;
  childTaskIds: string[];
  fileEntries: FileEntry[];
};

type PostCommentRequest = TaskMutationContext & {
  taskId: string;
  body: string;
  mentions: string[];
  anchorType: "task" | "file" | "script_version";
  anchorId: string | null;
};

type CreateTaskRequest = MutationContext & {
  title: string;
  contentType: ContentType;
  priority: Priority;
  dueDate?: LocalDate | null;
  shootDate?: LocalDate | null;
  dateAssigned?: LocalDate;
  brief?: string | null;
  assignees?: Partial<Assignees>;
  platforms?: string[];
  parentTaskId?: string | null;
  brandApproved?: boolean;
};

type UpdateTaskRequest = TaskMutationContext & {
  taskId: string;
  patch: Partial<{
    title: string;
    contentType: ContentType;
    priority: Priority;
    dueDate: LocalDate | null;
    shootDate: LocalDate | null;
    dateAssigned: LocalDate;
    assignees: Partial<Assignees>;
    platforms: string[];
    brief: string | null;
    brandApproved: boolean;
    parentTaskId: string | null;
  }>;
};

type AddDriveLinkRequest = TaskMutationContext & {
  taskId: string;
  slot: FileSlot;
  url: string;
};

type SubmitScriptRequest = TaskMutationContext & {
  taskId: string;
  fileEntryId: string;
};

type ReviewRequest = TaskMutationContext & {
  taskId: string;
  versionId?: string; // required for script review
  decision: Decision;
  comment?: string; // required for request_changes
  overrideReason?: string; // Admin acting outside the default reviewer policy
};

type ScheduleTaskRequest = TaskMutationContext & {
  taskId: string;
  scheduledAt: UtcInstant;
  platforms: string[];
};

type ReleaseTaskRequest = TaskMutationContext & {
  taskId: string;
  publishedUrl: string;
};
```

`TaskSummary` is the card/list DTO above. It never contains activity, comments, or script body text. `TaskDetail` adds legacy/import fields, brief, parent/child IDs, and current file history. Script body snapshots are returned only from the task's script-version read and only to users who can read the task.

## 3. Read contract

Reads are not server actions. The browser subscribes directly to Firestore using the Firebase client SDK; security rules enforce the same scope as the query.

| Read surface | Query/authorization rule | Returned data |
|---|---|---|
| Board and task lists | `visibleTo array-contains currentUid`, `archived == false`; filters may only narrow this result. Released board column limited to 14 days. | Task summaries. |
| Shoot/due calendar | Query tasks in caller's `visibleTo` scope by `shootDate` or `dueDate`; schedule/release events use visible tasks. | Only events for tasks the caller can read. |
| Task drawer | Read task only when UID is in `visibleTo`; subcollections inherit parent task visibility. | Task detail, file entries, script-version metadata/snapshot, activity, comments. |
| Released archive | Same visibility filter; stage Released; order by `releasedAt`; archived excluded. | Released task summaries. |
| Release calendar | Any active signed-in user may read `releaseCalendar`; only title, date/time, and platform(s). | Minimal calendar projection; never the task record. |
| Team member picker | Active users read safe fields from `userProfiles`; Admin reads full `users`. | Display name, avatar, active state; role details only where the caller is authorized. |
| Audit | Admin only; query by actor, action, and date range. | Audit events without secrets or file contents. |
| Saved filters | Owner only under `users/{uid}/savedViews`. | Name and filter values. |

The client cannot write directly to any task, activity, script, file, comment, audit, user, invite, config, receipt, or calendar-projection document.

## 4. R1 write actions

All action names below are server-side TypeScript functions with Zod input schemas. Return types are `ActionResult<T>`. Each task mutation returns the updated task summary and the activity event ID where applicable.

### Task lifecycle and fields

| Action | Input | Authorization and behavior |
|---|---|---|
| `createTask` | `mutationId`, title, content type, priority; optional due/shoot dates, brief, assignees, platforms, parent task, and brand approval. | Admin only. Enforce title 3–120 chars; Very High/Important needs due date; YT Short needs a valid YouTube Video parent; only role-compatible users can be assigned. Allocate `CMS-####` transactionally. Start at Script except YT Short, which starts at Shoot Done – Editing Pending. |
| `updateTask` | `mutationId`, task ID, `expectedUpdatedAt`, allowlisted patch. | Admin may update title/type/priority/due and shoot dates/dateAssigned/assignees/platforms/brief/brand approval/parent. Writer may update brief on assigned tasks. Strategists may update title/platforms/brief for their platform's content. Changing priority to Very High/Important requires a due date in the same patch. `stage`, script state, editing status, release status, and derived fields are never accepted. Revalidate content-type and parent/child invariants after a type or parent change. |
| `archiveTask` / `restoreTask` | `mutationId`, task ID, `expectedUpdatedAt`. | Admin only. Set/clear archive fields, write activity and audit, remove/recreate calendar projection as applicable. Never hard-delete. |
| `setEditingStatus` | `mutationId`, task ID, `expectedUpdatedAt`, status. | Assigned editor or Admin; status `finished` is only set by cut approval. `waiting_for_review` atomically transitions to Edit Done – Review Pending and requires a current Rough cut or Final file. |
| `setThumbnailStatus` | `mutationId`, task ID, `expectedUpdatedAt`, status. | Assigned thumbnail owner (must hold an editor role), fallback assigned editor, or Admin. A required thumbnail cannot be marked Done without a current Thumbnail file. |

### Files and script review

| Action | Input | Authorization and behavior |
|---|---|---|
| `addDriveLink` | `mutationId`, task ID, `expectedUpdatedAt`, slot, Drive URL. | Enforce the per-slot policy in the data model (including its broader reference-slot access); Admin may override. Accept supported Drive file/folder URL shapes only, extract `driveFileId`, append a file-history entry, set current pointer, set `name: null` in R1, and recompute blocker. Never accept arbitrary URLs or upload bytes. |
| `submitScript` | `mutationId`, task ID, `expectedUpdatedAt`, current Script doc `fileEntryId`. | Assigned Script Writer only. Requires a current Drive link. Read/export text through the approved read-only Drive authorization, capture immutable `bodySnapshotText` and hash, create next script version, move task to Script Review, and append activity atomically after revalidating the file pointer. If authorization or export fails, do not create a partial version. |
| `reviewScriptVersion` | `mutationId`, task ID, `expectedUpdatedAt`, script version ID, decision, optional comment, optional override reason. | Default reviewer: Admin for YouTube Video/Ad Video/Brand Collab; matching platform strategist for Short Form/YT Short. Admin may approve any. Request changes requires a 10+ character comment and moves to Script Redo. Approval pins `approvedScriptVersionId` to the snapshot and moves to Script Approved – Shoot Pending. Admin override outside default reviewer role requires a 10+ character reason. |
| `reviewCut` | `mutationId`, task ID, `expectedUpdatedAt`, decision, optional comment, optional override reason. | Same reviewer policy as scripts. Request changes requires a 10+ character comment and returns task to Shoot Done – Editing Pending with editing status In Progress. Approval sets editing status Finished and moves to Review Done – Schedule Pending. Admin override requires a reason. |

The read-only Drive authorization is an explicit R1 dependency. If a writer has not authorized access to the linked Google Doc, `submitScript` returns `drive_authorization_required`; there is no silent fallback to an unversioned approval.

### Pipeline, scheduling, release, and comments

| Action | Input | Authorization and behavior |
|---|---|---|
| `markShootDone` | `mutationId`, task ID, `expectedUpdatedAt`. | Assigned Shooter or Admin. Requires current Raw footage; transitions Script Approved – Shoot Pending to Shoot Done – Editing Pending. |
| `adminOverrideTaskStage` | `mutationId`, task ID, `expectedUpdatedAt`, target stage, reason, optional comment. | Admin only. Applies any target stage through the shared transition function; reason is required and recorded in audit. No caller can directly set `stage`. |
| `scheduleTask` | `mutationId`, task ID, `expectedUpdatedAt`, `scheduledAt`, selected `platforms`. | Assigned Reels Scheduler or Admin from Review Done onward. One shared time and selected platform set in R1. Requires Final file, required thumbnail Done, and Brand approved where applicable. Upserts `releaseCalendar` projection in the same transaction. |
| `releaseTask` | `mutationId`, task ID, `expectedUpdatedAt`, published URL. | Assigned Scheduler or Admin. Requires valid HTTPS URL; moves Scheduled to Released, stores the single primary URL and `releasedAt`, and updates calendar projection. |
| `postComment` | `mutationId`, task ID, body, mentions, anchor type and anchor ID. | Any user who can read the task. Mentions must resolve to active users in the task's `visibleTo`; anchors must belong to the task. Append comment and activity in one transaction. |

### Admin and personal settings

| Action | Input | Authorization and behavior |
|---|---|---|
| `inviteUser` | `mutationId`, email, one or more roles. | Admin only. Normalize email, create/update invite allowlist, and record audit. Only invited email can complete sign-in. |
| `changeUserRoles` | `mutationId`, UID, new role list. | Admin only. Update user record/claims, trigger idempotent `visibleTo` backfill, and audit the change. |
| `deactivateUser` | `mutationId`, UID. | Admin only. Mark inactive, revoke refresh tokens, trigger visibility backfill, preserve attribution, and record Drive-folder removal reminder. |
| `saveBoardView` / `deleteBoardView` | `mutationId`, view ID as needed, name and supported filters. | Authenticated user may manage only their own views. Filters narrow visible tasks and cannot broaden `visibleTo`. |
| `updateConfig` | `mutationId`, config key, validated config patch. | Admin only. Updates display labels, configured platforms, content types, or priorities without changing stable stored enum keys. |
| `previewRole` | UI-only role selection; no server mutation. | Admin-only, read-only simulation. It may narrow displayed results but never changes server identity or grants the simulated role's write permissions. |

### Sheet import

`previewSheetImport` and `commitSheetImport` are Admin-only server jobs. Preview returns row mapping, warnings, and ambiguous-row review items without writes. Commit is idempotent on `legacyId`, allocates task IDs, applies the approved mapping directly (not through normal stage transitions), computes derived fields, and writes import activity/audit records. Re-running a completed import updates matching legacy tasks rather than duplicating them.

## 5. Shared transition engine

Named actions are the only client-facing transition interfaces. `submitScript`, `reviewScriptVersion`, `markShootDone`, `setEditingStatus`, `reviewCut`, `scheduleTask`, `releaseTask`, and `adminOverrideTaskStage` all delegate to one pure `transition(task, action, actor, input)` function. It returns the validated field changes or a named denial; the server action applies those changes with task, activity, derived fields, and receipt in one transaction. There is no generic client action that accepts an arbitrary stage value.

## 6. Error codes

| Code | Meaning / UI response intent |
|---|---|
| `unauthenticated`, `user_inactive` | Sign in again or contact Admin. |
| `permission_denied`, `role_mismatch`, `not_assigned`, `slot_forbidden` | Caller lacks the specific role, assignment, or slot permission required. Use a specific denial code where one exists. |
| `due_date_admin_only`, `shoot_date_admin_only`, `assignees_admin_only`, `reviewer_only`, `scheduler_only` | Named permission denials for sensitive fields and workflow actions. |
| `not_found`, `task_archived` | Task cannot be changed in its current state. |
| `validation_error` | Field-level input error; include `field`. |
| `stale_task` | Another change landed first; return current task summary and reconcile. |
| `invalid_transition` | Target stage is not legal from current stage. |
| `needs_comment`, `override_reason_required` | Backward move or Admin override needs required text. |
| `missing_script`, `drive_authorization_required`, `drive_snapshot_failed` | Script link or readable snapshot unavailable; do not advance stage. |
| `missing_raw_footage`, `missing_cut`, `missing_final`, `thumbnail_pending`, `brand_not_approved` | Transition guard not satisfied. |
| `missing_schedule`, `platform_required`, `published_url_invalid` | Schedule/release input is incomplete or invalid. |
| `parent_task_invalid`, `assignee_role_mismatch` | Related task or assignment violates the model. |
| `idempotency_key_reused` | Same mutation ID was reused with a different request body. |
| `import_row_needs_review` | Row is ambiguous; route to Admin import review without guessing. |

## 7. Acceptance scenarios

- Admin and role-appropriate reviewer can approve a script; a writer cannot self-approve; Admin can approve across types with a reason when overriding the default reviewer policy.
- Script submission captures a stable snapshot; changing the Drive source later does not change the submitted/approved snapshot. Script submission is disabled offline; other supported mutations queue and replay.
- Every backwards transition without a 10+ character comment is rejected; Admin arbitrary-stage override without a reason is rejected.
- Shooter/editor/scheduler can mutate only their assigned work and permitted fields; non-Admin due-date, shoot-date, title, priority, and assignment writes are denied.
- `visibleTo` queries and Firestore rules agree; a Scheduler sees all content types from Review Done onward, while other users remain scoped by role.
- Scheduling fails with the specific missing guard; successful schedule writes task and release-calendar projection atomically. Releasing requires a valid HTTPS URL.
- Drive links are validated, current-file history is preserved, and no client can write Firestore task or audit documents directly.
- Replaying the same mutation ID returns the original result; offline replay order is preserved and a stale/denied command blocks dependent queued actions.
- Import preview performs no writes; commit is idempotent by `legacyId` and logs imported rows.

## 8. R1 boundary

R1 does not expose binary uploads, Google publishing APIs, per-platform schedule/link records, Drive preview metadata, push/email notification actions, captions jobs, or teleprompter actions. CSV export is planned in R3 by the Project Plan; the Product Requirements list it without an explicit release tag, so this draft follows the plan and excludes it from R1 unless product scope is changed.
