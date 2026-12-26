# Hive

A note sequencer on a hexagonal grid: cursors walk across tiles and play their notes, started by a pulse or by incoming notes. It makes
notes, not sound: place it before an instrument.

**This is a modified copy, not the original.** Hive is by André Michelle and comes from
[`ports/hive` in open-webclap](https://github.com/andremichelle/open-webclap/tree/006dc71da24c7498809fed31e55fb9a16c4519d4/ports/hive)
(commit `006dc71`), with the parts of `modules/opendaw-clap` and `modules/opendaw-page` it uses. Hive is CC0-1.0, see [LICENSE](LICENSE);
the modules are MIT, see [modules/LICENSE](modules/LICENSE); the font Rubik is under the OFL.

This copy is built with [circuit-forge](https://github.com/plugin-circuit-external/circuit-forge) as a threaded WCLAP.
What was changed, and what to know: [wclap/NOTES.md](wclap/NOTES.md).

- `plugin/`, `page/`: Hive
- `modules/`: the parts of open-webclap it uses
- `wclap/`: the build
