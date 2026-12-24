# Khuzdul: notes for coding sessions

Khuzdul is a planned suite of self-checks for locked things: encrypted files, database columns, APIs and services. It reports what they still give away to someone without the key, and rehearses fixes. Nothing is built yet. Read `ROADMAP.md` for the current milestone and `docs/DESIGN.md` for the design. An earlier plan for a secrets vault was dropped; ignore it if you meet it in git history.

## Rules
- Check the gates in `ROADMAP.md` first: no M1 until D6 says go or narrow; no M4 or M5 until D7 says go. Never fill in D6, D7 or other people's answers yourself. Stop and ask the owner.
- Work only on the user's own files or local copies that Khuzdul started. No remote targets, no scanning, no bulk mode. In the reader, no network code at all.
- Never print, log, store or export cell contents, secret values, unlocked file names, a label for a row, a hash of a value, or a repeat marker. Say "this can be read", not what it says.
- Allowed in output: table, column and locked file names as they appear in the input (cleaned), and the name and version of a match from the public software list. Shareable reports and baselines follow the stricter rules in DESIGN section 10.
- Do not build a guesser: no dictionaries, brute force or recovery of values or people. The user cannot type a value to look for in a database; Khuzdul makes the fake one itself.
- Khuzdul does not encrypt or decrypt user data and never asks for a key.
- Treat every input as hostile: files, names inside them, and replies from services.
- Write the test with known truth first, including a case where the check must stay silent.
- Every finding states its confidence and every report lists what was not checked. Never write "safe" or "secure" as a result, and never give an overall score.
- Show estimates as a range. State the conditions beside any number.
- A new module must pass the entry test in DESIGN section 8.
- Experiments run on this machine only, with fake or public data. If one shows a flaw in someone else's software, do not write it in this repository. Tell the owner, so its maintainers can be told privately first.
- Do not claim "first", "only" or "nothing like it exists". Say what was searched.
- No Tolkien words, scripts, quotations or artwork beyond the project name. See `docs/BRAND.md`.
- Do not copy code from GPL or AGPL tools.
- Research dates from December 2026. Check it again before relying on it.
