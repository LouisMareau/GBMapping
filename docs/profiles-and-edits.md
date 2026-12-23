# Profiles and edits files

## Profiles

A ROM knows its places' names ("PETALBURG CITY" for the city, its gym and its
houses alike), not the names its maps have in a decompilation. For the original
games those names are built in (`PetalburgCity_Gym`). For your own project, a
profile `.json` dropped with the ROM gives them:

```json
{
  "game": "pokeemerald",
  "name": "My hack",
  "groups": [{"name": "gMapGroup_TownsAndRoutes", "maps": ["PetalburgCity", "SlateportCity"]}]
}
```

Optional fields, for the ROM the search gets wrong: `gMapGroups` and
`gRegionMapEntries` (ROM offsets, decimal), `mapsec16` (map headers whose
region map section is 16 bits wide: the headers usually tell it themselves),
`regionNames`.

### The maps' originals

A hack that brings another game's maps and redraws them with its own
tilesets can keep, for each, the map as it was: a layout no map uses, on the
tilesets the map came with. The profile tells the editor where, and the
[reference view](using.md#two-views-the-map-and-what-to-work-from) shows it next to
the map:

```json
{
  "gMapLayouts": 8069344,
  "groups": [{"name": "gMapGroup_Kanto", "maps": [
    {"name": "PalletTown", "layout": 602, "original": 878},
    {"name": "Route1", "layout": 617}]}]
}
```

`gMapLayouts` is the ROM offset of the layouts table; `original` is the id of
the layout that keeps the map as it was (the table's entry `id - 1`, as the
games count their layouts). `layout`, the map's own, is there for the reader:
the ROM tells it. An original is only looked at: nothing is ever written to
it, and it isn't part of the edits files.

## Edits files

```json
{"format": "GBMapping/1", "game": "BPEE", "title": "POKEMON EMER",
 "maps": {"0.9": {"width": 20, "height": 20, "blocks": [], "border": []}},
 "tilesets": {"0x3DF704": {"metatiles": {"12": [1, 2, 3, 4, 5, 6, 7, 8]}, "attributes": {"12": 3},
                           "tiles": {"498": "0011…"}, "palettes": {"12": [0, 32767]}}}}
```

Maps go by `group.number` (a layout several maps share is told once), tilesets
by ROM address, metatiles by their number in the tileset. A block is
`metatile | collision << 10 | elevation << 12`; a metatile is eight
`tile | hflip << 10 | vflip << 11 | palette << 12`.

`"events"` holds, by map, the events of the maps whose events changed, all of
them (`{"objects": [{"id": 1, "graphics": 7, "x": 5, "y": 8, "elevation": 3,
"movement": 8, "range": [1, 1], "trainer": 0, "sight": 0, "script":
"0x081E8022", "flag": 0}], "warps": [{"x": 14, "y": 8, "elevation": 0, "warp":
1, "group": 1, "num": 2}], "triggers": [{"x": 10, "y": 1, "elevation": 3,
"var": 16464, "value": 0, "script": "0x…"}], "signs": [{"x": 15, "y": 13,
"elevation": 0, "kind": 0, "data": "0x…"}]}`). Scripts are ROM addresses: a
file is for that ROM, or a build with its scripts at the same place, but for
the scripts written in the editor, which `"scripts"` holds by the address
they had (`{"0x08E3D23C": {"text": "Hello!", "std": 2}}`): applied, each is
written anew, and the events that ran it run the new one. What rebuilds a game
from its sources has to write the events into the maps' `map.json` and the
texts as scripts.

A Game Boy Color game's edits are told in the editor's terms: a map twice as
wide and as high as it has blocks, each of its tiles the quarter of a block,
`((block / 4) * 2 + y) * 8 + (block % 4) * 2 + x` for the quarter at `x`, `y`
(0 or 1). Its tilesets go by where the editor put them, which is the same
each time that ROM is opened: such a file is for that ROM.

A metatile numbered past the tileset's last one is a new one: applying the
file gives the tileset the metatiles up to it. What rebuilds a game from its
sources has to add them to the tileset's metatiles and attributes the same
way.

A map given another tileset says which: `"primary"` or `"secondary"`, the
tileset's address. A tileset made in the editor has `"new": {"secondary":
true, "copy_of": "0x3DFBB4"}` and is then told whole (every metatile, every
tile that isn't empty, its 16 palettes), `copy_of` being the tileset it was
made as a copy of, when it was. Applied, it's made anew wherever that ROM
has room, and the maps that had it are given it there. `"originals"` holds,
by map, the maps' originals that were renumbered because metatiles changed
places.

`tiles` and `palettes` are only there when tiles were drawn on or brought from
another tileset, or a colour changed: a tile's 32 bytes (4 bits a pixel, as
the ROM has them once unpacked) in hexadecimal, by its number in the
tileset, and a palette's 16 colours (15 bits each) by its number. What reads
an edits file to rebuild a game from its sources has to write those too, or
the metatiles point at tiles that aren't there.

`"graphics"` holds the tiles of [animations' frames](using.md#the-tiles-animations)
that were drawn on: a tile's 32 bytes in hexadecimal, by where the tile is in
the ROM (`{"0x510644": "0011…"}`). They aren't part of a tileset, and are
written where they are: such a file is for that ROM, or a build that has its
frames at the same place. Applied, only what is a frame's tile in that ROM is
written; the rest is told and left alone. What rebuilds a game from its
sources has to find the picture the frame comes from instead.
