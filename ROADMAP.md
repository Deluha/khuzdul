# Khuzdul roadmap

*Spoken only inside the mountain.*

Status: **planning finished, nothing built.** Written 24 December 2026, then attacked by AI reviewers in two rounds and corrected. No human expert has reviewed it.
Read [docs/DESIGN.md](docs/DESIGN.md) before starting a milestone.

## The goal

A team's encrypted vault and the proof of how it is used, in one tool with no server to rent. Software uses secrets it never holds, under rules signed offline, and teammates can check the record.

**First users:** teams of two to ten people whose automation or coding agents call paid or powerful APIs, and who must be able to show what used which key. People working alone are supported, but the ledger protects them less.

## Decisions

| # | Decision | Status |
|---|---|---|
| D1 | Build a secrets vault and machine protocol from the owner's brief | Agreed |
| D2 | Focus on *vault and proof in one tool*. Cut human chat. Configs can be stored, but programs that read them do hold them | **Owner to confirm before M0** |
| D3 | Public product name | **Owner to decide before M4.** Working name: Khuzdul. See [BRAND.md](docs/BRAND.md) |
| D4 | Go, age and ML-DSA-44; no cryptography of our own | Stands unless the owner objects |
| D5 | Linux first for the Gate. Linux and macOS for the command line | Stands unless the owner objects |
| D6 | "Experimental, do not use for production secrets" stays until an independent human review is published | Stands unless the owner objects |
| D7 | Run the Step 0 check before building | **Owner to confirm.** Recommended |
| D8 | Step 0 result: go, stop or waived | Not yet recorded |
| D9 | Go/no-go result after M4 | Not yet recorded |

## Order of work

Step 0 → M0 → M1 → M2 → M3 → M4 **(first public release, then go/no-go)** → M5 → M6 → M7 → M8

**The first useful stopping point is M4.** Earlier milestones are parts, not products.

### Step 0. Is it worth building?
A throwaway test with fake keys, kept out of the product.
- [ ] Run agent-custody in strict mode, credstore, and fnox with its sandbox. Write down what each cannot do that Khuzdul would
- [ ] Join SOPS and agent-custody by hand and note where it hurts
- [ ] Show the result and a one-page description to three to five people who run agents or automation in a team

**Go on if** the gap is still real and at least two people name something they would use it for. The owner can also choose to build it for its own sake. That is a fine reason, and should be written here.

### M0. Foundations
Write the rules before the code.
- [ ] Go module, CI, pinned dependencies, licence checks
- [ ] Byte-level specification of every file in DESIGN section 7 and of ledger entries, under the neutral name `hold/v1`
- [ ] Re-check the December 2026 cryptography advice
- [ ] Attack vectors, written first:
  - whole hold replaced with a new root; swapped, truncated and oversized files
  - rollback of root, charter, rules and hall separately; old charter with a fresh bundle from a removed keeper
  - fork at one version; skipped versions; merge that drops one side
  - hall key from another epoch or hall; staging data replayed into production; partial removal; removed keeper's voided header; old rules with a new charter; expired charter
  - stolen keeper key changing a destination; added recipient; missing recovery key
  - quorum met by one key twice; signature reused for another purpose
- [ ] Claims register: every public claim paired with the test that proves it
- [ ] `SECURITY.md`, the notice about AI-written code, and the product name in one constant

**Done when** a second verifier, written in a separate session from the specification alone and given each vector's stated starting point (fingerprint and highest-seen marks), accepts every good vector and rejects every bad one; and CI runs the Wycheproof and CCTV vectors that exist for the primitives we use.

### M1. The Secret Tongue (the vault)
- [ ] `init` with two root keys, a recovery key and a printed root fingerprint
- [ ] Offline signing by file: `request`, `show`, `sign`, `import`
- [ ] `hall add`, `keeper add` and `remove`, `caller add` and `remove`, `charter renew`, `operation add`, `edit` and `remove`
- [ ] `seal`, `reveal`, `merge`, `status`
- [ ] Import from dotenv and SOPS
- [ ] Recovery check, and documented recovery with stock `age`

**Done when** every M0 vector is refused with a clear message; `age` and `rage` can both recover a hall; root signing works on a computer with no network; and each parser survives 24 CPU-hours of fuzzing without a crash.

### M2. The Stone Ledger
Built and tested with a test Gate key.
- [ ] Append, checkpoint, countersign, consistency proof and `ledger restart`, stored as plain files
- [ ] `khuzdul-verify` as a separate program
- [ ] `ledger show`, including how far it is countersigned
- [ ] Checkpoint exchange through git or a file

