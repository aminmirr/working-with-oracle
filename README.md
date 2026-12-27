# working-with-oracle

An agent skill for writing and debugging Oracle SQL and PL/SQL. It collects Oracle behaviors that differ from standard SQL or other databases and cause errors, wrong results or very slow queries.

It follows the [Agent Skills](https://agentskills.io) format: one `SKILL.md`, no scripts and no dependencies.

## What it covers

- Finding the database version and `COMPATIBLE` setting before choosing syntax
- Loading a query result into a PL/SQL variable with `SELECT ... INTO`
- Limiting rows: `FETCH FIRST` on 12c+, `rownum` on every version
- Scalar subqueries next to aggregates (`ORA-00937`)
- Correlated subqueries nested too deep before 12c (`ORA-00904`)
- Identifier length limits (`ORA-00972`)
- `ORDER BY` picking a select-list alias over a column (`ORA-00935`)
- `LEFT JOIN` conditions that force a slow nested loop

## Install

With the [skills CLI](https://skills.sh/docs/cli):

```bash
npx skills add aminmirr/working-with-oracle
```

Or, for Claude Code, clone it into your personal skills folder:

```bash
git clone https://github.com/aminmirr/working-with-oracle.git ~/.claude/skills/working-with-oracle
```

To use it in one project only, clone it into that project's `.claude/skills/` folder.
For other agents that support Agent Skills, put the folder where that agent looks for skills.

## Use

The agent loads the skill when you work on Oracle SQL or PL/SQL, or hit an `ORA-` error. You can also call it directly in Claude Code:

```
/working-with-oracle
```

When the Oracle version is unknown, the skill prefers syntax that works on every version. It may ask you for the version once and record it in the project's `CLAUDE.md`.

## License

[MIT](LICENSE)
