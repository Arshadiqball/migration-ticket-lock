---
name: migration-ticket-lock
description: "Checks that a migration names the ticket and does not drop a table. Use when writing a schema migration."
license: MIT
---

# Migration ticket

The ticket number is in the migration. The text does not drop a table.

This is for People writing a migration that names its ticket and does not drop a table. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "spec": "ticket 77",
  "anchor": "ticket",
  "draft": "Ticket 77 adds an index on invoices."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
