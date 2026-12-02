# pg-publication-allow

People adding a table to a publication that exists.

Every publication is on the cluster list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-publication-allow
```

Manual:

```bash
cp -r skills/pg-publication-allow ~/.claude/skills/pg-publication-allow
```

## Command

```bash
python skills/pg-publication-allow/scripts/check.py check skills/pg-publication-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
