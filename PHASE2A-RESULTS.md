# Gnome Tavern — Phase 2a results (deploy + repo)

Run 2026-11-27, after Aldiyawan approved the full phase 2
("Gas fase 2 Gnome Tavern sampai submit"). This file covers deploy + repo;
the demo video and the DoraHacks submission are separate phase-2 steps.

## Network

- Gno.land **Onyx testnet** (Test17), chain ID `onyx-1`
- RPC: `https://rpc.onyx.testnets.gno.land:443`
- Realm path: `gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard`
- gnoweb URL: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard

## Wallets (testnet only)

Keybase: `tools/keybase/` (gnokey `-home`). Mnemonics are stored ONLY in
`tools/WALLET-BACKUP.txt` (mode 600, excluded from git) — never in this file.

| Key | Role | Address |
|---|---|---|
| `tavern` | deployer / quest poster | `g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5` |
| `adventurer` | demo counterparty | `g1rvu4mjutxcumkrwpld30t35xmhh47rtcqwmscj` |

The `tavern` address is also the GNOT prize-payout address for the
DoraHacks form (RESEARCH.md §8).

## Funding

The web faucet (`faucet.onyx.testnets.gno.land`, JSON-RPC `drip`) requires a
reCAPTCHA token, so it cannot be driven from this sandbox. Funding was done
through the **official agent faucet** for Onyx instead
(`POST https://faucet-agent.onyx.testnets.gno.land/fund`), 50 GNOT each:

| Address | Amount | Drip tx hash |
|---|---|---|
| tavern | 50,000,000 ugnot | `f66fcc8f4d116b4c32455608845854e3ff8a121fa80be2f43a3827f331df7d4e` |
| adventurer | 50,000,000 ugnot | `99c3877e537e1ee5ac80f018a285a2f12faefb15ab310fc29c031c045591b404` |

Balances verified on chain via `gnokey query bank/balances/...`:
both accounts showed `"50000000ugnot"`.

### Sandbox RPC relay (why gnokey points at 127.0.0.1:26657)

