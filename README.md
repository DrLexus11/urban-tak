# urban-tak

An ATAK plugin for urban disaster response.

ATAK's navigation gives you a straight-line bearing to a destination. In open
terrain that is enough. In a city it points through a block of flats, and a
responder following it walks into a wall, backtracks, and loses time they do not
have.

This plugin is what that turns into when the theatre is a dense city after an
earthquake:

- **Road navigation** — turn-by-turn on the real street and footpath network,
  entirely offline, with foot and vehicle profiles that genuinely differ.
- **Address lookup** — put a phoned-in street address on the map without
  copying coordinates out of a consumer map and pasting them in.
- **Rubble reporting** — mark a street impassable and have every subsequent
  route avoid it, for everyone, not just the reporter.
- **Building status** *(direction)* — tap a building, report what was found,
  query what is known.

Built for Istanbul earthquake response. The requirements come from that; the
software should be useful anywhere the streets are dense and the network is
down.

Built by [Imperium Softworks](https://imperiumsoftworks.com), which builds
communications for the moments when the normal ones fail. A 2016 study put the
chance of an M>7.3 earthquake affecting Istanbul within 30 years at about 47%
when time dependence and stress transfer are included, and 35% on a
time-independent model
([Murru et al., 2016](https://pubs.usgs.gov/publication/70174292)). This plugin
is part of our work to tie search and rescue teams, medical staff and
coordinators together when that happens. See also our
[hardware](https://imperiumsoftworks.com/hardware/) and
[kurumlar için (Turkish)](https://imperiumsoftworks.com/tr/kurumlar).

## Status

**Early.** The repository is being scaffolded. The routing engine is not yet
chosen, and that decision gates the rest — see
[docs/RoutingEngineDecision.md](docs/RoutingEngineDecision.md).

## Design commitments

**Offline is the default, not a degraded mode.** The day this matters most is
the day the internet is down. No feature may require a network call at runtime.

**Rubble is a change to the road graph, not a marker.** A plugin that draws
rubble and routes straight through it is worse than one that draws nothing,
because it looks like it works. This constraint is why the routing engine has to
accept edge costs that change at request time, and it eliminates otherwise
excellent engines.

**Not everyone can run a plugin.** ATAK plugins are Android-only. Teams also
run iTAK on iOS and WinTAK. A capability available only here is unavailable to
part of the team — sometimes acceptable, never accidental.

## Documentation

| | |
| --- | --- |
| [Requirements](docs/Requirements.md) | What this has to do, and why, from the field |
| [Roadmap](docs/Roadmap.md) | Order of work and what gates what |
| [Routing engine decision](docs/RoutingEngineDecision.md) | Open, and it blocks everything |
| [Mesh contract](docs/MeshContract.md) | The seam with the mesh transport, and who owns what |

## Relationship to the mesh

This plugin has **no Reticulum dependency**, deliberately. It is the ATAK-side
domain problem — navigation, geocoding, building data — and it works standalone
on a device with no radio at all.

Two of its features become more useful when a mesh is present: a rubble report
is worth more when every team learns it, and building status is worth more when
it can be queried from elsewhere. The transport for that lives in a separate
project, and the boundary is written down in
[docs/MeshContract.md](docs/MeshContract.md): this repository decides what a
thing means, the transport decides how it travels.

## Building

Not yet. The plugin builds against the ATAK-CIV SDK, which is distributed by
TAK.gov rather than from a public package repository, and the SDK version must
match the ATAK build it will load into. Setup instructions land with the
phase 0 scaffolding.

## Contributing

Issues and pull requests are welcome once the scaffolding settles.

**One rule applies from the start:** nothing operational goes in this
repository. No real coordinates from exercises, no callsigns, no team details,
no credentials or keys — not in code, tests, fixtures, commit messages or issue
text. Test data is synthetic or sanitised.

## Licence

Not yet chosen.
