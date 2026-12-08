<p align="center">
  <a href="https://nirvq.xyz">
    <img src="https://nirvq.xyz/assets/og-card-v2.png" alt="NIRVQ — Sealed once. Designed for decades." width="760" />
  </a>
</p>

<p align="center">
  <b>Post-quantum data sealing for archives that must stay confidential for decades.</b><br/>
  Every archive is sealed under two independent key-encapsulation mechanisms at once — ML-KEM-768 and HQC-192 —
  combined with a threshold-held anchor secret, so that one broken algorithm is an event, not a breach.
</p>

<p align="center">
  <a href="https://nirvq.xyz"><b>Website</b></a> ·
  <a href="https://nirvq.xyz/evidence"><b>Evidence</b></a> ·
  <a href="https://x.com/nirvqHQ"><b>X — @nirvqHQ</b></a> ·
  <a href="mailto:contact@nirvq.xyz"><b>contact@nirvq.xyz</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Website-nirvq.xyz-0e7490" alt="Website: nirvq.xyz" />
  <img src="https://img.shields.io/badge/Evidence-executed%20%26%20published-0e7490" alt="Evidence: executed and published" />
  <img src="https://img.shields.io/badge/Bitcoin%20anchor-block%20979115-0e7490" alt="Bitcoin anchor: block 979115" />
  <img src="https://img.shields.io/badge/Status-in%20development-6b7280" alt="Status: in development" />
</p>

---

## What NIRVQ is

NIRVQ is a sealing system for long-horizon archives — seed backups, records, and evidence that must remain confidential for thirty to fifty years, long past the arrival of cryptographically relevant quantum computers.

Most encryption bets everything on one algorithm. NIRVQ seals every object into an **NVQ4 envelope** whose key is derived from three independent inputs at once: the **ML-KEM-768** shared secret, the **HQC-192** shared secret, and an **anchor secret** that is threshold-held by the key service and never placed in the envelope. Around the seal sit the systems that keep it alive for decades: threshold epoch keys, migration that re-wraps ciphertexts without ever decrypting them, a tamper-evident provenance log anyone can verify, a threat-feed-driven immune system, and governed epoch burning.

## The problem — harvest now, decrypt later

Adversaries are recording encrypted traffic and archives today, waiting for a quantum computer — or a classical breakthrough — to make them readable. For data with a short life that is a manageable risk. For data that must stay secret for decades, the exposure window is the whole archive lifetime: the ciphertext only has to be copied once, and the algorithm only has to fall once.

A single-algorithm archive therefore carries a single point of failure with a fifty-year fuse. NIRVQ is built so that no single failure — one broken KEM, one leaked secret, one compromised custodian — is enough.

## How it works

**The combiner.** The envelope key is derived from the ML-KEM-768 secret, the HQC-192 secret, and the anchor secret together. The two KEMs come from different hardness families (lattices and codes), so a breakthrough against one family says nothing about the other — and the anchor is held by the key service, not stored with the ciphertext.

| If this fails | The archive still holds, because |
| --- | --- |
| ML-KEM-768 is broken | HQC-192 and the anchor secret remain |
| HQC-192 is broken | ML-KEM-768 and the anchor secret remain |
| The anchor secret leaks | Both KEMs remain — the seal holds while at least one KEM holds |

**Living Ciphertexts.** When a primitive is weakened, sealed objects migrate: the envelope header is re-wrapped under fresh key material **without decrypting the payload**. Migration is owner-absent and threat-triggered — archives do not sit exposed while someone schedules a decryption party.

**Ciphertext Passport.** Every envelope carries a hash-chained provenance record — sealing, migrations, burns — in a transparency log that third parties can verify independently, anchored in Bitcoin. Provenance is a receipt, not a promise.

**Threshold epochs and the immune system.** Epoch keys are held under threshold custody: no single custodian can reconstruct them. A signed threat feed revokes weakened primitives and quarantines suspect material, and compromised epochs can be burned under governance so their key material is retired for good. A liveness beacon gates sealing on the system being in a known-good state.

**ABSOLUTE tier.** For the highest-value material, NIRVQ offers a separate one-time-pad service — information-theoretic confidentiality that does not depend on any algorithm holding.

<details>
<summary><b>Inside an NVQ4 envelope</b></summary>

<br/>

An NVQ4 envelope binds, in one authenticated object: the combiner-derived key material (per-profile AND-set of the three inputs), the wrapped payload key, the epoch it was born in, and its Passport lineage. Re-wrap migration replaces the header's key wraps and extends the lineage; the payload bytes are never touched. Verification — by the owner or by an independent third party — replays the Passport chain and checks it against the Bitcoin-anchored checkpoints.

</details>

## Evidence & reports

NIRVQ's claims are published at the level they were actually demonstrated — executed, measured, and anchored, with the limits stated alongside:

