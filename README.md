# SQL Agent Factory

A learning pet project: a small AI agent factory built on [opencode](https://opencode.ai). The agents answer questions about online store data with PostgreSQL queries and review the database design.

> **Status:** early development. This README describes the intended design. Completed stages are checked off in the roadmap.

## Agents

| Agent | What it does |
|---|---|
| `builder` | creates and updates other agents from a spec |
| `sql-analyst` | turns a plain-language question into a single `SELECT` |
| `schema-reviewer` | finds problems in the table design |

## Stack

- opencode (agents defined in Markdown files)
- PostgreSQL
- Python 3 with `psycopg` (test runner)

## Planned layout

```
.
├── .opencode/agents/    # agents
├── specs/               # one spec per agent
├── db/                  # schema.sql, seed.sql, roles.sql
├── evals/               # test questions
├── results/             # test run results
├── eval.py              # test runner
└── requirements.txt
```

Reference queries are kept **outside the repository** so that agents cannot read them. Agents must be denied access to external directories.

## Development workflow

1. Write or change the spec in `specs/`.
2. Add test questions and reference queries.
3. Ask `builder` to create or update the agent.
4. Review the diff, especially the agent's permissions.
5. Run the tests.
6. Investigate failures, fix them, and repeat.
7. Commit the spec, the agent, and the results together.

### Spec template

```
Goal:
Input:
Output:
Forbidden:
When information is missing:
Done when:
```

## Evaluating agents

`eval.py` will run an agent on each question, execute the SQL it returns, and compare the result with that of the reference query. It compares data, not query text.

Planned usage:

```
python eval.py sql-analyst
```

## Safety

- Agent-generated SQL runs only as a read-only database user.
- Use only a test database with fictional data.
- Keep passwords and the connection string in environment variables or `.env`. The `.env` file is listed in `.gitignore`.
- Check every new agent's permissions by hand before its first run.

## Roadmap

- [ ] 0. Database: PostgreSQL, 4 tables, test data, read-only user
- [ ] 1. 10 test questions with reference queries
- [ ] 2. `sql-analyst` agent, written by hand
- [ ] 3. Automated tests in `eval.py`
- [ ] 4. `builder` agent and a shared agent template
- [ ] 5. `schema-reviewer` agent, created with `builder`
- [ ] 6. Results log, comparison of models and prompts