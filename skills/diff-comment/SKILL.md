---
name: diff-comment
description: "Every review comment quotes a span that appears in the diff. Use when writing pull request comments or a code review."
license: MIT
---

# Review comment quote

Each comment includes a quote copied from the diff. No quote, no comment.

This is for Reviewers who want a comment tied to the diff. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the diff. Comments may only quote lines that are in it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "diff": "total = sum(line.amount for line in lines)",
  "comments": [
    {
      "quote": "total = sum(line.amount for line in lines)",
      "comment": "Good. This is the number we should store."
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the quote and the comment.

Ask: Ship it, or change it?
