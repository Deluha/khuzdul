# Khuzdul design

Status: proposed, 24 December 2026. Nothing here is built. Early experiments are described in [RESEARCH.md](RESEARCH.md).

## 1. What it is

A set of self-checks for locked things. Each answers the same question: **what can someone without the key still work out?**

It is not a port scanner, vulnerability scanner, encryption-settings checker, secret scanner or vault. Good free tools exist for those (section 9).

## 2. Whose view

Every report names the outsider it stands in for.

| Outsider | Has | Does not have |
|---|---|---|
| Copy holder | Your encrypted folder, database dump or git repository | Any key or password |
| Former member | The same, plus a key that worked in the past | A current key |
| Stranger | An anonymous connection or an ordinary account | Permission to see the hidden thing |

Khuzdul does not model someone with your keys, inside your running system, or watching your real network traffic.

## 3. Two engines

**The reader** opens files and never touches the network. It serves databases, folders and git.

**The twin test** starts local copies of a service that differ in one hidden fact and compares what a stranger sees. It serves APIs, services and ports. It is a separate command, built after the first release.

They share the finding format and the report, not their insides. Pretending it is one engine would make both worse.

## 4. The reader

Each format has a small reader that turns a locked thing into rows:

| Field | Meaning |
|---|---|
| Where, item, field | Table and column, or folder and file |
| Moment | Date or git revision, if known |
| Repeat marker | In memory only, with its kind: **same bytes**; **same IV** (the value did not change even though the key did, as in SOPS); or **same index bucket** (equal or colliding, as with a shortened search index) |
| Size | True size where the format allows it to be worked out, otherwise locked size |
| Who can open it | If the format says |

**Which columns are locked?** A dump does not say. Khuzdul suggests likely ones from known library formats, and the user confirms them in a small file that can also name the library. Unconfirmed guesses are listed apart and never become findings. Everything else is listed under "not checked".

The checks:

1. **Empty or filled.** Which rows have a value at all. Many apps leave empty cells unencrypted, so "who has a diagnosis" can show even when the diagnosis is well encrypted.
2. **Repeats.** Which locked values match, and how uneven the groups are.
3. **Lengths.** Whether size separates items into groups.
4. **Unchanged since.** What stayed the same after someone lost access. The whole history is read, because a value can change and change back.
5. **Matches something public.** Sets of sizes against a list of public software.
6. **Plain hashes.** Khuzdul makes a long, random, plainly fake value for the user to add to a test row. The reader compares it with a stated list of hashes and spellings and passes on only the result. Without it: "not checked". A miss reads "not found as" with the list, never "fine". Ordinary values are refused, because looking up a real email would turn the check into a way to find people.
7. **This one document.** For folders only: could someone who already has a document tell that you have it too? One document per run, always estimated.

**Estimates about people** need public statistics chosen by the user. Khuzdul gives the share of rows an outsider could label, never the labels, in three named scenarios: close, rough and poor statistics. For example "75%, 14% or 2%, depending on how good their statistics are". The noise levels are fixed and published, each uses many seeded draws, and the report says this is not a confidence interval.

Large files are read as a stream. Where counts do not fit in memory, the report says which results are sampled.

## 5. A finding

| Part | Example |
|---|---|
| What is visible | "The country column is encrypted, but equal countries look equal" |
| To whom | Copy holder |
| Evidence | 40 distinct values; the commonest covers 5,515 of 20,000 rows |
| Confidence | **Certain from the format**; **observed** in N of N local runs; **estimated**, with its error rate or scenarios; or **cannot tell** |
| Fix | Encrypt the same value differently each time |
| What it closes | The repeats |
| What it costs | Searching by exact value stops working |
| What it leaves | Old copies still show the pattern |

Every report ends with **what was not checked**. The words "safe" and "secure" are never a result, and there is no overall score. In one test, an existing tool's single score rated the leakiest folder best.

## 6. Protection

Khuzdul never encrypts, decrypts or changes your data or systems. It can still protect in four ways:

1. **Rehearse** a fix on Khuzdul's own rows or recorded replies, then run the same checks again. Marked "simulated". No key is needed: random encryption gives every row a new marker; padding rounds sizes up; a keyed hash clears only the plain-hash finding and **leaves repeats and lengths**; an encrypted placeholder hides empty cells. Timing is never rehearsed.
2. **Hand over** the change to make in the tool you already use. If that tool has no such setting, say so and mark the rehearsal "for comparison only". Check this for folder padding in rclone and gocryptfs.
3. **Prove** it worked by looking again at the real result. Marked "applied and checked".
4. **Hold back** a backup or release that gives away more than the agreed baseline.

