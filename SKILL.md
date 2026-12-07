---
name: working-with-oracle
description: Use when writing or debugging Oracle SQL or PL/SQL, limiting rows (top-N, random sample, first n rows), naming a new table/column/alias/index/identifier, nesting correlated or scalar subqueries, or hitting an ORA-#### error — Oracle-specific syntax, PL/SQL blocks (declare/begin/end), identifier length limits, or any behavior that differs from standard SQL or from other databases.
---

# Working with Oracle

## Overview

Oracle-specific SQL and PL/SQL rules and gotchas — behaviors that differ from
standard SQL or from other databases (SQL Server, Postgres, MySQL) and cause
compile errors or wrong results. This is a reference guide: each entry is a
self-contained rule with a before/after you can copy.

## When to Use

- Writing or debugging a PL/SQL block (`declare` / `begin` / `end`)
- Naming a new table, column, alias, index, or any other identifier
- Nesting a subquery inside another subquery that references the outer query
- Any Oracle SQL or PL/SQL that errors (`ORA-####`) or behaves differently from standard SQL or other databases
- Browse the topic sections below — each is a standalone rule, and the list grows over time

Not for: standard, portable SQL that behaves the same everywhere; non-Oracle
databases (they have their own procedural languages — T-SQL, PL/pgSQL).

## Know the target database's version

Several rules below depend on the Oracle version and on the `COMPATIBLE`
parameter. Resolve them once per project, in this order:

1. **Look it up.** Search the project's `CLAUDE.md` for an `Oracle version:`
   line (and `Oracle COMPATIBLE:`). If present, use those values.
2. **If missing, ask the user once** to run these and paste the output:

   ```sql
   select banner from v$version where rownum = 1;
   select value from v$parameter where name = 'compatible';
   ```

   `v$parameter` needs privileges some users lack; the first query alone is
   still useful. When the user answers, add this to the project's `CLAUDE.md`
   so later sessions find it:

   ```markdown
   ## Oracle
   - Oracle version: 11.2.0.4
   - Oracle COMPATIBLE: 11.2.0.4.0
   ```

   Record an observed fact the same way when the exact version is unknown,
   e.g. `- Oracle version: unknown; FETCH FIRST fails (so pre-12c)`.
3. **If the version is still unknown** (no answer, no access), do not block
   the task: write the version-agnostic form that each section below marks
   as "works on every version".

## PL/SQL: initialize variables with SELECT INTO, not `:= (subquery)`

In PL/SQL a variable **cannot** be initialized or assigned from a SQL query with
the `:=` operator. `:=` expects a PL/SQL *expression*, not a query — putting a
subquery there fails at **compile time** with `ORA-06550` / `PLS-00103`. This is
true both for a default value in the `declare` section and for `:=` assignment
inside `begin`.

To pull a query result into a variable, use `SELECT ... INTO` inside the `begin`
block.

```sql
-- ❌ WRONG — ORA-06550: a subquery is not a valid := initializer
declare
    v_ym number := (select floor(min(file_date) / 100) from some_table);
begin
    ...
end;
/

-- ✅ RIGHT — fetch into the variable with SELECT ... INTO in the body
declare
    v_ym number;
begin
    select floor(min(file_date) / 100) into v_ym from some_table;
    ...
end;
/
```

Notes:
- The `SELECT ... INTO` query must return **exactly one row**. Aggregates
  (`min`/`max`/`count`) are safe; otherwise no rows raises `NO_DATA_FOUND` and
  multiple rows raises `TOO_MANY_ROWS`.
- This only applies **inside** a PL/SQL block. Plain SQL run on its own — a
  `SELECT`, `INSERT`, or CTAS — never hits this; it has no variables.

## Limiting rows: `FETCH FIRST` only on 12c+, `rownum` works on every version

`FETCH FIRST n ROWS ONLY` / `OFFSET ... FETCH NEXT` exist only from Oracle
12c. On 11g and earlier the statement fails to parse.

