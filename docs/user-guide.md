# User guide

QuickSeat has two roles. Admins run the setup. Invigilators (shown as "Exam helper" in the app) generate and look up seating on exam day.

On a phone, the main menu is a bar at the bottom of the screen. The sign-out icon is always in the header.

## Signing in

Go to the app's address. Use either:

- **Email and password.**
- **Continue with Google.** Your Google email must already exist as a user. The app has no self-signup. If you see "not registered", ask an admin to add you.

Sessions last 8 hours. After that you sign in again.

## First-time setup (admin)

Do these in order:

1. **Add programs** under More → Programs. Examples: Software Engineering, Business.
2. **Import students** under Students → Import, one file per year group. See [import formats](import-formats.md). Or add one student at a time with the add form.
3. **Create exams** under Exams. Add one by hand, or import a whole timetable.
4. **Add users** under More → Users. Leave the password empty for a Google-only account.

## Exams

The Exams page lists sessions in tabs. Same-day exams are grouped by year, then sorted by time.

Opening an exam shows:

- Date, time, year, and the number of students on the roster.
- The seat count for the room.
- The allocation, once generated: seat number, student, program.
- Export buttons for PDF and Excel.

### Roster (admin)

By default the roster is every active student in the exam's year. You can add a student from any year, for a resit for example, or remove one. Changes apply to the next generate or regenerate. Seats already issued do not change.

### Generate the seating

1. Open the exam.
2. Optionally set the **seat count**. Leave it at the default for one seat per student. Enter a larger number if the room has more seats than students. Students are then spread across the room.
3. Press generate.

If there are more students than seats, or no students, you get an error and nothing is saved.

### Regenerate

Use this if the seating must be redone.

- **Invigilator:** one regeneration per exam. After that the button is blocked.
- **Admin:** any number of times. You must type a reason each time.

The old list is kept as history. The new list becomes the active one. Refreshing the page never changes seats.

### Export

Use PDF to print and Excel to edit. Both are labeled with the exam, date, time, and version number. They contain the active version only.

### Audit history (admin)

Each exam has an audit page. It lists every generation: who, when, from which version to which, and the reason for admin overrides.

### Danger zone (admin)

- **Delete allocation** erases every version and audit entry for the exam. It also resets the invigilator's one regeneration. This cannot be undone.
- **Delete exam** works only when the exam has no allocation. Delete the allocation first.

## Finding a seat

Search looks across all active allocations. Invigilators find it in the bottom bar. Admins find it under More. Type a name, matric number, or seat number. Each result shows the seat and the exam it belongs to.

## Students (admin)

The Students page lists the registry with search. You can add one student, import many, or delete one.

- A student who never had a seat is deleted.
- A student who has had a seat is **archived**. They disappear from the registry, search, and rosters. Their past seats and exports stay accurate.

## Common questions

**A student was added after I generated the seating.** Adding a student updates rosters, not issued seats. Regenerate to include them. Invigilators have one regeneration, so an admin may need to do it.

**I generated twice by mistake.** The second attempt is rejected. Use regenerate instead.

**Google sign-in says the account is not registered.** An admin must add that exact email under More → Users.
