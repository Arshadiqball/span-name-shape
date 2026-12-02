# span-name-shape

People naming a trace span.

The name is lowercase dotted words.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/span-name-shape
```

Manual:

```bash
cp -r skills/span-name-shape ~/.claude/skills/span-name-shape
```

## Command

```bash
python skills/span-name-shape/scripts/check.py check skills/span-name-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
