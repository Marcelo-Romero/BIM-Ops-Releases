<p align="center"><img src="readme-logo.png" alt="BIM-OPS" width="520"></p>

# BIM-Ops

**A first-person team shooter played inside real buildings, straight from Revit.**

Export a building from Autodesk Revit and fight through it with friends over your local network. Its walls,
floors, stairs and roofs come through, and so do doors that open, windows that shatter, and the architect's own
rooms. Built with Unreal Engine 5.

This repository holds the **downloads** only. Get them from [Releases](../../releases/latest).

---

## Download

| File | What it is |
|---|---|
| `BIM-Ops-<version>-Setup.exe` | **The game.** Installs it with the Visual C++ runtime and a LAN firewall rule (needs admin). |
| `BIM-Ops-<version>.zip` | The game without an installer: unzip it and run `BimOps.exe`. |
| `BIM-Ops-Revit-AddIn-<version>-Setup.exe` | **The Revit add-in** (Revit 2023-2027), to export your own buildings. No admin needed. |
| `BIM-Ops-Revit-AddIn-<version>.zip` | The add-in without an installer: copy a year's folder into `%AppData%\Autodesk\Revit\Addins\<year>`. |

The installers are not signed, so Windows SmartScreen warns about them: click **More info → Run anyway**.

**Requirements:** Windows 10 or 11 (64-bit) and a DirectX 12 graphics card. On first launch the game measures your
PC and picks a graphics preset, which you can change in Settings.

**Everyone in a match needs the same version.** The version is shown at the bottom of the main menu, and different
versions can't connect to each other.

---

## Playing

- **Host Game**: pick a building, a mode, a map style and how many bots, then **Start Match**. Your LAN address is shown, so
  friends know what to type.
- **Join Game**: type the host's address.
- **Character**: pick a skin. It is painted in your team's colour.
- **Settings**: sensitivity, field of view, volume and graphics quality.

Players are split into **ALPHA** and **BRAVO**.

- **Team Deathmatch**: the first team to 25 eliminations, or the team ahead after 8 minutes, wins.
- **Hardpoint**: one of the building's rooms is live at a time. Hold it for 60 seconds to score, and the room moves.
  Stepping out for up to 3 seconds keeps it yours (the clock pauses). The first team to 5 wins. It needs a building
  exported with rooms.
- **Battle Royale**: each team drops in, and the gas closes in until the last circle shuts inside the building.
  There are no respawns: the last team standing wins.
- **Plunder** (after Call of Duty: Warzone's): grab cash from chests, parachuted cash drops and other players, and
  bank it. The first team to $100,000 starts a 2-minute Bonus Round; the most cash at the end wins.
  - Cash you carry is at risk: dying drops half of it. Banked cash is safe.
  - Bank it in a **Cash Deposit Balloon** (from chests, put down with **B**) or a **chopper** your team can call to a
    helipad once it has 30% of the goal. Press **E** at either to deposit. The cash goes to the team that deposits
    last, so you can steal the other team's, or shoot their balloon down before it takes off.
  - The leading team's richest player wears the crown once they pass 20% of the goal, and every map pings them.

The building stands in the middle of a 500 m walled arena with eight landmarks to fight through: a hospital, a
warehouse, an apartment block, a gas station, a factory, a train station, an airfield and a stadium.

Four **vehicles** (jeeps and trucks) wait around the arena. Press **E** beside one to get in: the driver drives
from a chase camera, and up to three passengers shoot their own guns. Vehicles burn and blow up under fire
(explosives hurt them most), taking everyone aboard with them, and running someone over at speed kills them. A
wreck is replaced elsewhere 90 seconds later (not in Battle Royale). The host can turn vehicles off.

In every mode but Hardpoint, a minimap in the top-left corner turns with you, and a red X marks where you last
died, so you can go back for what you dropped. When you join, you can pick the host's team, the other team, or the
smaller one. **M** opens a full-screen map with the landmarks, and the vehicles: white when free, otherwise in
the colour of the team riding them.

Teammates' names show over their heads (enemies' only when you can see them). **Ping** a spot for your team as in
Warzone: a tap marks it in yellow, a quick double tap marks danger in red, and a tap on an enemy you can see puts a
red marker on them; pings show on screen and on the map. Drop the gun in your hands (**Z**) to give it to a
teammate.

The host also picks a **map style**, in any mode and with any building. The map itself stays the same:

