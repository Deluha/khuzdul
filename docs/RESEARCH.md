# Research behind the plan

Gathered 24 December 2026 by AI research agents. **Checked** means the source was opened a second time and the claim confirmed while writing the plan. Everything else was reported by one agent with its source. Re-check anything before relying on it.

## Existing tools

| Tool | What matters to us | |
|---|---|---|
| [agent-custody](https://github.com/svayatta/agent-custody) (Apache-2.0) | **Closest.** Signed grants, policy, and a Merkle log entry before the call. Its [threat model](https://github.com/svayatta/agent-custody/blob/HEAD/packages/receipts/docs/threat-model.md) says post-quantum signatures are "not present". The gateway's own keys come [from environment variables](https://github.com/svayatta/agent-custody/blob/HEAD/packages/receipts/docs/configuration.md). It has a vault for users' own credentials, not a team store | Checked |
| [credstore](https://github.com/AymanBAHHOU/credstore) (licence not confirmed) | Broker under its own service account, approvals, hash-chained log | Checked |
| [agent-secret-broker](https://github.com/roor0/agent-secret-broker) (reported MIT) | macOS broker under its own account, reads SOPS files, passes values to the tool's environment | Checked |
| [fnox](https://github.com/jdx/fnox) (MIT) | age in git, no server, [proxy with placeholder credentials](https://fnox.jdx.dev/guide/proxy.html). Its [audit log](https://fnox.jdx.dev/guide/audit.html) is "not tamper-proof" and a failed write "never fails the read". Its optional [sandbox](https://fnox.jdx.dev/guide/proxy.html) leaves the proxy as the command's only way out | Checked |
| [varlock](https://varlock.dev/guides/proxy/) (MIT) | Local proxy, same user as the agent: "raises the bar rather than being a hard boundary". Paired with a sandbox it "becomes a real one" | Checked |
| [iron-proxy](https://github.com/ironsh/iron-proxy) (Apache-2.0) | Widest protocol support; structured JSON audit; intercepts TLS | Checked |
| [Fly tokenizer](https://github.com/superfly/tokenizer) (Apache-2.0) | Seals a secret together with its allowed hosts | |
| [Infisical Agent Vault](https://github.com/Infisical/agent-vault) | Standalone version no longer recommended by its makers | |
| [HASP](https://github.com/gethasp/hasp) (Fair Core License, not open source) | HMAC-chained log, checkable only by someone who could also forge it | |
| [SOPS](https://github.com/getsops/sops) (MPL-2.0) | The standard for secrets in git. We import from it | |
| [OpenBao](https://github.com/openbao/openbao) (MPL-2.0) | The right answer for people who want a server | |
| [SUDP paper](https://arxiv.org/abs/2604.24920) | Formal model of one-time authorised operations, close to our writs | |

## Cryptography
- Checked: [Filippo Valsorda's reading of the December 2026 US advisory](https://words.filippo.io/nsa-advisory/), that 256-bit elliptic curves are "likely broken or significantly weaker than we thought". It is an interpretation. The advisory itself could not be opened.
- Checked: his [recommendations](https://words.filippo.io/right-answers): age with post-quantum keys, and ML-DSA-44 signatures.
- Checked: [age 1.4.0](https://github.com/FiloSottile/age/releases/tag/v1.4.0), 1 December 2026. Go 1.27 adds `crypto/mldsa`, with context strings, and [ML-DSA support in TLS and certificates](https://go.dev/doc/go1.27).
- age [does not authenticate the sender](https://words.filippo.io/age-authentication/), hence our own signatures.
- [The Update Framework](https://theupdateframework.github.io/specification/latest/): the model for rollback and freshness.
- [2026 study of attacks on password managers](https://eprint.iacr.org/2026/058): failures came from unbound context and unauthenticated keys.
- Current YubiKeys have no post-quantum algorithms. The [age plugin's](https://github.com/str4d/age-plugin-yubikey/releases) ML-KEM seed can be extracted.
- Test vectors: [Wycheproof](https://github.com/C2SP/wycheproof), [CCTV](https://github.com/C2SP/CCTV).

## Brokering
- Caller-controlled destinations leaked stored keys in [LiteLLM, CVE-2026-84377](https://api.osv.dev/v1/vulns/CVE-2026-84377) and [Airflow, CVE-2026-146860](https://airflow.apache.org/security/cve-2026-146860/).
- CI job memory is readable by malicious steps: [TanStack postmortem](https://tanstack.com/blog/npm-supply-chain-compromise-postmortem).
- Request signing: [RFC 9421](https://www.rfc-editor.org/rfc/rfc9421.html).

## Ledger and offline signing
- Checked: C2SP [cosignature format](https://github.com/C2SP/C2SP/blob/main/tlog-cosignature.md) says ML-DSA-44 "SHOULD be used for new deployments". The [checkpoint format](https://github.com/C2SP/C2SP/blob/main/tlog-checkpoint.md) lets a log sign for itself with it, and does not cover extension lines.
- [Flaws in systemd's sealed journal](https://eprint.iacr.org/2023/867) were in its verifier and indexes, not its cryptography.
- [SOPS advisories, August 2026](https://github.com/getsops/sops/security/advisories): a hostile file could direct a user's token to an attacker's server.
- [PSBT](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0174.mediawiki): the model for offline signing requests.

## Assurance and funding
- Checked: [NLnet's AI policy](https://nlnet.nl/foundation/policies/generativeAI/2.0/) excludes AI-written code and documentation.
- [OSTIF](https://ostif.org/get-an-audit/) quotes $30,000 to $200,000 for an initial audit.

## The name
- [Tolkien Estate FAQ](https://www.tolkienestate.com/frequently-asked-questions-and-links/) and the [Hobbit to Xymon rename](https://lists.xymon.com/xymon/2008-July/020417.html).

## Review of this plan
Four AI reviewers attacked the first draft: a cryptographer, an attacker, a fresh coding session and a market sceptic. They raised 46 issues, 11 of them blockers. The main corrections: destinations and grants are now signed offline, a hold needs a fingerprint from outside the repository, forks and removals have defined rules, the workload has its own OS user, and agent-custody was found and compared. Two fresh reviewers then checked the corrected version and found gaps in rollback, removal and restore rules, which were fixed in the text; that last round of fixes was not reviewed again. These are AI reviews, not an audit.
