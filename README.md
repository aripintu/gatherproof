# GatherProof — Proof-of-Attendance on Gno.land

**On-chain event check-in for meetups, workshops, and hackathons.**
An organizer creates an event, attendees check in with a code, and the
resulting roster is a public, tamper-evident record rendered straight
from the chain — no server, no database, no sign-up sheet that anyone
can quietly edit afterwards.

Built for the **Gnome Tavern Hackathon** (DoraHacks · Gno.land), Default Track.

## Live demo (Onyx testnet)

- **Live page:** https://onyx.testnets.gno.land/r/g1al2r0t85l5tfzky330fyzsha8xfksk6q5du4dd/attendance
- **Realm path:** `gno.land/r/g1al2r0t85l5tfzky330fyzsha8xfksk6q5du4dd/attendance`
- **Chain:** Onyx testnet (`onyx-1`)

Transactions (all verifiable on-chain):

| Step | Tx hash | Block height |
|---|---|---|
| Deploy (`addpkg`) | `+v+Y/usTD+jbhF+yQEjHFqisz0cvkKyoqH7fk1IoH5c=` | 1516295 |
| `CreateEvent` — "Gnome Tavern Launch Meetup", capacity 50 | `gFr1vlFV0ubedy3Aqx86WdRmBH3UGQmPw8JKDfWGBO4=` | 1516312 |
| `CheckIn` — first attendee checked in | `WTrmnCoNNWmKP8EkKnnVESeVUSZzu5ShPFYns8mZyXw=` | 1516315 |

A public demo event is live on the realm: event **#1 "Gnome Tavern
Launch Meetup"** (capacity 50). Its check-in code is
`tavern-launch-2026-checkin` — public on purpose, so anyone, including
the judges, can try a real check-in and watch the roster update.

## Why this (real-world usefulness)

Every meetup, workshop, community call, and hackathon has the same
problem: "who actually showed up?" is answered by a spreadsheet, a
Google Form, or someone's memory — all editable, all losable.
Attendance matters for POAPs and perks, for grant and community
reporting, for waitlist fairness at capacity-limited venues, and for
proving a community is real. GatherProof makes the attendance record
itself on-chain: created once, appended only by the attendees
themselves, readable by anyone, forever.

## Features

- **Create event** — name, capacity, and a check-in code. The caller
  (taken from the realm context, never from a parameter) becomes the
  organizer.
- **Code commitment** — only `hex(sha256(code))` is stored on-chain;
  the code itself never touches the chain.
- **Check in** — present the code; each address can check in at most
  once per event. Wrong code and duplicate check-ins are rejected.
- **Waitlist** — when an event is full, further check-ins join a
  waitlist instead of failing silently.
- **Close event** — only the organizer can close an event; closed
  events reject all further check-ins.
- **Public roster** — `Render` shows the event list and, per event,
  the organizer, status, counts, the checked-in roster, and the
  waitlist, in deterministic (AVL-tree) order, as clean Markdown for
  gnoweb.
- **No coins, no escrow, no tokens** — the realm never holds or moves
  funds, which removes the entire money-handling risk class by design.

## How it works

One realm, one file (`attendance.gno`):

- **State:** an AVL tree of events keyed by zero-padded ID; each event
  holds two AVL trees (roster, waitlist) keyed by attendee address, so
  all rendered output is deterministically ordered — no Go map
  iteration anywhere user-visible output is produced.
- **Crossing functions** (interrealm v2): `CreateEvent(cur realm, …)`,
  `CheckIn(cur realm, …)`, `CloseEvent(cur realm, …)`. Caller identity
  always comes from `cur.Previous().Address()` — never from an
  `address` function parameter, which anyone could spoof.
- **`Render(path)`:** `""` → event list; `"event/<id>"` → one event's
  roster and waitlist.
- **Only external import:** `gno.land/p/nt/avl/v0`, which already
  exists on-chain — the realm needed no adaptation and no vendored
  dependencies to deploy.
- **Tests** (`attendance_test.gno`) cover creation (+ organizer
  recorded from realm context, code stored hashed only), successful
  check-in, duplicate check-in rejection, duplicate waitlist
  rejection, wrong-code rejection, capacity → waitlist,
  organizer-only close, closed-event rejection, and rendering.
  6 tests, all passing (`gno test`, verified 2026-11-30).

## Run locally

Requires the Gno toolchain **v1.8.0** (`gno`, `gnokey`, `gnodev`).
Note: the v1.8.0 release binaries embed a CI stdlib path, so set
`GNOROOT` to a checkout of the gnolang/gno source at the matching
version — with `GNOROOT` set, the realm and its test-only
dependencies (`gno.land/p/nt/testutils/v0`, `gno.land/p/nt/uassert/v0`)
resolve from the source tree and everything below just works:

```bash
export PATH="$HOME/.gno/bin:$PATH"
export GNOROOT=/path/to/gnolang/gno    # v1.8.0 checkout

gno fmt .
gno lint .
gno test . -v        # use `gno test .` (this package), not `./...`

# local chain + web UI
gnodev .             # gnoweb at http://localhost:8888
```

> **Fallback (offline/sandboxed networks):** if `gno` cannot download
> `gno.land/p/...` packages in your environment, create a
> `gnowork.toml` workspace in a parent directory and vendor the
> official example packages (`nt/avl`, `nt/testutils`, `nt/uassert`,
> `nt/ufmt`, `onbloc/diff`, copied verbatim from the v1.8.0 source
> tree) under `gno.land/p/` there. That is a local-testing workaround
> only — which is why `gnowork.toml` and `gno.land/` are gitignored
> in this repo. A real deployment resolves the same packages on-chain.

## Deploy to Onyx testnet

Already deployed (see "Live demo" above). To redeploy under your own
namespace:

```bash
# 1. Create a dedicated testnet-only key and fund it at
#    https://faucet.gno.land (select the current testnet, Onyx).
#    NEVER deploy from a wallet that holds real assets.
#    Budget a few GNOT: Onyx charges a per-byte storage fee on state
#    writes, on top of gas (our deploy + first event + first check-in
#    cost ~1.65 GNOT total).
gnokey add my-key

# 2. Point gnomod.toml at your own namespace:
#    module = "gno.land/r/<your-g1-address>/attendance"
#    (on a public testnet you can only addpkg under your own address)

# 3. Deploy (chain-id onyx-1). addpkg is gas-hungry — simulation for
#    this realm used ~14.5M gas, and the fee must scale with
#    gas-wanted (10,000 ugnot was rejected as "insufficient fee"
#    for 16M wanted; 20,000 ugnot passed):
gnokey maketx addpkg \
  -pkgpath "gno.land/r/<your-g1-address>/attendance" \
  -pkgdir . \
  -gas-fee 20000ugnot -gas-wanted 16000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  my-key

# 4. Use it (CreateEvent/CheckIn also write storage;
#    5M gas-wanted was enough for both in our run):
gnokey maketx call -pkgpath "gno.land/r/<your-g1-address>/attendance" \
  -func CreateEvent -args "My Meetup" -args 50 -args "<a-long-random-code>" \
  -gas-fee 6000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  my-key

# Live page: https://onyx.testnets.gno.land/r/<your-g1-address>/attendance
```

> **Deployment note (relay trick):** if `gnokey` fails against the
> public RPC with `tls: first record does not look like a TLS
> handshake` while `curl` works, your network likely forces traffic
> through an HTTP proxy that the Go RPC client ignores (this happened
> in our sandbox). The workaround used for the live deployment above:
> a small local plain-HTTP JSON-RPC relay on `127.0.0.1` that forwards
> each request to the real RPC over HTTPS through the environment
> proxy, with normal TLS certificate verification — then point
> gnokey at `-remote http://127.0.0.1:26658`. The relay script is a
> sandbox-specific tool and is not included in this repo; any
> equivalent local forwarder works.

## Security notes & honest limitations

- **Caller identity** is always taken from the realm context
  (`cur.Previous().Address()`), never from a parameter.
- **Code-hash caveat:** the stored SHA-256 hash hides the code from
  casual on-chain readers, but a short or guessable code can be
  brute-forced offline. Use a long, random code. This is a
  commitment, not encryption.
- **Check-in proves** that an address presented the code — it does
  not by itself prove a specific human was physically present. Pair
  it with on-site code distribution (show the code only at the venue)
  for real events.
- **Waitlisted attendees are not auto-promoted** (there is no cancel
  function yet); the waitlist is a public, ordered record the
  organizer can work from.
- **Testnet only** (Onyx). Not audited; do not use for anything of
  value on mainnet.
- **Keys:** the deploying key is a dedicated testnet-only key. It is
  not in this repository — `keybase*`, `*mnemonic*`, and `*.key` are
  gitignored by design, and you should keep yours out too.

## Roadmap

- Cancel check-in + automatic waitlist promotion
- Organizer-managed co-hosts and per-event check-in windows
- Optional POAP-style attendance badge (GRC721) for checked-in
  addresses
- A small web frontend on top of the realm's Render output

## AI disclosure

This project was built with substantial AI assistance (code drafting,
testing, and documentation), as permitted by the hackathon rules. The
code is original work created for this hackathon, is fully understood
and can be explained by the submitting builder, and builds on the
official Gno.land examples and documentation (gnolang/gno, v1.8.0) as
learning references — not copied submissions.

## Tech stack

Gno · Gno.land · Go · Smart Contracts (realms) · AVL trees ·
SHA-256 commitments · gnoweb · Onyx testnet

## License

MIT — see [LICENSE](LICENSE).