| Known version | Use |
|---|---|
| 12c or later | `FETCH FIRST` or `rownum` |
| 11g or earlier | `rownum` only |
| Unknown | `rownum` only (works on every version) |

When the rule says `rownum` only, it covers every query: samples, top-N,
quick checks, and alternatives you mention in comments.

`rownum` is assigned **before** `ORDER BY` runs. Putting it at the same query
level as the sort takes n arbitrary rows and *then* sorts them: no error,
silently wrong result (a "random sample" that isn't random, a "top 20" that
isn't the top). Any sorted limit must sort in a subquery and filter `rownum`
outside it.

```sql
-- ❌ WRONG unless the version is known to be 12c+
select col1, col2 from foo order by dbms_random.value
fetch first 150 rows only;

-- ❌ WRONG — runs, but picks 150 arbitrary rows, then shuffles them
select col1, col2 from foo
where rownum <= 150
order by dbms_random.value;

-- ✅ RIGHT — sort inside, limit outside
select * from (
    select col1, col2 from foo
    order by dbms_random.value
)
where rownum <= 150;
```

Notes:
- `rownum < n` returns n-1 rows. For exactly n rows write `rownum <= n`.
- No sort at all (just "any n rows")? `where rownum <= n` at the same level is fine.
- Top-N after aggregation (`group by ... order by count(*) desc`) uses the same
  outer-query pattern.

## Scalar subquery next to aggregates: ORA-00937

In a query with aggregates (`count`, `min`, `max`, `sum`...) and no
`GROUP BY`, Oracle treats a scalar subquery in the select list as a
**non-aggregated column**, even if the subquery is uncorrelated and
returns one value. The statement fails with
`ORA-00937: not a single-group group function`. Other databases accept
this; Oracle does not. It typically bites one-row profile / data-quality
summaries ("total rows, distinct ids, and how many duplicates").

Compute each part as its own one-row aggregate and `cross join` them.

```sql
-- ❌ WRONG — ORA-00937: the scalar subquery is not an aggregate
select
    count(*)                as total_rows,
    count(distinct cust_no) as distinct_cust_no,
    (select count(*) from (
        select cust_no from foo group by cust_no having count(*) > 1
    ))                      as duplicated_cust_no
from foo;

-- ✅ RIGHT — two one-row aggregates side by side
select s.total_rows, s.distinct_cust_no, d.duplicated_cust_no
from (
    select count(*) as total_rows, count(distinct cust_no) as distinct_cust_no
    from foo
) s
cross join (
    select count(*) as duplicated_cust_no
    from (select cust_no from foo group by cust_no having count(*) > 1)
) d;
```

Notes:
- No aggregates at the outer level (plain row-by-row select)? A scalar
  subquery is fine there.

## Correlation deeper than one level inside a scalar subquery: ORA-00904 before 12c

Before 12c, a **scalar subquery in the select list** sees the outer query's
columns only at its own level. A subquery nested inside it (a `not exists`,
`in`, or another scalar subquery) that references the outer query fails
with `ORA-00904: "P"."PREV_D": invalid identifier`, even though the alias
is plainly in scope. 12c and later accept it. (Nesting under the outer
query's own `WHERE` is a different case and is allowed at any depth.)

| Known version | Use |
|---|---|
| 12c or later | nested correlation or joins |
| 11g or earlier | at most one level of correlation |
| Unknown | at most one level of correlation (works on every version) |

**The trap:** extending a query whose select list already holds working
scalar subqueries (`(select count(*) from t c where c.d = p.d)`: one level,
fine). The natural next column puts `not exists (... where o.d = p.prev_d)`
*inside* that scalar subquery: two levels. That the `not exists` sits in
the scalar subquery's `WHERE` clause does not help; the scalar subquery is
what limits it.

Inside a select-list scalar subquery, any nested subquery that names an
outer alias means rewrite: compute the values with joins and `group by`,
then join the result back to the driving rows.

```sql
-- ❌ WRONG before 12c — p.prev_d is two levels down: ORA-00904
select p.d,
       (select count(*) from snap c
         where c.snapshot_date = p.d
           and not exists (select 1 from snap o
                            where o.snapshot_date = p.prev_d
                              and o.id = c.id)) as inserted_ids
from pairs p;

-- ✅ RIGHT — no correlation at all; works on every version
with cur as (select p.d, s.id from pairs p join snap s on s.snapshot_date = p.d),
     prv as (select p.d, s.id from pairs p join snap s on s.snapshot_date = p.prev_d),
     agg as (
         select coalesce(c.d, o.d) as d,
                sum(case when o.d is null then 1 else 0 end) as inserted_ids,
                sum(case when c.d is null then 1 else 0 end) as deleted_ids
         from cur c
         full outer join prv o on o.d = c.d and o.id = c.id
         group by coalesce(c.d, o.d)
     )
select p.d, nvl(a.inserted_ids, 0) as inserted_ids, nvl(a.deleted_ids, 0) as deleted_ids
from pairs p
left join agg a on a.d = p.d;
```

Notes:
- When asked to add columns "in the same style" as existing scalar
  subqueries, the version rule still wins: rewrite to joins and say why.
- Inline views in `FROM` (including `MINUS`/`UNION` inside them) cannot see
  the outer query at all before 12c: there is no `LATERAL`.

## Identifier length limit — check `COMPATIBLE`, not the Oracle version

Every identifier (table, column, alias, index, PL/SQL variable/procedure name)
has a length limit, and **which limit applies depends on the database's
`COMPATIBLE` initialization parameter — not on which Oracle version is
installed.** Exceeding the active limit fails the whole statement at
parse/compile time with `ORA-00972: identifier is too long`.

| Oracle version | `COMPATIBLE` | Limit |
|---|---|---|
| 11g, 12.1 | (fixed, not configurable) | 30 bytes |
| 12.2 or later (18c, 19c, 21c, 23c...) | < 12.2 | still 30 bytes |
| 12.2 or later | >= 12.2 | 128 bytes |

**The trap:** a database running a newer Oracle version has *not* necessarily
raised the limit. `COMPATIBLE` is a separate, DBA-controlled setting, raising
it is a one-way door (can't be lowered again without side effects), so plenty
of upgraded databases stay well below their version's ceiling indefinitely.
"We're on 19c" tells you nothing about `COMPATIBLE` by itself — don't infer
128 bytes from the version number alone.

Read `Oracle COMPATIBLE:` from the project's `CLAUDE.md` (see "Know the
target database's version"); below 12.2.0 the 30-byte limit is still in
force, regardless of Oracle version.

Compare version numbers **numerically, component by component**, never as
text: `19.0.0` is **above** 12.2 (19 > 12), so it gives 128 bytes;
`12.1.0.2` is below 12.2 (30 bytes); `11.2.0.4` is below 12.2 (30 bytes).

Without a confirmed `COMPATIBLE >= 12.2`, default to the 30-byte/30-character
limit (works on every version). This most often bites when an identifier is composed from multiple
semantic pieces — a descriptive prefix stacked onto an already-longish source
column name sails past 30 easily, because each piece looks reasonable alone:

```sql
-- ❌ 32 characters — ORA-00972 on any 30-byte-limited database
    is_score_donated_flag as first_loan_is_score_donated_flag

-- ✅ 21 characters — matches the source column's own name, still unambiguous
    is_score_donated_flag as is_score_donated_flag
```

Notes:
- The limit applies to each identifier **individually** — a fully-qualified
  `schema.table.column` reference is checked segment by segment, not as one
  combined string.
- Count the actual character length before finalizing a composite name.
  Don't eyeball it.
