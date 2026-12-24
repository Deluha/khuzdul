# Khuzdul design

Status: **plan, not built.** Written and reviewed 24 December 2026. Sources are in [RESEARCH.md](RESEARCH.md).

## 1. What Khuzdul is

A team's encrypted vault and the proof of how it is used, in one tool with no server to rent.

Secrets live encrypted in a git repository. A service that needs one asks the **Gate**, a small broker on the same machine, to perform one described operation. The Gate checks rules signed by an offline key, writes a signed entry in the **Stone Ledger**, uses the secret itself, and returns the result. If the entry cannot be written, the secret is not used.

### Why it should exist

Every single part of this already exists somewhere. Nobody we found has joined them.

| Tool | Has | Leaves open |
|---|---|---|
| SOPS | Encrypted secrets in git | Hands over the plaintext. No proof of use |
| fnox, varlock | Secrets in git or a store, used through a local proxy. Both offer an optional sandbox | fnox's log is "not tamper-proof". Separation from the workload is an option, not the default |
| credstore, agent-secret-broker | A broker under its own OS user | Very small projects. No rules signed offline |
| agent-custody | **The closest.** Signed grants, and a verifiable log entry before the call | Built for AI agents' tool calls. Keys come from environment variables, so it is not a team vault. No post-quantum signatures yet |

Khuzdul is the combination: team vault, separate broker by default, rules signed offline, a ledger teammates countersign, hidden names, and post-quantum protection from the first version.

That is a narrow edge and a search result, not proof. The standing question for every feature is: ***why not SOPS plus agent-custody, or fnox?***

## 2. The brief, and what we can truthfully claim

| Brief | Problem with the literal claim | What Khuzdul will claim |
|---|---|---|
| Zero-knowledge | No zero-knowledge proofs are involved, and something must hold plaintext at the moment of use | The storage host never holds secret names or values in plaintext. Plaintext exists in the Gate, on keepers' devices when they edit, and at the service the key belongs to |
| Zero metadata leaked | A git host sees how many keepers, Gates, callers and halls exist, their public keys, who wrote each version, version counts, ledger size, padded sizes and timing | Names, values and rules are encrypted and sizes padded. The docs list everything that still shows |
| Each environment speaks its own dialect | A custom cipher per environment would be weaker | Each hall (environment) has its own random keys and signed context. Same reviewed cryptography everywhere |
| Immutable, never erased | Whoever holds the signing key and the only copy can rewrite or delete it | Tamper-evident: a change to history that another device has already seen is detected when they next compare |
| Every access, rotation and decryption is logged | A keeper can decrypt offline with other software | Every use through the Gate is logged first. Every change to secret values is in the hall's signed history, and rules keep their past versions. A keeper's own local reading cannot be logged reliably, and we say so |
| Services get single-use tokens, never the secret | Only true when the Gate performs the operation | Four labelled modes (section 4). In 0.1 the Gate spends one writ per call internally. Writs that travel come with remote machines |
| Master keys only on offline hardware | Today's YubiKeys have no post-quantum keys | The root key is made and used on an offline computer. A hardware token can be an extra factor |
| Protects configs | A program that must read a value has to receive it | Sensitive config can be stored in a hall, but reading it is Revealed mode, so the "never holds it" claim does not apply. Until M6 only a keeper can read one |
| Protects internal comms | A chat system is a separate product | Signed, sealed messages between machines, after the first release. **No human chat** |

**Banned in public text unless qualified:** immutable, unbreakable, zero-knowledge, zero metadata, audited, revoked.

## 3. Words

Lore names are for the product's voice. Commands and errors use plain words beside them.

| Name | Meaning |
|---|---|
| Hold | One encrypted store, in a git repository |
| Hall | One environment inside a hold, such as staging or production |
| The Secret Tongue | A hall's own keys and context |
| Keeper | A person's device allowed to open and edit a hall |
| Caller | A workload, identified by its OS user on a Gate's machine |
| Gate | The local broker, `khuzduld` |
| Writ | One caller, one operation, one use, short life |
| Stone Ledger | The Gate's tamper-evident log |
| Deep-Delve | The offline root keys and signing procedure |

We do not use Cirth, Tengwar, or any Tolkien word, script, map or quotation beyond the project name. See [BRAND.md](BRAND.md).

