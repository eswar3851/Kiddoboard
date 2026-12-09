# Kiddoboard — production app plan

## Recommendation and scope

Build an Android app with Angular, Ionic and Capacitor, backed by Supabase (managed PostgreSQL, authentication and server functions). This keeps the main application in TypeScript, gives a native Android APK, and can later support phones and a browser. Use Ionic for navigation, touch controls and Android behavior, with Material 3 inspired design tokens; do not combine entire Ionic and Angular Material component libraries. This is a proposed stack, pending the device compatibility spike below.

The first release serves one family with multiple child profiles and can expand to multiple households safely. Points are non-monetary reward units. Keep real payments, banking, chat, advertising, analytics trackers and a rewards marketplace outside version one.

Assumptions awaiting confirmation: shared cloud accounts across devices, parent approval before points are awarded, a shared tablet with child PINs, daily and selected-weekday chores, and a family timezone. The design preview uses fictional names and data. It is an interactive concept, not a native app or a Figma document. The workspace was initially empty.

## Device compatibility is the first gate

Fire HD 10 is an Android-derived Fire OS device, without guaranteed Google Play Services. “Fire HD 10” alone does not establish Android API level or WebView capability. Confirm generation/model, Fire OS, Android API level, installed WebView and available storage before choosing exact dependency versions.

1. Build a small signed APK with the proposed Angular/Capacitor combination and install it on the actual tablet.
2. Verify startup, WebView rendering, local SQLite, secure credential storage, Wi-Fi loss/reconnect, Android back navigation, rotation, large text and app resume.
3. Confirm that the maintained Capacitor release's minimum SDK, Angular browser support, bundled JavaScript features, and each native plugin support this exact device. Record a tested compatibility matrix and lock dependency versions.
4. If an older tablet fails this gate, evaluate native Kotlin + Jetpack Compose for a maintained solution. Do not promise modern web frameworks on an unsupported WebView or quietly pin an obsolete runtime. A tested compatible maintained release is acceptable.

Use responsive CSS pixels and Android density-aware layouts, not the screen's physical pixel resolution. Optimize landscape two-pane layouts on the tablet and portrait single-column layouts on phones. Ship essential assets with the app; no remotely loaded fonts, imagery or icons needed at runtime. Avoid Google sign-in, Firebase Cloud Messaging, Google-dependent APIs and Play-only billing. Local reminders are sufficient for v1; Amazon Device Messaging or separate provider adapters are a later option.

Install privately using a signed APK first. Enable installation from the chosen file manager only when needed. Check whether the device is used in the adult profile or an Amazon Kids profile: availability, sharing and installation restrictions differ and must be tested. Plan Amazon Appstore and Google Play publication separately if public distribution is wanted; verify their current policies at release time. Keep the signing key backed up privately, maintain version codes and test updates without data loss. Store keys and service credentials must never enter the repository.

## People, sign-in and permissions

### Parent

- Create a household with email/password, verified email, password recovery and optional MFA. Managed authentication stores credentials; the app never stores plaintext passwords.
- Create, rename and archive child profiles; choose an avatar and reset their PIN. Child profiles need no email or birth date.
- Create one-off, daily or selected-weekday chores for one or several children, with local time, optional due window, start/end dates, reminder and non-negative whole-number points. Blank points means zero.
- Review Today/Week per child; approve, return for redo, or skip an occurrence with a reason.
- Inspect each wallet and transaction history; make explicit credit/debit adjustments with reasons. Redeem points by a parent-entered debit in v1; no child spending flow required.
- Change future schedules, manage paired devices, export household data and request household deletion.

### Child

- Choose their avatar and enter a personal PIN on a paired family device; see only their own chores and wallet.
- View Today and Week; navigate past dates read-only. Clearly distinguish upcoming, due, awaiting approval, completed, skipped and missed chores.
- Mark a current-day chore complete and see the resulting status. See confirmed points separately from pending points.
- Restart an eligible current-day chore under the rules below. View wallet balance and readable history; cannot change points, profiles, schedules or past chores.
- Switch profile through a locked transition. Accessing Parent always needs parent reauthentication, even if a parent previously used the device.

### Authentication design

