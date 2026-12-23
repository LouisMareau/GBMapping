# Building GBMapping

Rust (stable) with the `wasm32-unknown-unknown` target, and
[Trunk](https://trunkrs.dev) for the web build.

```bash
trunk serve
```

serves the editor on http://127.0.0.1:8080 and rebuilds on every change;
`trunk build --release` writes the site to `dist/`, ready for any static host.

```bash
cargo run --release -p gbmapping
```

runs the desktop program.

| | |
| --- | --- |
| `crates/gbmapping-core` | the ROM: finding the tables, reading maps and tilesets, drawing, editing, undo, edits files; `events` reads and writes the maps' events and the texts they say, `sprites` finds the people's sprites; `anims` finds the tiles' animations; `gbc` reads a Game Boy Color ROM into the same model and writes the edits back. No UI, no I/O. |
| `crates/gbmapping` | the editor, with [egui](https://github.com/emilk/egui); its page, manifest and service worker for the web |
| `tools/` | generators (behavior names, map names, the names of sprites, movements and items, icons) and the browser check |

## Checks

```bash
cargo test -p gbmapping-core
```

runs the core's tests on made-up ROMs. Real ones can't be in the repository;
name yours and they're opened, drawn and edited too. A ROM's profile goes
after it, behind a `|`: every original it tells is then read and checked
(its own tilesets, every metatile it uses, the map's size). Every map's events
are read and written back, which must change no byte. A `.gbc` has its
own check: read, drawn in colours, saved as it was opened, then with a block
painted:

```bash
GBMAPPING_TEST_ROMS="emerald.gba;my-hack.gba|my-hack.json;crystal.gbc" cargo test -p gbmapping-core --test roms -- --nocapture
```

`cargo run -p gbmapping-core --example inspect -- game.gba 0.9 map.png` lists
a ROM's maps and draws one, without the editor (`original` before the
picture's name draws the map's original).

```bash
node tools/browser/check.mjs game.gba [profile.json] [reference.gbc [map]]
```

checks the built site in a headless Chrome, end to end: a ROM in through the
file chooser, tiles painted with the mouse, undo, the saved ROM and the
exported edits compared with what they should be, tiles taken back from the
reference, a map's original shown on its own tilesets when the profile tells
one, a tileset copied for a map, two metatiles made to change places, a
metatile duplicated and drawn on, a frame of an animation drawn on, a tile of
another tileset put in a metatile, a person added who says a text and another
dragged in the Events mode, each undone, the edits kept across a reload, the app installable
and working offline. Screenshots land in
`target/browser-check/`. A second ROM is opened as the reference of the first,
with the first's map `map` on screen: Crystal next to the hack that has its
maps, `JohtoNewBarkTown` for instance. A `.gbc` given first is checked on its
own: a block picked, painted, undone, and the saved ROM compared.

## Publishing

`.github/workflows/site.yml` tests, builds and publishes the site to GitHub
Pages on every push to `main` (the repository's Pages source is "GitHub
Actions").

GBMapping was first written in plain JavaScript; that version is in the
repository's history (commit `64acd01` is the last to hold it). The Rust
editor reads and writes the same edits files, and offers again the edits the
first version kept in the browser.

## The README

Keep `README.md` short and easy to read: what the project is, one line per important feature, how to run it, and links. Details go in `docs/`.
