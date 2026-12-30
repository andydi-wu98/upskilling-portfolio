# Week 2: JOINs

Completed 2026-12-30.

## The lesson

### Why data is split across tables

Real trial data is not stored in one big table. Subject records live in one table, site details in another, and each table holds each fact once. The `subjects` table records only a subject's `site_id`; the site's name and city live in `sites`. Splitting avoids repeating the site name on every subject row, and a site detail can be corrected in one place.

- A **primary key** is the column that uniquely identifies each row of a table: `subject_id` in subjects, `site_id` in sites.
- A **foreign key** is a column in one table that points at another table's primary key: `subjects.site_id` points at `sites.site_id`.

### What a JOIN does

A **JOIN** combines two tables into one result by matching rows on a shared column. The **ON** clause states the matching rule, almost always equality between the foreign key and the primary key:

```sql
FROM subjects
JOIN sites ON subjects.site_id = sites.site_id
```

For each subject row, the database finds the site row with the same site_id and attaches its columns, so one result row can show `subjects.protocol` next to `sites.site_name`.

### Qualified column names

Once two tables are in a query, a column is named `table.column`: `subjects.status`, `sites.city`. This is required when both tables have a column with the same name (both have `site_id`), and it is good practice everywhere because it makes clear which table each fact comes from. Table and column names must match the real names exactly: the tables here are `subjects` and `sites` (plural), and the columns are `site_id`, `subject_id`, `site_name`, `city`, `protocol`, `status`.

### INNER JOIN and LEFT JOIN

- **JOIN** on its own means **INNER JOIN**: only rows with a match on both sides are returned. A subject with no matching site, or a site with no subjects, disappears from the result.
- **LEFT JOIN** keeps every row of the table named first (the left table), matched or not. Where no match exists, the other table's columns are filled with **NULL**.
- **NULL** means "no value". It is not zero and not an empty string, and it cannot be tested with `=`. The test is `IS NULL` (or `IS NOT NULL`).
- Table order matters in a LEFT JOIN: `FROM sites LEFT JOIN subjects` preserves all sites; `FROM subjects LEFT JOIN sites` would preserve all subjects instead.

### Full query structure with a JOIN

```sql
SELECT table.column, table.column   -- columns to show, from either table
FROM table_a                        -- the first table
JOIN table_b ON table_a.key = table_b.key   -- how rows match
WHERE condition                     -- row filter, applied after the join
ORDER BY column;                    -- sort
```

WHERE works exactly as in Week 1 and can filter on columns from either table, because by the time WHERE is applied the join has already combined them. ORDER BY should use a column that has a value on every result row; in a LEFT JOIN, a column from the right table can be NULL, which sorts unpredictably.

### OR versus IN

- OR joins complete conditions, never values: `sites.city = 'Ottawa' OR sites.city = 'London'` works; `sites.city = ('Ottawa' OR 'London')` does not, because `=` expects a single value.
- IN is shorthand for the same-column, equals-only pattern: `sites.city IN ('Ottawa', 'London')` is identical in meaning to the OR version.
- Use OR when the two sides differ in column, operator, or table. When OR meets AND, group the OR in parentheses because AND binds tighter.

### The data

Synthetic table `subjects` (subject_id, site_id, protocol, status), the same 12 subjects as Week 1:

| subject_id | site_id | protocol | status |
|---|---|---|---|
| SUB-001 | S01 | ONC-101 | Active |
| SUB-002 | S02 | ONC-101 | Active |
| SUB-003 | S01 | ONC-101 | Withdrawn |
| SUB-004 | S01 | ONC-102 | Active |
| SUB-005 | S05 | ONC-101 | Withdrawn |
| SUB-006 | S03 | ONC-101 | Active |
| SUB-007 | S02 | ONC-102 | Active |
| SUB-008 | S01 | ONC-101 | Screening |
| SUB-009 | S05 | ONC-101 | Active |
| SUB-010 | S03 | ONC-101 | Completed |
| SUB-011 | S03 | ONC-102 | Active |
| SUB-012 | S05 | ONC-101 | Active |

Synthetic table `sites` (site_id, site_name, city). S04 has no subjects:

| site_id | site_name | city |
|---|---|---|
| S01 | Maple Oncology Centre | Toronto |
| S02 | Lakeshore Research Clinic | Mississauga |
| S03 | Northgate Cancer Institute | Ottawa |
| S04 | Bayview Trial Unit | Hamilton |
| S05 | Riverbend Oncology | London |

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

Same pattern, different parameters. Active subjects in Ottawa or London (4 rows: SUB-006, SUB-009, SUB-011, SUB-012):

```sql
SELECT subjects.subject_id, sites.site_name, sites.city, subjects.status
FROM subjects
JOIN sites ON subjects.site_id = sites.site_id
WHERE subjects.status = 'Active'
  AND sites.city IN ('Ottawa', 'London')
ORDER BY subjects.subject_id;
```

ONC-101 subjects in Mississauga or London (4 rows: SUB-002, SUB-005, SUB-009, SUB-012; Withdrawn SUB-005 is included because the filter is protocol, not status):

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

## Repetition set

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

## Lessons locked in

- The ON condition pairs the shared column (site_id in both tables); qualify shared column names with their table (subjects.site_id, sites.site_id).
- INNER JOIN returns only matches on both sides; LEFT JOIN keeps every row of the first table, filling the other table's columns with NULL.
- NULL is tested with IS NULL, never with =.
- Sort by a column that exists on every row (sites.site_id), not one that can be NULL (subjects.site_id in a LEFT JOIN).
- No commas in the WHERE clause (conditions join with AND/OR), and no trailing comma in the SELECT list.
- Exact names and spelling: tables are plural (subjects, sites), the column is city (not cite or site_city), and text values must match exactly (Mississauga); a misspelled value fails silently, returning fewer rows with no error.

All data is synthetic. No real patient or trial data.
