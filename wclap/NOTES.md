# Hive

WCLAP of [Hive](https://github.com/andremichelle/open-webclap/tree/006dc71da24c7498809fed31e55fb9a16c4519d4/ports/hive) by André Michelle
(CC0-1.0), built from the original's sources with threads. Not an official build.

Build: `scripts/build-port.sh ../hive` in `circuit-forge`.

## Notes

Hive makes notes, no audio, so its notes were compared with those of the author's own bundle, sample by sample: start and stop, jumps, a loop, tempo
changes, all eight patterns, moving parameters, incoming CLAP and MIDI notes. All are the same, and so are the saved states. The author's own 13 tests
pass, too. After every stop, jump and pattern change no note hangs.

## What was changed

- After a reset, a stop of the processing or a deactivation, the next block ends the notes that still sounded. The original only forgets them, so they
  hang in a host that doesn't end them itself.
- What the page and the audio both use is atomic, and an edited tile or a loaded state is checked before the audio can see it. The original is made for
  hosts with one thread.
- A pattern with so many splits that all 64 cursors are in use no longer writes past their list; a cursor that finds no room ends, as
  the original does with new ones.
- The host learns the new values after loading a state.
- The font Rubik is in the bundle. The original loads it from Google with every opening of the editor.

## What to know

- Hive needs a host that sends its notes on to an instrument, and a playing transport.
- When a host stops calling a plugin at once, for a bypass or because it was removed, a plugin can't send note offs any more. Then the host has to end them.
- A jump of a beat or less is taken for the groove of a plugin before it, as in the original. So a loop shorter than one beat plays once and is then
  silent.
- Not tested: in a DAW, in openDAW, and what hosts do with Hive's sounding notes on a bypass or a removal.
- The automatic check hears Hive's notes as sines of the test page.
