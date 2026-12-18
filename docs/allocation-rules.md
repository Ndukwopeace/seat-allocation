# Allocation rules

The logic lives in [`lib/allocation.ts`](../lib/allocation.ts). The rules are enforced there and by database constraints, so the UI cannot bypass them. The `BR-` and `FR-` tags match comments in the code.

## Who is seated

A session's population is its **roster**: the `SessionParticipant` rows for that session.

- When an exam is created, the roster is filled with every active student in the exam's year, across all programs (BR-06).
- Archived students are skipped.
- Students imported or added later are added to any existing session for their year.
- An admin can add any active student to one session (for example, a resit), or remove one.
- Roster edits affect the **next** generate or regenerate. They never change seats already issued.

## How seats are assigned

1. Load the roster. If it is empty, stop with an error (FR-ALL-03).
2. Resolve the room's seat count: the value passed in, else the session's last saved value, else the number of students.
3. If the seat count is smaller than the roster, stop with an error.
4. Build the list `1..seatCount`, shuffle it with Fisher-Yates using `crypto.randomInt`, and keep the first *N* numbers.
5. Give one number to each student.
6. In a single transaction, write the `Allocation` row, all `SeatAssignment` rows, the new `totalSeats` on the session, and the `AuditLog` row. All of it saves or none of it does (FR-ALL-09).

Because numbers are drawn from the whole room, a 100-seat room with 40 students gives 40 numbers scattered across 1 to 100, not 1 to 40.

## Versions

Each generation creates a new `Allocation` row with the next `version` number. The **active** allocation is the highest version. There is no `isActive` flag, so nothing can fall out of sync. Older versions stay in the database and in the audit trail.

| Version | Method | Who |
| --- | --- | --- |
| 1 | `GENERATE` | Admin or invigilator |
| 2 | `REGENERATE_INVIGILATOR` | Invigilator, once |
| 2, 3, ... | `REGENERATE_ADMIN_OVERRIDE` | Admin, reason required |

## Regeneration limits

| Rule | Behavior |
| --- | --- |
| BR-08 / BR-09 | An invigilator gets exactly one regeneration per session. A second attempt fails. |
| BR-10 | An admin can always regenerate, even after the invigilator's use. |
| BR-11 | Every admin regeneration needs a non-empty reason, including the first. |
| Order | `generate` fails if an allocation exists. `regenerate` fails if none exists. |

## Concurrency

`Allocation` has a unique constraint on `(examSessionId, version)`. If two requests try to create the same next version, one commits and the other hits a unique violation. That one is turned into `ConcurrentAllocationError` with a retry message (FR-ALL-10). A session never ends up with two active allocations.

## Database guarantees

On `SeatAssignment`:

- `@@unique([allocationId, seatNumber])`: no two students share a seat in one version (BR-02).
- `@@unique([allocationId, studentId])`: each student has one seat per version (BR-01).

## Deleting things

| Action | Who | Effect |
| --- | --- | --- |
| Delete allocation | Admin | Erases all versions, seat assignments, and audit entries for the session. Also resets the invigilator's regeneration allowance. Irreversible. |
| Delete exam session | Admin | Allowed only when the session has no allocation history. Delete the allocation first. |
| Delete student, no seat history | Admin | Removed outright. |
| Delete student, has seat history | Admin | Archived. Hidden from the registry, search, and rosters. Past seats and exports stay intact. |

## Errors

All are subclasses of `AllocationError`, so callers map each to a message without string matching.

| Error | Raised when |
| --- | --- |
| `ExamSessionNotFoundError` | The session id does not exist |
| `EmptyPopulationError` | The roster is empty |
| `AlreadyGeneratedError` | `generate` is called on a session that has an allocation |
| `NotYetGeneratedError` | `regenerate` is called before any allocation |
| `RegenerationLimitReachedError` | An invigilator's second regeneration |
| `MissingOverrideReasonError` | An admin regenerates with no reason |
| `NotEnoughSeatsError` | Seat count is below the roster size |
| `ConcurrentAllocationError` | Lost a race for the next version number |
