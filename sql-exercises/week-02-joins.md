# Week 2: JOINs

Completed 2026-12-30 (run early at Andy's request, in the early hours of Wednesday instead of the Wednesday-evening slot; Thursday 2026-12-31 is New Year's Eve).

Synthetic tables: `subjects` (subject_id, site_id, protocol, status; 12 rows, same subjects as Week 1) and `sites` (site_id, site_name, city; 5 rows: S01 Maple Oncology Centre, Toronto; S02 Lakeshore Research Clinic, Mississauga; S03 Northgate Cancer Institute, Ottawa; S04 Bayview Trial Unit, Hamilton; S05 Riverbend Oncology, London). S04 has no subjects, deliberately.

Clinical question: turn site codes into a readable monitoring roster, filter it by site geography and subject status, and surface an activated site that has enrolled nobody.

## Task 1: Every subject with site name and protocol (12 rows)

```sql
SELECT subjects.subject_id, sites.site_name, subjects.protocol
FROM subjects
JOIN sites ON subjects.site_id = sites.site_id
ORDER BY subjects.subject_id;
```

## Task 2: JOIN + WHERE, Active subjects in Toronto (2 rows: SUB-001, SUB-004)

```sql
SELECT subjects.subject_id, sites.site_name, sites.city, subjects.status
FROM subjects
JOIN sites ON subjects.site_id = sites.site_id
WHERE subjects.status = 'Active'
  AND sites.city = 'Toronto'
ORDER BY subjects.subject_id;
```

Extra practice runs Andy asked for, same pattern, different parameters:

Active subjects in Ottawa or London (4 rows: SUB-006, SUB-009, SUB-011, SUB-012):

```sql
SELECT subjects.subject_id, sites.site_name, sites.city, subjects.status
FROM subjects
JOIN sites ON subjects.site_id = sites.site_id
WHERE subjects.status = 'Active'
  AND sites.city IN ('Ottawa', 'London')
ORDER BY subjects.subject_id;
```

ONC-101 subjects in Mississauga or London (4 rows: SUB-002, SUB-005, SUB-009, SUB-012; note Withdrawn SUB-005 is included because the filter is protocol, not status):

```sql
SELECT subjects.subject_id, sites.site_name, sites.city, subjects.status
FROM subjects
JOIN sites ON subjects.site_id = sites.site_id
WHERE subjects.protocol = 'ONC-101'
  AND sites.city IN ('Mississauga', 'London')
ORDER BY subjects.subject_id;
```

## Task 3: LEFT JOIN, every site and every subject (13 rows)

```sql
SELECT sites.site_name, sites.city, subjects.subject_id
FROM sites
LEFT JOIN subjects ON sites.site_id = subjects.site_id
ORDER BY sites.site_id, subjects.subject_id;
```

12 subject rows plus one row for S04 with subject_id NULL. An INNER JOIN would have hidden S04 entirely.

## Task 4: Flag the site with no subjects (1 row: Bayview Trial Unit, Hamilton)

```sql
SELECT sites.site_name, sites.city
FROM sites
LEFT JOIN subjects ON sites.site_id = subjects.site_id
WHERE subjects.subject_id IS NULL
ORDER BY sites.site_id, subjects.subject_id;
```

## Follow-up: OR vs IN

- OR joins complete conditions, never values: `sites.city = 'Ottawa' OR sites.city = 'London'` works; `sites.city = ('Ottawa' OR 'London')` does not, because `=` expects a single value.
- IN is shorthand for the same-column, equals-only pattern: `sites.city IN ('Ottawa', 'London')` is identical to the OR version.
- Use OR when the two sides differ in column, operator, or table. When OR meets AND, group the OR in parentheses because AND binds tighter.

## Lessons locked in

- The ON condition pairs the shared column (site_id in both tables); qualify shared column names with their table (subjects.site_id, sites.site_id).
- INNER JOIN returns only matches on both sides; LEFT JOIN keeps every row of the first table, filling the other table's columns with NULL.
- NULL is tested with IS NULL, never with =.
- Sort by a column that exists on every row (sites.site_id), not one that can be NULL (subjects.site_id in a LEFT JOIN).
- No commas in the WHERE clause (conditions join with AND/OR), and no trailing comma in the SELECT list.
- Exact names and spelling: tables are plural (subjects, sites), the column is city (not cite), and text values must match exactly (Mississauga); a misspelled value fails silently, returning fewer rows with no error.

## Repetition set (extra practice, Andy's request, same night)

R1, roster with city (12 rows):

```sql
SELECT subjects.subject_id, sites.city, sites.site_name, subjects.protocol
FROM subjects
JOIN sites ON subjects.site_id = sites.site_id
ORDER BY subjects.subject_id;
```

R2, Withdrawn subjects in Toronto or London (2 rows: SUB-003, SUB-005):

```sql
SELECT subjects.subject_id, sites.site_name, sites.city, subjects.protocol
FROM subjects
JOIN sites ON subjects.site_id = sites.site_id
WHERE subjects.status = 'Withdrawn'
  AND sites.city IN ('Toronto', 'London')
ORDER BY subjects.subject_id;
```

R3, LEFT JOIN with protocol (13 rows):

```sql
SELECT sites.site_name, sites.city, subjects.subject_id, subjects.protocol
FROM sites
LEFT JOIN subjects ON sites.site_id = subjects.site_id
ORDER BY sites.site_id, subjects.subject_id;
```

R4, empty-site flag with site_id (1 row: S04):

```sql
SELECT sites.site_name, sites.site_id, sites.city
FROM sites
LEFT JOIN subjects ON sites.site_id = subjects.site_id
WHERE subjects.subject_id IS NULL;
```

All data is synthetic. No real patient or trial data.
