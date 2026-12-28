# Engine changes compared to lo12-recomp 1.0.0

- **Picture:** each texture coordinate follows the matrix given to the transform unit (XF), not the command processor's copy. Without this, projected shadows and glows were missing and the pool water had streaks.
- **Performance:** video commands are read on another processor core, as on the console, and effect programs are trimmed before they go to the graphics card. The game's threads are switched inside one Windows thread instead of being woken across processor cores. A picture that is slightly late is shown at once, instead of waiting for one more screen refresh. On Windows, the threads that make and show pictures run ahead of other programs, and the engine sleeps when the game has nothing to do instead of keeping a core busy.
- The memory for an event's models and HD pictures is set aside when the game starts, so loading an event no longer holds the picture for 30 to 60 milliseconds to ask for it.
- **Stalls as an event opens:** the specialised pipelines of the materials each event draws with (`crates/render/src/known.txt`) are made in the background from the start, at the lowest priority. Until now the first pictures of a scene were drawn with the generic pipeline, 0.1 to 0.2 s each on a Radeon RX 580. Materials and kinds of draw met for the first time are written down beside the pipeline cache (`materials.txt`, `kinds.txt`) for the next start.
- **Sound:** with no output device at startup, the engine keeps looking for one instead of staying silent.
- **HD textures:** the event pictures are enlarged by a small neural network (`crates/gx/examples/hdtex-net.bin`, 281 KB), trained only for this game with the scripts in `tools/hdtex-net`.
- **Frame rate:** 30, 60, 120, 240, unlimited, or automatic from the monitor. The game itself runs at up to 60; frames above that are drawn in between.
- **Online:** the game's clock and task switches can follow the game's own time, which keeps several copies identical. Rooms for 2 to 4 players, joined by code. Over the internet (`far.rs`): an encrypted meeting at a public service, UDP hole punching, and an encrypted tunnel between the PCs.
- **Controls:** up to 4 players with a full controller (the original gave the second player only A and B). Holding can repeat the button.
- **Player's controls in the game:** the Wii Remote pictures are replaced by the buttons and stick of the controller in use, and the wrist strap screens at startup are skipped.
- **Display:** HD textures, FSR, resolutions from 360p to 8K and several window sizes.
- **Setup:** uses the compiler included in the package, with no internet.
- **Look:** name, icon, colors and Portuguese in the pause menu. If the launcher is not open, the engine opens this project's launcher.
- **Portuguese:** with `LO12_GAME_LANGUAGE=pt`, the English menus, instructions and advice are shown in Brazilian Portuguese (`game-build/app/src/portuguese.txt`). Not in online rooms.
- **Title screen:** B alone opens the pause menu, where the game can be closed (`game-build/app/src/leave.rs`).
