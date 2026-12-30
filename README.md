# Sega Soccer Slam VR

An unofficial, **experimental** way to play **Sega Soccer Slam (GameCube, European release)** in virtual reality, on a
PC with a headset or directly on a Meta Quest 3. It runs the original game code and redraws the match in true
stereoscopic 3D.

- **Tabletop**: the whole pitch, with its stands, stays still in front of you like a big model. Lean in and look around it.
- **First person**: play through the eyes of the player you control. The view follows whoever is selected.

> **Version 0.2, experimental.** Expect bugs. The Quest version has only had short tests on a Quest 3, and no complete
> playthrough. If something goes wrong, please open an [issue](../../issues) and attach `soccerslamvr.log`.

> A fan project, not affiliated with or endorsed by SEGA, Black Box Games or Nintendo. All trademarks belong to their owners.
> **The game is not included**, in whole or in part: you need your own copy.

☕ **Enjoying this mod?** If you'd like to say thanks, you can buy me a coffee on [Ko-fi](https://ko-fi.com/migcar69). Every coffee keeps the next game coming to VR. Thank you!

🥽 **Looking for more VR mods like this one?** [UnflatVR](https://unflatvr.com/) is a great site that collects VR mods for flat games (PCVR, Quest and more), all in one place.

## What you need

- **Your own disc image of Sega Soccer Slam, European release (`GSSP8P`)**, as `.iso`, `.gcm` or `.ciso`. Other releases do
  not work. Convert other formats, such as `.rvz`, to `.iso` first.
- About 3 GB free on the PC. No console BIOS is needed.
- **PC version**: Windows 10/11 64-bit, a processor with AVX2, a Direct3D 11.1 graphics card, a PC VR headset with two motion
  controllers and an OpenXR runtime (SteamVR or the Meta app).
- **Quest version**: a Meta Quest 3 in developer mode, a USB cable, and a Windows PC for the installation only.

## Installation

Download the files from the [Releases](../../releases) page.

**PC** - `soccerslamvr-0.2.zip`

1. Extract the zip to a folder and copy your disc image into it.
2. Turn on the headset and the controllers and start the VR runtime.
3. Run **`Play in VR.bat`**. The first time it extracts the disc into the `game` folder; after that the image is no longer needed there.

`Play in VR (last save).bat` starts from your latest save.

**Meta Quest 3** - `soccerslamvr-quest-0.2.zip`

1. Extract the zip to a folder and copy your disc image into it.
2. Connect the Quest by USB and accept USB debugging in the headset.
3. Run **`Install on Quest.bat`**. It installs the app and copies the game (1.2 GB). It needs `adb`: install SideQuest, or
   extract Android's platform-tools into the same folder.
4. On the Quest: **Library > Unknown Sources > Sega Soccer Slam VR**. The PC is no longer needed.

**Updating from 0.1**: extract the new zip over the old folder and run the same `.bat` file again. Your saves and options are
kept, and the game is not copied to the Quest a second time. Changes you made to the `.ini` files are replaced.

Uninstalling the app also deletes the game and your saves from the headset.

## Controls

| Controller | Action |
|---|---|
| Left stick | move the player: forward = away from you, whatever the view |
| A | pass, switch player; accept in menus |
| Right trigger or B | shoot (hold for a stronger shot), shove; B = back in menus |
| Left trigger | turbo |
| X or Y | deke, steal the ball |
| Right grip | special move, when the power bar is full |
| Left grip | protect the ball |
| Menu | pause, skip films (the first one is skipped with A) |
| Right stick | directional pad, needed in some menus |
| Right stick in first person | left / right: turn by 45 degrees; up or down: look at the ball, or at the goal if you have the ball |
| Right stick click, held | recentre the view |
| Both stick clicks together | save, anywhere in the game |
| **Left stick click, held** | **options** |

### Gamepad (Quest version)

A DualSense, or another Bluetooth gamepad such as the Xbox one, can be used on the Quest together with the motion controllers. Pair it
in the headset under **Settings > Devices > Gamepad > Bluetooth** (DualSense: hold Create and PS until the light flashes). Nothing
needs to be set in the app.

| DualSense | Xbox | Action |
|---|---|---|
| Left stick | Left stick | move the player |
| Cross | A | pass, switch player; accept in menus |
| Circle | B | shoot, shove; back in menus |
| Square or Triangle | X or Y | deke, steal the ball |
| R2 | RT | turbo |
| L2 | LT | special move |
| L1 or R1 | LB or RB | protect the ball |
| Directional pad | Directional pad | menus |
| Right stick | Right stick | turn the view in first person |
| Options | Menu | pause, skip films |
| **Create** | **View** | **open and close the options** |
| Right stick click, held | Right stick click, held | recentre the view |
| Both stick clicks together | Both stick clicks together | save |

Only the DualSense has been tried. The PC version is played in VR with the motion controllers only.

### In a match

On the *Choose Sides* screen, move your controller left or right before pressing Menu. If it stays in the middle, the
computer plays by itself (demo mode).

In the second half the teams change ends, as in the original game.

## Options

Hold the left stick down to open them. They are saved.

| Option | Choices |
|---|---|
| View | **tabletop** / first person |
| First person: turning | **automatic, to ball and goal** / right stick only |
| Pitch length | 80 cm to **5 m** |
| Pitch direction | lengthways (goal at far end) / **sideways (goals left / right)** |
| Pitch height | 20 cm to **1.1 m** below your eyes |
| Pitch distance | **10 cm** to 1.3 m |
| Stadium | pitch only / **pitch and stands** / everything |
| Fog | **off** / as in the game |
| Smooth edges, Sharpening, Resolution | Quest only; lower the resolution if the picture stutters |
| Load save | go back to one of your saves |

Bold = default. A few more settings, with their explanation, are in `games/GSS.ini` and `soccerslamvr.ini`.

## Good to know

- Menus, films and the *Hot Potato* and *Brawl* minigames are shown on a flat screen in front of you.
- In first person, goals, replays and cut-scenes go back to the tabletop view.
- PC and Quest saves are separate.
- First person moves you around quickly: if you are prone to motion sickness, start with the tabletop.
- Log file: `soccerslamvr.log`, next to the program on the PC, in `Android/data/com.soccerslamvr.quest/files` on the Quest.

## Credits

Uses the Khronos OpenXR loader (Apache 2.0) and, on the Quest, glslang. Their licences are in the `licenses` folder of the zips.
