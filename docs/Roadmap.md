# Roadmap

Order of work and what gates what. **Update this file when the order changes** —
a schedule that lives only in a conversation gets re-derived a week later.

This repository runs **in parallel** with the mesh work in
`~/projects/microReticulum_Firmware`, starting immediately. It is not scheduled
after it. See `CLAUDE.md` for why.

---

## Phase 0 — decide and prove, before writing plugin code

Two things run at once. Neither depends on the other, and everything after
depends on both.

**0a. The routing engine spike.** `docs/RoutingEngineDecision.md` holds the
criteria and the spike definition. The deciding axis is dynamic edge blocking at
request time; an engine that cannot do it eliminates requirement 3 entirely.
Time-box it and write the numbers into that file, including the rejected
candidates and why.

**0b. A plugin that loads.** The smallest possible ATAK plugin: builds against
the ATAK-CIV SDK, installs, appears in the plugin list, opens a pane, draws one
thing on the map. No routing, no data.

This is deliberately trivial and deliberately first. The point is to hit the
plugin lifecycle, the SDK version pinning, the signing requirements and the
install path while the only thing that can be wrong is the scaffolding. Every
problem found here is a problem not found later while also debugging a router.

**Also in phase 0, because of lead time:** start the data pipeline. An Istanbul
extract, a reproducible build script, and an early measurement of `addr:*`
coverage — requirement 2's feasibility rests on that coverage, and it is much
better known now than after the geocoder is written.

**Gate:** an engine chosen with numbers behind it, and a plugin that loads on
the target ATAK build.

---

## Phase 1 — navigation that respects the city

Requirement 1. Turn-by-turn routing on the real network, offline, foot and
vehicle profiles that genuinely differ.

Replacing a straight-line bearing with a route through streets is the whole
value of this phase, and it is independently useful the day it works — before
any rubble or address feature exists.

**Gate:** a responder can route across a district on a phone with no network,
and the route uses streets.

---

## Phase 2 — rubble, and routes that avoid it

Requirement 3, and the first feature that spans both repositories.

Order within the phase matters:

1. **The edge model first.** How a blocked edge is identified stably across
   devices and across a data refresh. This is owed to the mesh repo's PR D —
   see `docs/MeshContract.md` — so it is written down and handed over before
   the encoding is designed on that side, not after.
2. **Local reporting and local routing response.** Report a street impassable;
   the next route avoids it. Entirely on-device, no mesh involved. This must
   work for the reporter with no radio at all.
3. **Replication**, once the mesh side carries it.

Reporting has to work one-handed, on a phone, by someone who is tired. Design
for that, not for the demo.

**Gate:** blocking a street on device changes the next route, and the change
survives an app restart.

---

## Phase 3 — address lookup

Requirement 2. Search by address, see candidates with their *mahalle*, drop a
marker on the chosen one.

Scheduled after rubble deliberately. Rubble is what makes routing correct; an
address search on top of a router that walks teams into blocked streets is
polish on a broken thing. It is also the requirement most at risk from data
coverage, which phase 0 will have measured by now.

Expect the work to be in Turkish address normalisation rather than in search:
abbreviations (`Cd.`, `Sk.`, `Mah.`), the dotted and dotless İ/ı case-folding
trap that corrupts Turkish text under a naive `toLowerCase()`, and the weight
*mahalle* carries relative to street.

A confidently wrong match is worse than no match. Show candidates; let a human
choose.

**Gate:** command post staff can put a phoned-in address on the map without
leaving ATAK.

---

## Phase 4 — buildings

Requirement 4, and the direction rather than a committed scope. Footprints,
stable building identity, tap to report status, query a status.

The pull-for-one, push-for-the-neighbourhood split in `docs/MeshContract.md`
should shape the API before it exists.

Gated on the government feed being understood — one of the open field
questions in `docs/Requirements.md`.

---

## What is deliberately not scheduled

- **Chat, contacts, teams.** Considered and rejected in the mesh repo's
  delivery plan. ATAK plugins are Android-only and the fleet has iTAK and
  WinTAK operators.
- **Anything requiring a network at runtime.**
- **Any Reticulum dependency in this repository.**

---

## Field notes outrank this file

The user has notes coming from real use. Everything above is inferred from the
requirement as stated and from one lab capture. When the field notes land they
take precedence, and this roadmap is re-cut around them rather than defended.
