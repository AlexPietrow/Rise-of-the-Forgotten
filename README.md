# Rise of the Forgotten (RotF)

![Rise of the Forgotten](images/banner.png)

An unofficial fan mod that adds a 13th town to Heroes of Might and Magic III: Horn of the Abyss. The town is **Gród**, a Slavic town in the swamp, with its own creatures, heroes, buildings, spells, artifacts and music.

**Website with download and help: https://alexpietrow.github.io/Rise-of-the-Forgotten/**

This is a **beta** (version 0.42). Expect bugs, and please report them on [Discord](https://discord.gg/v3eUazBkd).

## What you need

- Heroes of Might and Magic III Complete
- [Horn of the Abyss](https://h3hota.com/en/download) **1.8.1, English or Russian** (RotF comes in the same language)
- The current HD Mod (HD+), with its launcher started at least once

Other versions and languages do not work yet. The installer checks this and tells you what is wrong.

## Install

1. Download `RotF_0.42_installer.exe` and start it. Windows may warn about an unknown publisher, because the installer is not signed. Click **More info**, then **Run anyway**.
2. Check the Heroes 3 folder (the one with `HotA.dll` in it) and click **Install**.
3. Start `HD_Launcher.exe`, choose **RotF HD.exe** in the list (the straw doll) and press **Play**.

Your normal Horn of the Abyss is not changed. Choose `h3hota HD.exe` in the launcher to play it as before.

**Mac:** run the installer inside the same Wine or Porting Kit app that your Heroes 3 is in.

## VCMI

RotF also comes as a mod for [VCMI](https://vcmi.eu) 1.8.0 or newer (Windows, macOS, Linux, Android, iOS). You need your own Heroes III Complete for it, but not Horn of the Abyss or HD Mod. It is in English, Polish and Russian, and follows the language you choose in the VCMI launcher. This version is new and has hardly been played yet.

1. Download [`vcmi/grod.zip`](https://github.com/AlexPietrow/Rise-of-the-Forgotten/raw/main/vcmi/grod.zip). Do not unpack or rename it.
2. Start the VCMI launcher, click **Import files** and choose `grod.zip`.
3. Start a new game and choose Gród as your town.

A few artifacts and buildings work differently there, see the [website](https://alexpietrow.github.io/Rise-of-the-Forgotten/#vcmi).

## Play

Start a new game and choose Gród as your town. On random maps Gród can also be rolled as a random town. Old saved games will not have the new things in them.

| Level | Creature | Upgrade |
|---|---|---|
| 1 | Broomling | Muckling |
| 2 | Drowner | Bolotnik |
| 3 | Wisp | Wisp Maiden |
| 4 | Wapa | Black Wapa |
| 5 | Kiteling | Planetnik |
| 6 | Noonwraith | Nightwraith |
| 7 | Kuronoga | Kuromora |

Some things to try:

- **Marzanna's Pyre** (in the town and on the map) gives your hero more movement for the rest of the week. It also sells the Marzanna Doll for 1000 gold. She stands in the Ammo Cart's place and slows all enemies by 1.
- **Bald Mountain** and the **Drowned Mill** are creature banks near Gród towns, where the guards stand in the middle and your army around them.
- **The Sacred Grove** stands near Gród towns too. Beat the Leshy and his trees and you get treasure, the Fern Flower, and a Leshy to hire every week. In the VCMI version you hire him at a second place, Leshy's Hollow.
- **Popiel's Tower** can stand anywhere on a random map. A Rat King guards the gold and an artifact there. Strike him with a sword and he splits in two, so bring archers or magic. He is not in the VCMI version yet.
- **Eleven new artifacts**, for example Raskovnik, which opens the gate in a siege, and the Fern Flower, which doubles what its hero finds on the map but withers if he goes home.

## Remove

Start the installer again and click **Remove RotF**. Horn of the Abyss stays as it was. Saved games made with RotF need the mod to load.

## Known issues

- RotF works in the online lobby if everyone in the game has the same version. Never play rated games with RotF: the [lobby rules](https://sites.google.com/view/hota-lobby-en/rules_gaming) do not allow software that changes the game, and you could be banned.
- The installer was tested in Wine, not yet on many Windows PCs.
- If the game crashes, please send `grod_log.txt` and `HD_CRASH_LOG.txt` from your Heroes 3 folder.

## Credits

Made by the RotF team. Not made or endorsed by the HotA Crew, the author of HD Mod, the VCMI team, or Ubisoft.

Most of the code was written with the help of Claude. The 3D models were made with Meshy, and the art with Gemini and ChatGPT. The town music was composed with Claude and is played with the free GeneralUser GS SoundFont by S. Christian Collins.

The download contains no HotA data file and no game exe; the installer builds what it needs from your own copy.
