MOVE FULL CHESTS 1.0.2 - Enshrouded mod

Pick up a chest WITH its items. Normally the game only lets you pick up an
empty chest. With this mod, the normal "pick up" prompt also works on a chest
that still holds items: the chest goes into your backpack, and when you place
it again the items are back inside, in the same slots.
Empty chests work exactly as before.

WHAT'S NEW IN 1.0.2
  * Kiln in your own game: the Kiln zip (now move-full-chests-kiln-<version>.zip)
    works in solo and when you host, not only on dedicated servers.
  * If you have both the Scripts copy and the Kiln copy, only one of them runs
    (the log says which copy stayed off).

WHAT'S NEW IN 1.0.1
  * Works with the Enshrouded update of 1 December 2026 (game 1.0.2.0) and
    the hotfix 1.0.2.3. 1.0.0 switches itself off on those versions
    ("move handler missing").

BEFORE YOU USE IT
  * BACK UP YOUR SAVE first (solo: your save folder; server: the savegame folder).
  * Try it with a chest of cheap items first (some wood and stone) before you
    move a chest that holds valuable items.

HOW IT WORKS
  When you pick up a full chest, its items move into a hidden holding chest
  (an Enormous Magic Chest) about 30 m under the ground below it. The move uses
  the game's own item transaction: if anything goes wrong, the game refuses the
  pickup and nothing moves. When you place a chest of the same kind, the items
  go into it within a second or two.
  The first time you look at a full chest, picking it up can stay blocked for a
  moment while the holding chest is made. Empty holding chests stay underground
  and are reused for later moves.
  Items wait safely while you carry the chest, also through a restart: they are
  part of the world and saved with it.

REQUIRES
  Ultimate ASI Loader (dinput8.dll or winmm.dll in the game folder),
  OR Kiln (game or dedicated server; see INSTALL).

INSTALL
  The mod runs where the world runs: your game in solo or when you host co-op,
  or the dedicated server. Players who join do not need it.
  Solo and hosts (move-full-chests-<version>.zip):
    Copy the "Scripts" folder into the game folder (the one with enshrouded.exe).
  Kiln, in your game or on a dedicated server (move-full-chests-kiln-<version>.zip):
    Copy the "kiln" folder into the game folder (enshrouded.exe) or the server
    folder (enshrouded_server.exe). Kiln loads kiln\native\MoveFullChests by itself.
    Use one zip or the other, not both.
  Dedicated server without Kiln: use the first zip. The server needs the
    Ultimate ASI Loader (dinput8.dll) next to enshrouded_server.exe.

CHECK IT WORKED
  move-full-chests.log next to enshrouded.exe / enshrouded_server.exe says
  "ready: full player chests can be picked up once a vault is ready", and logs
  every pickup ("PICKED UP full chest ...") and every return of the items
  ("RESTORED: chest ... has the items again").
  If it says "plugin OFF", a game update changed the code the mod needs: the
  game then behaves as without the mod (full chests stay blocked) and the mod
  needs an update.

GOOD TO KNOW
  * Works with the player chests you build (Small to Enormous, magic or not,
    Wooden and Silver Chest). Quick Stack Stations are not included.
  * The items go into the next chest of the SAME kind you place.
  * Moving to another base: pick the chest up, teleport to another flame
    altar and place it there. You can carry several full chests in one trip.
  * Multiplayer: the items go to the player who picked the chest up. After a
    server or game restart the mod no longer knows who that was, so the next
    player who places a chest of that kind gets them.
  * If your backpack has no room for the chest, the game refuses the pickup as
    usual and the items stay in the chest.

UNINSTALL
  Place every chest you moved first, so its items are back inside. Then delete
  Scripts\MoveFullChests.asi (Kiln: kiln\native\MoveFullChests). Items still
  waiting in a holding chest stay underground; install the mod again and place a
  chest of that kind to get them back.

Licence: MIT (see licences/).
