---
name: actual-budget
description: Manage Actual Budget data via the @actual-app/cli command-line tool. Use when the user mentions Actual Budget, asks about their personal budget, finances, expenses, income, transactions, accounts, categories, payees, rules, or schedules — or wants to query, add, update, reconcile, or analyze budget data from an Actual sync server. Covers every CLI command group (accounts, budgets, categories, category-groups, transactions, payees, tags, rules, schedules, ActualQL queries, server) plus the cents/format conventions and safe-mutation patterns the agent needs to avoid corrupting the user's books.
license: MIT
compatibility: Requires Node.js >= 22 and the @actual-app/cli npm package. Connects to a running Actual sync server (self-hosted or actualbudget.com) configured via environment variables, CLI flags, or a config file. Setting up the server itself is out of scope.
metadata:
  upstream-docs: https://actualbudget.org/docs/api/cli/
  upstream-source: https://github.com/actualbudget/actual/blob/master/packages/docs/docs/api/cli.md
---

# Actual Budget CLI

The `@actual-app/cli` tool (`actual` binary) lets you read and modify an Actual Budget over its sync server: accounts, budgets, categories, transactions, payees, tags, rules, schedules, and ad-hoc ActualQL queries.

> The upstream project marks the CLI as **experimental** — flags and output may change. If a command in this skill behaves unexpectedly, check `references/cli.md` (and refresh it from upstream) before assuming user error.

## When to use this skill

Activate when the user is working with their personal Actual Budget data, not just discussing finance generally. Strong signals:

- Mentions "Actual Budget", "Actual", `actual` CLI, `@actual-app/cli`, or sync server
- Asks to look up, add, update, delete, import, export, or analyze: transactions, accounts, balances, categories, payees, rules, schedules, monthly budgets
- Asks to reconcile, categorize, run a report on, or query their books

Weaker signals (verify before acting): bare references to "my expenses", "my budget", "my income". Confirm they mean Actual before running mutating commands.

## Setup (do not assume; verify first)

The skill does **not** install or configure the server. Before running any command:

1. **Check the binary is available**: `actual --help`. If missing, suggest `npm install --location=global @actual-app/cli` (or local install). Node ≥ 22 is required.
2. **Check connection config exists**. The CLI reads, in order: CLI flags → env vars → config file. The user must have one of:
   - Env vars: `ACTUAL_SERVER_URL`, `ACTUAL_SYNC_ID`, and either `ACTUAL_PASSWORD` or `ACTUAL_SESSION_TOKEN`
   - A config file (`.actualrc`, `.actualrc.json/.yaml`, `actual.config.*`, or `"actual"` key in `package.json`)
3. **Sanity-check the connection** with a non-mutating call before anything else: `actual server version`. If this fails, stop and surface the error — do not retry mutations against an unconfigured server.

If config is missing, ask the user how they'd like to provide it. **Prefer env vars or session tokens over plaintext passwords in config files.**

## Critical conventions — read before issuing commands

These are the easy ways to corrupt the user's data or produce wrong answers.

### Amounts are integer cents, always

- `5000` = $50.00, `-12350` = -$123.50, `100` = $1.00
- When the user says "budget $50 for groceries", you pass `--amount 5000`. Never pass `50` or `50.00`.
- A negative amount is an outflow (expense); positive is an inflow.

### Output format affects what the numbers mean

- `--format json` (default): raw integer cents. Use this whenever the agent will parse output to make further decisions.
- `--format table` and `--format csv`: amounts are **auto-converted to decimals** for display (e.g. `1665.00` instead of `166500`). Use these when showing results to the user.
- Never feed `table`/`csv` output back into another command as an amount — you'll be off by 100×.

### Look up IDs by name before mutating

Most mutating commands take opaque UUIDs, not names. Use:

```bash
actual server get-id --type accounts   --name "Checking"
actual server get-id --type categories --name "Groceries"
```

If the lookup returns nothing or multiple matches, stop and ask the user — do not guess.

### ActualQL pitfalls

- **Split transactions**: a parent holds the full amount, children hold each split. When summing or counting, filter `"is_parent": false` to avoid double-counting.
- **Uncategorized rows**: `category.name` is `null` for transactions without a category. Account for it in filters/groupings.
- **No date sub-fields**: `date.month`, `date.year`, etc. are not valid AQL fields. To group by month, fetch transactions with a date-range filter and aggregate locally.
- **Don't loop CLI invocations**: each call opens a new server connection. Looping per-month or per-account will hit rate limits or auth failures. Fetch the whole range in one query and process locally.

