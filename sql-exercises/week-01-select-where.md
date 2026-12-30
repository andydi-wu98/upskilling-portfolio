# Week 1: SELECT / WHERE

Completed 2026-12-23.

## The lesson

### What a table is

A database stores data in tables. A table has **columns** (one kind of fact, such as status) and **rows** (one record each, such as one subject). Every query in this phase reads from a table and returns a smaller table as its result.

### Query anatomy

A basic query has up to four parts, always in this order:

```sql
SELECT column1, column2   -- which columns to show
FROM table_name           -- which table to read
WHERE condition           -- which rows to keep (optional)
ORDER BY column;          -- how to sort the result (optional)
```

- **SELECT** lists the columns in the result, in the order they should appear. It does not filter anything; it only chooses what is shown.
- **FROM** names the one table being read.
- **WHERE** filters rows. Each row is tested against the condition; only rows where it is true are returned. A condition compares a column to a value, for example `status = 'Active'`.
- **ORDER BY** sorts the result rows. Ascending (A to Z, earliest date first) is the default; `DESC` reverses it. Without ORDER BY, row order is not guaranteed.
- The **semicolon** marks the end of the query. It goes once, at the very end.

### Writing values and conditions

- Text values go in **single quotes**: `'Active'`, `'ONC-101'`. Numbers and dates in this dataset are also written quoted when they are stored as text or dates: `'2026-09-01'`.
- Matching is exact, including case and spelling: `'active'` does not match `'Active'`.
- Comparison operators: `=` equal, `>` after/greater than, `<` before/less than.
- **AND** requires both conditions to be true. **OR** requires at least one. Each side of AND/OR must be a complete condition: `site_id = 'S02' OR site_id = 'S05'`, never `site_id = ('S02' OR 'S05')`.
- AND is evaluated before OR. When mixing them, group the OR conditions in **parentheses** so the intended logic survives: `status = 'Active' AND (site_id = 'S02' OR site_id = 'S05')`.
- Commas appear only in the SELECT column list. WHERE conditions are joined by AND/OR, never by commas.
- **IN** is shorthand for an OR chain on one column: `site_id IN ('S02', 'S05')` means the same as `site_id = 'S02' OR site_id = 'S05'`. The `=` is replaced by IN, not combined with it.
- **BETWEEN** covers a range: `enrolled_date BETWEEN '2026-09-01' AND '2026-09-30'`.

### The data

Synthetic table `subjects`: subject_id, site_id, protocol, status, enrolled_date. 12 rows; sites S01, S02, S03, S05; protocols ONC-101 and ONC-102.

| subject_id | site_id | protocol | status | enrolled_date |
|---|---|---|---|---|
| SUB-001 | S01 | ONC-101 | Active | 2026-08-14 |
| SUB-002 | S02 | ONC-101 | Active | 2026-09-18 |
| SUB-003 | S01 | ONC-101 | Withdrawn | 2026-10-02 |
| SUB-004 | S01 | ONC-102 | Active | 2026-09-25 |
| SUB-005 | S05 | ONC-101 | Withdrawn | 2026-11-06 |
| SUB-006 | S03 | ONC-101 | Active | 2026-10-21 |
| SUB-007 | S02 | ONC-102 | Active | 2026-08-28 |
| SUB-008 | S01 | ONC-101 | Screening | 2026-11-19 |
| SUB-009 | S05 | ONC-101 | Active | 2026-09-09 |
| SUB-010 | S03 | ONC-101 | Completed | 2026-07-30 |
| SUB-011 | S03 | ONC-102 | Active | 2026-10-30 |
| SUB-012 | S05 | ONC-101 | Active | 2026-11-12 |

## Task 1: All subjects on protocol ONC-101 (9 rows)

```sql
SELECT subject_id, site_id, status
FROM subjects
WHERE protocol = 'ONC-101';
```

## Task 2: Active subjects at site S02 (2 rows: SUB-002, SUB-007)

```sql
SELECT subject_id, site_id
FROM subjects
WHERE status = 'Active'
  AND site_id = 'S02';
```

## Task 3: Enrolled after 2026-09-01, earliest first (9 rows)

```sql
SELECT subject_id, enrolled_date
FROM subjects
WHERE enrolled_date > '2026-09-01'
ORDER BY enrolled_date;
```

## Task 4: Active subjects at sites S02 or S05 (4 rows: SUB-002, SUB-007, SUB-009, SUB-012)

```sql
SELECT subject_id, site_id, status
FROM subjects
WHERE status = 'Active'
  AND (site_id = 'S02' OR site_id = 'S05');
```

## Bonus challenge: Active ONC-102 subjects at S01 or S03 (2 rows: SUB-004, SUB-011)

```sql
SELECT subject_id, site_id, status, protocol
FROM subjects
WHERE status = 'Active'
  AND protocol = 'ONC-102'
  AND (site_id = 'S01' OR site_id = 'S03');
```

## Follow-up: IN shortcut

`site_id IN ('S02', 'S05')` is equivalent to `(site_id = 'S02' OR site_id = 'S05')`, as a single condition. Example variant (Active, ONC-101, sites S02/S05; 3 rows: SUB-002, SUB-009, SUB-012):

```sql
SELECT subject_id, site_id, status, protocol
FROM subjects
WHERE status = 'Active'
  AND protocol = 'ONC-101'
  AND site_id IN ('S02', 'S05');
```

IN works for one column with many values; different columns still join with AND. Ranges use BETWEEN.

## Lessons locked in

- OR needs a full condition on both sides.
- The semicolon ends a query; it only goes at the end.
- AND is evaluated before OR, so put OR groups in parentheses when mixing them.
- Match text values exactly, including case ('Active').
- Table and column names must match exactly (subjects, site_id).
- ORDER BY is two words; ascending is the default.
- Commas separate columns in the SELECT list only; WHERE conditions are joined by AND/OR, never commas.

All data is synthetic. No real patient or trial data.
