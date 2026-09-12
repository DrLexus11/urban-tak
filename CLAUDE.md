# urban-tak

An ATAK plugin for urban disaster response: road navigation, address lookup,
rubble reporting, and building status. Built for Istanbul earthquake response,
where the theatre is dense urban and a straight-line bearing between buildings
is worthless.

**This repository has no Reticulum dependency and must not acquire one.** That
separation is deliberate and load-bearing — see *Why this repo is separate*
below.

## Read this before planning work

- `docs/Requirements.md` — what this has to do and why, from the field.
- `docs/Roadmap.md` — the order of work and what gates what.
- `docs/RoutingEngineDecision.md` — **open, and it blocks everything.** The one
  decision that cannot be revisited cheaply.
- `docs/MeshContract.md` — the seam with the sibling repo, and who owns what.

Update the roadmap when the order changes. Phasing that lives only in a
conversation gets re-derived a week later, which is what these files exist to
prevent.

## Sibling repositories

- `~/projects/microReticulum_Firmware` — ESP32 mesh firmware and the CoT
  bridge. Owns transport, codecs and getting data to everyone.
- `~/projects/columba` — Android Reticulum/LXMF app.

Both are ours. `docs/TAKDeliveryPlan.md` in the firmware repo is the programme
schedule this repository runs in parallel with.

## Why this repo is separate

Two reasons, and the second is the one that matters.

**Scope.** Navigation, geocoding and building data are a GIS problem. Mesh
transport is a radio problem. Mixing them produces a codebase where a routing
bug and a lost-packet bug look the same in a log.

**It is the cheap place to learn ATAK plugin development.** Nobody on this
project has shipped an ATAK plugin. The Reticulum plugin — scheduled last in
the sibling repo — is where that inexperience is most expensive, because a bug
there reads as "message lost on a mesh" and costs days deciding whether it is
the plugin or the radio. Here a bug is "wrong route": visible instantly,
reproducible at a desk, with no radio involved. Every hour spent learning the
plugin lifecycle here is an hour not spent learning it over a LoRa link.

This repo is also the only workstream not blocked on transport work, and it
carries the longest lead time in the programme — an offline road graph and
building footprints for Istanbul is a data pipeline, and none of it depends on
the mesh.

## Target platform

Taken from real events captured in our lab, not assumed:

- **ATAK-CIV 5.6** on Android (`os="36"`), device SAMSUNG SM-A546E.
- Team members also run **iTAK (iOS)** and **WinTAK**. Neither can load ATAK
  Android plugins. Anything this plugin is the *only* route to is unavailable
  to them — weigh that before making a feature plugin-only.

Verify the plugin API version against the ATAK-CIV SDK before writing code:
ATAK plugins are compiled against a specific plugin API and refuse to load on a
mismatch. Pin the SDK version in the build and record it here.

## Public repository

This is public and intended to be useful to anyone doing urban disaster
response. Consequences:

- No fleet secrets, node hashes, callsigns, IFAC passphrases, real coordinates
  from exercises, or team member details — not in code, tests, fixtures,
  commit messages or issue text.
- Test fixtures use sanitised data. When sanitising, **keep the entropy**:
  replacing identifiers with zeros changes how they compress and has already
  produced a wrong measurement once in the sibling repo.
- Licence is not yet chosen. Settle it before the first external contribution.

## Standing constraints

- Push to `origin` (DrLexus11) only.
- Disaster-first: a responder with a dead battery and no signal is the design
  case. Offline is the default, not a degraded mode.
- Field reality over demo polish. The user has field notes coming; when they
  land they outrank anything inferred here.
