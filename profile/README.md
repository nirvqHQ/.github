<p align="center">
  <img src="https://raw.githubusercontent.com/nirvqHQ/nirvq-website/main/assets/logo.png" alt="NIRVQ" width="360" />
</p>

<p align="center">
  <b>Post-quantum sealing for data that must stay secret for decades.</b><br/>
  Every archive is sealed under two independent key-encapsulation mechanisms at once —
  ML-KEM-768 and HQC-192 — combined so that a breakthrough against either one, alone, reveals nothing.
</p>

<p align="center">
  <a href="https://nirvqhq.github.io/nirvq-website/"><b>Official website</b></a> ·
  <a href="https://github.com/nirvqHQ/nirvq-website">Website repository</a> ·
  <a href="https://x.com/nirvqHQ">X — @nirvqHQ</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-blue" alt="Python 3.12" />
  <img src="https://img.shields.io/badge/KEMs-ML--KEM--768%20%2B%20HQC--192-0e7490" alt="ML-KEM-768 + HQC-192" />
  <img src="https://img.shields.io/badge/liboqs-0.16.0-0e7490" alt="liboqs 0.16.0" />
  <img src="https://img.shields.io/badge/Status-Phase%201%20reference%20implementation-6b7280" alt="Phase 1 reference implementation" />
  <img src="https://img.shields.io/badge/License-Proprietary-6b7280" alt="Proprietary license" />
</p>

---

## What NIRVQ is

Most encryption bets everything on one algorithm. NIRVQ bets on a **three-input combiner**: three independent 32 B secrets feed HKDF-SHA-384 under `"NIRVQ-COMB-v1"` — slot 1, the ML-KEM-768 shared secret `ss_1`; slot 2, the HQC-192 shared secret `ss_2`; and slot 3, the anchor secret `S_3`, threshold-held by the key service and never placed in the envelope (only its 48 B SHA-384 commitment travels). Each profile seals with its own AND set of those three inputs — CORE `{1}`, VAULT-FEDERAL `{1,3}`, VAULT `{1,2,3}` — so the seal survives as long as **any one** of its inputs survives. A sealed object is an **NVQ4 envelope** with three profiles — CORE (`0x01`), VAULT-FEDERAL (`0x05`), and VAULT (`0x07`) — carrying the combiner output, header-only re-wrap, successor verification, and epoch burn. There is no fourth or fifth slot: the envelope slot map uses only bits 0–2 (bit 3 must be 0), and no five-slot sealer exists. When a family is credibly broken, operator-held ciphertexts **migrate without owner action**; harvested copies keep their birth-epoch protection.

Beyond the seal itself, the system includes threshold key custody, a tamper-evident Passport and transparency log, a signed liveness beacon with a fallback covenant, an immune system that grades and quarantines suspect material, governance with epoch burn, and **ABSOLUTE** — a separate, experimental one-time-pad service for the highest-value archives.

## Repositories

| Repository | Visibility | What it is |
| --- | --- | --- |
| [nirvq-website](https://github.com/nirvqHQ/nirvq-website) | Public | The official website — 25 pages, live at [nirvqhq.github.io/nirvq-website](https://nirvqhq.github.io/nirvq-website/) |
| `nirvq-system` | Private | The Phase 1 reference implementation — combiner, NVQ4 envelope, key service, Passport, beacon, immune system, governance, ABSOLUTE, and the full proposal |

## Measured state

The reference implementation is tested, not asserted:

- **9 failed, 2,265 passed, 1 skipped, 26 xfailed** — full suite, final fix-round Run 9 (2,793.82 s; **NOT green**). All 9 failures are attributed: 6 by-design CI tests (B2/B8/B9 — the CI draft deliberately omits them), 2 SBOM stale pins (the closure legitimately grew 9 → 11 for the ruled B-1 Argon2id keyfile), and 1 known ABS-09 canary-ship flake. 0 product regressions vs Run 8 (30 failed / 2,092 passed), with an end-to-end demo at **15/15** and an independent Node.js KAT verifier at **40/40**
- **10,495 B** measured per-envelope birth overhead
- **77 verified findings** from an internal red-team audit (of 117 reported; 0 Critical, 20 High, 39 Medium, 58 Low) — all 20 Highs fixed and verified by reproduction before and after; no red-team High re-appears in Run 9
- **Coverage 90.77% line (13,015/14,339) / 85.99% branch (4,571/5,316)** — the M-1 limb (≥90% / ≥80%) **PASSES**, the third measured pass in a row (margin over the 90% line floor is now 0.77 points)

## Honest status

This is a **Phase 1 reference implementation — not a production system.** No review gate is claimed passed (no G-1, no G-COMB, no M-LC-1). The combiner's AND-survival is *specified and gated*, not demonstrated, and the anchor-alone extractor assumption (A-EXT) is unendorsed. The ACSP gate does **not** pass — a silent anchor compromise is not yet detected. The independent review the proposal specifies has not run yet.

We publish the numbers, the failures, and the open items alongside the results, because a sealing system that hides its defect history cannot be trusted with fifty-year archives.

## The proposal

The full proposal — architecture, combiner specification, envelope format, threat model, evidence rules, roadmap, and budget — is published with the reference implementation. Author: **Lila Ram Kandel**.

## Contact & licensing

- Founder: **Lila Ram Kandel** — [web3.kaveyjoe@gmail.com](mailto:web3.kaveyjoe@gmail.com) · [X @kaveyjoe](https://x.com/kaveyjoe)
- NIRVQ and its contents are under a **proprietary commercial license**. Commercial use, resale, or white-labelling requires a written commercial license from the founder.
