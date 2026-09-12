# Celeritas

**Celeritas** is a symbolic-music engine for .NET — chord, key, mode, progression and modulation analysis, harmonization, voice leading, orchestration, ornamentation, figured bass, MIDI and MusicXML — with Python bindings.

This wiki is a signpost. The documentation is generated from the sources on every push to `main` and lives in one place, so that it cannot drift from the library:

## 📖 Documentation site — [sheinv78.github.io/Celeritas](https://sheinv78.github.io/Celeritas/)

| I want to… | Go to |
|---|---|
| Install the package and run a first analysis | [Getting started](https://sheinv78.github.io/Celeritas/guide/getting-started.html) |
| See what the library does, in ten minutes | [10-minute tour](https://sheinv78.github.io/Celeritas/guide/tour.html) |
| Understand the time model, `NoteBuffer`, SIMD dispatch, enharmonic spelling | [Concepts](https://sheinv78.github.io/Celeritas/concepts/time-model.html) |
| Know why a confident key detection reads `0.2`, not `0.9` | [Reading confidence values](https://sheinv78.github.io/Celeritas/concepts/confidence.html) |
| Copy a recipe for a task | [Cookbook](https://sheinv78.github.io/Celeritas/COOKBOOK.html) |
| Look up a type or member | [API reference](https://sheinv78.github.io/Celeritas/api/) |
| Move code from 0.9.x to 0.10 | [Upgrading to 0.10](https://sheinv78.github.io/Celeritas/guide/upgrading-to-0.10.html) |
| Read or write MusicXML | [MusicXML guide](https://sheinv78.github.io/Celeritas/guide/musicxml.html) |
| Use the engine from Python | [Python quickstart](https://sheinv78.github.io/Celeritas/guide/python.html) · [bindings README](https://github.com/sheinv78/Celeritas/blob/main/bindings/python/README.md) |

## In the repository

- [README](https://github.com/sheinv78/Celeritas#readme) — what Celeritas is and is not, features, performance, quick start
- [Examples](https://github.com/sheinv78/Celeritas/tree/main/examples) — twelve runnable programs; CI runs each and checks it prints what it documents
- [CHANGELOG](https://github.com/sheinv78/Celeritas/blob/main/CHANGELOG.md) — every behaviour change, release by release
- [Architecture decision records](https://github.com/sheinv78/Celeritas/tree/main/docs/adr)
- [Contributing](https://github.com/sheinv78/Celeritas#-contributing) · [Roadmap](https://github.com/sheinv78/Celeritas/blob/main/ROADMAP.md) · [License (BSL 1.1)](https://github.com/sheinv78/Celeritas/blob/main/LICENSE.md)
- [Issues](https://github.com/sheinv78/Celeritas/issues) — bugs and feature requests

## Why the documentation is not here

Wiki pages are edited by hand and checked by nothing. The pages on the site are built from the XML documentation and the Markdown in [`docs/`](https://github.com/sheinv78/Celeritas/tree/main/docs); CI compiles every C# block in them against the library and runs every example against its documented output, so a page that describes a version of the library that no longer exists fails the build instead of misleading a reader.
