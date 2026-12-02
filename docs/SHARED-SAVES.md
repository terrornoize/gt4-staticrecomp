# Shared save library (several PCs)

Saves > **Shared folder** > **Choose shared folder…** keeps the saves and replays of both games in a folder
that several PCs share, for example `C:\Users\<you>\OneDrive\SaveGames\gt4-staticrecomp`. The choice is stored per PC in
`settings.toml` as `[install] library_path`.

## What goes where

| In the shared folder | Stays on each PC |
|---|---|
| `games\<id>\Saves` (active save, slots, `.backup` copies) | settings, controls, wheel (`%APPDATA%\GT4Recomp\config`) |
| `games\<id>\Replays` | card backups (`games\<id>\backups`, about 8 MB each) |
| `games\<id>\in-use.json` while a PC plays | the runtime card (`<install>\data\games\<id>\runtime\card.ps2`) |

## Choosing the folder

- A game whose library in the shared folder is still empty gets a **copy** of this PC's saves and replays.
- A game that already has saves there (another PC put them there) **uses those**; this PC's library is left where it was.
- Nothing is moved or deleted. **Use this PC's folder** goes back to the local library and leaves the shared folder as it is.

So: choose the folder on the PC that has the saves first, let it sync, then choose the same folder on the other PCs.

## Safety rules

- **Stale card.** Before each Play the launcher used to harvest the runtime card left by the last run. With a shared
  library that card can be older than the library (another PC saved meanwhile). The launcher now records the SHA-256 of the
  card it wrote or harvested (`card.ps2.harvested`) and harvests only a card the game changed since then (a run whose
  harvest did not happen). This applies with or without a shared folder.
- **Superseded save.** A card with no record (left by a launcher from before this feature) is harvested, but a harvest
  never puts back a save the library already replaced: when the card's game save is identical to a copy in
  `Saves\.backup` or `Saves\Active\.replaced`, it is left alone (`Report::stale_on_card`). Without this, the first Play
  on a PC that last ran the old launcher put that PC's old save back over the newer one from another PC (2026-11-25).
  - The save's modified time on the card is **not** usable for this. The game writes the hour in its own time zone (8 hours
    ahead of the owner's) without moving the date, so a save made at 23:46 read "Dec 1 07:46", earlier than the "Dec 1
    09:26" of the save made at 01:26 that morning. A first fix compared those times and kept a whole evening's progress
    out of the library (2026-12-01; recovered from the card backup in `games\<id>\backups`).
- **Folder not there** (OneDrive not signed in, drive missing): the launcher shows this PC's library but refuses Play, so
  the progress does not split between two places.
- **Another PC is playing**: `in-use.json` names the PC that started the game; it is removed after the harvest. Play on
  another PC warns once; a second Play press starts anyway (for a PC that crashed and left the file behind). Cloud sync
  takes time, so this is a warning, not a lock.

## OneDrive tips

- Right-click the folder > **Always keep on this device**, so the files are never cloud-only placeholders.
- Wait for the sync icon to turn green before playing on another PC.

## Code

`launcher/crates/gt4l-core/src/shared_library.rs` (folder check, copy, card record, in-use marker),
`paths.rs` (`UserDirs::with_shared_library`), `config.rs` (`library_path`), `gt4l-tauri/src/state.rs`
(`open_libraries`), `saves.rs` (`prepare_card`, `harvest_card`), `commands.rs` (`play`, `library_state`,
`choose_library_folder`, `reset_library_folder`), `ui/js/pages/library.js` (`mountSharedFolder`).
