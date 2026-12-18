# Import formats

Admins can bulk-load students and exam sessions. Both accept `.csv` or `.xlsx` (first worksheet only), up to 10 MB. Each import shows a **preview** first. Valid rows and errors are listed by row number. Nothing is saved until you confirm.

Header matching ignores case, spaces, and punctuation. `Start Time`, `start-time`, and `start_time` are the same column.

Templates to copy: [`public/student-import-template.csv`](../public/student-import-template.csv) and [`public/session-import-template.csv`](../public/session-import-template.csv).

## Students

Page: **Students → Import**. Pick the year this file is for, then upload.

```csv
matric_number,full_name,program,year
SIU25SWE001,John Doe,Software Engineering,Year 1
SIU25CYB014,Mary Jane,Cybersecurity,Year 1
```

| Column | Accepted headers | Rule |
| --- | --- | --- |
| `matric_number` | `matric_number`, `matric` | Required. Uppercased. Must be new |
| `full_name` | `full_name`, `name` | Required |
| `program` | `program` | Required. Must already exist (case-insensitive). Create it under Admin → Programs first |
| `year` | `year` | Required. `1`, `Year 1`, `YEAR_1` all work. Must match the year chosen on the page |

A row is rejected when it has a missing field, a matric number already in the registry or repeated in the file, an invalid year, a year that differs from the selected one, or an unknown program. Blank rows are skipped.

Imported students are added to the roster of any existing exam in their year.

## Exam sessions

Page: **Exams → Import**. One timetable file can cover every year.

```csv
year,date,start_time,end_time,label
Year 1,2026-08-31,08:00,10:00,Trimester 4 Finals
Year 2,2026-08-31,13:00,15:30,Trimester 4 Finals
```

| Column | Accepted headers | Rule |
| --- | --- | --- |
| `year` | `year` | Required. Year 1 to 5 |
| `date` | `date` | Required. `YYYY-MM-DD`. Excel date cells also work |
| `start_time` | `start_time`, `start` | Required. 24-hour `HH:MM`. 12-hour with AM/PM also works |
| `end_time` | `end_time`, `end` | Required. Must be after start |
| `label` | `label` | Optional |

A row is rejected when a field is missing or invalid, when end is not after start, when an exam for the same year, date, and start time already exists, or when the file repeats that combination. The clash check runs again at confirm time, so an exam created after the preview is still caught.

Each created exam gets a roster from its year cohort.