## 4. The guarantee

This is what the tests must prove:

> A caller can make the Gate perform operations it was granted, each call at most once, up to its rate limit. The caller does not receive the stored secret.

It holds only if all of these are true:

- The Gate runs as a different OS user from the caller, or on a different machine.
- The caller's OS user is not a keeper's user, cannot read any keeper or root key, and cannot become root (including through `sudo` or Docker).
- The Gate is not compromised, and its state has not been rolled back from a backup.
- The destination does not return the credential in its response in a form we fail to spot.

A compromised service can still do what it was granted, and read the results. It cannot take the key away and use it elsewhere.

If the connection drops after sending, the entry says **outcome unknown** and the Gate never retries by itself.

### Four modes

| Mode | What the caller gets | Example |
|---|---|---|
| **Signed** | A result. The key signs inside the Gate and never travels | AWS SigV4 |
| **Brokered** | A result. The Gate adds the credential and makes the call | An HTTPS API with a bearer key |
| **Minted** | A real, short-lived, reusable credential | A GitHub App token |
| **Revealed** | The secret itself | A library that insists on a password |

- An operation whose response contains a credential must be declared minted. Version 0.1 does not allow one to be defined.
- **Gate reveal** is off by default for each secret, needs a reason, and is logged. **Keeper reveal** is a local decryption on a keeper's own device. It cannot be prevented or reliably logged.
- For minted and revealed credentials, the ledger proves issue, not use.

## 5. Threat model

**We defend against**
- A malicious or breached git host that reads, swaps or replaces files, for any device that was given the hold's fingerprint by another route.
- The same host rolling files back, for a device that has seen newer ones or was given minimum versions.
- A compromised service running as its own OS user.
- A stolen repository.
- One stolen keeper device changing destinations or granting access. It can still read and replace the secrets of its halls.
- A former member reading anything written by a device that has seen the removal.
- Quiet editing of ledger history that another device has seen.

**We do not defend against**
- Root on the Gate's machine, a compromised Gate, or a stolen root key. After a stolen root key, make a new hold and replace every secret.
- A first-time device that is shown an old but genuine copy.
- A host that simply withholds updates, until the charter expires and the Gate stops. `status` shows the age of what is loaded.
- A destination that returns the credential in a disguised form.
- Secrets a former member already read.
- One person with one device lying about their own ledger.
- Uses lost from the ledger after its last shared checkpoint, if the Gate is restored from a backup.

**Same-user mode** is allowed for trying Khuzdul out. It prints and logs `convenience mode: not a security boundary`.

**CI:** a job can read its runner's memory. We claim CI protection only when the Gate runs outside the runner.

**Containers:** the OS user ID is the identity. A container that shares a user ID with the host shares its grants.

## 6. Cryptography

Rule one: **we write no cryptographic construction.** We choose, combine at the format level, and test.

| Need | Choice | Why |
|---|---|---|
| Language | Go 1.27 or later | HPKE, ML-KEM and ML-DSA are in the standard library, TLS and certificates support ML-DSA, and the reference age library is Go. Cost: memory wiping is best effort |
| Encryption | age 1.4 or later, post-quantum hybrid recipients only | Reviewed format, two implementations, and stock `age` can recover the data |
| Signatures | ML-DSA-44, with a purpose string per use, such as `hold/v1/charter` | Current expert advice. A leading cryptography engineer read December 2026 US government advice as meaning 256-bit elliptic curves may be weaker than believed. That is an interpretation, not a published attack |
| Ledger signatures | C2SP checkpoint cosignatures, ML-DSA-44 type `0x06`, exactly as specified | Works with existing tools. This format has no purpose string, so it uses a **dedicated key that signs nothing else**, and no extension lines |
| Offline keys at rest | age passphrase encryption | Standard format |
| Remote transport | TLS 1.3 with hybrid key exchange | No new handshake |

- One version number names one fixed set of algorithms. There is no negotiation. A tested `migrate` command moves a hold to a new set.
- Classic recipients (X25519, SSH, classic YubiKey) are refused.
- Hall keys are generated independently, never derived from a master key.
- The on-disk format uses the neutral name `hold/v1`, so renaming the product never breaks data.
- We re-check these algorithms before freezing the format at 1.0.

