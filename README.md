<p align="center">
  <img src="assets/amber_architecture.svg" width="100%" alt="Amber — Deterministic Time-Travel Replay Engine">
</p>

<h1 align="center">Amber (<code>v0.1.0</code>)</h1>

<p align="center">
  <strong>Deterministic Time-Travel Replay &amp; What-If Debugger Engine over BLAKE2b-256 hash-chained blocks in pure <a href="https://github.com/yantna/yant">Yant</a> (<code>v2.9</code>).</strong>
</p>

## Pure Yant Architecture

| Module | Role &amp; Compiler Guarantee |
| :--- | :--- |
| [`src/fossil.yant`](src/fossil.yant) | Pure `uses []` — `AmberBlock` BLAKE2b-256 chain with constant-time `ct_eq` verification, single-use `linear struct ReplayTicket`, and SMT-provable `clamp_conf_bps` |
| [`src/replay.yant`](src/replay.yant) | Pure `uses []` — `trait ReplayPolicy` + bounded `replay_with_policy[P: ReplayPolicy]` (`StrictPolicy`, `RelaxedPolicy`), capturing threshold closure `make_threshold_policy`, and Before/After diffing |
| [`src/timeline_svg.yant`](src/timeline_svg.yant) | Pure `uses []` — HTML5 + inline SVG Before/After Time-Travel Diff Dashboard |
| [`src/main.yant`](src/main.yant) | Records 5-tick timeline, verifies every hash link, replays alternate policies, writes `./memory/amber_replay.html`, and asserts `rc_live() == 0` |

## Quick Start

```sh
yant check src/main.yant
yant test src/fossil.yant
yant test src/replay.yant
yant run --manifest yant.toml src/main.yant
yant prove --emit-smt2 src/fossil.yant
```
