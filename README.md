# PvZ Versus

Plants vs. Zombies versus matches with friends, as a mod for two other games:

- **Super Mario 64** (sm64coopdx): play on the classic 2D board, or walk the lawn in 3D as Mario.
- **Minecraft 26.3** (Java Edition, Fabric): play on a TV in your world while your friends watch.

## Get the mod

**[Open the builder](https://slopstersslop.github.io/pvz-versus/)**

This project has no Plants vs. Zombies files in it. The builder is a web page that makes the mod from your own copy of the game.

1. Open the builder and choose sm64coopdx or Minecraft.
2. Choose `main.pak` from your Plants vs. Zombies folder. On Steam, right-click the game, then Manage, then Browse local files.
3. Wait a few minutes with the tab open, then save the mod.

You need:

- Plants vs. Zombies: Game of the Year Edition for PC
- An internet connection. The page downloads its tools, and some art from the PvZ Plus Plus project.

Your game files stay on your computer. Nothing is uploaded.

You can also download `coopdx.html` or `minecraft.html` from this repository and open it in your browser.

### Install it in sm64coopdx

1. Start sm64coopdx and drag `PvZ Versus.zip` onto its window.
2. Host a game and turn on PvZ Versus in the mods list.

### Install it in Minecraft

1. Install [Fabric Loader](https://fabricmc.net/use/installer/) for Minecraft 26.3.
2. Put `pvz-versus-1.0.0.jar` and [Fabric API](https://modrinth.com/mod/fabric-api) for 26.3 in your `mods` folder.
3. Start Minecraft with the Fabric profile.
4. Craft the TV, or find it in the creative search. Place it and use it.

| | | |
|---|---|---|
| Planks | Planks | Planks |
| Sunflower | Glass | Rotten Flesh |
| Planks | Redstone Dust | Planks |

Every player needs the mod. A server needs the jar and Fabric API too.

## What is in it

- Plants against zombies, one player on each side, with the original animations, sounds and music
- Custom, random and quick battles
- Card bans, up to five for each side
- Optional upgrade plants and extra zombies
- A battle line: other players wait, watch and get their turn

Only in sm64coopdx: the 3D lawn, where Mario collects sun, carries and plants cards, and can hit the other team.

## Good to know

- Made with sm64coopdx 1.5.1 and Minecraft 26.3. Other versions may not work.
- Tested with several game windows on one PC. Not yet tested across separate PCs or with a real controller.
- Please share the builder, not the finished mod. The finished mod has files from your own game in it.

## Credits

- Plants vs. Zombies (art, music, sounds): PopCap and EA
- [PvZ Plus Plus](https://github.com/ThomasDarkson/PvZPlusPlus): Thomas Darkson
- [stabledecompile](https://github.com/InLiothixi/stabledecompile): InLiothixi
- [PvZ Widescreen](https://github.com/HenryJk/PvZWidescreen): HenryJk
- sm64coopdx: Coop Deluxe Team
- Fabric: FabricMC

The builder also loads Pyodide, NumPy, Pillow, libopenmpt (through chiptune3) and wasm-media-encoders.

## Licences

- PvZ Plus Plus: Apache License 2.0 ([LICENSE.txt](LICENSE.txt)). Changed here: its versus mode was rewritten in Lua, with a 3D lawn and a battle line added, and taken over to Minecraft.
- stabledecompile: MIT License ([LICENSE-stabledecompile.txt](LICENSE-stabledecompile.txt))
- PvZ Widescreen: GNU GPL version 3 ([LICENSE-PvZWidescreen.txt](LICENSE-PvZWidescreen.txt)). Some of its pictures are used, by way of PvZ Plus Plus.

These licences do not cover the Plants vs. Zombies art, music, sounds and names, which belong to EA and PopCap.

## For the original creators

If you made any of the art, music, sounds or other assets used here and want this project taken down, please post in [Discussions](https://github.com/slopstersslop/pvz-versus/discussions).

## AI disclosure

AI was used only for the code, which was made with Claude by Anthropic. No AI was used to create any of the game's art, music, sounds or voices. The simple pictures on the Minecraft TV block were drawn by a script.

---

Fan-made and free. This project is not endorsed by or affiliated with EA or its licensors, Nintendo, Mojang or Microsoft.