| Style | What it is like |
|---|---|
| **Battlefield** | The daytime battlefield. |
| **Night** | Moonlight and lit rooms. Everyone has a flashlight (**L**), vehicles have headlights, and bots see less far, unless your light is on. |
| **Alien world** | A violet sky, crystal spires and giant glowing mushrooms, with low gravity: you jump about 2 m high. |
| **Winter** | Snow on the ground, the roofs and the trees, and more falling. |
| **Desert sunset** | A low orange sun over sand. |
| **Storm** | Rain, lightning and thunder. Nobody sees as far. |
| **Toxic wasteland** | Dead trees and glowing pools in a green haze. |

The host can add up to 15 **bots** (Beginner, Intermediate or Expert) in every mode.

Every mode has **loot**: chests in the rooms and around the arena (the host sets how many), and rarer gold chests.
They hold armor plates, frag and smoke grenades, C4, mines, medkits, and three more guns: the Sidearm, the Launcher
and the **Marksman**, a sniper rifle with a 7x scope that is inaccurate unless you scope in. Watch for the glint of
an enemy's scope.

The game comes with one sample building, a small single-storey one. To play anywhere else, export your own
building from Revit (see below).

### Controls

| Action | Keyboard / mouse | Gamepad |
|---|---|---|
| Move / look / jump | WASD / mouse / Space | Left stick / right stick / A |
| Fire | Left mouse | RB |
| Aim down sights / scope | Right mouse (hold) | LB |
| Sprint | Left Shift (hold) | LT |
| Crouch | Left Ctrl (hold) | B |
| Reload | R | X |
| Switch weapon | 1 / 2 / 3, Q, mouse wheel | D-pad down (tap) |
| Flashlight (Night) | L | D-pad down (hold) |
| Open a chest, take a gun, open / close a door, deposit cash | E | Y |
| Drop the gun in your hands (for a teammate) | Z | Right stick (hold) |
| Get in / out of a vehicle | E | Y |
| Drive / handbrake (driver) | WASD / Space | Left stick / A |
| Change seat (in a vehicle) | Left Ctrl or C | B |
| Throw a frag / smoke grenade | G / T | D-pad right / - |
| Place C4 / detonate it | F / X | - |
| Place a mine | V | - |
| Use a medkit | H | D-pad left |
| Put down a Cash Deposit Balloon (Plunder) | B | - |
| Ping a spot for your team (twice quickly: danger) or an enemy in sight | Middle mouse or Left Alt | D-pad up |
| Scoreboard | Tab (hold) | View |
| Full-screen map | M | Left stick (press) |
| Pause menu | Esc | Start |

### If joining fails

- The host's firewall is the usual cause. The installer sets it up. With the zip, allow `BimOps-Win64-Shipping` in
  Windows Security → Firewall → Allow an app, for Private **and** Public networks.
- Both PCs must be on the same network. Guest Wi-Fi often blocks devices from seeing each other.
- The game uses UDP port 7777.

---

## Play your own building

1. Install the **BIM-Ops Revit add-in**.
2. In Revit, go to **BIM-Ops → Export to Game**. The save dialog opens in `Documents\BIM-Ops\Buildings`: keep that
   folder.
3. In the game, go to **Host Game**. Your building is in the list, marked **CUSTOM**. Pick it and start the match.

Friends who join download the building from you automatically and keep it in
`Documents\BIM-Ops\Buildings\Downloaded`.

Tips for a good export:

- **Place rooms.** They light the interior and make Hardpoint playable.
- **Give elements real materials.** Anything left "by category" comes out grey.
- **Watch transparency.** Any material even slightly transparent becomes breakable glass.
- **Textures must be PNG or JPEG.**
- **Linked models aren't exported.**

---

## Credits

- The first-person character, animations, and weapon models come from Epic Games' Unreal Engine First Person
  template, under the Unreal Engine EULA.
- The Marksman rifle is ["SV-98 Sniper Rifle"](https://www.fab.com/listings/02db3e6b-1d19-421f-9c87-c8e0a89a3a5b)
  by SpatialNeglect, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Rescaled and
  repositioned for the game.
- The jeep is the Offroad car from Epic Games' Unreal Engine Vehicle template, under the Unreal Engine EULA.
- The truck is ["ZIS-42 Soviet Military Truck"](https://www.fab.com/listings/52dd5495-c89f-4ff6-bbe2-92c83e26ea65)
  by EVOLVE Studio, under the Fab Standard License. Rescaled for the game.
