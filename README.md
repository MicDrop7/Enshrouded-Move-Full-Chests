# Move Full Chests

**Version 1.0.2** · native plugin · Downloads:
[move-full-chests-1.0.2.zip](move-full-chests-1.0.2.zip) (Ultimate ASI Loader: solo, hosts, servers) ·
[move-full-chests-kiln-1.0.2.zip](move-full-chests-kiln-1.0.2.zip) (Kiln: your game or a server)
(or from [Releases](https://github.com/MicDrop7/Enshrouded-Move-Full-Chests/releases/tag/v1.0.2) · Nexus Mods: [mods/453](https://www.nexusmods.com/enshrouded/mods/453))

> **1.0.2:** the Kiln zip now also works in your own game (solo and hosting), not only on dedicated servers.
> 1.0.1 and later work with the Enshrouded update of 1 December 2026 (game 1.0.2.0) and its hotfixes.

> **Before you use it:**
> - **Back up your save first.** Solo: your save folder. Server: the savegame folder.
> - **Try it with cheap items first.** Move a chest with some wood and stone before you move a chest that holds
>   valuable items.

## What it does

Moving a chest normally means emptying it, picking it up, carrying it, placing it and filling it again. With this mod
you just pick it up:

- **The game's own prompt:** walk up to a full chest and use the normal "pick up". No build mode, no new keys.
- **Items come back:** place the chest anywhere and its items are back inside a second or two later, in the same slots.
- **Empty chests** work exactly as before.
- **Safe moves:** the items move inside the game's own item transaction. If anything goes wrong, the game refuses the
  pickup and nothing moves.
- **Saved with your world:** items wait safely while you carry the chest, also through a restart.

### How it works

When you pick up a full chest, its items move into a hidden holding chest (an Enormous Magic Chest) about 30 m under
the ground below it. When you place a chest of the same kind, they move into it. The first time you look at a full
chest, picking it up can stay blocked for a moment while the holding chest is made. Empty holding chests stay
underground and are reused. There is no data patch: without the mod, nothing about your chests changes.

### Who needs it

The mod runs where the world runs: your own game in solo or when you host co-op, or the dedicated server. Players who
join do not need it.

## Requirements

- **Ultimate ASI Loader (x64)**: <https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases>. Its dll
  (`dinput8.dll` or `winmm.dll`) goes next to the `.exe`. Needed for the main zip. If you already have a
  `Scripts` folder with other `.asi` mods, you have it.
- **Kiln** by Frostdev: <https://www.nexusmods.com/enshrouded/mods/301>. Only if you use the Kiln zip (in your game or on a server).

## Installation

### Solo, or hosting a co-op world

1. Back up your saves.
2. Extract `move-full-chests-1.0.2.zip` into the game folder (the one with `enshrouded.exe`), so you have:
   ```
   ...\steamapps\common\Enshrouded\Scripts\MoveFullChests.asi
   ```
3. Start the game and try it on a chest with a few cheap items.

### Solo or hosting, with Kiln

1. Back up your saves.
2. Extract `move-full-chests-kiln-1.0.2.zip` into the game folder:
   ```
   ...\steamapps\common\Enshrouded\kiln\native\MoveFullChests\MoveFullChests.dll
   ```
3. Start the game through Kiln and try it on a chest with a few cheap items.

Use the Kiln zip or the main zip, not both. If both copies are there, only one runs and the log says which stayed off.

### Dedicated server with Kiln

1. Stop the server and back up its savegame folder.
2. Extract `move-full-chests-kiln-1.0.2.zip` into the server folder (the one with `enshrouded_server.exe`):
   ```
   <server>\kiln\native\MoveFullChests\MoveFullChests.dll
   ```
3. Start the server. Kiln loads the plugin by itself.

### Dedicated server without Kiln

The server needs the Ultimate ASI Loader (`dinput8.dll`) next to `enshrouded_server.exe`.

1. Stop the server and back up its savegame folder.
2. Extract `move-full-chests-1.0.2.zip` into the server folder:
   ```
   <server>\Scripts\MoveFullChests.asi
   ```
3. Start the server.

**Rented servers:** many hosts do not allow extra DLLs such as `dinput8.dll`. Without the ASI Loader the plugin cannot
load. Ask your host, or use Kiln.

## Check it worked

`move-full-chests.log` next to the game or server `.exe`:
```
ready: full player chests can be picked up once a vault is ready
PICKED UP full chest ... are in vault ... until that player places a chest of this kind
RESTORED: chest ... has the items again; vault ... is empty and spare
```
If it says **plugin OFF**, a game update changed the code the mod needs. The game then behaves as without the mod
(full chests stay blocked) and the mod needs an update.

## Good to know

- Works with the player chests you build: Small to Enormous, magic or not, and the Wooden and Silver Chest. Quick
  Stack Stations are not included.
- The items go into the next chest of the **same kind** you place.
- **Moving to another base:** pick the chest up, teleport to another flame altar and place it there. You can carry
  several full chests in one trip.
- **Multiplayer:** the items go to the player who picked the chest up. After a server or game restart the mod no
  longer knows who that was, so the next player who places a chest of that kind gets them.
- If your backpack has no room for the chest, the game refuses the pickup as usual and the items stay in the chest.

## Uninstalling

First place every chest you moved, so its items are back inside. Then delete `Scripts\MoveFullChests.asi` (on Kiln:
`kiln\native\MoveFullChests`). Items still waiting in a holding chest stay underground; install the mod again and place
a chest of that kind to get them back.

## Credits

- Ultimate ASI Loader by ThirteenAG: for the main zip, not included.
- Kiln by Frostdev: for the Kiln zip, not included.

---

More Enshrouded mods by MicDrop7: [Smart Workshop](https://github.com/MicDrop7/Enshrouded-Smart-Workshop) · [Survivor Crafting Anywhere](https://github.com/MicDrop7/Enshrouded-Survivor-Crafting-Anywhere) · [Quick Stack Area](https://github.com/MicDrop7/Enshrouded-Quick-Stack-Area) · [Free Skill Unlocks](https://github.com/MicDrop7/Enshrouded-Free-Skill-Unlocks) · [Skill Point Rewards](https://github.com/MicDrop7/Enshrouded-Skill-Point-Rewards) · [More Flame Altars](https://github.com/MicDrop7/Enshrouded-More-Flame-Altars).
