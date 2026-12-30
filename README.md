# PvZ Versus

Plants vs. Zombies versus matches with friends, in your browser, in a Windows game of its own, or in three other games:

- **Browser**: play against the computer, or send a friend a link and play against each other. Nothing to install.
- **Windows**: a game of its own. Play against the computer, or online with friends by room code or IP address.
- **Super Mario 64** (sm64coopdx): play on the classic 2D board, or walk the lawn in 3D as Mario.
- **Minecraft 26.3** (Java Edition, Fabric): play on a TV in your world while your friends watch.
- **VRChat**: a TV prefab for your own world. Players walk up to it, and their pointer is the mouse.

## Get the mod

**[Open the builder](https://slopstersslop.github.io/PVZ-VERSUS-PORTS/)**

This project has no Plants vs. Zombies files in it. The builder is a web page that makes the mod, the VRChat prefab or the Windows game from your own copy of the game.

1. Open the builder and choose Windows, sm64coopdx, Minecraft or VRChat.
2. Choose `main.pak` from your Plants vs. Zombies folder. On Steam, right-click the game, then Manage, then Browse local files.
3. Wait a few minutes with the tab open, then save the file it makes.

You need:

- [Plants vs. Zombies: Game of the Year Edition](https://store.steampowered.com/app/3590) for PC. The newer [Plants vs. Zombies: Replanted](https://store.steampowered.com/app/3654560) does not work with the builder.
- An internet connection. The page downloads its tools.

Your game files stay on your computer. Nothing is uploaded.

You can also download `game.html`, `play.html`, `windows.html`, `coopdx.html`, `minecraft.html` or `vrchat.html` from this repository and open it in your browser.

### Play in the browser

1. Open the [browser game](https://slopstersslop.github.io/PVZ-VERSUS-PORTS/game.html) and choose your `main.pak`. The page saves what it makes in your browser, so you only do this once. After that, you only type your name and press Play.
2. Choose a side and press **Let's Rock!** The Computer button sets how good your opponent is.
3. To play with friends, press **Invite** and send them the link. They need their own `main.pak` too. Up to seven friends can join; whoever is not playing watches and waits in the line.

The game runs in the browser of the player who made the link, so that tab has to stay open. A public [PeerJS](https://peerjs.com) server brings the browsers together. Then they connect directly, so you and your friends can see each other's IP address. Only share the link with people you trust. Some networks do not allow direct connections.

### Play the Windows game

For Windows 10 or 11, 64 bit, with a graphics card that has DirectX 10 or newer.

1. Extract `PvZ Versus for Windows.zip` and start `PvZ Versus.exe`. Keep the `data` folder next to it.
2. To play with friends, choose **Host a Game** and send them the room code. They choose **Join a Game** and type it in. Up to 12 players can be in a room; whoever is not playing watches and waits in the line.
3. You can also join by IP address, in your own network or over a VPN such as Radmin VPN. The port is 47777 (UDP). The host has to let in everybody who joins without the code.

- Everybody needs exactly the same version. The game checks this, and the version is in the corner of the title screen.
- Windows or your antivirus may stop the program or ask first, because it is new and not signed. It is your choice whether to run it. The first time you host or join, Windows may also ask about the firewall.
- Matches use rollback netcode: your own moves show at once, also on a slow connection.
- Players connect directly to each other, and everything between them is encrypted. **Players in the same room can see each other's IP address**, so only play with people you trust.
- Room codes go through [ntfy.sh](https://ntfy.sh), a free public service. It sees your IP address, but not the code, your name or the match. Public STUN servers from Google and Cloudflare tell the game what your address looks like from outside. Nothing is sent while you play against the computer.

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

### Put it in a VRChat world

You need the [VRChat Creator Companion](https://vrchat.com/home/download) and a world project (Unity 2022.3 with the Worlds SDK).

1. Open your world project in Unity.
2. Choose Assets, then Import Package, then Custom Package, and pick `PvZ Versus.unitypackage`. The first import takes a few minutes.
3. Drag `Assets/PvZ/PvZ Versus` into your scene.
4. For more than one TV, drag it in again. Then choose PvZ Versus, then Give every screen its own picture, in the menu at the top.

Choose the Board object inside the prefab to change it for your world:

- **TV:** width, height above the floor, frame on or off, frame colour
- **Sound:** music volume, effects volume, and how far away it is heard
- **Distances:** how far a desktop player can walk before the TV lets go, and from where the picture stands still to save work
- **Game:** the first lawn, computer opponent on or off, whether a host's settings are kept for their next visit, pictures per second, and the VR pointer angle

The prefab uses layer 22 for its own camera, so keep that layer free.

### Bets and item matches in Minecraft

Press **Bets** at the TV, or use `/pvz bet`.

- **Bets:** if you are not playing in the next round, click who you think will win and put in your items. If you are right, you get them back plus an even share of the items bet on the other player. Bets close when the cards go down. If nobody bet against you, your items come back.
- **Item matches:** press **Item Match** on that page. Both players have to be at the TV. You both put items up and both have to agree. The winner of your next round against each other gets everything. Item matches are always one against one, so agreeing to one turns team battles off.
- A player who leaves during the match loses it. If the match is called off or the server stops, everybody gets their items back.
- A match can only be started at a TV. There is no command for it.
- `/pvz cancel` calls off your bet or item match before the match starts.

## What is in it

- Plants against zombies, one player on each side or in teams of two, with the original animations, sounds and music
- Custom, random and quick battles. Quick battles deal both sides random cards that can hold out against each other. The plants always get an explosive, and a Coffee Bean if they are dealt mushrooms by day
- 6 to 10 cards for each side
- Optional Imitaters for both sides
- Card bans, up to five for each side
- Optional upgrade plants and extra zombies
- A computer opponent with four levels, Easy, Normal, Hard and Lunatic, for playing alone or filling up a team
- Match modifiers, such as double health, faster recharge or no lawn mowers
- Cards show how many seconds are left until they are ready
- A battle line: other players wait, watch and get their turn
- Ten lawns: Day, Night, Pool, Fog, Roof, Full Pool, 6 Lane Day, Dirt Lane, Dirt Lane Night and Inverse Pool. The host picks one, leaves it to chance, or the players vote, with map bans if the host turns them on
- Every lawn plays its own music from the original game, and the drums join in when many zombies are on the lawn
- Rounds: the two teams change sides after each match, and the players vote for the lawn of every further match. Best of 3 is the usual setting; the host can choose a single match or any length from best of 3 to best of 10. When an even number of matches ends level, one more match decides

Only in sm64coopdx: the 3D lawn, where Mario collects sun, carries and plants cards, and can hit the other team. In the pool gardens he can wade into the water and walk on lily pads. Every lawn has a 3D version, even the sloping Roof.

## What is different from PvZ Plus Plus

The matches follow the VS mode of PvZ Plus Plus: the same gravestones, targets, sudden death, damage and speeds, and the same costs and recharge times for its cards. These things are different.

**In all versions**

- You play online with friends, each on their own screen, instead of two players at one PC.
- Up to four players can play in one match: the host can turn on team battles, two against two. A team shares its sun or brains and its cards.
- Two players cannot take the same side one against one. Asking for the taken side makes the two swap.
- More players can join. They wait in a battle line, watch, and get their turn.
- There are three ways to choose cards: custom, random and quick battles. Random cards follow the host's rules, and the plants always get an answer to every zombie the other side is dealt.
- The host can raise the number of cards each side has from 6 up to 10.
- The host can turn on Imitaters. Each side can then take one, as a second copy of any card. The copied card is grey. A copied plant is grey on the lawn too. The zombies send an Imitater Zombie, which turns into the copied zombie in its own colors.
- Each side can ban up to five cards before a match, if the host turns bans on.
- The last defense against a zombie cannot be banned. For example, one of Cactus, Cattail and Blover always stays against the Balloon Zombie.
- The host can also ban cards for everybody, choose how much sun and how many brains the sides start with, and set how fast sun plants and gravestones produce.
- The host can change the price, speed and recharge time of single cards (Wall-nut, Tall-nut, Pumpkin and Garlic have health instead of speed), move the line between the two sides, and turn on match modifiers.
- You can play against the computer, on four levels.
- The host can turn on upgrade plants: Gatling Pea, Twin Sunflower, Gloom-shroom, Winter Melon, Spikerock, Cob Cannon, Cattail and Gold Magnet.
- Upgrade plants go on free ground like any other plant. Cob Cannon needs two free squares.
- Upgrade plants cost more than in Plants vs. Zombies: Gatling Pea 425, Twin Sunflower 200, Gloom-shroom 225, Winter Melon 500, Spikerock 225, Cattail 275 and Cob Cannon 600.
- Cattail also stands on grass. Gold Magnet collects sun, because there are no coins.
- The host can turn on extra zombies: Giga-gargantuar (650), Giga Football Zombie (550) and the six Zombotany zombies.
- Lily Pad, Tangle Kelp, Sea-shroom, Snorkel Zombie and Dolphin Rider Zombie can be used on the Pool, Fog and Full Pool lawns, and Flower Pot on the Roof and the Dirt Lanes.
- Zombies can place gravestones in the pool. They float on ducky tubes.
- Snorkel Zombies come up from under the water, on any square of the zombies' side. Dolphin Rider Zombies walk in from the right. Other zombies that come up in the pool wear seaweed.
- Football, Jack-in-the-Box and Newspaper Zombies can go into the pool too, on a ducky tube.
- Five lawns are new. In Full Pool every lane is water, 6 Lane Day has six lanes of grass, in the two Dirt Lanes plants need a Flower Pot in the middle lane, and Inverse Pool has two lanes of grass between two pools.
- Three more zombie cards: Balloon Zombie (325), Bungee Zombie (125) and Imp (25). The Balloon Zombie flies over the plants. Cactus and Cattail pop its balloon, explosions do too, and Blover blows it away. The Bungee Zombie takes a plant away unless an Umbrella Leaf is near.
- Blover also clears the fog for a while.
- Marigold is left out.

**Only in sm64coopdx**

- A 3D lawn. You walk around as Mario, pick up sun or brains, carry your card to a square and plant it there.
- Mario stands on a Cob Cannon to aim and fire it, and can hit the other team.
- The 2D board is still there, and the host chooses which one to use.

**Only in VRChat**

- You play the 2D board on a TV in the world. On a computer, the middle of your view is the pointer; in VR, it is your hand.
- Every player hears the match from the TV, only within the distance the world's creator set.
- VR players can walk away and keep their seat and their place in line.
- Each host's settings can be kept for their next visit to the world.

**Only in the Windows game**

- Room codes, joining by IP address, a list of games in your own network, and a host who can lock the room or remove players.
- If the host leaves, the next player runs the room.

**Only in Minecraft**

- You play on a TV that you craft and place in your world. Friends nearby can watch the match on it.
- Whoever placed the TV is the host while they are at it. When the host leaves, the player who has been at the TV the longest takes over.
- While you play, Minecraft's own music and sounds are silent, hostile mobs leave you alone and you cannot be hurt.
- You can bet Minecraft items on who will win the round, or challenge somebody to a match for items.
- Anybody near the TV hears the match. Each player can set how loud PvZ music and PvZ sounds are, or turn them off, with the sliders on the TV or in Options, Music & Sounds.
- The results screen shows the players' own Minecraft faces.
- The computer opponent plays under a Minecraft name, such as Herobrine or jeb_, or a name the host types in.

## Good to know

- Made with sm64coopdx 1.5.1 and Minecraft 26.3. Other versions may not work.
- The sm64coopdx and Minecraft mods were tested with several game windows on one PC. Not yet tested across separate PCs or with a real controller.
- The Windows game was tested with several copies on one PC over pretended bad connections. Not yet tested between two homes.
- The VRChat prefab was tested by one player on a computer. Not yet tested in VR, on Quest, or with several players in VRChat.
- Please share the builder, not the finished mod, prefab or Windows game. They have files from your own game in them.

## Credits

- Plants vs. Zombies (art, music, sounds): PopCap and EA
- [PvZ Plus Plus](https://github.com/ThomasDarkson/PvZPlusPlus): Thomas Darkson
- [stabledecompile](https://github.com/InLiothixi/stabledecompile): InLiothixi (also the Giga Football Zombie art)
- [PvZ Widescreen](https://github.com/HenryJk/PvZWidescreen): HenryJk
- Minecraft TV, lawn path repair and the four new lawns (put together from the original art): Slopster. The TV uses the spruce planks texture from Minecraft by Mojang.
- sm64coopdx: Coop Deluxe Team
- Fabric: FabricMC
- VRChat, its SDK and UdonSharp: VRChat Inc. and the UdonSharp authors
- SharpDX, used by the Windows game: Alexandre Mutel (MIT License, its text comes with the game)
- ntfy.sh, which passes on the Windows game's room codes: Philipp C. Heckel

The builder also loads Pyodide, NumPy, Pillow, libopenmpt (through chiptune3) and wasm-media-encoders. The Windows page, the VRChat page and the browser game also load Wasmoon (Lua), and the browser game loads PeerJS for playing with friends.

## Licences

- PvZ Plus Plus: Apache License 2.0 ([LICENSE.txt](LICENSE.txt)). Changed here: its versus mode was rewritten in Lua, with a 3D lawn and a battle line added, and taken over to Minecraft, VRChat, Windows and the browser.
- stabledecompile: MIT License ([LICENSE-stabledecompile.txt](LICENSE-stabledecompile.txt))
- PvZ Widescreen: GNU GPL version 3 ([LICENSE-PvZWidescreen.txt](LICENSE-PvZWidescreen.txt)). Some of its pictures are used, by way of PvZ Plus Plus.

These licences do not cover the Plants vs. Zombies art, music, sounds and names, which belong to EA and PopCap.

## For the original creators

If you made any of the art, music, sounds or other assets used here and want this project taken down, please post in [Discussions](https://github.com/slopstersslop/PVZ-VERSUS-PORTS/discussions).

## AI disclosure

AI was used only for the code, which was made with Claude by Anthropic. No AI was used to create any art, music, sounds or voices.

---

Fan-made and free. This project is not endorsed by or affiliated with EA or its licensors, Nintendo, Mojang, Microsoft or VRChat Inc.
