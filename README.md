<p align="center">
  <img src="assets/brand/banner.jpg" width="100%" alt="Amber banner">
</p>

<h1 align="center">Amber (<code>v0.2.0</code>)</h1>

<p align="center">
  <strong>Deterministic Time-Travel Replay &amp; Tamper-Evident Audit/Ledger Engine over BLAKE2b-256 hash chains and ML-DSA-65 signatures in pure <a href="https://github.com/benthica/isurus">Isurus</a>.</strong>
</p>

## Pure Isurus Architecture

<p align="center">
  <img src="assets/amber_architecture.svg" width="100%" alt="Amber — Deterministic Time-Travel Replay &amp; Tamper-Evident Ledger Engine">
</p>

| Module | Role &amp; Compiler Guarantee |
| :--- | :--- |
| [`src/fossil.isr`](src/fossil.isr) | Pure `uses []` — `AmberBlock` BLAKE2b-256 chain with constant-time `ct_eq` verification, single-use `linear struct ReplayTicket`, and SMT-provable `clamp_conf_bps` |
| [`src/replay.isr`](src/replay.isr) | Pure `uses []` — `trait ReplayPolicy` + bounded `replay_with_policy[P: ReplayPolicy]` (`StrictPolicy`, `RelaxedPolicy`), capturing threshold closure `make_threshold_policy`, and Before/After diffing |
| [`src/timeline_svg.isr`](src/timeline_svg.isr) | Pure `uses []` — HTML5 + inline SVG Before/After Time-Travel Diff Dashboard |
| [`src/main.isr`](src/main.isr) | Records 5-tick timeline, verifies every hash link, replays alternate policies, writes `./memory/amber_replay.html`, and asserts `rc_live() == 0` |
| [`src/ledger.isr`](src/ledger.isr) | **v0.2.0** Pure `uses []` — Single-use `linear struct AssetPacket` &amp; `linear struct LedgerVoucher` (`E219_USE_AFTER_MOVE`), SMT-provable checked arithmetic &amp; conservation contracts (`checked_add_amount`, `checked_sub_balance`, `verify_conservation_step`, `check_monotonic_ts`), BLAKE2b-256 chain with `ct_eq`, and pure `crypto_mldsa65_verify` |
| [`src/ledger_svg.isr`](src/ledger_svg.isr) | **v0.2.0** Pure `uses []` — Standalone SVG tamper-evidence proof visualization (Capability Keystone palette: `#134E4A`, `#475569`, `#B45309`, `#F7F8FA`) |
| [`src/ledger_demo.isr`](src/ledger_demo.isr) | **v0.2.0** End-to-end demo: ML-DSA-65 keygen/signing, 4 conservation-checked transfers using `linear AssetPacket` + `linear LedgerVoucher`, full positive verification, negative tamper proofs (+1 amount &amp; timestamp rollback), writes `./memory/amber_ledger_proof.svg`, and asserts `rc_live() == 0` |

## v0.2.0 Tamper-Evident Audit & Ledger Engine

- **Anti-Double-Spend & Single-Use Settlement (`linear struct AssetPacket` / `LedgerVoucher`)**: Each minted asset packet and issued ledger voucher can be consumed exactly once at compile time. Reusing a moved packet or voucher is rejected with `E219_USE_AFTER_MOVE`.
- **SMT-Provable Conservation & Arithmetic Contracts**: `checked_add_amount`, `checked_sub_balance`, and `check_monotonic_ts` carry formal `pre`/`post` bounds verifiable via `isurus prove --emit-smt2 src/ledger.isr`.
- **Post-Quantum Authenticity & Hash Chaining**: Every entry payload (`seq|from|to|amount|timestamp_ms|prev_hash`) is chained with BLAKE2b-256, checked in constant time with `ct_eq`, and signed per-record with **ML-DSA-65** (`crypto_mldsa65_*`).
- **Negative Tamper Proofs**: Mutating a single amount (`150 → 151`) fails both `ct_eq` hash-chain and `ML-DSA-65` signature verification. Rolling back a timestamp (`1766464212000 → 1766464200000`) fails `check_monotonic_ts`, `ct_eq`, and `ML-DSA-65`.

## Quick Start

```sh
# v0.1.0 Time-Travel Replay Engine
isurus check --manifest isurus.toml
isurus test src/fossil.isr
isurus test src/replay.isr
isurus run --manifest isurus.toml src/main.isr
isurus prove --emit-smt2 src/fossil.isr

# v0.2.0 Tamper-Evident Audit & Ledger Engine
isurus check src/ledger.isr
isurus check --manifest isurus.toml src/ledger_demo.isr
isurus audit src/ledger.isr
isurus test src/ledger.isr
isurus prove --emit-smt2 src/ledger.isr
mkdir -p ./memory
isurus run --manifest isurus.toml src/ledger_demo.isr
```
