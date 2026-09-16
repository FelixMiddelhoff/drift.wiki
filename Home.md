# Drift wiki

Static lints that catch game-simulation non-determinism — `HashMap`/`HashSet` iteration, unseeded RNG, wall-clock reads, unordered parallelism, pointer-width fields on hashed state, non-associative float arithmetic reachable from simulation code — before they cause a lockstep/rollback-netcode desync.

- [Main repo](https://github.com/FelixMiddelhoff/drift)
- [Docs site](https://felixmiddelhoff.github.io/drift/) — full rule catalog and quickstarts for every binding (Rust, C#/Unity, Unreal, Godot)
- [Rule catalog](https://felixmiddelhoff.github.io/drift/rule-catalog.html)
- **[Unreal walkthrough: adding drift to a project](Unreal-Walkthrough)** — full step-by-step example, this wiki's own copy of the docs-site page
