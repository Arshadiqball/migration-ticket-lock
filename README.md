# migration-ticket-lock

People writing a migration that names its ticket and does not drop a table.

The ticket number is in the migration. The text does not drop a table.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/migration-ticket-lock
```

Manual:

```bash
cp -r skills/migration-ticket-lock ~/.claude/skills/migration-ticket-lock
```

## Command

```bash
python skills/migration-ticket-lock/scripts/check.py check skills/migration-ticket-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
