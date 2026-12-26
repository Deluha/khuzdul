# Khuzdul roadmap

*Spoken only inside the mountain.*

Status: **planning. No product code exists.** Written 24 December 2026. It replaces an earlier plan for a secrets vault, which was dropped because open source tools already cover its parts.
Read [docs/DESIGN.md](docs/DESIGN.md) before starting a milestone.

## The goal

One suite, one question: **it's locked, so what does it still give away?** Point Khuzdul at your own encrypted files, database, API or service. It tells you in plain words what someone without the key can still work out, how sure it is, and what a fix would close and cost.

Ordinary scanners look for doors left open. Khuzdul listens at the doors you locked.

**First users:** developers who encrypt database columns or keep encrypted folders and backups somewhere they do not fully trust, and need to know what those copies reveal.

## What each area becomes

| Asked for | In the plan | What already exists | When |
|---|---|---|---|
| Databases | What protected columns in a dump still reveal | Published attacks and research code. No tool found that reports on your own dump | M1, released in M3 |
| Files | What a locked folder still reveals, including public software inside it | trycrypt does basic checks for Cryptomator only | M2, released in M3 |
| APIs | Whether a stranger can tell that something hidden exists | Parlov does "exists or not" for one object. The wider method was published in 2011 | M4, if Step 0 and D7 say go |
| Services and ports | What a login port tells someone without a password | **Weakest fit.** TSA and sidecheck cover traffic size and timing | M5, if Step 0 and D7 say go |
| Encrypted secrets in git | What a removed teammate can still read | One person's project already does the core | M7 |
| Protection | Rehearse a fix, prove it worked, stop a worse copy leaving | Baselines and gates exist in other tools | M1 onward, gate in M6 |

**On the rule that no open source tool may exist:** we found none for the whole, or for the database report. Parts of the other areas exist. Databases, folders and git use one engine, the reader; APIs and services use another, the twin test.

## Decisions

| # | Decision | Status |
|---|---|---|
| D1 | Build the outsider's-view self-check | Agreed 24 December 2026 |
| D2 | Extend it to databases, APIs, services and ports | Asked for by the owner. Planned as two engines, without rebuilding port or vulnerability scanners |
| D3 | Describe it as "a suite that shows what your locked data still gives away", not "a cybersecurity and encryption protection suite" | Agreed 25 December 2026, because it does not encrypt or block anything |
| D4 | Include encrypted secrets in git, although a tool tied to one person's setup already does the core of it | Agreed 25 December 2026, as an exception to the "nothing exists" rule, with credit |
| D5 | Public name | Agreed 25 December 2026: Khuzdul stays the codename, and the first release launches under a name of our own. **Owner to choose that name before M3.** See [BRAND.md](docs/BRAND.md) |
| D6 | Step 0 result: go, narrow or stop | Not yet recorded |
| D7 | Go/no-go after the first release | Not yet recorded |
| D8 | Go; one self-contained program; no account, no server | Stands unless the owner objects |

## Order of work

Step 0 → M1 → M2 → M3 **(first public release, then go/no-go)** → M4 → M5 → M6 → M7 → M8

### Step 0. Is it true, and does anyone care?
Throwaway scripts on fake data, kept outside this repository. Only conditions and results go into RESEARCH.md. The early numbers come mostly from data the tests made up themselves, so this comes first.
- [ ] *Session.* **Database:** fill two real open source apps or libraries that encrypt columns with fake data, dump them, and read the dumps without the key
- [ ] *Session.* **Database:** measure how the estimate falls as the outsider's public statistics get worse
- [ ] *Session.* **Folder:** encrypt three realistic folders with real tools: a code project, a company share and a home folder
- [ ] *Session.* **API:** repeat the twin test on a second app, with a control that creates and deletes a dummy record
- [ ] *Session.* **Service:** repeat the login test on one service, with identical copies as the control and a stated error rate
- [ ] *Session.* Search again for tools that already do this, and update RESEARCH.md
- [ ] *Session.* Make one sample report from the fake data, and a short question sheet: Is this true? Did you know it? Would you change something?
- [ ] *Owner.* Show both to three to five people who run a database or an encrypted folder
- [ ] *Owner.* Record the result in D6