## 7. Structure of a hold

```
.hold/
  root            root public keys, how many must sign, and      signed by root
                  every past version, each signed by the last
  charter         keepers, Gates, callers, recovery key, and    signed by root
                  each hall's current epoch, public key and
                  rules version and hash. Random IDs only
  halls/<random id>/
    rules         operations, allowed hosts, who may call,       encrypted; signed by root
                  names, and past versions
    keys          the hall's private key, wrapped for each      encrypted
                  keeper, Gate and the recovery key
    history       chain of signed version headers               signed by keepers
    bundle        secret names and values                       encrypted; covered by history
  checkpoints/    ledger checkpoints and countersignatures
```

**Who controls what.** The offline root decides who belongs, where each secret may be sent, and who may ask. Keepers decide the secret values. So a stolen keeper device cannot point a secret at a new destination through the Gate.

**The first trust step.** A repository cannot vouch for itself: a hostile host could supply a completely fake one. Every device, Gate and CI job is given the hold's **root fingerprint by another route** before first use. Without it, Khuzdul refuses to open or seal.

**One encrypted bundle per hall**, not one file per secret. It hides how many secrets exist and which one changed. Anyone who can write to a hall can also read it.

**Version headers.** Each header holds the hold, hall, epoch, version, ciphertext hash, charter version and hash, writer, and one or two parent hashes.
- A device accepts a new header only if the last one it saw is an ancestor.
- Two headers with the same version are a **fork**. The Gate keeps its last good version, and a keeper runs `merge`, which names both parents and takes the next version.

**Checks on every open**
1. Root matches the fingerprint. A new root needs the old root's signatures as well, and asks for confirmation on each device. CI refuses a new root until its pinned fingerprint is updated.
2. Root, charter, rules and each hall have separate "highest seen" marks. None may go backwards, and the same version with a different hash is refused. A rules file must match the version and hash in the charter.
3. The hall key opened from `keys` must match the public key in the charter.
4. The bundle matches its header, whose writer is in the charter.
5. The charter has not expired. After expiry, sealing and all Gate operations are refused, and `status` says why. A keeper can still read, with a warning. `charter renew` extends it.
6. CI, which remembers nothing, pins the fingerprint and minimum root, charter and hall versions in its own configuration.

**Removing a keeper or Gate** is one change set: new charter, new hall key, re-wrapped keys, re-encrypted and root-signed rules, re-encrypted bundle and its new header. Partial sets are refused. The charter records the last header that counts; any later one from a removed keeper is void. A device that had accepted a voided header returns to the recorded one and continues from there. Khuzdul then lists every secret they could have read, and the removal stays *incomplete* until each is replaced at its issuer.

**Recovery.** The recovery key is created before the first secret and listed in the charter. After every new hall key, status shows `recovery unproven` until a test decryption with the recovery key succeeds. Recovery with stock `age` skips Khuzdul's signature checks, so the docs say to use it only on a copy you trust.

**Every file is hostile input.** Nothing from a file is acted on before it is verified: by signature, or for `keys` by matching the opened key to the charter. Sizes are bounded and parsers are fuzzed.

## 8. The Gate

**Identity and setup**
- Three OS users: the keeper (a person), the Gate, and the caller (the workload). The installer creates the last two.
- `gate add` creates the Gate's keys in a private directory it alone can read. Root on that machine can read them. The offline root enrols its public keys.
- `gate load` sends hold files over the socket. The Gate copies them with size limits, verifies the copy, then switches in one step. It never runs git and never reads a path another user can write.
- The program, its service file, its configuration and their parent directories must be owned by root and not writable by others, or the Gate refuses to start.
- At startup it reports the isolation really present. It falls back to convenience mode if a caller's user owns a keeper key or can become root.

**Operations**
- The unit of permission is a **named operation**: secret, scheme, exact host and port, method, path template, allowed query keys, body limit, allowed headers, response rules, rate limit and callers. Nothing is allowed by default.
- The caller can never supply or change a destination. Two other products leaked stored keys that way in 2026.
- The Gate, not the adapter, matches a request to an operation. Exactly one must match. It extracts the parameters, refuses encoded slashes, dot segments and duplicate headers or query keys, and **builds a new request**.

