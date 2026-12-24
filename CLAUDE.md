# Khuzdul: notes for coding sessions

Khuzdul is a planned secrets broker: a team vault in git, a local broker so software uses secrets it never holds, rules signed offline, and a tamper-evident ledger. Nothing is built yet. Read `ROADMAP.md` for the current milestone and `docs/DESIGN.md` for the design.

## Rules
- Check the gates in `ROADMAP.md` first: no M0 until D2 is confirmed and D8 says go or waived; no M5 until D9 says go.
- Write no cryptographic construction. Use age and the Go standard library as DESIGN section 6 says.
- Write the attack tests before the code they attack.
- Treat every file, response and request as hostile input.
- Never print, log or put in an error: a secret, a hash of a secret, or an outbound request after a credential is added.
- The on-disk format and purpose strings use the neutral name `hold/v1`, never the product name.
- A caller never supplies a destination, a command line or bytes to sign.
- Do not weaken the guarantee in DESIGN section 4 or widen scope past section 12 without asking the owner.
- No public claim without a test in the claims register. Do not write immutable, zero-knowledge, zero metadata, unbreakable or audited unqualified.
- No Tolkien words, scripts, quotations or artwork beyond the project name. See `docs/BRAND.md`.
- Use only fake secrets in tests and examples.
- Library versions and security advice in these documents date from December 2026. Check them again before relying on them.
