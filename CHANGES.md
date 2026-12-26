# Engine changes compared to lo12-recomp 1.0.0

- **Picture:** each texture coordinate follows the matrix given to the transform unit (XF), not the command processor's copy. Without this, projected shadows and glows were missing and the pool water had streaks.
- **Performance:** video commands are read on another processor core, as on the console, and effect programs are trimmed before they go to the graphics card.
- **Online:** the game's clock and task switches can follow the game's own time, which keeps several copies identical. Rooms for 2 to 4 players, joined by code.
- **Controls:** up to 4 players with a full controller (the original gave the second player only A and B). Holding can repeat the button.
- **Player's controls in the game:** the Wii Remote pictures are replaced by the buttons and stick of the controller in use, and the wrist strap screens at startup are skipped.
- **Display:** HD textures, FSR, resolutions from 360p to 8K and several window sizes.
- **Setup:** uses the compiler included in the package, with no internet.
- **Look:** name, icon, colors and Portuguese in the pause menu. If the launcher is not open, the engine opens this project's launcher.