**Outbound:** HTTPS only, exact hosts, resolve once and dial that address, no private or metadata addresses unless listed, no redirects followed, no inherited proxy settings, no caller-supplied authentication headers.

**Inbound**
- Allowlisted headers only. Uncompressed responses only.
- The Gate searches for the secret and for the exact header it sent: raw, hex, URL-encoded and base64 at every alignment. A match blocks the response and tells the operator to rotate. This is best effort.
- Version 0.1 buffers responses up to a limit and **does not support streaming**. It suits tool and service APIs, not streamed AI model traffic.
- Short secrets are refused for brokered use, because a reflecting endpoint could be used to test guesses.

**One use, exactly recorded**
- The ledger is the only record of use. Writing the intent entry, with its random writ ID, **is** spending the writ.
- On start, any intent without a result is closed as `unknown` before new work begins. A failed disk write stops the Gate.
- Rate and in-flight limits apply before the intent is written. Space for the result is reserved first. Refusals are recorded as periodic totals, so a noisy caller cannot fill the disk.
- One Gate per ledger. No clustering.
- Writs that travel, for remote callers or human approval, are bound at issue to the redeemer, operation version and exact parameters. They are not in 0.1.

**Using it with existing software.** `khuzdul run -- <command>` starts a small adapter as the caller's own user. It listens on loopback, points the program's API base URL at itself, and gives it a random run-only value in place of the API key.
- It refuses any request without that value, or with an unexpected `Host` or `Origin`. Otherwise any local user or web page could borrow the caller's rights.
- Other processes of the same user can read the value and use the grant. They still cannot get the secret.
- We do not intercept TLS, so programs without a configurable base URL are not supported at first.

## 9. The Stone Ledger

- Before using a secret, the Gate durably writes an **intent** entry and signs a checkpoint. After, it writes a **result**. If the intent cannot be written, the request is refused.
- The Gate's ledger key is the only signer. Keepers' changes are recorded by the hold's own signed history instead.
- An entry holds: number, claimed time, event type, random writ, secret, operation and caller IDs, secret, rules and charter versions, mode and outcome.
- An entry never holds secrets, hashes of secrets, names, parameters, command lines, error text or personal data. Names are looked up in the hold when shown.
- Entries stay with the Gate and are exported as plain files. The repository carries checkpoints, and a proof that each one extends the one before.
- Each teammate's device keeps the last checkpoint it saw, demands proof that the new one extends it, and countersigns. A mismatch stops with a loud error.
- Output always shows how far the ledger is countersigned. Entries after that point are unprotected.
- **After a restore from backup** the operator loads the newest shared checkpoint. A Gate that is behind it refuses to run. Without that step, the Gate cannot tell. `ledger restart` begins a new ledger, authorised by the root, whose first entry records where the old one ended.
- `khuzdul-verify` is a separate small program that needs only the ledger and public keys.
- Public witnesses and logs are off by default, because they reveal activity.

A person working alone can keep checkpoints on a second device or a printed QR code. With one device they get corruption detection only, and we say so.

## 10. Deep-Delve

- The offline computer receives a file with the full proposed change and the hash of the current state. It recomputes the change, **shows it in words**, and signs. It refuses anything it cannot explain. This exists from the first version of the vault.
- USB file first. QR later, for small requests.
- Quorum is a list of separate signatures from different keys, M of N. No threshold signatures or everyday Shamir.
- Default for one person: any 1 of 2 root keys, stored in different places. This protects against loss, not theft. For a team: 2 of 3.
- A yearly `drill` proves that recovery works.
- The software cannot prove that a computer was offline, and says so.

## 11. The protocol between machines

- A machine creates its own key and is enrolled by a one-time code or by GitHub's OIDC identity.
- Requests are signed with RFC 9421 over method, authority, path, query, body digest and writ, with created, expires, nonce and tag required.
- **Sealed messages:** one enrolled machine can send another a signed and encrypted message.

## 12. Out of scope

A hosted service, web dashboard, clustering, single sign-on, a SQL firewall, general database proxying, TLS interception, a generic "sign these bytes" command, human chat, and any custom cipher or token format. Anyone happy to run a secrets server should use OpenBao.