A child PIN is a convenience credential scoped to a parent-paired device, not an ordinary cloud password. Parent pairing grants a revocable device identity stored in Android Keystore-backed secure storage. A server endpoint validates a rate-limited PIN attempt for that device and issues a short-lived child-scoped session. Never embed the parent's token, service-role key or a household-wide database token in child mode. PIN verifiers are server-side, salted and protected with an appropriate password hash, plus device/household rate limits and lockout; do not put verifier hashes in downloadable profile tables. Parent reauthentication is required for device enrollment and PIN reset.

First login, device pairing and parent actions require connectivity. An unlocked child session may continue viewing and queuing actions offline. Profile switches require online validation in v1; do not claim secure offline PIN authentication before separately designing and reviewing it. A child session cannot enter Parent. Lock child mode after configurable inactivity and lock Parent promptly on backgrounding. Persist neither parent secrets nor session tokens in browser localStorage.

## Exact chore and wallet rules

### Recurring chores are templates; each scheduled date has an occurrence

Store the schedule separately from each actual child's dated chore. Every occurrence snapshots title, time window, points and approval policy. Editing a template changes future unstarted occurrences only. Existing completed/pending records retain their original terms. Archiving a template or child never deletes wallet history.

The service materializes the next 30 days using a scheduled job plus an idempotent on-demand backfill. Use a unique key such as `(assignment_id, local_date, slot_id)` to prevent duplicates. Weekday schedules are local-calendar rules, not “every 24 hours.” Store the IANA family timezone, local date and resolved UTC instants; explicitly handle daylight-saving gaps/overlaps. Changing the timezone affects future unstarted occurrences after a parent-confirmed effective date.

### Lifecycle

`to_do → pending_approval → completed`

With immediate awards enabled: `to_do → completed`. A parent return moves `pending_approval → to_do` with a note; a skip closes the occurrence without points. A timed due window marks lateness, but the recommended default allows completion until the family's local day ends. Midnight closes outstanding occurrences as missed; pending parent reviews may remain pending after midnight and parents may review them later.

“Restart” means reopen the same dated occurrence, not create another earning opportunity:

- Current day, pending approval: the child may withdraw and restart; no points were posted.
- Current day, already completed with points: child requests restart; parent confirmation atomically reverses the award and reopens it. Later completion can earn the same net award once.
- Past date: no child mutation of any kind, including restart, withdrawal or completion. Parent corrections require a reason and preserve audit history.
- Future date: visible, but cannot be completed early in v1.
- A new day creates a new occurrence automatically; it never resets yesterday's record.

Use database transactions and row locks/version checks for every completion, approval, restart and adjustment. Repeated requests return the original result through idempotency keys. Server-derived family date determines edit eligibility; changing the tablet's clock must not unlock history. The UI disabling a button is not an authorization control.

### Points ledger

Use append-only integer ledger entries with child, household, signed amount, type, occurrence link, timestamp, actor, reason, idempotency key and reversal link. Balance is the sum of posted entries; pending points never count as available. Never overwrite a balance or delete a transaction to correct it. Corrections use linked reversal/adjustment entries. Enforce at most one unreversed award per occurrence with a database constraint and transactional logic. Each restart/completion cycle must reconcile to no more than the snapshotted reward.

Normal redemption may not exceed available balance. A reversal of an already spent award must still reconcile truthfully: allow a visible negative balance after a parent-confirmed correction and block further redemption until restored. No automatic late penalties in v1. Zero-point chores remain completable and do not create pointless ledger rows.

## Offline behavior and synchronization

SQLite stores the child's cached dated chores, read-only confirmed wallet summary and an action outbox. Android Keystore-backed storage holds tokens. Scope caches by household and profile, protect sensitive data using vetted platform/plugin facilities and clear them on revocation/logout; do not expose a previous child's screen during switching.

- Every pending write has an operation ID, occurrence ID, expected version and action; display “Waiting to sync” separately from “Awaiting approval.”
- Children can queue today's completion or pending withdrawal while their authorized session is unlocked. Confirmed balance changes only after server acceptance.
- Sync on reconnect, launch and resume; background delivery is best effort under Fire OS power restrictions. Never depend on a midnight device timer to generate chores.
- Server state wins for locked dates, changed permissions and conflicting updates. Resolve duplicate submissions idempotently; show a clear retry or parent-review message for rejected changes.
- Recommended strict historical rule: the server must receive a child's mutation before local midnight. Yesterday's queued action arriving today becomes a parent-review request and cannot silently rewrite history. This is a deliberate tradeoff; a grace-window policy could be added only after defining it explicitly.
- Expired tokens require refresh before syncing. Parent approvals, PIN validation, setup, redemption and schedule edits are online-only in v1. Offline storage is a cache, not the durable source of truth.

