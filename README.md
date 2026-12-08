# Game2Web Alpha 0.4

Game2Web is a browser-based converter prototype for Windows game packages and RPG Maker projects.

## Current prototype

- Import a game folder or ZIP.
- Inspect supported Enigma Virtual Box (EVB) executables and extract standard, uncompressed EVB virtual filesystems.
- Detect RPG Maker MV, MZ, XP, VX, VX Ace, and RPG Maker 2000/2003 signatures.
- Export RPG Maker MV/MZ projects as a static web ZIP or a single self-contained HTML file.
- Export MV/MZ projects to an experimental PortMaster package when a compatible Linux ARM64 NW.js runtime archive is supplied.
- Export XP/VX projects for the browser when a compiled mkxp-web-jspi runtime ZIP is supplied.
- Export XP/VX/VX Ace projects to an experimental PortMaster package when a compatible Linux ARM64 mkxp-z runtime is supplied.

## Important limitations

- This is an alpha, not a universal EXE-to-browser compiler. Native Windows code cannot be converted automatically into browser code.
- EVB extraction currently handles the standard uncompressed VFS format. aPLib-compressed and legacy EVB variants are not yet handled.
- RPG Maker XP/VX browser export requires a separately compiled mkxp-web-jspi runtime. Ruby scripts may need per-game compatibility work. VX Ace browser export is not supported by the current web adapter.
- RPG Maker 2000/2003 are detected but do not yet have an integrated export adapter.
- MV/MZ single-file HTML export is supported; it embeds game files and loads assets on demand.
- PortMaster packages require user-supplied ARM64 runtimes. Hardware compatibility and full playthroughs have not yet been verified.

## How to use

1. Download and extract `Game2Web_Alpha_0.4.zip`.
2. Open `Game2Web_Alpha_0.4/index.html` in a modern desktop browser.
3. Import a game folder or ZIP. For Enigma-packed games, import the EXE.
4. Review the detected engine and available export buttons.
5. Supply the requested runtime archive for exports that require one.

## Runtime references

- XP/VX browser runtime: https://github.com/Dim145/mkxp-web-jspi
- XP/VX/VX Ace native runtime: https://github.com/mkxp-z/mkxp-z
- RPG Maker 2000/2003 engine: https://github.com/EasyRPG/Player

The app does not bundle proprietary game files or third-party runtimes. Use only games and runtime files you are authorized to use.
