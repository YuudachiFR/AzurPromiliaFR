# Azur Promilia — French Translation Patch (unofficial)

A small Windows tool that puts **French** text into the Japanese PC version of
*Azur Promilia*, and can put the original Japanese back at any time.

> **Language:** I currently translate into **French only**. Other languages are not
> planned for now.

> **Unofficial.** This project is not affiliated with, endorsed by or supported by
> Yostar, Manjuu or any rights holder of *Azur Promilia*. Modifying game files may go
> against the game's terms of service. Use it at your own risk.

---

## Download

Get **`AzurPromiliaFR.exe`** from the [latest release](../../releases/latest).
It is a single executable: no installer and nothing else to download.

Windows SmartScreen or your antivirus may warn about it, because the exe is not
code-signed. Only download it from this repository's Releases page.

## How to use

1. **Close the game _and_ the launcher.** The patcher refuses to change anything while
   `AzurPromiliaJP.exe` or `AZUPRO_JP_Gamelauncher.exe` is running.
2. Run `AzurPromiliaFR.exe`. The default game folder is `D:\YostarGames\AZUPRO_JP`.
   If yours is elsewhere, use **Parcourir** to pick the folder that contains
   `AzurPromiliaJP.exe`.
3. Click **Installer le français** (install French).
4. Start the game **directly** with `AzurPromiliaJP.exe`. The launcher's
   *repair / verify files* feature puts the Japanese files back.

To go back to Japanese, close the game and launcher, then click
**Restaurer le japonais** (restore Japanese).

After a game update, open the patcher and click **Installer le français** again.

## How it works

The game keeps almost all of its text in a single data file in its local asset cache.
When you install, the patcher:

1. finds that file and checks that it is the expected game data;
2. makes a **verified backup** of the original in `%LOCALAPPDATA%\AzurPromiliaFR`;
3. adds the French lines to the end of the file and points the game's text table at
   them. The original Japanese lines stay inside the file, untouched;
4. writes a small marker, so the exact original can be rebuilt later;
5. checks the result **before** writing anything. If the patched file would not give
   back the exact original byte for byte, nothing is written.

Restoring rebuilds the original from that marker, or from the backup if needed, and
checks that the result is **byte-identical** to the original.

What the patcher does **not** do:

- it does not modify the game executable, the launcher or any other file;
- it does not interact with the anti-cheat in any way: no hooking, no injection, no
  memory access;
- it sends nothing about you or your account anywhere. Its only network request is
  the update check against this repository's public releases.

## Updates

At startup, and when you click **Vérifier les MAJ**, the patcher checks this
repository's latest release:

- **Translation updates** download only the new translation catalog. The patcher then
  offers to reinstall it into the game in one click.
- **Patcher updates** download the new exe, swap it in and restart.

Each release carries a `manifest.json` listing the SHA-256 of every file. A download
that does not match is discarded.

## Translation status

- About **68,000** lines are translated so far: menus, items, skills, quests and
  dialogue.
- More lines are being added, in particular recent dialogue and tutorial text.
- The translation is made with a **local AI model** and then checked automatically.
  Lines whose formatting tags (colors, placeholders) do not survive translation are
  rejected.
- Some text is still in Japanese:
  - lines the checks rejected;
  - a few interface elements that are stored somewhere else in the game.

Found something still in Japanese, or a bad translation? Open an
[issue](../../issues) with a screenshot.

The translation catalog contains **only French text**. Japanese lines are referenced by
a hash, so no game text is redistributed.

## Logs and bug reports

Everything the patcher does is logged in detail: paths, file sizes and hashes, step
timings, network requests and full errors. The log is here:

```
%LOCALAPPDATA%\AzurPromiliaFR\logs\patcher.log
```

The **Ouvrir les logs** button opens that folder. Attach `patcher.log` when you report a
problem.

## Source code

The patcher is distributed **as a binary only**. Its source code is not published, and
this repository holds only the documentation and the releases. See [LICENSE](LICENSE).

## Disclaimer

*Azur Promilia* and all related names and trademarks belong to their respective owners.
This repository does not distribute any game files or assets. You are responsible for
how you use this tool.
