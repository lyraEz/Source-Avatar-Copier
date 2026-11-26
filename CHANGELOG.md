# Changelog

## 28.1.0 - 2026-11-26

The script is the v28.1.0 build, with these changes for the public repository:

- The server features (skin sync, shared names, skin requests, short share codes, Community, Chat, verified creators and presence) use one address, `Config.ServerUrl`, which replaces `Config.SyncUrl`. It is empty in this repository, so nothing is sent, and the window hides what can't work without it: the Community and Chat views, Post, the **Skin requests** switch and the verified creator themes. Share gives the full `LYRA3:` code.
- **Run again after a teleport** loads `src/avatar-copier.lua` from this repository in the next server.
- The **Discord invite pop-up** switch replaces the two start-up switches that only the author's loader used.
- The anime themes and their artwork are not included. The classic and seasonal themes are.
- Removed the pages, logs and notes only the author's test builds used, and code nothing called anymore (the same older helpers 25.0.1 removed, which had come back with the newer script).
- Comments were trimmed to the ones that explain fragile or game-specific code. The explanations are in `docs/`, with new pages for Home, Customize, Plugins, the server features and themes and languages.

Changes since 25.0.1, from the release notes:

- **28.1**: search by description in Community, a Verified tab and creator profiles, verified creator themes.
- **28.0**: instant Auto-load from a saved copy of its avatar, applied before the window is built; recently built and previewed avatars go on at once; user suggestions while typing in Copy Avatar; R6 or R15 pictures, and round pictures without the held gear; game coats such as Haki drawn on the copied avatar.
- **27.3**: "Same as the game" always uses the game's rig, Roblox's avatar panel opens once on the worn avatar, game-built copies and first-person bodies wear the copied avatar, layered clothing shows in pictures.
- **27.2**: a live connection for skin sync where the executor has `WebSocket.connect`.
- **27.1**: **Keep the game's clothes** and **Keep the game's items**, gear and avatar backgrounds in the shop, selecting and deleting several skins, shared names and badges.
- **27.0**: a new window: a side menu with every page, Home, Quick find, a theme gallery, a Back chip and To the top.
- **26.x**: the Plugins tab and Lyra Tools, short share codes and packs, the Community and Chat, themes, fonts, text size and six languages, emote slots and sets, the copied avatar in the Roblox menu, the leaderboard and Roblox's avatar panel, your name and badge on your screen, and many visual-only and game fixes. 26.0.1 removed the <kbd>R</kbd> left-hand copy, which flipped the character in games that reload on <kbd>R</kbd>. The free camera on <kbd>V</kbd> is gone too.
- **25.1 to 25.3**: the Customize tab, shop favorites, copying item IDs, catalog games keep the game's own clothes, and fixes for games losing their own animations.

## 25.0.1 - 2026-10-22

First public release of the source. The script is the v25.0.1 build, with these changes for the public repository:

- Released under the GNU General Public License, version 3 or later.
- The skin sync server is now `Config.SyncUrl`. It is empty in this repository, so skin sync is off until a server is set.
- The last Portuguese messages are now in English.
- Removed 33 functions, 3 variables and the `Config` keys `DoorsCameraFix`, `SpoofGameEvents` and `RestoreYourTagAfterRespawn` that nothing used anymore (an older apply path, camera, dummy and tool-protection helpers, and a name tag restore chain). Nothing the script does changes.
- `Store.write` no longer returns an error message together with a successful save. Callers only read the message after a failure, so nothing visible changes.
- Comments were trimmed to the ones that explain fragile or non-obvious code. The longer explanations moved to `docs/`, with one page per tab of the window.

Changes in the 25.0.1 build itself: saved skins accept HDR colours and particle acceleration, and effect values Roblox cannot rebuild are skipped instead of failing the whole skin.

## Earlier versions

Summaries come from the original release notes.

- **25.0.0**: skin sync between script users, a visual-only overlay mode that follows Evade's render rig, a fix for hovering and double jumps after a body change, lighter saving, and the shop's Limiteds filter and item ID search.
- **20.0.0**: skins keep their visual effects (particles, fire, sparkles, smoke, lights, trails and beams). An unused `__namecall` hook was removed.
- **15**: released as Avatar Studio. The updates that followed added reopening the hidden window by opening the Roblox menu 3 times, reopen hints limited to the methods that work on the device, shop emotes, folded advanced options, applied avatars kept in Recent, the interface size setting at the top of Settings with an 85% default, shop sub-filters, and your worn avatar in the Roblox menu.
- **14.7**: in-window toast notifications, resize animations and Creator page tweaks. 14.7.1 fixed toasts stretching to the full screen height.
- **14.6**: swap effect, visual timeline and a compact, resizable window.
- **14.5**: first version kept in source control.
