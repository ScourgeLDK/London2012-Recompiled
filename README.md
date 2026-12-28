# Mario & Sonic London 2012 Recompiled

Play **your own copy** of *Mario & Sonic at the London 2012 Olympic Games* (Wii) natively on Windows. The game's code is translated and compiled on your PC, with no emulator.

> Fan project, not affiliated with Nintendo, SEGA or the International Olympic Committee. **Nothing from the game is included**: no disc image, code, art or music.

## What you need
- 64-bit Windows 10 or 11
- A graphics card with Vulkan 1.3
- Your own **European** copy of the game (`SIIP8P`) as an **`.rvz`** (or `.wia`). If it is inside a `.zip` or `.7z`, extract it first
  - `.wbfs`, `.iso` and `.ciso` files are encrypted and only work with the Wii common key, which is not included
- About 8 GB of free space

## How to play
1. Download `London2012-Recompiled.zip` from **Releases** and extract the whole folder. The green **Code** button and `London2012-Source-Code.zip` only contain source code and will not run the game.
2. Open `London2012.exe`.
3. Pick the file of your copy. Recompiling starts by itself. It runs only once, takes about 10 minutes on a good PC and needs no internet, because the compiler comes in the package.
4. When it finishes, press **Play**.

Windows may warn that the program is unrecognized, because it is not digitally signed.

## Features
- 360p to 8K, FSR 3.1 and anti-aliasing
- HD screens: the launcher redraws your own game's letters, buttons and event pictures at 4x (about 1 GB, made on your PC)
- The game in Brazilian Portuguese (menus, event instructions and advice), besides the six languages on the disc
- Resolutions up to 4K and beyond
- Frame rate: automatic, 30, 60, 120, 240 or unlimited (above 60, extra frames are drawn between the game's own)
- The game teaches and asks for moves using the buttons and stick of your controller (PlayStation, Xbox, Nintendo, or keyboard and mouse) instead of the Wii Remote
- No wrist strap warning screens at startup
- Up to 4 controllers on one PC
- Online rooms for up to 4 players with a 6-character code, on the same network or over the internet
- "Hold to repeat the button", for anyone who cannot press quickly
- Mods, save backups, and a launcher in 42 languages
- The launcher tells you when there is a new version and installs it, without opening a browser

## Known limits
- Online over the internet is new. It was tested through the real meeting service, but not yet between two homes. Some connections (mobile or shared ones) may block it.
- Privacy: PCs find each other through the public service [ntfy.sh](https://ntfy.sh) and learn their own address from a public STUN server (Cloudflare or Google). Addresses are sent encrypted and never shown or logged by the game. Those services see your IP, as any website does, and ntfy.sh keeps it in its logs for up to 60 days. After that the PCs talk directly, so each one has to use the other's IP. Share the code only with people you know, or choose "Same network only".
- Online was tested with 4 games running on one PC, not yet between different PCs.
- Everyone in a room must use the same version.
- Heavy events may drop below 60 fps on older processors.

## Source code, license and credits
The engine is a modified version of [lo12-recomp](https://github.com/adriadam10/lo12-recomp), by **adriadam10**, under the **GPL-3.0**. This project is therefore also GPL-3.0, and its complete source code, including the modified engine, is in `London2012-Source-Code.zip`, under **Releases**. See [CREDITS.md](CREDITS.md), [CHANGES.md](CHANGES.md) and [BUILDING.md](BUILDING.md).