A popular fix can be weak, and the report should say so. In a simulation, Padmé padding lowered exact version matches from 90% to only 71%. Rounding up to powers of two lowered them to 20%, but the package itself was still named 99% of the time.

## 7. The twin test

1. Start several fresh copies without the secret and several with it. The secret is one thing: a hidden project, an account, an old password setting.
2. Send the same requests to all of them as a stranger, in random order.
3. Ignore anything that also differs between copies in the same group.
4. Report what always differs between the groups, grouped by cause.
5. Report timing apart from content, with an error rate from a published statistical method.

**Three controls, all required:**
- **Identical copies**, to measure false alarms.
- **A matched control:** the same operations, ending without the secret. For a hidden record, create a dummy and delete it. For a setting, change it and change it back.
- **A harmless change** the recipe names, such as one more public record.

Differences shared with the matched control are reported as "shows activity, not that a hidden item exists now", not dropped. The report states how many copies ran, corrects for the number of fields compared, and gives the smallest timing gap it could have seen. In the first experiment, 14 of 15 flagged replies for one secret were shifted ID numbers, which any ordinary activity also causes.

It finds only leaks of the facts you name, and only those that show up every time. A clean result says nothing about other facts.

The idea is established: non-interference testing, published for web applications by 2011. What we did not find is a working open source tool that does it for a stranger's view of a whole API.

## 8. Entry test for new modules

A new area joins only if all are true:
- It answers the one question about something locked, hidden or access-controlled.
- It fits the reader's rows or the twin test's copies without changing the core.
- A real local experiment, one that could have failed, produced a useful finding.
- A search found no maintained open source tool with the same core, or the owner accepted an exception.
- It can run on the user's own copy, with no remote target and no recovered values.

## 9. Not ours

| Need | Use |
|---|---|
| Find open ports and service versions | nmap |
| Check TLS settings | testssl.sh |
| Find known vulnerabilities | nuclei, OWASP ZAP |
| Find secrets left in plain text | gitleaks, sops-lint |
| Test whether one API object can be detected | Parlov |
| Measure what network traffic reveals | TSA; Whisper Leak for AI chat |
| Monitoring and alerts | Wazuh |
| Encrypt things | age, SOPS, gocryptfs, rclone, restic |

Also out: container images (few people encrypt them), linking separate services to one owner (OnionScan), and anything that recovers values or people.

## 10. Safety

**Of the tool itself**
- Every input is hostile. Readers have limits on size, depth and memory, and are fuzzed.
- Names from input are cleaned before display, so they cannot control a terminal or a web page.
- No cell contents, secret values, unlocked file names, row labels, hashes of values or repeat markers in output, logs, errors, baselines or crash reports. No telemetry.
- Allowed: table, column and locked file names, counts, and the name and version of a public software match.
- **Shareable reports and baselines give away more than they seem to.** They hold bands, not exact counts or sizes; groups under 10 are left out; per-item sizes are never written; names are hidden unless asked for; and a readable yes or no is reported without its length. Text and JSON output that breaks these rules says "private: do not share".
- A test build of the reader fails if any network package is linked in.
- Twin test recipes run commands. Use only recipes you trust. Copies run in containers with no outside network, fake data and capped request rates.

**Against misuse**
- Local files and local copies only. No addresses, bulk mode, guessing or shipped lists of sensitive documents.
- Someone could still run it on a stolen copy, use the one-document check on another person's folder, or change the code. We reduce what it gives them; we cannot prevent it.

**Toward others**
- Flaws found in other projects go to their maintainers privately, and are not named here before that.

## 11. Stack

Go, one self-contained program for Linux, macOS and Windows. Standard library first. One package for rows, checks, findings and rehearsal, and one small package per format. No plug-in system until outside contributors need one. The twin test uses the user's own container tool. The list of public software is a separate file built only from public packages.

## 12. How the original brief lives on

| Brief | Now |
|---|---|
| Zero metadata leaked | The thing Khuzdul checks, rather than promises |
| No Outsiders | The report is written from the outsider's side |
| Secret Tongue | What your locks still say, translated into plain words |
| Carved-in-stone ledger | The Stone Ledger: a baseline of what you give away, compared at each release |
| Air-gapped | The reader has no network code |
| Look, mark and tagline | Kept |