## Proposed architecture and data

| Area | Choice | Purpose |
| --- | --- | --- |
| UI | Maintained Angular + TypeScript + Ionic | Routing, accessible touch controls, reusable screens |
| Android shell | Maintained Capacitor + Android Studio | APK, lifecycle, native adapters |
| Local data | Maintained compatible SQLite plugin + outbox | Offline cache and safe retries |
| Secure storage | Audited Keystore-backed plugin | Device/session credentials |
| Backend | Supabase managed PostgreSQL, Auth and server functions | Parent accounts, child sessions, transactional domain actions |
| Authorization | Server endpoints + row-level security | Household isolation and child restrictions |
| Reminders | Capacitor-compatible local notification plugin | Optional device-local reminders |
| Testing | Angular unit tests, API/database integration tests, browser E2E, native device checks | Permissions, accounting and compatibility |
| CI | Type checks, lint, tests, build, dependency checks; protected release signing | Repeatable release and rollback |

Primary records: `households`, `parent_memberships`, `child_profiles`, protected `child_credentials`, `paired_devices`, `child_sessions`, `chore_templates`, `chore_assignments`, `chore_occurrences`, `wallet_entries`, `action_receipts`, `audit_events`. Use foreign keys and household scoping throughout. Minimize stored personal information and index household/child/date/status queries.

Expose commands such as create child, create schedule, complete occurrence, withdraw submission, approve completion, request/confirm restart, adjust wallet, redeem points and revoke device. Write these as narrow transactional operations, not arbitrary client table edits. Child-facing endpoints derive household and child identity from the authenticated session. Service credentials stay on the server. If using custom child tokens with Supabase, prove compatible JWT verification/claims and RLS policies in the security spike; otherwise route child requests through server functions with explicit authorization. Never weaken policies to make the prototype work.

Server/database checks enforce: household isolation, child ownership, parent-only management, local-date locks, immutable ledger, positive reward bounds, valid state transitions, unique active rewards, version preconditions and replay-safe operation IDs. Parent-only audit shows who changed what and why, without logging PINs or tokens.

## Interface and visual direction

Material 3 inspired surfaces, soft indigo/lavender and mint panels, warm gold for points, rounded 20–28px containers, generous whitespace and clear hierarchy. Meaningful graphic elements use bundled vector illustrations and icon assets rather than heavy photo backgrounds. Use a friendly space/garden theme, selectable illustrated avatars and a brief, optional completion celebration. No leaderboards comparing siblings or punitive streak mechanics.

- Profile chooser: big avatar tiles, child PIN, distinct Parent entry.
- Child Today: personal greeting, daily progress, time-grouped chores, prominent completion action, pending labels and compact wallet card.
- Child Week: seven-day selector with a readable agenda below on small screens; past days are visibly locked. Tablet can show a fuller week layout.
- Wallet: available balance, separate pending points and chronological transactions. No implication of currency.
- Parent overview: per-child summaries, pending approvals and quick add chore.
- Chore editor: title, child selection, recurrence, time, points, approval and preview of the next dates; visible validation.
- Parent child management: create/archive profile, avatar, reset PIN and device pairing.
- Parent wallet: child filter, ledger, credit/debit action and reason.

Use 48dp-equivalent touch targets, readable 16px-equivalent body type, WCAG AA contrast, labels in addition to color, TalkBack descriptions, font scaling, keyboard navigation where applicable and reduced-motion support. Prefer subtle 150–220ms opacity/transform transitions. Avoid repeated looping animations, blur-heavy panels and expensive shadows. Keep long chore lists efficient. Build empty, loading, error, offline, denied, missed and no-points states as first-class designs.

The accompanying concept previews the principal flow with sample data; parent entry is intentionally accessible for design review and is not real authentication. Security, backend behavior, complete account management and the full editor are implementation work.

## Delivery plan and exit criteria

Indicative effort for one experienced developer, including review and iteration; these are planning estimates, not a fixed deadline. A first-time Android developer should expect extra learning time. Total roughly 7–11 weeks depending on device compatibility and offline complexity.

