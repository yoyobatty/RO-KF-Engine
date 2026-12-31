# 64-bit engine for Red Orchestra, Darkest Hour, Killing Floor and UT2004

Built files only, there's no source code here. You need the game itself, on Steam or for UT2004 any install of it.

Everything is on the **[Releases](https://github.com/yoyobatty/RO-KF-Engine/releases/latest)** page. Grab the one you need:

| File | What it's for |
|---|---|
| `ro-engine-windows-...zip` | Red Orchestra: Ostfront 41-45 and Darkest Hour |
| `kf-engine-windows-...zip` | Killing Floor |
| `ut-engine-windows-...zip` | Unreal Tournament 2004, goes on top of 3369 or OldUnreal's 3374 |
| `mapport-...zip` | For mappers: moves maps between UT2004, Killing Floor and Red Orchestra |
| `ro-linux-server-...zip` | Red Orchestra and Darkest Hour servers on Linux |
| `kf-linux-server-...zip` | Killing Floor servers on Linux |
| `ro-linux-client-...tar.xz` | Red Orchestra on Linux without Proton, still a test. Darkest Hour isn't ready on it yet, use Proton for that one |
| `kf-linux-client-...tar.xz` | Killing Floor on Linux without Proton, still a test |
| `dh-server-speedup-windows-...zip` | Faster server script for Darkest Hour servers on Windows, still a test |
| `kf-server-speedup-windows-...zip` | Faster server script for Killing Floor servers on Windows, still a test |
| `kf-server-speedup-linux-...zip` | The same for Killing Floor servers on Linux |

## Install

1. Close the game, unzip the whole thing somewhere and run `Install.bat`. It finds the game through Steam, or asks where
   it is.
2. Start Steam, then start the game with `play-ro.bat`, `play-dh.bat` or `play-kf.bat` in the game's folder. The editor
   has its own, like `edit-kf.bat`. UT2004 doesn't need Steam running, that one is `play-ut.bat`. There's a shortcut on
   your desktop too, like "Killing Floor 64-bit".

It all goes into a new `System64` folder, `SystemPatched` for UT2004. The game's own files stay as they are, and starting it from Steam still gets you
the normal game. `Uninstall.bat` takes ours out again. It's in the game's `EnginePatch` folder too, so you can delete the
folder you unzipped.

Mods go into `System` like always, with their inis. If a mod's ini is in `System64` too, that one counts.

UT2004: you can join 3369 and 3374 servers with it, and players on those can join yours. It makes its own settings the
first time you start it, so set up your name and keys again.

Darkest Hour: ours and the normal one use the same settings file. If the normal one stops with "Can't find file for package
'D3D11Drv'", an older version of ours left Direct3D 11 in there. Get the newest one, start it once and close it again.

Windows may say "Windows protected your PC" because the file comes from the internet. Click **More info**, then
**Run anyway**. The installer is plain text (`enginepatch.ps1`), you can open it in Notepad and see what it does.

## Updating

Run `update-kf.bat`, `update-ro.bat` or `update-ut.bat` in the game's folder, next to the play ones. It gets the newest
version from here. If you don't have that file yet, run `Update.bat` from the folder you unzipped or the `Install.bat` of a
newer zip once.

On Linux there's no updater. For the Linux client and server get the new file and unpack it over the old one, your
settings stay. Stop the game or server first.

## Servers with VAC

You can join them like in the normal game. This is a changed engine though, and Valve's rules allow bans for changed game
DLLs. We don't know of anyone who got one for this, and players say VAC does nothing in these games. Only Valve knows for
sure, so it's your call. Start the normal game from Steam if you don't want any risk. To get a warning before you join
one, set `WarnAboutVAC=True` under `[Engine.GameEngine]` in the game's ini in
`System64` (for Darkest Hour that's `DarkestHour\System\DarkestHour.ini`).

Don't copy our files into the game's own `System` folder. That's the normal game, and it does join VAC servers.

## Linux

Steam has native Linux versions of these games, but the zips work on the Windows version. Pick a Proton version in the
game's Properties > Compatibility, let Steam download it, then run `./linux.sh` from the zip in a terminal and paste the
launch option it prints into Steam.

There's also a client that runs on Linux without Proton. It's early, few people have tried it. Unpack the `linux-client`
file into the game's folder and run `bash linux-client.sh` there.

It draws with Direct3D 11 through DXVK. There's also a Vulkan renderer that takes less CPU, you turn it on in Settings >
Display > Render Device. It's new, so if something looks off, pick Direct3D 11 there again.

Hosting a server on Linux doesn't need Proton. Get the `linux-server` zip and unzip it into the server's folder, the one
with `Maps` and `System` in it. The readme inside has the rest.

## Found a bug?

Open an [issue](https://github.com/yoyobatty/RO-KF-Engine/issues) and say which game, which map and what you did. If it crashed, add the
game's log from `System64` (`RedOrchestra.log` or `KillingFloor.log`), or `SystemPatched\UT2004.log` for UT2004. Take a look through it first, logs can have your
Windows user name in them.

The games and their engine belong to Epic Games and Tripwire Interactive. [LICENSES.txt](LICENSES.txt) has the licenses of
the other things in the zips.
