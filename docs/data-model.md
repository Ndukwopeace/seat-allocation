# Data model

Defined in [`prisma/schema.prisma`](../prisma/schema.prisma). Migrations are in `prisma/migrations/`. The generated client goes to `app/generated/prisma` and is gitignored. `npm install` regenerates it.

```mermaid
erDiagram
    User ||--o{ Allocation : generates
    User ||--o{ AuditLog : performs
    Program ||--o{ Student : has
    Student ||--o{ SessionParticipant : "sits via"
    ExamSession ||--o{ SessionParticipant : roster
    ExamSession ||--o{ Allocation : versions
    ExamSession ||--o{ AuditLog : records
    Allocation ||--o{ SeatAssignment : contains
    Allocation ||--o{ AuditLog : produces
    Student ||--o{ SeatAssignment : "is seated"
```

## Tables

### `users`

| Column | Notes |
| --- | --- |
| `email` | Unique, stored lowercase |
| `passwordHash` | Null for a Google-only account |
| `role` | `ADMIN` or `INVIGILATOR` (shown in the UI as "Exam helper") |

### `programs`

A unique `name`, such as "Software Engineering". Program names are matched case-insensitively on import.

### `students`

The registry, loaded once and reused for every session.

| Column | Notes |
| --- | --- |
| `matricNumber` | Unique, stored uppercase (BR-13) |
| `year` | `YEAR_1` to `YEAR_5` |
| `archivedAt` | Set instead of deleting when a student has seat history |

### `exam_sessions`

One sitting for one year group.

| Column | Notes |
| --- | --- |
| `year` | Year group writing the exam |
| `label` | Optional, for example "Semester 1 Finals" |
| `date`, `startTime`, `endTime` | Date, plus start and end timestamps |
| `totalSeats` | Room capacity. Null means one seat per student. Updated on each generation |

### `session_participants`

The roster. Unique on `(examSessionId, studentId)`.

### `allocations`

One row per generation or regeneration. Unique on `(examSessionId, version)`.

| Column | Notes |
| --- | --- |
| `version` | 1, 2, 3, ... The highest is active |
| `method` | `GENERATE`, `REGENERATE_INVIGILATOR`, `REGENERATE_ADMIN_OVERRIDE` |
| `overrideReason` | Set for admin overrides |

### `seat_assignments`

One student, one seat number, within one allocation. Unique on `(allocationId, seatNumber)` and on `(allocationId, studentId)`.

### `audit_logs`

Who did what and why. Separate from the version history, which says only *what* the allocation is.

| Column | Notes |
| --- | --- |
| `action` | `ALLOCATION_GENERATED`, `ALLOCATION_REGENERATED`, `ALLOCATION_ADMIN_OVERRIDE` |
| `fromVersion` | Null for the first generation |
| `toVersion` | The version this event created |
| `reason` | Required for admin overrides |

## Enums

- `Role`: `ADMIN`, `INVIGILATOR`
- `YearGroup`: `YEAR_1` to `YEAR_5`
- `AllocationMethod`: `GENERATE`, `REGENERATE_INVIGILATOR`, `REGENERATE_ADMIN_OVERRIDE`
- `AuditAction`: `ALLOCATION_GENERATED`, `ALLOCATION_REGENERATED`, `ALLOCATION_ADMIN_OVERRIDE`

## Migrations

| Migration | Change |
| --- | --- |
| `20260830010017_init` | Initial schema |
| `20260830022649_make_password_hash_nullable` | Allows Google-only accounts |
| `20260830110800_add_session_participants_and_student_archive` | Per-session rosters and student archiving |
| `20260831002450_add_exam_session_total_seats` | Room seat count |

Create a migration after editing the schema:

```bash
npx prisma migrate dev --name describe_the_change
```

Apply existing migrations without prompts, as CI and production do:

```bash
npx prisma migrate deploy
```