- **Lifecycle verification — 21 of 21 checkpoints executed**, covering sealing, threshold epochs, beacon gating, re-wrap migration, third-party verification, feed revocation, and epoch burn.
- **NAAS-1 adversarial assurance — 22 of 22 attacks rejected as expected**, across envelope tampering, combiner stripping, Passport forgery, and registry manipulation.
- **Bitcoin anchoring** — the evidence manifest is committed in **Bitcoin block 979115** (OpenTimestamps), so the record's existence and date do not depend on trusting NIRVQ.
- **Five ecosystem papers (8 December 2026)** — Bitcoin, Ethereum, Banking, Solana and AI papers are published in the public [NIRVQ Research](https://github.com/nirvqHQ/nirvq-research) repository and on [nirvq.xyz](https://nirvq.xyz/evidence), each with its full hash-verifiable evidence bundle and its own folder README. Their anchors: the Bitcoin paper's anchor is **confirmed in Bitcoin block 979218**; the Ethereum anchor root was **executed on the Sepolia test network** and the Solana anchor **executed on Solana devnet** (mainnet anchoring not performed for either); the Banking and AI timestamps are **calendar-attested, with Bitcoin confirmation pending**.

| Document | Link |
| --- | --- |
| Evidence & gates — what is demonstrated, what is not | [nirvq.xyz/evidence](https://nirvq.xyz/evidence) |
| NIRVQ Research — the five papers and their evidence bundles | [github.com/nirvqHQ/nirvq-research](https://github.com/nirvqHQ/nirvq-research) |
| Bitcoin paper — Sealing Bitcoin's Long-Lived Secrets (PDF, 70 pages) | [nirvq.xyz/docs/NIRVQ-BITCOIN-PAPER.pdf](https://nirvq.xyz/docs/NIRVQ-BITCOIN-PAPER.pdf) |
| Ethereum paper — Sealing Ethereum's Long-Lived Secrets (PDF, 49 pages) | [nirvq.xyz/docs/NIRVQ-ETHEREUM-PAPER.pdf](https://nirvq.xyz/docs/NIRVQ-ETHEREUM-PAPER.pdf) |
| Banking paper — Sealing the Bank Archive (PDF, 40 pages) | [nirvq.xyz/docs/NIRVQ-BANKING-PAPER.pdf](https://nirvq.xyz/docs/NIRVQ-BANKING-PAPER.pdf) |
| Solana paper — Sealing Solana's Long-Lived Secrets (PDF, 56 pages) | [nirvq.xyz/docs/NIRVQ-SOLANA-PAPER.pdf](https://nirvq.xyz/docs/NIRVQ-SOLANA-PAPER.pdf) |
| AI paper — Sealing the Record of AI (PDF, 43 pages) | [nirvq.xyz/docs/NIRVQ-AI-PAPER.pdf](https://nirvq.xyz/docs/NIRVQ-AI-PAPER.pdf) |

## Status & production gates

NIRVQ is a **reference implementation — pre-production**, and this profile will not pretend otherwise. Custodians now run as separate processes on a single machine (not yet across separate machines or operators); key persistence is implemented as an opt-in and is off by default; an independent security review has not yet been engaged (a review package — scope, hashed code manifest, RFP draft, firm shortlist — is prepared but not sent); and the remaining production gates — distributed custody across separate operators, a real HSM boundary, and a multi-operator transparency log — are open and published on the [evidence page](https://nirvq.xyz/evidence). What is demonstrated is listed there at its measured level; what is not is listed too.

**Repositories.** The source repositories are **private during development**; this profile is NIRVQ's public face until they open.

| Repository | Visibility | What it is |
| --- | --- | --- |
| `nirvq-system` | Private | The reference implementation — combiner, NVQ4 envelope, key service, Passport, beacon, immune system, governance, ABSOLUTE |
| `nirvq-website` | Private | The source of [nirvq.xyz](https://nirvq.xyz) |
| [`.github`](https://github.com/nirvqHQ/.github) | Public | This organisation profile |
| [`nirvq-research`](https://github.com/nirvqHQ/nirvq-research) | Public | The five ecosystem papers (Bitcoin, Ethereum, Banking, Solana, AI) and their hash-verifiable evidence bundles |

## Adoption

Start at **[nirvq.xyz](https://nirvq.xyz)** — the design, the evidence, and the production-readiness gates are published there. Adoption and migration guidance (including the migration playbook for existing archives) is covered on the site and in the published reports; for pilots, evaluation, or licensing, write to **[contact@nirvq.xyz](mailto:contact@nirvq.xyz)**.

NIRVQ is proprietary software. Commercial use requires a licence — contact us at the address above.

## Security contact

Please report suspected vulnerabilities privately to **[contact@nirvq.xyz](mailto:contact@nirvq.xyz)**. Coordinated disclosure is appreciated — give us a reasonable window to verify and fix before publishing details.
