---
name: working-with-oracle
description: Use when writing or debugging Oracle SQL or PL/SQL, limiting rows (top-N, random sample, first n rows), naming a new table/column/alias/index/identifier, nesting correlated or scalar subqueries, ordering by an aggregate or expression of a column that is also a select-list alias, writing a LEFT/outer join whose ON clause filters the left table or contains OR, a join or CTAS that runs for hours (NESTED LOOPS OUTER over a VIEW / VW_LAT in the plan), or hitting an ORA-#### error — Oracle-specific syntax, PL/SQL blocks (declare/begin/end), identifier length limits, or any behavior that differs from standard SQL or from other databases.
license: MIT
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
- Writing a `LEFT JOIN` whose `ON` has more than equality join keys, or a join that is unexpectedly slow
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
    is_gift_wrapped_flag as first_order_is_gift_wrapped_flag

-- ✅ 20 characters — matches the source column's own name, still unambiguous
    is_gift_wrapped_flag as is_gift_wrapped_flag
```

Notes:
- The limit applies to each identifier **individually** — a fully-qualified
  `schema.table.column` reference is checked segment by segment, not as one
  combined string.
- Count the actual character length before finalizing a composite name.
  Don't eyeball it.

## ORDER BY resolves a bare name to the select-list alias first: ORA-00935

In `ORDER BY`, an unqualified name matches a **select-list alias** before a
source column — even inside an aggregate. `GROUP BY` is the opposite: it
cannot see aliases at all. Mixing these two up is the trap.

So when an aggregate is aliased with the name of the column it aggregates
(`sum(n_orders) as n_orders`), `order by min(n_orders)` means
`min(sum(n_orders))` and fails with
`ORA-00935: group function is nested too deeply`. If the outer function is
not an aggregate (`order by abs(n_orders)`), there is no error: it silently
sorts by the sum instead of the column.

Before writing `ORDER BY <agg>(col)` or `ORDER BY f(col)`, check the select
list: is any alias spelled `col`? If yes, qualify the column with its table
alias so it cannot match the select alias.

```sql
-- ❌ WRONG — n_orders in ORDER BY is the alias sum(n_orders): ORA-00935
select bucket, count(*) as n_customers, sum(n_orders) as n_orders
from per_customer
group by bucket
order by min(n_orders);

-- ✅ RIGHT — the qualified name is the column, never the alias
select p.bucket, count(*) as n_customers, sum(p.n_orders) as n_orders
from per_customer p
group by p.bucket
order by min(p.n_orders);
```

| Rationalization | Reality |
|---|---|
| "ORDER BY uses an aggregate expression, not the alias" | The name *inside* the aggregate still resolves to the alias. |
| "Oracle doesn't allow output aliases in GROUP BY / ORDER BY" | True for `GROUP BY` only. `ORDER BY` prefers aliases. |

Notes:
- A unique alias name (`sum(n_orders) as total_orders`) also avoids it, but
  output column names are often fixed by downstream code — qualifying
  keeps the name.

## LEFT JOIN: a left-table filter or an OR in `ON` forces a nested loop

Oracle turns every ANSI `LEFT JOIN` into an internal *lateral view* (a
correlated inline view) and then tries to merge it back into a normal outer
join. Two `ON` shapes stop the merge (Oracle Optimizer blog, "Outerjoins in
Oracle"):

- a predicate on **only the left (preserved) table**: `on l.flag = 1 and r.k = l.k`
- an **`OR`** in the join condition, including a negated `AND`:
  `not (a and b and c)` is `not a or not b or not c`

An unmerged lateral view runs as a **nested loop: the right side is read once
per left row**. No error, correct result, hours instead of seconds. A
`use_hash` / `pq_distribute` hint does **not** fix it: the view is correlated
to the left row, so there is nothing to hash-join (inferred from the plan
shape; the fix below is what removes it).

**Plan signature:** `NESTED LOOPS OUTER` over a `VIEW` (often named
`VW_LAT_...`), with the left-table predicate in a `FILTER` under that view.

**Rule (every version):** in `ON`, put only equality join keys and
predicates on the right table alone. Move a left-table condition into the join
key with `CASE`; apply any `OR` / cross-table check after the join.

```sql
-- ❌ WRONG — left-table filter and OR in ON: NESTED LOOPS OUTER, full scan of c per row of o
--    (millions of left rows: runs for hours on 11g)
select o.order_id, o.customer_by_id, c.customer_no as customer_by_account
from orders o
left join customer_accounts c
       on o.id_match_failed = 1
      and c.account_no = o.account_no
      and not (o.tax_id is not null and c.tax_id is not null and o.tax_id <> c.tax_id)
where o.customer_by_id is not null or c.customer_no is not null;

-- ✅ RIGHT — one equality in ON (hash join); the cross-table check after the join (seconds)
select order_id, customer_by_id, customer_by_account
from (
    select o.order_id, o.customer_by_id,
           case when c.customer_no is not null
                 and not (o.tax_id is not null and c.tax_id is not null and o.tax_id <> c.tax_id)
                then c.customer_no end as customer_by_account
    from orders o
    left join customer_accounts c
           on c.account_no = case when o.id_match_failed = 1 then o.account_no end
)
where customer_by_id is not null or customer_by_account is not null;
```

**Equivalence check before you move an `OR` out of `ON`:** the rewrite above
returns the same rows only because the right table has **at most one row per
join key**. If several right rows can match one left row, the original keeps
the left row once (null-padded) when none passes the condition, but the
rewrite keeps one null-padded copy per failing match. Then filter the right
table first (an inline view with the right-only conditions), reduce it to one
row per key before the join, or — when the condition needs both tables and you
only need "is there a match" — compute the matching left keys with an `EXISTS`
semi-join and left-join that result on the key alone.

| Version | What to do |
|---|---|
| 9i – 11.2 | Always rewrite. These shapes always become a lateral nested loop; there is no decorrelation. |
| 12.1 – 18c | Rewrite. 12.1 added lateral-view decorrelation (`VW_DCL_...` in the plan: rescued), but it is bypassed when left- and right-table predicates are mixed in `ON`. |
| 19c | Rewrite, above all for CTAS and `INSERT ... SELECT`: the 19c lateral-merge improvement covers stand-alone queries only, unless the DBA has the patch for fix control `31009032`. An `OR` across both tables is still not merged. |
| 21c+ | Reported fixed (one source). Still check the plan of a large join. |
| Unknown | Rewrite (works on every version). |

| Rationalization | Reality |
|---|---|
| "`use_hash` + broadcast forces a hash join" | A correlated lateral view can only be nested-looped; the hint has nothing to apply to. |
| "Conditions in `ON` keep unmatched rows null, so it's the cleanest form" | Correct result, wrong plan. Put the same logic in a `CASE` after the join. |
| "The right table is tiny, so a nested loop is cheap" | Tiny × millions of full scans is still hours. |

Do not use the hidden parameter `_optimizer_ansi_join_lateral_enhance` or a
`DECORRELATE` hint with a generated query-block name: the first needs Oracle
Support approval, the second breaks when the query changes.

Sources: Oracle Optimizer blog "Outerjoins in Oracle" (queries N and P);
M. Houri, "_optimizer_ansi_join_lateral_enhance" (12.1 decorrelation);
N. Noveljic, "Lateral View Improvement in Oracle 19c" (19c limits, 21c fix).
