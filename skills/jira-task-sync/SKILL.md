---
name: jira-task-sync
description: Sync Jira ticket statuses to tasks.md in the Obsidian vault. Fetches real-time status from Jira, shows a preview of changes, and applies only after user confirmation. Use when the user runs /jira-sync or asks to sync Jira tasks.
argument-hint: [--dry-run]
allowed-tools: [Read, Edit]
---

# Jira Task Sync — tasks.md

Syncs the status of Jira tickets referenced in `Tasks/tasks.md` with their current Jira status.
Non-Jira tasks (shadow tasks, PR validations, etc.) are **never** modified.

---

## Step 1 — Read tasks.md

Read the file at:
```
/Users/dennis.cardoso/Documents/obsidian/personal-knowledge-base/Tasks/tasks.md
```

---

## Step 2 — Parse Jira tasks

Find all **non-indented** lines that contain a Jira ticket reference matching `[PTGN-\d+]`.

For each match, extract:
- **Ticket ID** — e.g., `PTGN-1414`
- **Checkbox state** — `[ ]`, `[/]`, or `[x]`
- **Status tag** — `#task/focus`, `#task/next`, or `#task/backlog`
- **Full line text** (to safely reconstruct the edit later)

Skip:
- Lines starting with whitespace (indented subtasks) unless they have their own `PTGN-` reference
- Lines already marked `[x]` (completed) — log them as "already done, skipped"

---

## Step 3 — Fetch Jira status

For each ticket ID, call `mcp__atlassian__getJiraIssue` with:
- `cloudId`: `nubank.atlassian.net`
- `issueIdOrKey`: the ticket ID (e.g., `PTGN-1414`)
- `fields`: `["summary", "status", "assignee"]`

Fetch all tickets before proceeding to the next step.

---

## Step 4 — Map Jira status → Obsidian format

| Jira status | Checkbox | Tag |
|---|---|---|
| To Do / Backlog / Open | `[ ]` | `#task/backlog` |
| In Progress | `[/]` | `#task/focus` |
| In Review / Code Review / Waiting / Pending Review | `[/]` | `#task/next` |
| Done / Closed / Resolved / Won't Fix | `[x]` | keep current tag |
| Blocked / On Hold | keep current | keep current + add `*(bloqueado)*` if not present |
| Unknown / unrecognized status | keep current | keep current, flag as ⚠️ unknown |

---

## Step 5 — Build change preview

Compare current Obsidian state vs mapped Jira state and show:

```
📋 Jira → tasks.md — preview de mudanças

✏️  PTGN-1502  #task/next → #task/focus   (Jira: In Progress)
✅  PTGN-1380  [ ] → [x] done             (Jira: Done)
➖  PTGN-1414  sem mudança                 (Jira: In Progress = focus ✓)
⚠️  PTGN-9999  status desconhecido: "QA"  (mantido sem alteração)

⬛ Ignoradas — sem referência Jira (não serão modificadas):
   · Validação do fluxo de PR de growth
   · Fazer follow up com Felipe de Horizontal
   · Rodar um fluxo no Claude que busque listagem de datasets

N mudança(s) identificada(s). Aplicar?
```

If the `--dry-run` argument was passed, stop here. Do not apply any changes.

---

## Step 6 — Apply changes (after confirmation)

After the user confirms, apply edits to `tasks.md` using the Edit tool. For each task to update:

1. Replace only the **checkbox** (e.g., `[ ]` → `[/]`) on the matching line
2. Replace only the **`#task/STATUS` tag** on the same line (e.g., `#task/next` → `#task/focus`)
3. Do **not** modify any other part of the line — description, URL, Jira link, context tags, or inline notes
4. Do **not** modify indented subtask lines (unless they have their own `PTGN-` ref)
5. Do **not** delete or reorder any lines

After applying all changes, update the `updated` field in the frontmatter to today's date (YYYY-MM-DD).

---

## Constraints (never break these)

- **Never** delete a task line, even if the Jira ticket is Done
- **Never** modify tasks that have no Jira ticket reference
- **Never** modify indented subtask lines (tab/space prefix) unless they have their own `PTGN-` ref
- **Always** show the preview and wait for explicit confirmation before editing
- **Always** preserve all context tags: `#work`, `#personal`, `#deep`, `#quick`, `#meeting`, `#project`
- **Always** run all Jira fetches before showing the preview (no partial results)