### Self-signed certificates

Only set `NODE_TLS_REJECT_UNAUTHORIZED=0` if the user explicitly tells you they're using a self-signed cert on a trusted network. Surface the security caveat when you do.

## Destructive operations — always confirm with the user first

Treat these as never-auto-run. List the affected entities, show them to the user, get explicit go-ahead, **then** run the mutation.

| Command | Why it's risky |
|---|---|
| `accounts delete <id>` | Permanent. Use `accounts close` instead unless the user really wants deletion. |
| `accounts close <id>` | Without `--transfer-account`/`--transfer-category` the balance is dropped on the floor. |
| `categories delete <id>` / `category-groups delete <id>` | Without `--transfer-to`, transactions become uncategorized. |
| `transactions delete <id>` | Permanent. |
| `transactions import` (without `--dry-run`) | Bulk-writes; reconciliation may merge/split rows. **Always run with `--dry-run` first** and show the user the diff. |
| `payees merge --target <id> --ids ...` | Irreversible consolidation. |
| `rules delete` / `schedules delete` | Silent data loss for future automation. |
| `budgets set-amount` | Overwrites the existing month's budget for that category — read the current value first if the user said "increase by". |
| `server bank-sync` | Pulls live transactions from the bank. Confirm scope (single account vs. all). |

Pattern for any destructive op:

1. Read current state (`list`, `query run`, `accounts balance`, etc.) in `--format table` for the user.
2. State plainly what will change and ask for confirmation.
3. Execute. If it's a bulk import, prefer `--dry-run` first.

## Core workflows

In all examples, prefer `--format table` when output is for the user, `--format json` when the agent will parse it.

### Inspect the current month's budget

```bash
actual budgets month 2026-03 --format table
```

### Get an account balance

```bash
actual server get-id --type accounts --name "Checking"
actual accounts balance <id>                        # all-time
actual accounts balance <id> --cutoff 2026-03-31    # as of date
```

### List transactions in a date range

```bash
actual transactions list --account <id> \
  --start 2026-01-01 --end 2026-03-31 --format table
```

### Add a transaction

Amount in cents, negative for spend:

```bash
actual transactions add --account <id> \
  --data '[{"date":"2026-03-14","amount":-2500,"payee_name":"Coffee Shop"}]'
```

For more than a couple of rows, write a JSON file and use `--file`.

### Import with reconciliation (deduping)

```bash
actual transactions import --account <id> --file new.json --dry-run
# review output with the user, then re-run without --dry-run
actual transactions import --account <id> --file new.json
```

### Set a category budget for a month

```bash
actual server get-id --type categories --name "Groceries"
actual budgets set-amount --month 2026-03 --category <id> --amount 60000   # $600
```

### Ad-hoc analytics with ActualQL

Read-only and the right tool for "how much did I spend on X" questions.

```bash
# Last 10 transactions
actual query run --last 10 --format table

# Total spend (excluding split parents) in a category, current year
actual query run --table transactions \
  --filter '{"category.name":"Groceries","is_parent":false,"date":{"$gte":"2026-01-01"}}' \
  --select 'date,amount,payee.name' --order-by 'date:desc' --format table

# Sum by category — aggregate query needs --file
echo '{"table":"transactions","filter":{"is_parent":false,"date":{"$gte":"2026-01-01"}},"groupBy":["category.name"],"select":["category.name",{"amount":{"$sum":"$amount"}}]}' \
  | actual query run --file - --format table
```

Use `actual query tables` and `actual query fields <table>` to discover the schema before guessing field names.

### Sync before reading, when freshness matters

If the user just made changes elsewhere (mobile app, web UI), run `actual budgets sync` before queries.

## Reference

The full command grid — every flag, subcommand, and AQL example — is bundled at `references/cli.md`. Load it on demand when you need a flag you don't remember; don't paste its contents into the SKILL.md body.

It is a verbatim copy of the upstream documentation. To refresh it (the CLI is experimental and changes):

```bash
curl -fsSL https://raw.githubusercontent.com/actualbudget/actual/master/packages/docs/docs/api/cli.md \
  -o references/cli.md
```

Upstream: <https://actualbudget.org/docs/api/cli/>
