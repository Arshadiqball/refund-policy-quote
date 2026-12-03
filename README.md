# refund-policy-quote

People answering a refund question from the policy.

Every line is copied from the policy. This is not a new promise.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/refund-policy-quote
```

Manual:

```bash
cp -r skills/refund-policy-quote ~/.claude/skills/refund-policy-quote
```

## Command

```bash
python skills/refund-policy-quote/scripts/check.py check skills/refund-policy-quote/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
