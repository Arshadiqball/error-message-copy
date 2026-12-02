---
name: error-message-copy
description: "The message is 12 to 140 characters, says the next step, and bans empty apologies. Use when writing an error message, a form error, or an empty state."
license: MIT
---

# Error message

12 to 140 characters. The next step's words appear. No oops, and no something went wrong.

This is for People replacing the words something went wrong. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Say what failed and the next step the product can actually offer.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "next_step": "check the card number",
  "message": "The card was declined. Check the card number and try again."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the message and the character count.

Ask: Ship it, or change it?
