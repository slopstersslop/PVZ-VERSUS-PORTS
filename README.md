# PvZ Versus

Plants vs. Zombies versus matches with friends, as a mod for two other games:

- **Super Mario 64** (sm64coopdx): play on the classic 2D board, or walk the lawn in 3D as Mario.
- **Minecraft 26.3** (Java Edition, Fabric): play on a TV in your world while your friends watch.

## Get the mod

**[Open the builder](https://slopstersslop.github.io/PVZ-VERSUS-PORTS/)**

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

### Bets and item matches in Minecraft

Press **Bets** at the TV, or use `/pvz bet`.

- **Bets:** if you are not playing in the next round, click who you think will win and put in your items. If you are right, you get them back plus an even share of the items bet on the other player. Bets close when the cards go down. If nobody bet against you, your items come back.
- **Item matches:** press **Item Match** on that page. Both players have to be at the TV. You both put items up and both have to agree. The winner of your next round against each other gets everything. Item matches are always one against one, so agreeing to one turns team battles off.
- A player who leaves during the match loses it. If the match is called off or the server stops, everybody gets their items back.
- A match can only be started at a TV. There is no command for it.
- `/pvz cancel` calls off your bet or item match before the match starts.

## What is in it

- Plants against zombies, one player on each side or in teams of two, with the original animations, sounds and music
- Custom, random and quick battles
- Card bans, up to five for each side
- Optional upgrade plants and extra zombies
- Cards show how many seconds are left until they are ready
- A battle line: other players wait, watch and get their turn
- Five lawns: Day, Night, Pool, Fog and Roof. The host picks one, or the players vote, with map bans if the host turns them on
- Rounds: the two teams change sides after each match, and the first to win enough matches wins the round. Best of 3 is the usual setting; the host can choose from a single match up to best of 9

Only in sm64coopdx: the 3D lawn, where Mario collects sun, carries and plants cards, and can hit the other team. In the pool gardens he can wade into the water and walk on lily pads. The Roof is always played on the 2D board.

## What is different from PvZ Plus Plus

The matches follow the VS mode of PvZ Plus Plus: the same gravestones, targets, sudden death, damage and speeds, and the same costs and recharge times for its cards. These things are different.

**In both mods**

- You play online with friends, each on their own screen, instead of two players at one PC.
- Up to four players can play in one match: the host can turn on team battles, two against two. A team shares its sun or brains and its cards.
- Two players cannot take the same side one against one. Asking for the taken side makes the two swap.
- More players can join. They wait in a battle line, watch, and get their turn.
- There are three ways to choose cards: custom, random and quick battles.
- Each side can ban up to five cards before a match, if the host turns bans on.
- The host can also ban cards for everybody, choose how much sun and how many brains the sides start with, and set how fast sun plants and gravestones produce.
- The host can turn on upgrade plants: Gatling Pea, Twin Sunflower, Gloom-shroom, Winter Melon, Spikerock, Cob Cannon, Cattail and Gold Magnet.
- Upgrade plants go on free ground like any other plant. Cob Cannon needs two free squares.
- Some upgrade plants cost more than in Plants vs. Zombies: Gatling Pea 425, Cattail 275 and Cob Cannon 600.
- Cattail also stands on grass. Gold Magnet collects sun, because there are no coins.
- The host can turn on extra zombies: Giga-gargantuar and the six Zombotany zombies.
- Lily Pad, Tangle Kelp, Sea-shroom, Snorkel Zombie and Dolphin Rider Zombie can be used on the Pool and Fog lawns, and Flower Pot on the Roof.
- Zombies can place gravestones in the pool. They float on ducky tubes.
- Snorkel and Dolphin Rider Zombies walk in from the right. Other zombies that come up in the pool wear seaweed.
- Blover, Marigold and the Balloon Zombie are left out.

**Only in sm64coopdx**

- A 3D lawn. You walk around as Mario, pick up sun or brains, carry your card to a square and plant it there.
- Mario stands on a Cob Cannon to aim and fire it, and can hit the other team.
- The 2D board is still there, and the host chooses which one to use.

**Only in Minecraft**

- You play on a TV that you craft and place in your world. Friends nearby can watch the match on it.
- While you play, Minecraft's own music and sounds are silent, hostile mobs leave you alone and you cannot be hurt.
- You can bet Minecraft items on who will win the round, or challenge somebody to a match for items.
- Anybody near the TV hears the match. Each player can set how loud PvZ music and PvZ sounds are, or turn them off, with the sliders on the TV or in Options, Music & Sounds.
- The results screen shows the players' own Minecraft faces.

## Good to know

- Made with sm64coopdx 1.5.1 and Minecraft 26.3. Other versions may not work.
- Tested with several game windows on one PC. Not yet tested across separate PCs or with a real controller.
- Please share the builder, not the finished mod. The finished mod has files from your own game in it.

## Credits

- Plants vs. Zombies (art, music, sounds): PopCap and EA
- [PvZ Plus Plus](https://github.com/ThomasDarkson/PvZPlusPlus): Thomas Darkson
- [stabledecompile](https://github.com/InLiothixi/stabledecompile): InLiothixi
- [PvZ Widescreen](https://github.com/HenryJk/PvZWidescreen): HenryJk
- Minecraft TV and lawn path repair: Slopster. The TV uses the spruce planks texture from Minecraft by Mojang.
- sm64coopdx: Coop Deluxe Team
- Fabric: FabricMC

The builder also loads Pyodide, NumPy, Pillow, libopenmpt (through chiptune3) and wasm-media-encoders.

## Licences

- PvZ Plus Plus: Apache License 2.0 ([LICENSE.txt](LICENSE.txt)). Changed here: its versus mode was rewritten in Lua, with a 3D lawn and a battle line added, and taken over to Minecraft.
- stabledecompile: MIT License ([LICENSE-stabledecompile.txt](LICENSE-stabledecompile.txt))
- PvZ Widescreen: GNU GPL version 3 ([LICENSE-PvZWidescreen.txt](LICENSE-PvZWidescreen.txt)). Some of its pictures are used, by way of PvZ Plus Plus.

These licences do not cover the Plants vs. Zombies art, music, sounds and names, which belong to EA and PopCap.

## For the original creators

If you made any of the art, music, sounds or other assets used here and want this project taken down, please post in [Discussions](https://github.com/slopstersslop/PVZ-VERSUS-PORTS/discussions).

## AI disclosure

AI was used only for the code, which was made with Claude by Anthropic. No AI was used to create any art, music, sounds or voices.

---

Fan-made and free. This project is not endorsed by or affiliated with EA or its licensors, Nintendo, Mojang or Microsoft.
