---
description: Draft content in Legate, in an account's own voice
argument-hint: [what to draft; optionally "for @account on <campaign>"]
---

Draft this in Legate, with the Legate tools: $ARGUMENTS

Follow the drafting-for-legate skill:

1. If an account is named, or only one fits, call `get_context` with it, and with the campaign if there is one.
2. Write the draft, and save it with `create_draft`. Name the account and campaign the user named. With neither, it goes to their scratchpad for them to place.
3. Give the draft's link and say where it landed. Offer to ask for review, and do it only if they say yes.
