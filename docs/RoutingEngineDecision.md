# Routing engine — open decision, and it blocks everything

**Status: open. Decide this before writing plugin code.**

This is the one choice in the repository that cannot be revisited cheaply. Every
other decision here can be refactored; this one determines whether requirement 3
is buildable at all.

---

## The axis that decides it

Not speed. Not data size. **Whether the router can change the cost of an edge
at request time.**

Requirement 3 is rubble: a responder reports a street impassable, and every
route computed afterwards must avoid it. If the engine cannot take that at
request time, the plugin draws rubble on the map and routes straight through
it — which is worse than not drawing it, because it looks like it works.

### Why this is an architecture question, not a feature question

Fast offline routers get their speed from **preprocessing**, and the common
technique — contraction hierarchies — precomputes shortcut edges against a
*fixed* edge weighting. Change a weight and the preprocessing is invalid. That
is the whole trade: enormous query speed, bought by baking the costs in
advance.

So "can it block a road" is not a checkbox on a feature list. It decides which
family of algorithm the engine may use, and therefore which engines are even
candidates.

Broadly the families are:

| | Dynamic costs | Query speed | Fit |
| --- | --- | --- | --- |
| Contraction hierarchies, weights baked | No, without re-preprocessing | Fastest | Wrong shape for us |
| Customisable / multi-level, weights updatable by a customisation pass | Yes, but as a batch step | Fast | Viable if the pass is cheap on-device |
| Flexible / on-the-fly costing, no shortcut preprocessing | Yes, per request | Slower | Right shape, and speed must be proven |

**Our routes are short.** A responder is routing across a district, not across a
country. The usual argument for contraction hierarchies — continental routing in
milliseconds — buys us much less than it costs us. That should weigh heavily.

---

## Candidates to evaluate

None of these has been tested here. Treat every claim below as a hypothesis to
verify in the spike, not as a finding.

**BRouter.** Android-native, offline by design, profile-driven with costs
evaluated at routing time, and has a first-class concept of *nogo* areas —
which is, more or less exactly, rubble. Strongest prior fit on the deciding
axis. Verify: profile expressiveness for foot vs vehicle, data preparation
effort, turn instruction quality, licence.

**GraphHopper.** Java, which makes the Android story simpler than a native
build, and supports both contraction hierarchies and a flexible mode with
per-request custom models. Verify: whether flexible mode is fast enough
on a mid-range phone for district-scale routes, and how blocking is expressed.

**Valhalla.** Tiled, designed around per-request costing options, and the tiling
suits loading only the districts a team is working in. Verify: Android build
effort via NDK, on-device memory, and tile size for Istanbul.

**OSRM.** Its speed comes from the preprocessing this requirement fights. Its
customisable variant can absorb updated weights through a customisation pass
rather than full re-preprocessing, which is how traffic updates work — whether
that pass is viable on a phone, in the seconds after a responder reports a
blocked street, is the question. Prior expectation is poor fit; verify rather
than assume.

---

## Evaluation criteria, in weight order

1. **Dynamic blocking at request time.** Mandatory. An engine that fails this
   is eliminated regardless of everything else.
2. **Fully offline on device.** Mandatory. No network call in the routing path,
   ever — the day this matters is the day the internet is down.
3. **Foot and vehicle profiles that genuinely differ.** A responder on foot can
   use stairs, cut through a courtyard and pick through a partially blocked
   street. A vehicle cannot. One profile with a different speed is not enough.
4. **Android viability.** JVM is cheaper than NDK. Weigh build and maintenance
   burden, not just whether it is possible.
5. **Data size and preparation for Istanbul.** Both the on-device footprint and
   the pipeline effort to produce it.
6. **Turn instructions with Turkish street names**, correctly encoded.
7. **Licence.** This repository is public and may need commercial use later.
   Check the engine *and* its data pipeline.

---

## The spike that settles it

Time-boxed, and it should produce a decision rather than a report.

1. Build an Istanbul extract once, and use the same extract for every candidate
   so the comparison is fair.
2. For each candidate, on a real mid-range Android device:
   - route across a district, on foot and by vehicle, and record the time;
   - block an edge on the computed route;
   - re-route and confirm the new route avoids it;
   - record how long the block took to take effect, and whether it required
     any preprocessing step.
3. Record the on-device data size and the memory high-water mark.
4. Write the decision and the numbers into this file, including the candidates
   rejected and why. A future contributor asking "why not OSRM" should find the
   answer here rather than re-running the spike.

**The pass criterion:** blocking an edge changes the next route, on device,
without a rebuild, fast enough that a responder does not notice the delay.

---

## Data pipeline, which starts regardless

Independent of the engine choice, and it has the longest lead time in the
programme, so it starts now:

- An **Istanbul extract** from OSM, cut to the operational area.
- **Road and footpath network** for both profiles.
- **Building footprints**, needed for requirement 4 and useful immediately for
  orientation.
- **Address data** — `addr:*` coverage in Istanbul is uneven; measure the
  coverage early, because requirement 2's feasibility depends on it and that is
  better known now than after the geocoder is written.
- A **reproducible build**: a script that turns a dated OSM extract into the
  on-device artefacts, so the data can be refreshed without archaeology.

Record the extract date with the artefacts. A road graph with no provenance is
a liability in an operation.