A reader **passes** if it gives at least one true finding that somebody asked did not already know.

| Would change something | Readers that pass | D6 |
|---|---|---|
| Two or more people | Both | **Go** |
| Two or more people | One | **Narrow** to that one |
| Anyone | None | **Stop** |
| Fewer than two people | Any | **Stop** |

**If narrowed to folders,** M1 is the core plus the M2 folder reader, without the database items. **If narrowed to databases,** skip M2. Either way the demo has one sample.
**The twin test is judged apart.** Drop M4 if no API finding survives the controls beyond "exists or not". Drop M5 if the service test shows only timing.

### M1. The core and the database reader
- [ ] Go module, CI, `SECURITY.md`, claims register
- [ ] The shared rows, checks, findings and four confidence labels from DESIGN sections 4 and 5
- [ ] Generated test dumps with recorded truth, written before the checks
- [ ] Reader for plain PostgreSQL dumps, as a stream
- [ ] `--suggest` proposes which columns look locked; the user confirms them in a small file (DESIGN section 4)
- [ ] Checks: empty or filled, repeats, lengths, plain hashes (using a fake value Khuzdul makes), the same marker in two columns
- [ ] Optional public statistics, giving three named scenarios for how many rows an outsider could label
- [ ] Fix rehearsal on a copy: random instead of repeating encryption, padding, keyed hash. Each with its cost
- [ ] `khuzdul look dump.sql`, as text and JSON
- [ ] `khuzdul look -` reads a dump from standard input, so an encrypted backup can be decrypted straight into it and no readable copy touches the disk. Khuzdul writes no temporary copy. The usage page shows the pipe for PostgreSQL's custom-format dumps, which `pg_restore -f -` turns into plain SQL

**Done when** each check finds every planted leak and is silent on every clean case in the test set; false findings on the Step 0 dumps are counted and published; number and ID columns are never suggested as locked in the test set; an ordinary email is refused as a planted value; a plain hash with no planted value is listed as "not checked"; a 10 GB dump is read in under 500 MB of memory; no cell contents appear in any output, log or error; the same dump gives the same findings from a file and from standard input, and a test shows that no temporary file is written; and the reader survives 24 CPU-hours of fuzzing without a crash.

### M2. The locked folder reader
- [ ] Readers for rclone crypt and gocryptfs folders, without the password
- [ ] Exact file sizes, folder shape, dates, and locked names that repeat
- [ ] Matching against public software, using an offline list built from public packages, with a small list built in
- [ ] "Could someone who has this document tell that I have it too?" A yes or no for one document the user supplies, always with the chance of a false match
- [ ] Fix rehearsal: what a packed backup format would hide. Size padding is shown for comparison unless the tool really offers it

**Done when** sizes are exact for folders made by the real tools; it names software in unseen test folders at a published rate; it is run on at least 200 folders holding none of the listed software, with the number of false names published; single-file matches are always marked estimated; and the row, finding and report formats needed no change.

### M3. First public release (0.1), then stop and look
- [ ] `khuzdul demo`: two locked samples built in, no setup and no network. It shows each finding, one fix rehearsed with before, after and cost, and the average success rate beside the sample
- [ ] Offline single-page report for sharing, in the brand style, following the sharing rules in DESIGN section 10
- [ ] A link in the report to a short feedback form that asks for no data. There is no telemetry
- [ ] Invite the Step 0 people, and post in the communities of the supported tools where their rules allow
- [ ] Install, usage and limits pages; every public claim in the register has a test
- [ ] Signed releases with checksums
- [ ] Choose the public name (D5)

**Done when** someone who has never seen it gets a first finding within a minute of installing on Linux, macOS and Windows.

**Go/no-go (D7), eight weeks after release. Go on if** at least five people outside the project ran it on their own data and at least two changed something because of it. Count only form replies and messages the owner records. Otherwise fix the reader or stop. Do not add areas to rescue it.

