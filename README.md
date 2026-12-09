# Game2Web Alpha 0.7.1

Game2Web is a browser-based converter prototype for Windows game packages and RPG Maker projects. The current standalone app is **[Game2Web_Alpha_0.7.1.html](Game2Web_Alpha_0.7.1.html)**.

## Current prototype

- Import a game ZIP, project folder, or Enigma Virtual Box EXE.
- Inspect standard, uncompressed Enigma Virtual Box virtual filesystems.
- Detect RPG Maker MV, MZ, XP, VX, VX Ace, RPG Maker 2000/2003, and selected native-engine signatures.
- Export MV/MZ projects as a static web ZIP or one self-contained HTML file.
- Export XP/VX projects as a browser ZIP or experimental single-file HTML when a compiled mkxp-web-jspi runtime ZIP is supplied.
- Export supported RPG Maker projects to experimental RG34XX / PortMaster package templates when the appropriate Linux ARM64 runtime is supplied.
- ZIP exports stream existing compressed ZIP entries where possible.
- Single-file HTML output writes resources individually. Browsers with the File System Access save picker write the output incrementally.

## MV/MZ single-file behavior

- Classic scripts execute synchronously in the original index.html order and before the browser's window.onload event. This preserves the standard RPG Maker MV main.js startup hook.
- The project's own System.json game title is used for the browser document title when present.
- The original HTML metadata, viewport, styles, project JavaScript, plugin list, and click/touch event registrations are retained.
- The exporter does not copy DSaF-specific game settings into other projects; each game keeps its own database and plugin parameters.

A small mock MV project was exported and opened in Chromium. The test verified the project title, window.onload boot, plugin setup order, and a clickable event handler. This is a smoke test, not a full-game playthrough.

## XP/VX single-file behavior and requirements

- The XP/VX one-file export embeds the supplied WebAssembly engine and game files.
- Alpha 0.7.1 adds a missing-mapping safeguard that hides the loading spinner, a bounded retry path for failed asset requests, and visible startup diagnostics for JSPI/WebAssembly failures.
- It requires a compiled mkxp-web-jspi runtime ZIP containing the runtime index, mkxp.js, mkxp.wasm, the loader scripts, and gameasync/rgss.rb.
- The runtime uses JSPI and requires a compatible desktop browser. Some games' Ruby/RGSS scripts need conversion for mruby. VX Ace browser export is not supported.
- These loader safeguards have been syntax-checked and exercised with a small mocked asset-loader test, but a full XP game boot still requires a real compiled runtime and game.

## Important limitations

- This is an alpha, not a universal EXE-to-browser compiler. Native Windows code cannot be automatically converted into browser code.
- Enigma extraction currently handles the standard uncompressed VFS format. aPLib-compressed and legacy EVB variants are not yet handled.
- RPG Maker 2000/2003 are detected but do not yet have an integrated export adapter.
- Without streamed saving, the in-memory single-file fallback is limited to projects estimated at 64 MiB or less.
- PortMaster runtime graphics, audio, input, and memory use require testing on the actual handheld.

## How to use

1. Download [Game2Web_Alpha_0.7.1.html](Game2Web_Alpha_0.7.1.html).
2. Open it in a modern desktop browser.
3. Import a game folder or ZIP. For a supported Enigma package, import the EXE.
4. Choose the required export. XP/VX browser and single-file exports need the compiled runtime ZIP first.

## Runtime references

- XP/VX browser runtime source and build instructions: https://github.com/Dim145/mkxp-web-jspi
- XP/VX/VX Ace native runtime: https://github.com/mkxp-z/mkxp-z
- RPG Maker 2000/2003 engine: https://github.com/EasyRPG/Player

No prebuilt mkxp-web-jspi runtime ZIP is included. The upstream project currently has no published release archive, and the existing Actions artifacts are unavailable. The engine binaries (mkxp.js and mkxp.wasm) must be built from source.

Game files and third-party runtimes are not bundled. Use only games and runtimes you are authorized to use.
