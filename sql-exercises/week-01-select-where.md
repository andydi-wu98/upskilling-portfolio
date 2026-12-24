# Week 1: SELECT / WHERE

Completed 2026-12-23 (launched a day early, ahead of the Thursday slot).

Synthetic table `subjects`: subject_id, site_id, protocol, status, enrolled_date (12 rows across sites S01, S02, S03, S05 and protocols ONC-101 / ONC-102).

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
