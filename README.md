# PlayStation All-Stars Mod Studio

Make mods for the **PlayStation All-Stars Battle Royale PC port**: new looks for the fighters, props and weapons built in a
3D Workshop, changes to moves and rules, new stages and modes. Then press **Test in game** and play your mod right away.

![3D Workshop](prints/workshop.jpg)

> The Mod Studio is a companion app for the PC port ([allstars-port](https://github.com/samuelMadureira23/allstars-port)).
> It does **not** include the game. The parts of the game it edits are read from **your own copy**, on your PC, and
> they never leave it.

## Use it with an AI
The Studio is made to work **with an AI agent on your PC** (Claude Code, Codex...). Everything you can click is also an
operation the AI can call, through `modstudio-cli.exe` or MCP.
- **Live:** with the Studio open, you see the AI work. The right tab opens, the part moves, the color changes.
  You take turns, and Undo (Ctrl+Z) works for both of you.
- **Beyond the ready-made options (explorer kit):** the AI can go where the menus don't. It can look up the game's known
  functions and structures, watch values during a fight, react to events (hit, KO, spawn, round) and use a live console in
  the running game. That is how it builds things like a survival mode. Whatever works is saved as a recipe the Studio
  can reuse.
- **Mods that teach the Studio:** every mod you make carries its discoveries (the operations and recipes that built it).
  **Import discoveries** reads another person's mod and shows what is new. It tests each item in an isolated area and adds
  the ones that work to your Studio's catalog, credited to their author. Code from a mod is never run.
- Setup: **AI assistance › Set up AI** in the Studio. A website chat cannot work in the Studio; the AI has to run on your PC.

![AI assistance](prints/ia.jpg)

## What you can do
- **3D Workshop:** build a costume or a prop from simple shapes (box, sphere, cylinder...) or import a `.glb`. Ready-made
  parts and examples are included. Shape, color, paint, stickers and sounds.
- **Paint the game's fighters:** recolor a fighter's own costume, part by part.
- **Moves and poses:** change which weapon or stance a button uses, and the entrance, victory and defeat poses.
- **Gameplay:** change damage, speed, how long a super lasts, and which animation a move plays.
- **Stages:** move, hide or add objects; start from a stage template; build a whole new stage from Workshop parts;
  make a boss or stage character move in time with the fight.
- **Modes and rules:** your own match rules, chosen from menus (no code), with full-power and camera options. Change
  the Gun Game HUD too: its words, colors and position.
- **Test in game:** the game opens straight into a fight with only your mod turned on, using your pad 1. Play it, change
  something, click **Update the mod in the game**, and keep playing.
- **Mod Manager:** every mod turns on and off in the port's Mod Manager.
- **Translations:** translate the game's texts (menus, moves, stories) side by side with the original, with checks for
  missing marks and letters the game's font can't draw. The mod carries only your translation; each player's launcher
  builds the text from their own game.
- **Course:** step-by-step lessons with pictures, in English, Portuguese and French (Help › Course).
- **Your projects are safe:** deleting a project sends it to the Recycle Bin.
- **Share your projects:** zip the .asmod folder and send it; it carries no paths from your PC or your user name, and opens on the other person's PC with their own game.

## Requirements
- Windows 10 or 11 (64-bit).
- The **PlayStation All-Stars PC port installed** (version 0.7.6 or newer) and your game set up in its launcher.
  Every Mod Studio release says which port versions it works with (`studio_manifest.json`).

## Install
**From the launcher (recommended):** open the port's launcher › **Mods** › **Mod Studio**. On the first click it
downloads the Mod Studio version that matches your port, installs it in `<port folder>\ModStudio` and opens it.
If you never click it, nothing is downloaded.

**By hand:** download `ModStudio-win64.zip` from the [latest release](../../releases/latest) and extract it **inside your
port folder** (the one with the launcher), so you get `<port folder>\ModStudio\modstudio.exe`.

## Updates
- The launcher keeps the Mod Studio up to date on its own, and always picks the newest version that works with your port.
- When the port gets an update the Studio needs, a small Studio update comes with it.
- If the Studio is open when a new version arrives, it shows **Mod Studio X available · Update**. It closes, the
  launcher swaps the version and opens the Studio again.
- Your projects (`user\modstudio`) are never touched by an update.

![Update available](prints/update.png)

## What is in the download
`ModStudio-win64.zip` contains the app only (`modstudio.exe`, `modstudio-cli.exe`, `_internal\`, and the course in
`docs\`). It contains **no game files** (models, textures, audio, archives or executables from the game) and **no keys**.
Each release also has `studio_manifest.json` (Studio version and the port versions it supports) and `SHA256SUMS.txt`
(checksums). The launcher checks the zip's SHA-256 before installing.

## Reporting a problem
Open an issue with what you did, what you expected and what happened. Attach a screenshot and, if the game was involved,
`modstudio_teste.log` from the port's logs folder.

## Legal
This is a fan project, not affiliated with or endorsed by Sony Interactive Entertainment or SuperBot Entertainment.
PlayStation All-Stars Battle Royale and its characters belong to their owners. You need your own legally obtained copy
of the game.
