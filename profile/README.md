<p align="center">
  <a href="https://nirvq.xyz">
    <img src="https://nirvq.xyz/assets/og-card-v2.png" alt="NIRVQ — post-quantum data sealing for the long term" width="760" />
  </a>
</p>

<h1 align="center">NIRVQ</h1>

<p align="center">
  <b>Post-quantum data sealing for the long term.</b><br/>
  Seal an archive once, under two independent post-quantum algorithms at once — and keep it<br/>
  provably sealed for decades, even if one of those algorithms falls.
</p>

<p align="center">
  <a href="https://nirvq.xyz"><img src="https://img.shields.io/badge/Website-nirvq.xyz-0e7490" alt="Website: nirvq.xyz" /></a>
  <a href="https://github.com/nirvqHQ/nirvq-research"><img src="https://img.shields.io/badge/Research-5%20papers%20published-0e7490" alt="Research: five papers published" /></a>
  <a href="https://github.com/nirvqHQ/nirvq-research/blob/main/LICENSE"><img src="https://img.shields.io/badge/Research%20licence-CC%20BY%204.0-0e7490" alt="Research licence: CC BY 4.0" /></a>
  <a href="mailto:contact@nirvq.xyz"><img src="https://img.shields.io/badge/Contact-contact%40nirvq.xyz-0e7490" alt="Contact: contact@nirvq.xyz" /></a>
</p>

<p align="center">
  <a href="https://nirvq.xyz"><b>Website</b></a> ·
  <a href="https://nirvq.xyz/evidence"><b>Evidence</b></a> ·
  <a href="https://github.com/nirvqHQ/nirvq-research"><b>Research</b></a> ·
  <a href="https://x.com/nirvqHQ"><b>X — @nirvqHQ</b></a> ·
  <a href="mailto:contact@nirvq.xyz"><b>contact@nirvq.xyz</b></a>
</p>

---

## What NIRVQ is

Adversaries are harvesting encrypted archives today, waiting for a cryptographically relevant quantum computer — or a classical breakthrough — to make them readable. For data that must stay confidential for thirty to fifty years, that is not a manageable risk: the ciphertext only has to be copied once, and the algorithm only has to fall once. A single-algorithm archive carries a single point of failure with a fifty-year fuse.

NIRVQ is a sealing system built so that no single failure is enough. Every object is sealed into an **NVQ4 envelope**: a combiner-derived key-encryption key wraps a random data-encryption key, and the combiner draws on three independent legs at once — the **ML-KEM-768** shared secret (lattice-based), the **HQC-192** shared secret (code-based), and an **anchor secret** that is threshold-held by the key service and never placed in the envelope. Confidentiality holds if at least one leg remains secret.

| If this fails | The archive still holds, because |
| --- | --- |
| ML-KEM-768 is broken | HQC-192 and the anchor secret remain |
| HQC-192 is broken | ML-KEM-768 and the anchor secret remain |
| The anchor secret leaks | Both KEMs remain — the seal holds while at least one KEM holds |

Around the seal sit the systems that keep an archive alive for decades:

- **Ciphertext Passport.** Every envelope carries a hash-chained provenance record — sealing, migrations, burns — in a transparency log that third parties can verify independently, with checkpoints anchored on public chains. Provenance is a receipt, not a promise.
- **Re-wrap migration.** When a primitive is weakened, envelopes migrate: the header is re-wrapped under fresh key material **without decrypting the payload** — owner-absent and threat-triggered, driven by a signed threat feed that revokes weakened primitives.
- **Threshold epochs and burning.** Epoch keys are held under threshold custody — no single custodian can reconstruct them — and a compromised epoch can be burned under governance, retiring its key material for good.
- **ABSOLUTE tier.** For the highest-value material, a separate one-time-pad service: information-theoretic confidentiality that does not depend on any algorithm holding.

---

## Proven, not promised

NIRVQ's claims are published at the level they were actually demonstrated — executed, measured, and anchored, with the limits stated alongside. Five ecosystem papers, each with its complete, hash-verifiable evidence bundle, are published in the public [NIRVQ Research](https://github.com/nirvqHQ/nirvq-research) repository:

