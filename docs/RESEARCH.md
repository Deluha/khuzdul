# Research behind the plan

Gathered 24 December 2026 by AI research agents. **Checked** means the source was opened a second time while writing the plan. Everything else was reported by an agent. Searches cannot prove that a tool does not exist. Re-check before relying on anything.

## Closest existing work

| Work | What it covers | What we did not find in it | |
|---|---|---|---|
| [trycrypt](https://github.com/7r13x3/trycrypt) (MIT) | Audits a Cryptomator vault from outside: sizes, dates, password strength | Other formats, matching public software, error rates, fix costs | Checked (README) |
| [LAA4STE4SQL](https://github.com/ste4sql/LAA4STE4SQL) | Research scripts for attacks on encrypted SQL | A report on your own dump | Checked (README) |
| [LEAKER](https://github.com/encryptogroup/LEAKER) | Evaluates published attacks on encrypted search | Reading a locked dump; it starts from readable data | |
| [CipherSweet planner](https://github.com/paragonie/ciphersweet/blob/master/src/Planner/FieldIndexPlanner.php) | Suggests an index size from row counts | Uneven real data | |
| [Parlov](https://github.com/gnufood/parlov) | Compares API replies for something that exists and something that does not | One hidden record's effect across a whole API | Checked (README) |
| [Freiling and Schinzel, 2011](https://dl.ifip.org/db/conf/sec/sec2011/FreilingS11.pdf) | The twin-test method for web applications | Released code. Only the abstract was read | |
| [TSA](https://github.com/kadron/tsa-tool) (GPL-3.0) | Measures what packet sizes and timing reveal, and mitigation | Reply contents, files, databases | Checked (README) |
| [sidecheck](https://github.com/casablanque-code/sidecheck) (MIT) | Timing leaks in your own web service, with a baseline | Content, other protocols | Checked (README) |
| [Diffy](https://github.com/opendiffy/diffy) (licence no longer open source) | Cancels noise by comparing two identical copies of a service | Privacy or timing | |
| [OWASP ZAP check 40023](https://www.zaproxy.org/docs/alerts/40023/) | Different replies for valid and invalid usernames on web logins | Other protocols, stored settings | |
| [vanixiets secret-rotation-report](https://github.com/cameronraysmith/vanixiets/tree/HEAD/pkgs/by-name/secret-rotation-report) | **Already finds SOPS secrets still known to a removed reader, without a key** | Use outside its author's own setup | |
| [Encrypted blob forensics](https://github.com/j340m3/nixos/blob/HEAD/docs/wiki/concepts/encrypted-blob-forensics.md) | What two SOPS values prove without a key | It is a document, not a tool | Checked |
| [sops-lint](https://github.com/eldpcn/sops-lint) | Finds plain-text mistakes in SOPS files | Removed people | |

## Our early experiments

Throwaway scripts by AI agents, on one machine, mostly with made-up data. They show what is worth testing properly. **None is a product claim.**

| Test | Result | Caution |
|---|---|---|
| Name public software from file sizes: 564 releases of 47 npm packages | Exact version 90%, right package 100%. After Padmé padding 71%; after rounding up to powers of two 20% | Simulated from gocryptfs's size formula. Each package had its own folder and was in the list |
| Private home folder: 324 files, real rclone and gocryptfs | Exact sizes for every file. rclone's repeated locked names showed a yearly pattern, though not what it was | 3 of 10 single-file matches with public documents were wrong |
| Encrypted country column, 20,000 fake rows in PostgreSQL | About 75% of rows could be labelled | Near the best case for the outsider. As their public statistics got worse it fell to 60%, 14%, then 2% |
| Optional diagnosis field, seen through length alone | Found with 100% precision and 97% recall. Padding hid it, and made the column 3.4 times larger | The test data was built so that length mattered |
| Twin test on one open source app, 398 requests per copy | No false alarms between identical copies; planted secrets changed 14 to 22 replies | Only 168 of 398 replies succeeded for the signed-in stranger. Mostly shifted ID numbers and "exists or not" answers. Fairer controls are needed |
| Login ports of two common services | Some facts about accounts could be told apart without a password | Local connection only, and some cases needed special conditions. One fix cleared a content leak but not the timing |
| SOPS, 40 generated repositories | 170 secrets flagged as known to a removed person, all correct | Clean histories. It missed 15 unchanged values, and could not judge 212 more in 60 repositories that used rotation. A reviewer found that SOPS keeps a value's IV on rotation, which gives better evidence than the test used |
| Shared core, 41-line script | One set of rows and checks worked on a database dump, SOPS history and an rclone folder | Not scored against known truth. It missed a weak email hash because no fake value was planted |

Possible flaws seen in other projects are not named here. They need checking and private reports first.

## Dropped, and why

- **Watching encrypted traffic sizes:** TSA and older research tools do it.
- **Tracking revealed facts over releases, as a product:** [surface-watch](https://github.com/Nextron-Labs/surface-watch) and [CASM](https://github.com/G2CV/CASM) do it for hosts. We keep it as a feature.
- **Linking services to one owner:** OnionScan and nmap do it.
- **Encrypted container images:** few users, and tools exist for most parts.
- **Searching a list for single documents in a private folder:** too many false matches. Kept only as a yes or no for one document the user supplies.
- **The earlier secrets vault:** fnox, varlock, SOPS, agent-custody, OpenBao and others cover its parts.
- **Other ideas searched:** decodable crash codes ([Deno](https://github.com/denoland/panic) and [Bun](https://github.com/oven-sh/bun.report) have them), a private dialect for cloud AI ([AInonymous](https://github.com/A-Som-Dev/ainonymous)).

## Review of this plan

The areas were tested by five AI agents, then attacked by three more, who dropped or shrank several. Three further AI reviewers read this plan and raised 30 issues, two of them blockers: a check that could have been used to look up real people, and possible flaws named beside products. The text was corrected; that last round of changes was not reviewed again. No human expert has reviewed any of it.

## Background

- Naveed, Kamara and Wright, 2015: the well-known study of inference attacks on encrypted database columns.
- [Padmé and PURBs](https://github.com/dedis/purb): padding that limits what sizes reveal.
- [Breaking and Fixing Content-Defined Chunking](https://eprint.iacr.org/2025/558): what encrypted backups reveal through piece sizes.
- Name: [Tolkien Estate FAQ](https://www.tolkienestate.com/frequently-asked-questions-and-links/) and the [Hobbit to Xymon rename](https://lists.xymon.com/xymon/2008-July/020417.html).
