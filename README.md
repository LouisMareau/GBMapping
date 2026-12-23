# GBMapping

A map and tileset editor for Game Boy Advance and Game Boy Color games. Your ROM never leaves your computer.

**[Try it in your browser](https://louismareau.github.io/GBMapping/)**

## Features

- **Paint maps** with the game's own tiles, collision and elevation.
- **Edit tilesets:** draw tiles, change colours and make new metatiles.
- **Edit events:** move and add people, warps and signs, and change what they say.
- **Edit animations** like doors, water and flowers, frame by frame.
- **Compare** side by side with the original map or another ROM.
- **Undo everything**, and never lose your edits when you close the page.
- **Save** the whole ROM, or share only your changes.
- **Works offline** once installed as an app.

## Games

| Game | State |
| --- | --- |
| Pokémon Emerald | Works |
| Pokémon Crystal | Works |
| Ruby, Sapphire, FireRed, LeafGreen, Gold, Silver | Not tested on a real ROM yet |

## Run it on your computer

You need Rust.

```bash
cargo run --release -p gbmapping
```

## Learn more

- [Using the editor](docs/using.md)
- [Profiles and edits files](docs/profiles-and-edits.md)
- [Building and testing](docs/building.md)
