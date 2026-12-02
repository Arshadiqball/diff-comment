# diff-comment

Reviewers who want a comment tied to the diff.

Each comment includes a quote copied from the diff. No quote, no comment.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/diff-comment
```

Manual:

```bash
cp -r skills/diff-comment ~/.claude/skills/diff-comment
```

## Command

```bash
python skills/diff-comment/scripts/check.py check skills/diff-comment/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
