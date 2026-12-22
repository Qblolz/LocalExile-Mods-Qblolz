# Qblolz's LocalExile Mods

Personal collection of my LocalExile mods, published as standalone releases for Waypoint's community mod
discovery (`localexile-mod`).

| Mod | What it does |
|---|---|
| [biggerstacks](mods/biggerstacks/) | Raises per-cell stack limits in the player inventory and normal stash tabs for ordinary stackable item types. |
| [passivemultiplier](mods/passivemultiplier/) | Separate multipliers for every passive point source: passive skill tree, ascendancy, Atlas tree, Wildwood ascendancy and Genesis Tree. |
| [thirdringslot](mods/thirdringslot/) | Gives every character the third ring slot, the stat The Unseen Hand ascendancy passive grants. |

Each mod in this collection is released on its own from the tag `<id>-v<version>` with the asset
`<id>-<version>.zip`. Install a release through Waypoint, or unpack the ZIP into
`LocalExile/Mods/Binaries/<id>/`.

## Building from source

The project mods build against a LocalExile checkout (`LocalExileRoot` defaults to a sibling `../LocalExile/`):

```sh
dotnet build mods/biggerstacks/Server/biggerstacks.csproj -c Release -p:LocalExileRoot=<path to LocalExile>
dotnet build mods/passivemultiplier/Server/passivemultiplier.csproj -c Release -p:LocalExileRoot=<path to LocalExile>
```

A release ZIP for a compiled mod holds `mod.json`, `settings.json` (when present) and the built DLL at its top level.
A script mod (such as `thirdringslot`) holds `mod.json` and its `.cs` files at the top level, moved out of `Server/`.
