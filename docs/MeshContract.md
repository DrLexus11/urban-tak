# The seam with the mesh

This repository has **no Reticulum dependency** and must not acquire one. It
still has to interoperate with the mesh for one requirement today and one
direction tomorrow. This file records who owns what, so neither side waits on
the other and neither side invents the other's half.

Sibling repository: `~/projects/microReticulum_Firmware`. Its
`docs/TAKDeliveryPlan.md` is the programme schedule.

---

## Division of ownership

| | urban-tak owns | The mesh repo owns |
| --- | --- | --- |
| Blocked road edges | The model, the routing response, the reporting UI | The wire format, replication, delivery |
| Building status | Footprints, identity, the query and report UI | The query transport and the NomadNet surface |
| Everything else here | All of it | Nothing |

The rule: **this repo decides what a thing means; the mesh repo decides how it
travels.** Neither owns both halves of anything.

---

## Blocked edges — needed for PR D over there

Requirement 3 in `Requirements.md`. A responder reports a street impassable, and
every node on the mesh must learn it.

**This is scheduled now, not later.** The wire format for a blocked edge is part
of the mesh repo's PR D, alongside the drawing codec and fragmentation — because
designing it with the other codecs is much cheaper than bolting it on
afterwards. That means **this repo owes a model definition before that PR is
written**, not after.

What the mesh side needs from us, and what it is waiting on:

- **How an edge is identified**, stably, across devices that may hold different
  builds of the road graph. This is the hard part and it is ours. An OSM way id
  plus an offset is one candidate; a geometry hash is another; a pair of
  coordinates with a tolerance is a third. The choice has to survive a graph
  rebuild from a newer extract, because otherwise every blockage report expires
  silently the day the data is refreshed.
- **Degree of blockage** — at minimum impassable, foot-only, and slow. Agree
  the set before it is encoded; adding a value later costs a protocol version.
- **Provenance and lifetime** — who reported it, when, and when it stops being
  trusted. Rubble gets cleared, and a stale blockage sends teams the long way
  round for days.

Airtime matters to the encoding: the mesh carries 383 bytes per packet, and a
blockage report should be tens of bytes, not hundreds. Prefer fixed-width
identifiers over strings. If an edge identifier cannot be made compact, say so
early — that is a design input for the other side, not a detail.

**Write the model into this file when it is settled**, and tell the mesh repo.
It is the interface; it should not live in one team's head.

---

## Building status — the direction

Requirement 4. Not scheduled yet; recorded so the model is not designed into a
corner.

The shape decision, taken early because it constrains the API before it exists:

- **Pull** for the single building an operator tapped. Cheap over the mesh —
  roughly 40 bytes out and 60 back, about a second round trip at four hops.
- **Push** a delta for the neighbourhood a team is working in. "Status for every
  building on this block" as N round trips is the wrong shape and will not
  survive contact with a loaded channel.

Transport is a NomadNet query surface on the mesh side. What this repo owes is
the same thing as for edges: a stable building identity that two responders
tapping the same building agree on, and that survives a data refresh.

---

## What the mesh gives us for free

Worth knowing so it is not rebuilt here:

- **Position, markers, chat and presence** already cross the mesh as typed
  codecs and arrive in ATAK as ordinary CoT. This plugin does not need to touch
  any of it.
- **Peers are identified by a Reticulum-rooted UID**, not a device identifier.
  If this plugin ever attributes a report to a person, use the UID ATAK already
  has.
- ATAK's own chat, contacts and teams stay in place. Replacing them was
  considered and rejected — iTAK and WinTAK operators cannot load Android
  plugins and would lose the feature outright.

---

## What we must not assume

- **That every operator can run this plugin.** iTAK and WinTAK cannot. A
  capability available only through this plugin is unavailable to part of the
  team; that is sometimes acceptable and must always be a decision rather than
  an oversight.
- **That the mesh is up.** Every feature here is offline-first. Mesh
  replication makes a blockage report useful to *others*; it must still be
  useful to the reporter with no radio at all.
