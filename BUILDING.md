# Building

Download `London2012-Source-Code.zip` from **Releases** and extract it. It has the whole project, including the engine. Run the commands below in the extracted folder.

## Launcher (`launcher/`)
It only uses what comes with Windows (.NET Framework 4):

```powershell
pwsh -File launcher/london2012/compilar.ps1
```

The result goes to `launcher/london2012/app`. Add `-Testes` to run the tests.

## Engine (`motor/`)
It needs Rust 1.100.1, LLVM-MinGW, CMake, Ninja and SDL 3. In Git Bash:

```bash
RUST=/d/rust LLVM=/d/llvm-mingw SDL=/d/sdl3 bash ferramentas/montar-motor.sh
```

This builds the engine and the texture maker (`motor/crates/gx/examples/hdtex.rs`) and copies everything to `launcher/london2012/app/motor`.

To prepare the game without internet, put the three official Rust 1.100.1 files for `x86_64-pc-windows-gnu` in `app/motor/compilador`: `rustc`, `rust-std` and `rust-mingw` (`.tar.xz`). The published zip already has them.

The game's code is never generated here: each person generates it from their own copy.
