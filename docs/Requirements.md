# Requirements

What this plugin has to do, and why. Stated from the field rather than from the
software.

The theatre is **Istanbul, earthquake response, dense urban**. That is not
background — it is the reason every requirement below differs from what a
general-purpose TAK deployment would need.

---

## 1. Road navigation

**ATAK's Bloodhound gives a straight-line bearing to a destination.** Between
buildings that is worthless: it points through a block of flats, and a
responder following it walks into a wall, backtracks, and loses time they do not
have. In open terrain a bearing is enough. In a city it is not.

**Required:** turn-by-turn routing on the actual road and footpath network,
entirely offline, for both vehicle and on-foot profiles. The two differ in more
than speed — a responder on foot can cross a park, use stairs and pass through
a courtyard; a vehicle cannot, and after an earthquake a vehicle also cannot use
a road a pedestrian can pick through.

**The constraint that decides the engine:** see requirement 3. Routing must
accept changes to edge costs *at runtime*, not only at preprocessing time. This
is not a performance preference — get it wrong and requirement 3 is unbuildable.
`docs/RoutingEngineDecision.md` carries the analysis.

---

## 2. Address lookup as a marker tool

**A report arrives from outside the mesh naming a street address.** Someone
telephones the command post and says a building is down at a particular address.
Today the only way to put that on the map is for command post staff to look the
address up in a consumer map, copy the coordinates, and paste them into ATAK.

That is slow at exactly the moment speed matters, and it is error-prone in a way
that is silent: a transposed digit puts a rescue team on the wrong street and
nobody discovers it until they arrive.

**Required:** search by address inside ATAK, see candidate matches on the map,
and drop a marker on the chosen one. Offline.

**The hard part is not the search, it is the addresses.** Turkish addressing is
`il / ilçe / mahalle / cadde-sokak / kapı no / daire`, and the neighbourhood
(*mahalle*) carries more weight than in the Anglophone address model most
geocoders are built around. OSM coverage of `addr:*` tags in Istanbul is
uneven; expect to need fuzzy matching, abbreviation handling (`Cd.`, `Sk.`,
`Mah.`), and Turkish-specific normalisation — including the dotted/dotless İ/ı
case-folding trap, where a naive `toLowerCase()` corrupts Turkish text.

A match that is confidently wrong is worse than no match. Show candidates with
their *mahalle* and let a human choose.

---

## 3. Rubble reporting, and navigation that respects it

**After an earthquake, roads are blocked by rubble.** A route that ignores that
is not merely suboptimal — it sends a team down a street they cannot pass, and
they lose the time twice: once going in, once coming back.

**Required:** report a road as impassable, or passable on foot but not by
vehicle, and have every subsequent route avoid it. For everyone, not just the
reporter.

**This is not a marker.** A marker is an annotation on a map; this is a change
to the road graph that the router must consume. Modelling it as a marker
produces a plugin that draws rubble and routes straight through it, which is
worse than not drawing it at all because it looks like it works.

Minimum model: which edge or edges, what degree of blockage (impassable /
foot-only / slow), who reported it, when, and a confidence or expiry — rubble
gets cleared, and a stale blockage sends teams the long way round for days.

**This is the one requirement that spans both repositories.** This repo owns the
model and the routing response; the sibling firmware repo owns replicating it
across the mesh. See `docs/MeshContract.md`.

---

## 4. Building status — the direction, not yet the requirement

Longer term, and the reason the data model matters now.

**Click a building, report its status. Query a building, get its status.**
Eventually against government feed data, where each building has a record.
Statuses of the kind: not yet assessed, assessed safe, damaged, collapsed,
search in progress, search complete, occupants unaccounted for.

For that to work at all, the plugin has to *know the buildings*: footprints,
identity stable enough that two responders reporting "this building" mean the
same one, and an address association so a phoned-in report and a map tap
converge.

**The query shape is a decision worth taking early**, because it constrains the
API before it exists. Over a mesh at 383-byte packets:

- An **individual** building query is cheap — roughly 40 bytes out, 60 back,
  about a second round trip at four hops. Fine for the building a responder
  just tapped.
- **"Every building on this block"** is a different animal, and N round trips
  is the wrong shape. That wants a pushed delta for the area a team is working
  in.

**Pull for the one building an operator tapped; push for the neighbourhood they
are standing in.** Design the API to that split rather than discovering it
under load.

Reticulum-side this is a NomadNet query surface, owned by the sibling repo.

---

## What this plugin must not do

- **Replace ATAK's chat, contacts or teams.** That was considered and rejected
  in the sibling repo's delivery plan: ATAK plugins are Android-only, and the
  fleet has iTAK and WinTAK operators who would lose the feature entirely.
- **Require a network.** Every requirement above is stated offline-first. A
  responder in a collapsed district has no cell service, and the day the plugin
  matters most is the day the internet is down.
- **Take a Reticulum dependency.** See `CLAUDE.md`.

---

## Open questions for the field

The user has field notes coming. These are the questions worth having answers
to; when the notes land they outrank anything inferred here.

1. Vehicle or on-foot — which profile is used more in practice, and at what
   point in an operation does it switch?
2. Who reports rubble: the team that hits it, or the command post relaying it?
   That decides whether reporting has to work one-handed on a phone in the rain.
3. How long is a blockage report trusted before it is re-verified?
4. Is building status reported by the searching team, or only by an assessment
   team with authority to mark a building safe?
5. What does the government building feed actually contain, and in what format?
