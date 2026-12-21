<p align="center">
  <img src="assets/EchoPatch_Enhanced_Logo.gif" style="max-width:75%">
</p>

EchoPatch Enhanced is a fork of [EchoPatch](https://github.com/Wemino/EchoPatch) by Wemino. It gives F.E.A.R., Extraction Point and Perseus Mandate an extra layer of polish, with more bug fixes and refinements, while keeping the gameplay true to its original design.

It includes every EchoPatch feature. This page lists only what Enhanced changes or adds. For everything else, see the [EchoPatch README](https://github.com/Wemino/EchoPatch#readme).

**Built on the latest EchoPatch `main` branch**

## How to Install
> [!NOTE]
> Compatible with F.E.A.R. Ultimate Shooter Edition (Steam) and F.E.A.R. Platinum (GOG), including Extraction Point and Perseus Mandate.
>
> **Download** EchoPatchEnhanced.zip from the [latest release](https://github.com/pytlivyy/EchoPatch-Enhanced/releases/latest).
> Extract the zip into the game's folder, next to `FEAR.exe`. Setup otherwise follows the [EchoPatch instructions](https://github.com/Wemino/EchoPatch#how-to-install).

> [!WARNING]
> Installing over EchoPatch replaces it, and the zip's `EchoPatch.ini` overwrites yours, resetting your settings. To keep them, back up your `EchoPatch.ini` first. Options missing from an older ini use their defaults.

### Data Mods
Some fixes change the game's own animation data, so they ship as three arch00 files. The game loads them through its `Default.archcfg`, which needs a one-time edit per game. Updates only replace the archive files.

| Game | Copy into | Add to `Default.archcfg` |
|---|---|---|
| F.E.A.R. | the game's folder | `EchoPatch.arch00` as the last line |
| Extraction Point | the `FEARXP` folder | `../EchoPatch.arch00`, then `EchoPatchXP.arch00`, just before the `Game` line |
| Perseus Mandate | the `FEARXP2` folder | `EchoPatchXP2.arch00` just before the `Game` line |

Extraction Point loads the base game's `EchoPatch.arch00` through `../`, the same way it loads the base game's own archives. Placing the lines after the game's archives lets the fixes override the game's files, while loose files in the `Game` folder still override everything.

> [!NOTE]
> Building from source packs the `data` folder into these archives automatically and requires Python 3 on the `PATH`.

## New Options
Added to `EchoPatch.ini`. All are enabled by default.

| Option | Section | What it does |
|---|---|---|
| `PlayerAnimationFixes` | `[Fixes]` | Fixes player body animation bugs, like run animations freezing after a kick or playing in the air |
| `UnifyWeaponCameraPosition` | `[Display]` | Keeps the camera in the same spot for every weapon. When disabled, the shift is eased instead |
| `FixCameraPitchSnap` | `[Display]` | Eases the view instead of snapping it up when crouching or moving while looking down |

## Changelog
Changes are grouped by what they change:
- **Game Bug Fixes**: bugs in the original games.
- **EchoPatch Fixes**: bugs in EchoPatch's own features.
- **EchoPatch Enhancements**: improvements to existing EchoPatch features.
- **Enhancements**: improvements to the games that are new in Enhanced.
- **Additions**: new features.
- **Data Mod Fixes**: fixes to the game's own data files. These need the one-time [Data Mods](#data-mods) setup.

All changes below are in the `main` branch. Each release's notes list the changes it includes.

🟢 = also merged into EchoPatch. Games are noted where a fix doesn't apply to all three.

**Game Bug Fixes**
- The view jumping when switching to the Shotgun, Chain Lightning Gun, SMG, Minigun or Laser Carbine, and bumping when switching weapons while crouched [`UnifyWeaponCameraPosition`].
- The view snapping up when crouching or starting to move while looking down [`FixCameraPitchSnap`].
- The next weapon flashing in the previous weapon's hands when switching quickly [`WeaponFixes`].
- The player's shadow snapping to the next weapon's pose when switching [`WeaponFixes`].
- Run animations freezing on their last frame, or stopping and restarting, after a kick [`PlayerAnimationFixes`].
- Running or walking off a ledge playing the run animation in the air instead of the fall animation [`PlayerAnimationFixes`].
- A weapon melee playing before the slide kick when looking down [`PlayerAnimationFixes`]. *XP, XP2*
- 🟢 Doors placed at an angle, like many double doors, refusing to open or close, or swinging into the player, players getting stuck in doors, and doors staying shut when used while touching them [`FixDoorCollision`].
- Weapon model's reload animation restarting before the arms finish, making the SMG magazine disappear at the end of a reload [`WeaponFixes`].
- Weapon model's animation restarting when crouching or standing up during a reload [`WeaponFixes`].

**EchoPatch Enhancements**
- **Custom FOV rebuilt**, up to 110. Moving the camera forward to keep the weapon in frame, as EchoPatch's Custom FOV does, stretches whatever is nearest the camera. Enhanced keeps the camera at the player's eyes and draws the arms and weapon exactly as they look at the game's default FOV of 70, the framing every weapon model and animation was made for:
  - Weapons keep their original shape at any FOV, with no stretched hands or weapon backs.
  - Details meant to stay on screen stay there, like the Laser Carbine's ammo counter, which otherwise drops out of view above 90.
  - Parts of reloads meant to stay off screen stay hidden, like the Penetrator's magazine swinging back up.
  - Looking down, your legs look more accurate. With EchoPatch's Custom FOV pushing the camera forward, you see them from in front of your body: the thigh starts right under the camera and looks short and wide, dropping almost straight down to the boot. In Enhanced, seen from your eyes, the thigh runs naturally from the bottom of the screen to the boot at its true size and place, with the arms and weapon in front of it instead of clipping through it.
  - The arms and weapon cast true-size shadows.
  - The camera never sits ahead of the body or closer to walls than the game intends.

**Additions**
- Data mod archives for fixes to the game's animation data. See [Data Mods](#data-mods).

**Data Mod Fixes** ([setup](#data-mods))
- Missile launcher crouched reload missing its second and third sounds.
- Minigun trigger finger letting go while firing, and never pressing the trigger when crouched. *XP, XP2*
- Shotgun pump lagging behind the hand when cocking.
- SMG not ejecting casings while aiming or on the first and last round of a burst, and ejecting extra casings during long bursts.
- SMG delay before the first shot when crouched and aiming.
- G2A2 ejecting one casing for a two-round burst.
- Crouched reloads out of step with the standing ones (Shotgun, G2A2, Type-7, VES advanced rifle), causing doubled or missing reload sounds.
- Penetrator crouched reload sounds playing at the wrong time.
- Laser carbine battery misaligned during reloads. *XP, XP2*

## Reporting Issues
Every Enhanced code change shows a popup if it fails to apply. If data mod fixes don't seem to work, check the `Default.archcfg` lines in [Data Mods](#data-mods) first. If something goes wrong, enable `ConsoleEnabled` and raise `DebugLevel` in `EchoPatch.ini`, reproduce the issue, and attach the log to an [issue](https://github.com/pytlivyy/EchoPatch-Enhanced/issues).

## Credits
- [Wemino](https://github.com/Wemino) for EchoPatch, which this project is built on.
- See the [EchoPatch credits](https://github.com/Wemino/EchoPatch#credits) for the libraries and research EchoPatch uses.