1. **Device and security spike — 3–5 days.** Confirm tablet model/OS, install a signed starter APK, test maintained stack/plugins, prototype parent/child sessions and transactional point award. Exit: a documented support matrix and demonstrated family isolation.
2. **Design and app shell — about 1 week.** Review the visual concept, refine phone/tablet layouts, navigation, PIN flow, accessibility and states. Exit: approved core flows and reusable tokens/components.
3. **Connected core — 2–3 weeks.** Parent onboarding, child profiles, recurrence, occurrences, child Today/Week, completion, approval, restart, wallets, corrections and date locks. Exit: all requested features functional with database-enforced permissions and ledger invariants.
4. **Offline and device integration — 1–2 weeks.** SQLite, outbox, reconnect/conflict UI, secure storage, reminders, resume and revocation. Exit: airplane-mode and reconnect tests on the actual Fire tablet.
5. **Hardening and family pilot — 1–2 weeks.** Security checks, accessibility, DST tests, backup/restore exercise, monitored crashes and a 7-day family pilot. Exit: no critical defects or duplicate/missing awards, and a successful signed update preserving data.
6. **Release — 2–3 days.** Private signed APK, installation guide, release notes, recovery procedure and owner operations guide. Public store review adds separate calendar time if requested.

Prefer a thin connected vertical slice before offline complexity: parent creates one child and one recurring chore; child completes it; parent approves; exactly one wallet entry appears. Then add the remaining features around this proven path.

## Production release checklist

- **Behavior:** daily/weekly recurrence, selected weekdays, midnight, timezone and DST boundaries, optional points, historical locks, restart/approval races, multiple devices, repeated taps, offline replay, spent-point reversal, archived children and schedule edits are covered.
- **Security:** attempts to access another child or household fail at the server; expired/revoked devices fail; child cannot obtain parent privileges; PIN brute force is throttled; no service key in the APK; deletion/export endpoints are authorized.
- **Device quality:** actual Fire HD 10 plus one representative Android phone, both orientations, supported oldest API/WebView, large text, TalkBack, network loss, app kill/resume, low storage and upgrade are checked. Verify local reminder permission and battery behavior rather than promising exact delivery.
- **Performance targets:** aim for cached usable launch within 2 seconds and feedback within 100ms on the target tablet; measure release builds. Track frame jank and memory before setting final budgets.
- **Operations:** development/staging/production separation, versioned migrations, daily managed backups with documented retention, restore rehearsal, error monitoring with redacted data, audit retention, dependency updates, support contact and incident procedure. Initial targets: recover within one day and lose at most the backup interval; tighten with provider backup/PITR options if needed.
- **Privacy:** parent consent and clear privacy notice, collect nicknames/avatars only where possible, no ads/trackers, explicit account export/deletion and retention policy. If distributing publicly, review applicable child-privacy and store family policies for the target regions.
- **Release:** protected signing key backup, reproducible CI build, update test, release rollback plan (including forward database fixes), install guide and versioned APK. Disable development logging in release builds.

## Running costs and decisions

Angular, Ionic and Capacitor's core tooling do not require a license purchase. Managed backend, backup retention, email delivery, monitoring and store developer accounts may incur fees; free tiers are useful for development but are not a production guarantee. Verify current provider prices and limits before committing. Local notifications avoid a push service for v1.

Before implementation, settle: exact Fire model/OS; shared-device versus multi-device use; parent approval versus immediate awards; child PIN preference and ages/reading needs; whether “restart” means withdrawal/reopen as proposed; desired reminder behavior; family timezone and week start; and private APK versus eventual store publication. None of these prevent reviewing the concept now.

## First-time Android development guide

1. Review the design and confirm the default behavior. Keep v1 to chores, approvals and points.
2. Install a compatible Node LTS, package manager, Android Studio, Android SDK and the JDK required by the selected maintained Capacitor release. Version-pin after the device spike.
3. Create the Angular/Ionic project and add Capacitor Android. Build web assets, sync them into Android and open the native project in Android Studio. Exact commands depend on the chosen versions and belong in the implementation README.
4. Enable developer options and USB debugging on the Fire tablet; connect it and authorize the development computer. Use Android Studio/ADB to install and inspect the debug app.
5. Build the thin vertical slice against a development backend; use fictional child data during development. Keep production secrets out of source control.
6. Add and test the rest, then conduct the family pilot. Test the signed release APK too: debug success does not prove release compatibility.
7. Back up the signing key, install the signed APK and keep a tested upgrade path. Use a staging environment for later changes so real wallets remain consistent.