### M4. The twin test for APIs
Two groups of copies of your app, started on your own computer, that differ by one hidden record. Can a stranger tell them apart?
- [ ] A separate command, so the reader stays free of network code
- [ ] Start copies in containers with no way out to the internet; refuse any address Khuzdul did not create
- [ ] Recipe file: how to start it, two fake accounts, the public data, the one secret
- [ ] Requests taken from the app's API description
- [ ] The three controls in DESIGN section 7
- [ ] Findings grouped by cause; timing reported apart, with an error rate
- [ ] Fix rehearsal on recorded replies, never in the app: hidden totals, uniform refusals, random IDs. Timing is "not rehearsed"

**Done when** it finds every planted leak in a sample app and is silent on the clean version and on all three controls; it runs on three unrelated open source apps with under 30 minutes of setup each; and any flaw found in them was reported privately first.
**Stop if** fair controls leave only "exists or not" answers, which Parlov already covers.

### M5. Services and their ports
Recipes for the twin test, not a new engine. Our part is what replies say and what stored settings change; other tools already measure timing.
- [ ] Login recipes for one database and one cache: does the port reveal that an account exists, or that its password was set before a security setting was raised? Name the products here only once their maintainers have been told or the behaviour is confirmed as already public
- [ ] After a fix, check content and timing separately. For timing, state the smallest gap the run could have seen
- [ ] A short guide for writing a recipe for another service

**Done when** both work from ready-made recipes, repeated runs agree at a stated error rate, and the report says the timing was measured locally and may not survive a real network.
**Stop if** only timing findings remain, each new service takes days, or results change between runs.

### M6. The Stone Ledger: stop it getting worse
- [ ] Save what was found as a baseline, following DESIGN section 10. It compares kinds of finding and bands, not raw counts
- [ ] `khuzdul look --against baseline`: what can be learned now that could not before
- [ ] A pass or fail result for scripts, so a backup or release can be held back

**Done when** unchanged input never changes the result over 100 runs; 100 dumps with 10% more rows of the same kind fail it no more often than a published rate; and a planted new leak always fails it. Timing findings stay out until they meet the same bar.

### M7. Encrypted secrets in git
Start by contacting the authors of the existing work.
- [ ] Reader for SOPS files and their git history, without the key
- [ ] Which secrets a removed person could read and that have not changed since
- [ ] Warn when removing someone did not stop them reading future secrets
- [ ] Values whose content can be read from length alone, such as yes or no, without printing them

**Done when** it is right on generated histories covering SOPS's edit, rotate and update-keys commands, plus merges and values changed and set back; and says "cannot tell" where the evidence runs out.

### M8. 1.0
- [ ] Independent human review published, with fixes
- [ ] Stable report format
- [ ] More readers and recipes only if they pass the entry test in DESIGN section 8. Candidates: MySQL and SQLite dumps, Cryptomator, git-crypt, object storage listings

## Main risks

| Risk | What we do |
|---|---|
| Findings are true but dull | Step 0 tests this before any product code |
| "Nothing found" is read as "safe" | Every report lists what was not checked; no overall score |
| Impressive numbers from easy tests | Ranges, conditions beside every number, real apps in Step 0 |
| Too much for one person | Two readers in the first release, then stop and look |
| Someone runs it on stolen data | Local only, no recovered values, no guessing, no bulk mode. This reduces harm and cannot prevent it |
| A fix does more harm than the leak | Show what stops working and what it costs, beside what it closes |
| Another tool fills the gap | Search again at Step 0 and before M3 |

## How to pick this up

1. Read this file, `docs/DESIGN.md` and `CLAUDE.md`.
2. **Do not start M1 until D6 says go or narrow, or M4 or M5 until D7 says go.** Only the owner fills these in.
3. Take the first milestone with unchecked boxes. Write its tests first.
4. Tick boxes in the same change as the work. If the design turns out wrong, change DESIGN.md in that change and say why.