| Paper | Pages | Public anchor | Read |
| --- | --- | --- | --- |
| **Bitcoin** — Sealing Bitcoin's Long-Lived Secrets | 70 | **Confirmed** in Bitcoin block [979218](https://mempool.space/block/979218) | [PDF](https://nirvq.xyz/docs/NIRVQ-BITCOIN-PAPER.pdf) · [Evidence](https://github.com/nirvqHQ/nirvq-research/tree/main/bitcoin) · [DOI](https://doi.org/10.5281/zenodo.24963103) |
| **Ethereum** — Sealing Ethereum's Long-Lived Secrets | 49 | **Executed** on Sepolia testnet, block [12292921](https://sepolia.etherscan.io/tx/0x53ebd0cf740756147cc488ea25c3b935d78467e78e9ff645b5b5caa792fd5d99) | [PDF](https://nirvq.xyz/docs/NIRVQ-ETHEREUM-PAPER.pdf) · [Evidence](https://github.com/nirvqHQ/nirvq-research/tree/main/ethereum) · [DOI](https://doi.org/10.5281/zenodo.24963115) |
| **Solana** — Sealing Solana's Long-Lived Secrets | 56 | **Executed** on Solana devnet, slot [530683591](https://explorer.solana.com/tx/4kwhHob5AshLfA54dvR7SkFqxh26FLaNrYhbxN5StGYshnbtAfhrq8m8aivRCGFrTr7YCSpMFc1qzhB4eNZ8Dps7?cluster=devnet) | [PDF](https://nirvq.xyz/docs/NIRVQ-SOLANA-PAPER.pdf) · [Evidence](https://github.com/nirvqHQ/nirvq-research/tree/main/solana) · [DOI](https://doi.org/10.5281/zenodo.24963128) |
| **Banking** — Sealing the Bank Archive | 40 | **Confirmed** in Bitcoin block [979233](https://mempool.space/block/979233) | [PDF](https://nirvq.xyz/docs/NIRVQ-BANKING-PAPER.pdf) · [Evidence](https://github.com/nirvqHQ/nirvq-research/tree/main/banking) · [DOI](https://doi.org/10.5281/zenodo.24963149) |
| **AI** — Sealing the Record of AI | 43 | **Confirmed** in Bitcoin block [979233](https://mempool.space/block/979233) | [PDF](https://nirvq.xyz/docs/NIRVQ-AI-PAPER.pdf) · [Evidence](https://github.com/nirvqHQ/nirvq-research/tree/main/ai) · [DOI](https://doi.org/10.5281/zenodo.24963176) |

- **Anchors, at exact strength.** The Bitcoin paper's own anchor is confirmed in [Bitcoin block 979218](https://mempool.space/block/979218) (anchoring [transaction](https://mempool.space/tx/696dac97d935d7df4a44028d11b78747eab7b31b010863724beec785acb3fccb)); an earlier evidence manifest is anchored in block [979115](https://mempool.space/block/979115) via OpenTimestamps. The Ethereum and Solana anchors are executed on public **test networks** (Sepolia, devnet) — mainnet anchoring was not performed for either. The Banking and AI evidence manifests are confirmed in Bitcoin block [979233](https://mempool.space/block/979233). No anchor is claimed at more than this.
- **Executed assurance.** The full lifecycle demonstration passes **21 of 21 checkpoints** (sealing, threshold epochs, beacon gating, re-wrap migration, third-party verification, feed revocation, epoch burn), and the NAAS-1 adversarial suite sees **22 of 22 attacks rejected as expected**.
- **Test suite.** **2,584 passed / 0 failed / 0 errors** (164 skipped). One known defect is disclosed, not hidden: a seal/burn race test hangs and is deselected until its service-level deadlock is fixed.
- **Verify it yourself.** Every evidence bundle ships with a SHA-256 manifest and verifies clean — [start here](https://github.com/nirvqHQ/nirvq-research#verify-it-yourself).

---

## Team

| Name | Role |
| --- | --- |
| **Kavey** | Founder |
| **Anurag Adhikari** | Co-founder |
| **Sijan Kandel** | Co-founder |

---

## Status — stated plainly

NIRVQ is a **pre-production reference implementation**, and this profile will not pretend otherwise:

- **Independent security review: not yet engaged.** A review package — scope, hashed code manifest (142/142 entries verified), RFP draft, firm shortlist — is prepared, but nothing has been sent and no firm engaged. The combiner's security is a plausible conjecture, not a proven theorem.
- **Custody today is single-machine.** Custodians run as separate processes on one host — not yet across separate machines or independent operators. Key persistence (G6) is implemented, opt-in, and off by default.
- **The PKCS#11 / HSM seam is untested against real hardware.** The KeyStore boundary exists; no hardware token has been run through it.
- **Zero customers, zero LOIs.** Pre-revenue. Design partners are a gate, not a claim.

What is demonstrated is listed at its measured level; what is not is listed too. The full gate list lives on the [evidence page](https://nirvq.xyz/evidence).

---

## Repositories

| Repository | Visibility | What it is |
| --- | --- | --- |
| [`nirvq-research`](https://github.com/nirvqHQ/nirvq-research) | Public | The five ecosystem papers and their complete, hash-verifiable evidence bundles (CC BY 4.0) |
| `nirvq-system` | Private | The reference implementation — combiner, NVQ4 envelope, key service, Ciphertext Passport, beacon, threat feed, governance, ABSOLUTE |
| `nirvq-website` | Private | The source of [nirvq.xyz](https://nirvq.xyz) |
| [`.github`](https://github.com/nirvqHQ/.github) | Public | This organisation profile |

The source repositories are private during development; this profile and the research repository are NIRVQ's public face until they open.

---

## What's next

The honest gates, in order of weight:

1. **Independent security and cryptographic review** — the prepared package, engaged and funded.
2. **Multi-operator custody** — threshold custodians on separate machines, run by separate operators.
3. **Hardware HSM testing** — the PKCS#11 seam proven against real tokens.
4. **The 16 MiB payload ceiling** — the shipped envelope refuses larger payloads; bulk classes stay gated until that lifts.
5. **Design partners** — two signed LOIs are the G-0 gate for everything commercial.

---

<p align="center">
  <a href="https://nirvq.xyz"><b>nirvq.xyz</b></a> ·
  <a href="mailto:contact@nirvq.xyz"><b>contact@nirvq.xyz</b></a> ·
  <a href="https://x.com/nirvqHQ"><b>@nirvqHQ</b></a>
</p>

<p align="center">
  For pilots, evaluation, or licensing, write to <a href="mailto:contact@nirvq.xyz">contact@nirvq.xyz</a>. Please report suspected vulnerabilities privately to the same address — coordinated disclosure is appreciated.<br/>
  NIRVQ is proprietary software; commercial use requires a licence.
</p>

<p align="center">© kaveyjoe</p>
