# BGS Attendance

Face-based attendance register for a small business, built with **Flutter**
(frontend) and **Firebase** (backend). Staff check in/out by presenting their
face to the front camera; the app matches a live face embedding against
enrolled staff, applies shift/grace rules (including the RED → absent
conversion), and Cloud Functions finalize the day, rebuild monthly summaries,
and send WhatsApp reminders to anyone who missed check-in.

## Features

- **Face check-in/out** — ML Kit face detection + MobileFaceNet (TFLite)
  embeddings, cosine-similarity matching with a configurable threshold
  (default 0.80), suitability checks (size, pose, eyes open).
- **Face enrollment** — capture 3–5 photos per staff member; embeddings are
  stored on the staff document in Firestore.
- **Attendance rules engine** — grace period per staff type (office staff /
  delivery boy), late = RED, every N RED days deduct 1 absent day, holidays,
  weekly offs, leave, half days. Unit-tested
  (`test/attendance_rules_engine_test.dart`).
- **Dashboard / Attendance / Reports** — today's live metrics, the day's log
  with manual corrections (reason required, audit-logged), and monthly
  payable-day summaries.
- **Staff directory** — add/edit/deactivate staff, shift assignment, privacy
  consent flag (required before storing biometric data).
- **Settings** — attendance rules, shifts (times, grace, weekly off days,
  applicability), and the holiday calendar, all stored in Firestore.
- **Auth gate** — email/password sign-in for administrators
  (Firebase Authentication). Staff never sign in.
- **Cloud Functions (scheduled)**
  - `finalizeDay` — daily 18:05 Asia/Dhaka, assigns the final status of the
    day (holiday > weekOff > leave > late/present > absent) and never
    overwrites manual corrections.
  - `recomputeMonthlySummary` — daily 18:20, rebuilds per-staff monthly
    summaries (present/RED/absent/leave/payable days).
  - `sendMissedCheckInReminders` — every 5 minutes 05:00–14:59, WhatsApp
    template messages (Meta Cloud API) for missed check-ins, deduplicated to
    one reminder per person per day, logged to `whatsappLogs`.
- **Security** — Firestore rules require an authenticated (admin) account;
  audit and WhatsApp logs are append-only / function-only.
- **Localization scaffolding** — English + Bengali ARB files
  (`lib/l10n/`), wired through `AppLocalizations`.
- Dark mode, Material 3, Riverpod state management.

## Project layout

```
lib/
  core/
    constants/       app_colors.dart, app_constants.dart
    models/          staff, attendance, shift/rules/summary/holiday/leave models
    providers/       firestore_providers.dart (stream providers + repositories)
    services/        attendance_rules_engine.dart, offline_sync_service.dart,
                     clock_integrity_service.dart, local_auth_service.dart
    theme/           app_theme.dart
  features/
    auth/            auth_gate.dart, login page, auth provider
    dashboard/       today's overview
    face_attendance/ camera page, detection overlay, enrollment dialog,
                     face service (ML Kit + TFLite), provider
    attendance/      daily log + manual correction dialog
    staff/           directory + add/edit form
    reports/         monthly summaries
    settings/        rules / shifts / holidays / account
  l10n/              generated localizations (en, bn)
functions/           Cloud Functions (TypeScript, Node 20)
firestore/           firestore.rules, firestore.indexes.json
assets/models/       put mobilefacenet.tflite here (see assets/models/README.md)
test/                rules-engine unit tests
legacy_backup/       broken earlier-iteration files (excluded from analysis;
                     safe to delete)
```

## Setup

### 1. Flutter app

```bash
flutter pub get
```

Create a Firebase project (Android package `com.bgs.attendance`), then:

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

This generates `lib/firebase_options.dart`. Update `lib/main.dart` to pass it
to `Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform)`
(the app currently calls `Firebase.initializeApp()` and shows a friendly
error screen when Firebase is not configured).

Add the face model: place `mobilefacenet.tflite` in `assets/models/`
(see `assets/models/README.md`). Without it everything works except live
face matching.

Create the admin account in **Firebase console → Authentication → Users →
Add user** (email/password), then sign in with it.

### 2. Firestore rules & indexes

```bash
firebase deploy --only firestore
```

### 3. Cloud Functions

```bash
cd functions
npm install
npm run build
cd ..
firebase deploy --only functions
```

Optional — WhatsApp reminders: create an approved template (e.g.
`missed_checkin_reminder` with two body parameters: staff name, shift name)
in Meta's WhatsApp Business Manager, then create the config document
`settings/whatsapp`:

```json
{
  "enabled": true,
  "token": "<Meta Cloud API permanent token>",
  "phoneNumberId": "<WhatsApp phone number id>",
  "templateName": "missed_checkin_reminder"
}
```

The token is only readable by signed-in admins (see `firestore/firestore.rules`).
For stricter security, move it to Secret Manager and reference it from the
function via the `secrets` option.

### 4. Verify

```bash
flutter analyze   # expect: No issues found
flutter test      # expect: all rules-engine tests pass
cd functions && npm run build   # expect: clean tsc build
```

## Data model (Firestore)

| Collection                     | Contents                                              |
| ------------------------------ | ----------------------------------------------------- |
| `staff/{staffId}`              | name, type, mobile, whatsapp, shiftId, active, faceEmbeddings, privacyConsent |
| `shifts/{shiftId}`             | checkInTime/checkOutTime ("HH:mm"), graceMinutes, weeklyOff (1=Mon..7=Sun), appliesTo |
| `holidays/{holidayId}`         | name, date, appliesTo                                 |
| `settings/rules`               | office_staff & delivery_boy {graceMinutes, redDaysPerAbsent}, faceMatchThreshold, totalPaidLeave |
| `settings/whatsapp`            | reminder config (see above)                           |
| `attendance/{yyyy-MM-dd}/records/{staffId}` | checkIn, checkOut, status, isRed, source, correction fields |
| `monthlySummary/{staffId}_{yyyy-MM}`        | day counts + payableDays                  |
| `leaves/{leaveId}`             | leave requests (status: pending/approved/rejected)    |
| `auditLogs/{id}`               | manual-correction trail (append-only)                 |
| `whatsappLogs/{id}`            | reminder log + dedupeKey (function-only writes)       |

## Attendance rules

1. Status precedence: **holiday > weekly off > approved leave > late/present
   (has check-in) > absent**.
2. A check-in after `shift start + grace minutes` is **late (RED)**. RED
   counts as present (they worked) but accrues deductions.
3. Every `redDaysPerAbsent` RED days (default 3) deduct **1 absent day**
   from pay for the month.
4. `payableDays = present + min(leave, paid-leave allowance) + holiday +
   weekOff + 0.5·halfDays − absentFromRed`.
5. Manual corrections (Attendance tab → tap a record) require a reason,
   set `source = manual_correction`, write an audit log entry, and are never
   overwritten by `finalizeDay`.

The same logic lives in `lib/core/services/attendance_rules_engine.dart`
(client, unit-tested) and `functions/src/index.ts` (server).