`gnokey` ignores `HTTP(S)_PROXY` env vars, and its direct TLS connections to
the Onyx RPC are intercepted in this sandbox ("tls: first record does not
look like a TLS handshake" — the same quirk documented in TEST-RESULTS.md).
All `gnokey` chain traffic therefore goes through a small local relay,
`tools/rpc-relay.py`, which listens on `http://127.0.0.1:26657` and forwards
to the real RPC over HTTPS via the sandbox egress proxy. Start it with:

```sh
python3 tools/rpc-relay.py   # RELAY_UPSTREAM defaults to the Onyx RPC
```

and use `-remote http://127.0.0.1:26657` on gnokey commands.

## Namespace switch + retest

- `questboard/gnomod.toml`: module →
  `gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard`
- `questboard/render.gno`: `RealmPath` const and the in-page `/r/...` links →
  the same address-based path; filetest imports updated to match.
- Re-ran `gno test .`: local package verdict **`ok .`** (all 16 tests pass,
  0 test errors). The single "build error" line is the known non-defect from
  TEST-RESULTS.md (the tool trying to fetch the not-yet-deployed remote copy
  of the module from mainnet RPC).

## Deploy

First attempt with the RESEARCH.md §8 gas values (wanted 10,000,000) failed
in simulation: the realm needs **40,912,806 gas**. Retried with
`-gas-wanted 45000000 -gas-fee 100000ugnot -max-deposit 2000000ugnot`:

- **Deploy tx hash: `VOErgPztlvTd5M2ltWv6YsWyRuf6UlIH5ZvcEwDB31k=`**
- Height: **1439555**, result `success: true`, gas used 40,912,806
- PKGPATH: `gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard`

### Enablement (GPAS) — the one external wait

Onyx runs the mainnet-line two-phase deploy: `MsgAddPackage` **parks** the
package (`code_submission_policy = "inert"`) and it only goes live when an
approver sends `MsgEnablePackage` after the GPAS checks pass.

- GPAS verdict for this package: **passed** at 2026-11-27T01:23:27Z
  (https://gpas.latest.testnets.gno.land/?path=gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard)
- Until the enable lands, `vm/qrender` answers "package not found" and
  gnoweb returns 404 — expected behaviour for a parked package, not a
  deploy failure. Other packages passed in the same window
  (`.../bench` 01:14Z, `.../verification` 00:20Z) were still parked at last
  check, so the approver is batching/lagging, not singling this package out.

- **BLOCKER found 2026-12-05 14:45 WIB (watch cron): GPAS verdict
  2026-12-04T11:33:12Z — "not enough gnot for storage: it cannot be
  enabled as submitted: the chain needs 2565800ugnot to store its 25658
  bytes, and its creator declared a max_deposit of 2000000ugnot,
  565800ugnot short."** The deploy's `-max-deposit 2000000ugnot` is
  below the storage cost, so this package can **never** enable as
  submitted — this is no longer approver lag. Fix: redeploy with
  max-deposit ≥ 2,565,800 ugnot (redeploy decision/path not yet made).
  gnoweb still 404 and `vm/qrender` errors as of this check, confirming
  the realm is not live.

## Live lifecycle demo (PostQuest → AcceptQuest → CompleteQuest)

**BLOCKED on package enablement (external approver) — not on anything in
this project.** Evidence: GPAS verdict "passed" at 2026-11-27T01:23:27Z;
`vm/qrender` polled every minute from 01:27Z to 01:44Z (18 checks) plus a
final check at 01:44:47Z — still "package not found", gnoweb still 404.
Packages passed earlier the same morning (`.../verification` 00:20Z,
`.../bench` 01:14Z) were still parked too, so the Onyx approver is simply
batching slowly today; yesterday's comparable realm (`r/g1q5ra.../tavernboard`,
passed 2026-11-26T17:36Z) is live now, so enablement does land.

Balances at the time of writing (post-deploy):

| Account | Balance |
|---|---|
| tavern | 49,900,000 ugnot (50,000,000 − 100,000 deploy gas fee) |
| adventurer | 50,000,000 ugnot |

Ready-to-run commands for the moment the realm enables (relay must be up,
see above; deadline = now + 1 day in unix seconds):

```sh
export PATH="$HOME/workspace/gnome-tavern/tools/bin:$PATH"
KB=$HOME/workspace/gnome-tavern/tools/keybase
ADDR=g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5
PKG="gno.land/r/$ADDR/questboard"
REMOTE=http://127.0.0.1:26657

# 1. tavern posts quest #1 with a 5 GNOT escrowed reward
printf 'questboard-tavern\n' | gnokey maketx call -home "$KB" -insecure-password-stdin \
  -pkgpath "$PKG" -func PostQuest \
  -args "Slay the spam goblins" -args "Clear the tavern cellar of spam goblins." \
  -args 5000000 -args <deadline-unix> -send 5000000ugnot \
  -gas-fee 2000ugnot -gas-wanted 2000000 -chainid onyx-1 -remote $REMOTE tavern

# 2. adventurer accepts quest #1
printf 'questboard-tavern\n' | gnokey maketx call -home "$KB" -insecure-password-stdin \
  -pkgpath "$PKG" -func AcceptQuest -args 1 \
  -gas-fee 2000ugnot -gas-wanted 2000000 -chainid onyx-1 -remote $REMOTE adventurer

# 3. tavern completes quest #1 — escrow pays the adventurer 5,000,000 ugnot
printf 'questboard-tavern\n' | gnokey maketx call -home "$KB" -insecure-password-stdin \
  -pkgpath "$PKG" -func CompleteQuest -args 1 \
  -gas-fee 2000ugnot -gas-wanted 2000000 -chainid onyx-1 -remote $REMOTE tavern

# verify: gnokey query bank/balances/<addr> -remote $REMOTE  (both accounts)
# and the board render: gnokey query vm/qrender -data "$PKG:" -remote $REMOTE
```

## GitHub repo

- **https://github.com/aldy007x/tavern-quest-board** (PUBLIC)
- Contents: `questboard/` (realm code, tests, filetests, gnomod.toml),
  `README.md`, `RESEARCH.md`, `TEST-RESULTS.md`, `LICENSE`, `.gitignore`.
- `tools/` is git-ignored: no toolchain binaries, no keybase, and
  **no wallet backup** in the repo.

## 2026-12-07 10:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via GET /abci_query (hex-encoded data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404 "Page not found".
- GPAS verdict UNCHANGED (last verified 2026-12-07 08:15 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z) — chain needs 2,565,800 ugnot to store 25,658 bytes; creator declared max_deposit 2,000,000 ugnot, 565,800 ugnot short. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot is still the only fix (no redeploy attempted — needs a decision). Deadline is 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 11:15 WIB — enablement check (cron gnome-tavern-enablement-watch)

- vm/qrender via GET /abci_query (hex-encoded data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45 WIB check 30 min earlier.
- GPAS blocker unchanged: "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 11:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45 and 11:15 WIB checks.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working. (An earlier hex-encoded attempt this run hit the known intermittent chain-wide qrender panic at vm/handler.go:145; re-check with the standard base64 format gave the clean package-not-found verdict.)
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> 302 -> onyx.testnets.gno.land -> HTTP 404.
- GPAS blocker unchanged (last verified 2026-12-07 08:15 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 12:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15 and 11:45 WIB checks.
- GPAS blocker unchanged (last verified 2026-12-07 08:15 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 12:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45 and 12:15 WIB checks.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last verified 2026-12-07 08:15 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 13:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45 and 13:15 WIB checks.
- GPAS blocker unchanged (last verified 2026-12-07 08:15 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 14:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45 and 13:45 WIB checks.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> 302 -> onyx.testnets.gno.land -> HTTP 404.
- GPAS blocker unchanged (last verified 2026-12-07 08:15 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 14:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender: 5 attempts (base64 data) all hit the known intermittent chain-wide qrender panic at vm/handler.go:145 — control probe gno.land/r/gnoland/blog panicked identically, so this is RPC-side, not questboard-specific. No clean verdict from qrender this run (earlier runs got clean 'package not found').
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404. Realm still NOT live.
- GPAS verdict RE-VERIFIED this run (fresh fetch): UNCHANGED — "not enough gnot for storage" (2026-12-04T11:33:12Z); chain needs 2,565,800 ugnot, max_deposit 2,000,000 ugnot, 565,800 ugnot short. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- NEW GPAS detail: page now states enablement is AUTOMATIC ("Packages that pass the checks are enabled automatically", last pass 2026-12-07T07:46:01Z) — no human approver batching; the storage shortfall is the sole blocker.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 15:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (hex-encoded data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45, 13:45, 14:15 and 14:45 WIB checks.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 15:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (hex-encoded data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45, 13:45, 14:15, 14:45 and 15:15 WIB checks. (First attempt this run used xxd, which is not installed in the sandbox, so it sent empty data and hit the expected '<pkgpath>:<path> syntax' error; the clean hex-encoded re-check gave the definitive verdict.)
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 16:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45, 13:45, 14:15, 14:45, 15:15 and 15:45 WIB checks.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 16:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (both hex and base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45, 13:45, 14:15, 14:45, 15:15, 15:45 and 16:15 WIB checks.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 17:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (hex-encoded data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45, 13:45, 14:15, 14:45, 15:15, 15:45, 16:15 and 16:45 WIB checks.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 17:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45, 13:45, 14:15, 14:45, 15:15, 15:45, 16:15, 16:45 and 17:15 WIB checks.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 18:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender: 4 attempts (base64 + hex data) all hit the known intermittent chain-wide qrender panic at vm/handler.go:145 — control probe gno.land/r/gnoland/blog panicked identically, so this is RPC-side, not questboard-specific. No clean verdict from qrender this run (earlier runs got clean 'package not found').
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404. Realm still NOT live.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45, 13:45, 14:15, 14:45, 15:15, 15:45, 16:15, 16:45, 17:15 and 17:45 WIB checks.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 19:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender: 5 attempts (base64 data) all hit the known intermittent chain-wide qrender panic at vm/handler.go:145 — control probe gno.land/r/gnoland/blog panicked identically, so this is RPC-side, not questboard-specific. No clean verdict from qrender this run (earlier runs got clean 'package not found'). (A hex-encoded attempt errored 'illegal base64 data at input byte 124' — the endpoint expects base64; hex is not a valid input format here.)
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404. Realm still NOT live.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 19:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45, 13:45, 14:15, 14:45, 15:15, 15:45, 16:15, 16:45, 17:15, 17:45, 18:45 and 19:15 WIB checks. (A repeat of the same query seconds later hit a transient 'Remote end closed connection without response'; the first attempt gave the clean verdict.)
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 20:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45, 13:45, 14:15, 14:45, 15:15, 15:45, 16:15, 16:45, 17:15, 17:45, 18:45, 19:15 and 19:45 WIB checks.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> 302 -> onyx.testnets.gno.land -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 20:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45, 13:45, 14:15, 14:45, 15:15, 15:45, 16:15, 16:45, 17:15, 17:45, 18:45, 19:15, 19:45 and 20:15 WIB checks.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 21:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45, 13:45, 14:15, 14:45, 15:15, 15:45, 16:15, 16:45, 17:15, 17:45, 18:45, 19:15, 19:45, 20:15 and 20:45 WIB checks.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 21:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45, 13:45, 14:15, 14:45, 15:15, 15:45, 16:15, 16:45, 17:15, 17:45, 18:45, 19:15, 19:45, 20:15, 20:45 and 21:15 WIB checks.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> 302 -> onyx.testnets.gno.land -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 22:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45, 13:45, 14:15, 14:45, 15:15, 15:45, 16:15, 16:45, 17:15, 17:45, 18:45, 19:15, 19:45, 20:15, 20:45, 21:15 and 21:45 WIB checks.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 22:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45, 13:45, 14:15, 14:45, 15:15, 15:45, 16:15, 16:45, 17:15, 17:45, 18:45, 19:15, 19:45, 20:15, 20:45, 21:15, 21:45 and 22:15 WIB checks.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 23:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45, 13:45, 14:15, 14:45, 15:15, 15:45, 16:15, 16:45, 17:15, 17:45, 18:45, 19:15, 19:45, 20:15, 20:45, 21:15, 21:45, 22:15 and 22:45 WIB checks.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-07 23:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45, 11:15, 11:45, 12:15, 12:45, 13:45, 14:15, 14:45, 15:15, 15:45, 16:15, 16:45, 17:15, 17:45, 18:45, 19:15, 19:45, 20:15, 20:45, 21:15, 21:45, 22:15, 22:45 and 23:15 WIB checks.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 00:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> 302 -> onyx.testnets.gno.land -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 00:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15 WIB check on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> 302 -> onyx.testnets.gno.land -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 01:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15 and 00:45 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 01:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15, 00:45 and 01:15 WIB checks on 2026-12-08.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 02:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15, 00:45, 01:15 and 01:45 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 02:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15, 00:45, 01:15, 01:45 and 02:15 WIB checks on 2026-12-08.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 03:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15, 00:45, 01:15, 01:45, 02:15 and 02:45 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 03:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15, 00:45, 01:15, 01:45, 02:15, 02:45 and 03:15 WIB checks on 2026-12-08. (An initial python urllib attempt returned empty values, then a transient 'Remote end closed connection without response'; the curl re-check gave the clean verdict.)
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> 302 -> onyx.testnets.gno.land -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 04:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15, 00:45, 01:15, 01:45, 02:15, 02:45, 03:15 and 03:45 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).



## 2026-12-08 04:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15, 00:45, 01:15, 01:45, 02:15, 02:45, 03:15, 03:45 and 04:15 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> 302 -> onyx.testnets.gno.land -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 05:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15, 00:45, 01:15, 01:45, 02:15, 02:45, 03:15, 03:45, 04:15 and 04:45 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 05:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15, 00:45, 01:15, 01:45, 02:15, 02:45, 03:15, 03:45, 04:15, 04:45 and 05:15 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> 302 -> onyx.testnets.gno.land -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 06:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15, 00:45, 01:15, 01:45, 02:15, 02:45, 03:15, 03:45, 04:15, 04:45, 05:15 and 05:45 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 06:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15, 00:45, 01:15, 01:45, 02:15, 02:45, 03:15, 03:45, 04:15, 04:45, 05:15, 05:45 and 06:15 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS verdict RE-VERIFIED this run (fresh fetch): UNCHANGED — "not enough gnot for storage" (2026-12-04T11:33:12Z); chain needs 2,565,800 ugnot, max_deposit 2,000,000 ugnot, 565,800 ugnot short. Enablement is automatic (last pass 2026-12-07T23:46:01Z) — the storage shortfall is the sole blocker. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 07:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15, 00:45, 01:15, 01:45, 02:15, 02:45, 03:15, 03:45, 04:15, 04:45, 05:15, 05:45 and 06:15 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 302 (redirect; prior runs confirmed the target returns 404).
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 07:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15, 00:45, 01:15, 01:45, 02:15, 02:45, 03:15, 03:45, 04:15, 04:45, 05:15, 05:45, 06:15, 06:45 and 07:15 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-08 06:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Enablement is automatic (last pass 2026-12-07T23:46:01Z) — the storage shortfall is the sole blocker. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 08:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15, 00:45, 01:15, 01:45, 02:15, 02:45, 03:15, 03:45, 04:15, 04:45, 05:15, 05:45 and 06:15 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 08:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15–06:15 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 09:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl: NO VERDICT this run — RPC unreachable from sandbox: 3 attempts to https://rpc.onyx.testnets.gno.land:443/abci_query all timed out after 25s (curl 28), and the control probe also returned empty. Transport failure, not a package verdict; do not read it as enablement either way.
- gnoweb cross-check via browser fetch: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404 "Page not found". Realm still NOT live — consistent with all prior checks (10:45–23:45 WIB on 2026-12-07 and 00:15–08:45 WIB on 2026-12-08).
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 09:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15–09:15 WIB checks on 2026-12-08. (The 09:15 WIB run had no RPC verdict due to a transport timeout; this run got a clean verdict.)
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working. (Note: render data sits in ResponseBase.Data, not Value.)
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> 302 -> onyx.testnets.gno.land -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-08 07:45 WIB; enablement automatic, last pass 2026-12-07T23:46:01Z): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 10:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15–09:45 WIB checks on 2026-12-08. (An initial python urllib attempt returned empty values — known sandbox quirk; the curl re-check gave the clean verdict.)
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working. (Render data sits in ResponseBase.Data, not Value.)
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-08 07:45 WIB; enablement automatic, last pass 2026-12-07T23:46:01Z): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 10:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15–06:15 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> 302 -> onyx.testnets.gno.land -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 11:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15–06:15 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> 302 -> onyx.testnets.gno.land -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 11:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15, 00:45, 01:15, 01:45, 02:15, 02:45, 03:15, 03:45, 04:15, 04:45, 05:15, 05:45 and 06:15 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> 302 -> onyx.testnets.gno.land -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 12:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15–06:15 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> 302 -> onyx.testnets.gno.land -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-07 14:45 WIB): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 12:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15–06:15 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker RE-VERIFIED this run (fresh fetch, followed 302 to gpas.onyx.testnets.gno.land): UNCHANGED — "not enough gnot for storage" (2026-12-04T11:33:12Z); latest pass 2026-12-08T05:45:01Z; chain needs 2,565,800 ugnot, max_deposit 2,000,000 ugnot, 565,800 ugnot short. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 13:15 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15–12:45 WIB checks on 2026-12-08. (A first attempt with a stray "0x" prefix on the base64 data errored 'illegal base64 data at input byte 84' — input-format mistake, not a chain verdict; the clean re-check gave the definitive verdict.)
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-08 12:45 WIB; enablement automatic, last pass 2026-12-08T05:45:01Z): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## 2026-12-08 13:45 WIB — enablement check (cron gnome-tavern-enablement-watch)
- vm/qrender via direct curl GET abci_query (base64 data): vm.InvalidPkgPathError — 'package not found: gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard'. Realm still NOT enabled — unchanged from the 10:45–23:45 WIB checks on 2026-12-07 and the 00:15–13:15 WIB checks on 2026-12-08.
- Control probe gno.land/r/gnoland/blog renders ("# Gno.land's blog / No posts.") — query format valid, RPC live, qrender working.
- gnoweb cross-check: https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard -> 302 -> onyx.testnets.gno.land -> HTTP 404.
- GPAS blocker unchanged (last re-verified 2026-12-08 12:45 WIB; enablement automatic, last pass 2026-12-08T05:45:01Z): "not enough gnot for storage" (2026-12-04T11:33:12Z); max_deposit 2,000,000 ugnot is 565,800 ugnot short of the 2,565,800 ugnot storage cost. Package can NEVER enable as submitted; redeploy with max_deposit >= 2,565,800 ugnot remains the only fix (no redeploy attempted — needs a decision). Deadline 18 Dec 2026 08:00 WIB.
- No lifecycle demo run, no user report per task body step 1. Cron NOT removed (body directs removal only on success).

## REDEPLOY with corrected max_deposit — 2026-12-08 (DONE, realm LIVE)

Approved by Aldiyawan 2026-12-08 14:07 WIB ("Jalan kan aja semua nya",
covering the outstanding redeploy item). Executed same day ~14:09–14:15 WIB.

- **Redeploy tx: `JxapMwvhJjn2ePUNIoj1t90oGk60P6Jma8K58dtChZQ=`**,
  height **1706971**, gas used 41,523,811 (wanted 45,000,000, fee 100,000ugnot).
- Same package path (the chain accepted a re-add over the parked package):
  `gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard`
- **max-deposit declared: 3,000,000ugnot** (cap) — above the 2,565,800ugnot
  storage cost that blocked the first submission (max_deposit 2,000,000ugnot).
- **Enablement: AUTOMATIC and fast.** First clean `vm/qrender` success at
  2026-12-08T07:10:20Z (~1 minute after the redeploy tx). At enablement the
  chain deducted exactly **2,565,800ugnot** (the storage cost) from the
  deployer: balance 49,800,000 -> 47,234,200ugnot.
- gnoweb LIVE (no more 404):
  https://latest.testnets.gno.land/r/g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5/questboard
- GPAS page still showed the cached 2026-12-04 verdict at last fetch
  (07:09Z, pre-enablement crawl); on-chain evidence (qrender + gnoweb +
  exact storage deduction) is definitive. GPAS should refresh on its next pass.
- The enablement-watch cron should find the realm live on its next run and
  remove itself per its own body.

### Live lifecycle demo — COMPLETED 2026-12-08

| Step | Tx hash |
|---|---|
| PostQuest #1 (tavern, 5 GNOT escrow, deadline +1 day) | `ZEYGF1eWGkbrxysxiCGKzjcVIq72qTn7OSXCztVcuik=` |
| AcceptQuest #1 (adventurer) | `BTeShk9yTXu0sXCkfYXxj0kzQSaeyQQ63dDDSMjwMME=` |
| CompleteQuest #1 (tavern -> adventurer paid 5,000,000ugnot) | `0yvmjePgmrSlA3QXQjxs1ZP9+Q7NJghGmK4QfWcFg4M=` |

Note: the lifecycle calls need more gas than the old ready-to-run block
assumed — PostQuest used ~3.51M, AcceptQuest 3,009,049, CompleteQuest
3,359,426. Use gas-wanted 5,000,000 / fee 5,000ugnot for headroom.

Final state after the demo:
- Board render: "Quests posted: 1, Currently open: 0, Locked in escrow: 0 GNOT"
- tavern balance: 42,056,300ugnot; adventurer balance: 54,988,600ugnot
- Realm address (escrow holder): `g1jcg4fpgqyn8dzmj9vywwzekq553wwj7vz83aw4`

### Second lifecycle confirmation — quest #2 (enablement-watch cron, 2026-12-08 14:15 WIB)

The enablement-watch cron's 14:15 WIB run found the realm live and re-ran the
full lifecycle as quest #2 (quest #1 was already COMPLETED by the redeploy
run above, so the recorded demo commands' quest ID 1 no longer applied).
Two simulation-only failures first (recorded gas-wanted 2,000,000 / fee
2,000ugnot is too low — PostQuest needs ~3.40M gas, AcceptQuest ~3.02M;
nothing was broadcast), then all three calls succeeded with gas-wanted
4,000,000 / fee 5,000ugnot:

| Step | Tx hash | Height | Gas used | Cost |
|---|---|---|---|---|
| PostQuest #2 (tavern, 5 GNOT escrow, deadline 1796800607) | `4gYVnQI0lbu1CYSFvmmP3oYm0VzWJ9N1LdchrCvgxLQ=` | 1707090 | 3,399,502 | 140,100ugnot |
| AcceptQuest #2 (adventurer) | `+aCsEXAMJWAfUidwbGkoGttXIuvJlH73K29i6CEuksk=` | 1707094 | 3,019,427 | 12,900ugnot |
| CompleteQuest #2 (tavern -> adventurer paid 5,000,000ugnot) | `GSm1W3JFaNlHx9IgZoUl4MXINuYZgSpRp3C8bw2gaE4=` | 1707097 | 3,368,760 | 5,000ugnot |

Verification after quest #2:
- `GetQuest(2)`: `#2 [COMPLETED] Slay the spam goblins — reward 5 GNOT, poster g13fd5s4h9ap0cggkgxnkqf0wawm9ew8x2kvnlv5, adventurer g1rvu4mjutxcumkrwpld30t35xmhh47rtcqwmscj`
- Board render: "Quests posted: 2, Currently open: 0, Locked in escrow: 0 GNOT"; gnoweb HTTP 200.
- Balances: tavern 42,056,300 -> **36,911,200ugnot** (-5,145,100 = 5,000,000 escrow + 140,100 PostQuest + 5,000 CompleteQuest); adventurer 54,988,600 -> **59,975,700ugnot** (+4,987,100 = +5,000,000 reward - 12,900 AcceptQuest). Realm escrow account balance: 0.
- GPAS re-verified this run: "passed", last pass 2026-12-08T07:17:01Z.
- Lifecycle is repeatable end-to-end on the live realm. Phase 2b (demo video with narration + DoraHacks BUIDL submission) is unblocked. Cron `gnome-tavern-enablement-watch` removed after this run per its body.
