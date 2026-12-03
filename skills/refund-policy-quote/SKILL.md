---
name: refund-policy-quote
description: "Copies the refund lines from the policy. Use when answering a refund question, a return note, or a policy reply."
license: MIT
---

# Refund policy quote

Every line is copied from the policy. This is not a new promise.

This is for People answering a refund question from the policy. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the policy. Copy the lines that answer the question.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "policy": "Returns are open for 14 days. Opened software is excluded.",
  "lines": [
    "Returns are open for 14 days",
    "Opened software is excluded"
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

Show the lines. This is not legal advice.

Ask: Ship it, or change it?
