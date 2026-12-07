# AskUser — harness question tool

Shared confirmation / clarification protocol for all commands in this repo.

## Name mapping

| Harness | Tool in the session tool list |
|---------|--------------------------------|
| Cursor | `AskQuestion` |
| Grok Build | `ask_user_question` |

**AskUser** means: call whichever of those tools is **actually present** in this session. Do not invent tool names. Do not assume Cursor vs Grok Build from branding alone — inspect the available tools.

`cursor_dialog` is **not** AskUser (it only manages personal rules).

## When to use

- Missing required args (subcommand, FQDN, MR ID, ticket fields, …)
- Explicit confirmation before mutating actions (commit, push, MR/PR create, Jira write, applying fixes)
- Fixed-choice deeper-dive / mode selection

## How to call

1. If `AskQuestion` **or** `ask_user_question` is available → **use that tool**. Map the conceptual question + labeled options into the tool’s schema.
2. Do **not** also paste numbered option lists into chat when a question tool is available.
3. Only if **neither** tool exists → present the **same** options as a numbered list in chat and wait for an explicit choice.
4. Never proceed on silence, “looks good”, or implicit continuation when confirmation is required.
5. If the tool returns skipped / empty / declined / no operator → treat as unanswered: **abort** or re-ask per the calling command (do not invent an answer).

### Conceptual shape (map to the live schema)

```text
Question: <short prompt>
Options:
  - label + short description (recommended first when one default exists)
  - include one freeform escape ("Other / I'll type it") only when fixed choices may not cover the case
```

Grok Build (`ask_user_question`) typically expects something like:

```json
{
  "questions": [
    {
      "question": "Proceed with this commit?",
      "options": [
        { "label": "Yes, commit", "description": "Branch if planned, stage, commit" },
        { "label": "Edit first", "description": "Adjust plan, then confirm again" },
        { "label": "Cancel", "description": "No writes" }
      ],
      "multi_select": false
    }
  ],
  "mode": "default"
}
```

Cursor (`AskQuestion`) uses the same intent: one (or a small batch of) fixed-choice questions with short option labels.

## Wording in command files

When a command says **AskUser**, follow this file. Phrases like “AskUser or abort” mean: ask via the question tool (or chat fallback above); if still unanswered, abort with the command’s usage message.

## Load path

Routers and single-file commands should **Read** this module once before the first AskUser gate when it is not already in context. Resolve relative to the command file:

1. Sibling `lib/ask-user.md` next to the command/skill tree (commands: `…/commands/lib/ask-user.md`; skills: prefer `~/.cursor/commands/lib/ask-user.md` or the clone’s `lib/ask-user.md`)
2. Else the path documented in the repo README install section
