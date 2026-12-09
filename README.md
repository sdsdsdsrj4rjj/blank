# Game2Web Alpha 0.5

Game2Web is a browser-based converter prototype for Windows game packages and RPG Maker projects. The current standalone app is **Game2Web_Alpha_0.5.html**.

## Current prototype

- Import a game ZIP, project folder, or Enigma Virtual Box EXE.
- Inspect standard, uncompressed Enigma Virtual Box virtual filesystems.
- Detect RPG Maker MV, MZ, XP, VX, VX Ace, RPG Maker 2000/2003, and selected native-engine signatures.
- Export MV/MZ projects as a static website ZIP or one self-contained HTML file.
- Export XP/VX projects as a browser ZIP or experimental single-file HTML when a compiled mkxp-web-jspi runtime ZIP is supplied.
- Export supported RPG Maker projects to experimental RG34XX / PortMaster package templates when the appropriate Linux ARM64 runtime is supplied.
- ZIP exports now pass through existing ZIP-compressed entries instead of fully expanding every input file in memory.
- Single-file HTML output streams files individually. On browsers with the File System Access save picker, the HTML is written incrementally rather than held as one enormous JavaScript string or ZIP buffer.

## XP/VX single-file requirements

The XP/VX one-file export embeds the supplied WebAssembly engine and the game's data in the generated HTML. It still needs a **compiled** mkxp-web-jspi runtime ZIP containing at least:

- `index.html`
- `mkxp.js`
- `mkxp.wasm`
- `gameasync/rgss.rb`
- `js/localforage.min.js`, `js/drive.js`, `js/dpad.js`, and `js/webbgm.js`

The runtime project uses JSPI. Use a compatible desktop browser (the runtime project's documented minimums are Chrome/Edge 137+ or Firefox 153+). Mobile-browser support is not assumed. Some games' Ruby/RGSS scripts may need conversion for the runtime's mruby environment. The single-file XP/VX adapter is experimental and has not been validated against a complete commercial game here.

## Important limitations

- This is an alpha, not a universal EXE-to-browser compiler. Native Windows code cannot be automatically converted into browser code.
- Enigma extraction currently handles the standard uncompressed VFS format. aPLib-compressed and legacy EVB variants are not yet handled.
- VX Ace browser export is not supported by the current web adapter.
- RPG Maker 2000/2003 are detected but do not yet have an integrated export adapter.
- If the browser does not support streamed save-to-file, the single-file builder limits its in-memory fallback to projects estimated at 64 MiB or less to reduce the risk of tab crashes.
- PortMaster runtime graphics, audio, input, and memory use still require testing on the actual handheld. A package being generated does not prove it boots.

## How to use

1. Download `Game2Web_Alpha_0.5.html`.
2. Open it in a modern desktop browser.
3. Import a game folder or ZIP. For a standard supported Enigma package, import the EXE.
4. Check the engine detection report and choose an available export.
5. For XP/VX browser or single-file exports, select your compiled mkxp-web-jspi runtime ZIP first.

## Runtime references

- XP/VX browser runtime: https://github.com/Dim145/mkxp-web-jspi
- XP/VX/VX Ace native runtime: https://github.com/mkxp-z/mkxp-z
- RPG Maker 2000/2003 engine: https://github.com/EasyRPG/Player

Game files and third-party runtimes are not bundled. Only export games and assets you are authorized to use.