**Done when** forged, truncated, reordered, forked and rolled-back ledgers are each detected by a device holding an earlier checkpoint; a restored Gate that is given a newer shared checkpoint refuses to run and can be recovered; and a test confirms that no secret, name or parameter reaches an entry.

### M3. The Gate
- [ ] `khuzduld`, `gate add`, `gate remove` and `gate load`
- [ ] Named HTTPS operations in brokered mode, intent before use, rate limits
- [ ] Isolation report at startup
- [ ] Hostile test suite:
  - destination: redirect, DNS rebinding, metadata address, header and path smuggling, keeper changing the host
  - response: raw, base64, Basic, gzip and split echo of the secret
  - caller: user without a grant, wrong user, container with a colliding user ID, flood of requests
  - state: `kill -9` at every step, full disk, restore from snapshot, expired charter
  - host: writable program path, caller who can read a keeper key

**Done when** the guarantee in DESIGN section 4 passes the whole suite on a clean machine.

### M4. First public release, 0.1
- [ ] Installer for systemd that creates the users and sets ownership
- [ ] `khuzdul run -- <command>`, tested against a second local user and a browser-style request
- [ ] Demo: a hostile program fails to find the key, and a doctored ledger fails verification
- [ ] README and terminal output in the project's visual style, with the monogram
- [ ] Signed release with provenance and checksums

**Done when** two of three outside testers get from the README to a verified first call in 30 minutes on a clean Ubuntu LTS machine, recovery key included.

### Go or no-go
Ask five people outside the project to use 0.1 with a test key and **a teammate who countersigns**.
- **Continue** if at least three would keep it, and can say why over SOPS plus agent-custody, or fnox.
- **Otherwise** offer the useful parts to those projects and stop, or change direction.

Re-check the tools in DESIGN section 1 here and at every later milestone.

### M5. Deep-Delve, complete
- [ ] M-of-N root, root rotation, `drill`
- [ ] Printed recovery key, and QR for small requests
- [ ] Optional YubiKey as an extra factor. **Needs the owner to buy two tokens**

**Done when** a 2-of-3 ceremony works offline, a tampered request is refused, and a lost root key can be replaced using the others.

### M6. Signing without release
- [ ] AWS SigV4 (signed mode)
- [ ] GitHub App tokens (minted mode)
- [ ] Gate reveal (revealed mode), off by default, for programs that must read a value
- [ ] Streaming responses, if testers asked for them

**Done when** each recipe passes its own hostile suite, and the ledger and command line show the correct mode. Postgres and SSH certificates wait for real demand.

### M7. The tongue between machines
- [ ] Enrolment by one-time code, then GitHub Actions OIDC
- [ ] Signed remote requests with writs that travel, and a published protocol specification with vectors
- [ ] Sealed messages between enrolled machines
- [ ] A small symbolic model of the writ exchange, checked by removing each defence in turn

**Done when** a GitHub Actions job performs an operation through a Gate on another machine without the secret entering the runner; and expired, replayed or altered requests, and 100 parallel uses of one writ, are handled correctly.

### M8. 1.0
- [ ] Independent human review of the format and the Gate, published with fixes
- [ ] Format frozen after a fresh look at the algorithms, with `migrate` tested
- [ ] Reproducible builds
- [ ] One-page website in the brand style
- [ ] macOS Gate, if users ask for it

**Done when** all of the above are true. No date replaces the review.

## Biggest risks

| Risk | Response |
|---|---|
| The gap closes. agent-custody adds a vault, or fnox adds a signed ledger | Step 0, then a re-check at every milestone. Be ready to contribute instead |
| People find separate OS users too much work | The installer does it. Watch testers do it at M4 |
| AI-written security code nobody has reviewed | No cryptography of our own, small core, attack tests first, experimental until a human reviews it |
| No money for a review | Initial audits quoted by OSTIF run from $30,000 to $200,000. NLnet does not fund AI-written code. Seek volunteer reviewers for the small core early |
| Doing too much | M5 onwards starts only after a "go" |

## How to pick this up in a new session

1. Read `CLAUDE.md`, this file, and the DESIGN sections for the current milestone.
2. **Do not start M0 until D2 is confirmed and D8 says go or waived. Do not start M5 until D9 says go.**
3. Take the first milestone with unchecked boxes. Work one box at a time, attack tests before code.
4. Tick a code box only when its test runs in CI. Tick a document box when the file is merged. Tick a test with people only when it happened.
5. Record any changed decision in the table, with the reason.
6. Never add a public claim without a line in the claims register.
