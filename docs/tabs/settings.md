[Docs](../README.md) / Tabs / **Settings**

# <img src="../assets/icons/settings.png" width="40" alt=""> Settings

> The defaults work for most people. Change only what you need.

That is the first line of the tab, and it is true: you can use the script without ever opening this page. Every change is saved right away and kept for the next run. **Quick find** (the search in the window's header, <kbd>Ctrl</kbd>+<kbd>K</kbd>) finds any setting by name and takes you to it.

Each setting name below links to the line in the script that creates its control. The last column links to the code that reads it.

## Window

| Setting | Default | What it does | Read by |
| --- | --- | --- | --- |
| [Interface size](../../src/avatar-copier.lua#L13134 "Makes the window and its text smaller or larger. Auto fits your screen.") | 85% | Scales the window and its text: **Auto**, or 70% to 130%. Auto is 94% on small screens and 100% elsewhere. | [`UI.scale`](../../src/avatar-copier.lua#L9587-L9592) |
| [Window size](../../src/avatar-copier.lua#L13136 "Drag the corner at the bottom right of the window to resize it.") | Automatic | Drag the grip in the bottom-right corner of the window to resize it. **Reset** brings back the automatic size and 85%. | [`UI.layout`](../../src/avatar-copier.lua#L9593-L9722) |

## Look

| Setting | Default | What it does | Read by |
| --- | --- | --- | --- |
| [Language](../../src/avatar-copier.lua#L13143 "The language of this window. Automatic follows your Roblox language.") | Automatic | English, Português, Español, Русский, Bahasa Indonesia or Tiếng Việt. Automatic follows your Roblox language. See [Themes and languages](../features/themes-and-languages.md). | [`Lang.load`](../../src/avatar-copier.lua#L2853-L2873) |
| Theme | Lavender | The window's colours, picked from a gallery of small pictures of the window. | [`UI.setTheme`](../../src/avatar-copier.lua#L19641-L19657) |
| [Theme decorations](../../src/avatar-copier.lua#L13150 "Shows the pieces a seasonal or verified theme puts around and inside the window.") | On | The pieces Halloween and Christmas put around the window. | [`UI.Decor.apply`](../../src/avatar-copier.lua#L19852-L19961) |
| [Font](../../src/avatar-copier.lua#L13151 "The letters used everywhere in this window. Each one is shown in its own font.") | Builder Sans | Builder Sans, Gotham, Nunito, Ubuntu, Fredoka One or Patrick Hand. | [`UI.setFont`](../../src/avatar-copier.lua#L19658-L19669) |
| [Text size](../../src/avatar-copier.lua#L13155 "Makes every text in this window smaller or larger.") | 100% | 80% to 130%, for every text of the window. | [`UI.restyle`](../../src/avatar-copier.lua#L19574-L19640) |

## Avatar

| Setting | Default | What it does | Read by |
| --- | --- | --- | --- |
| [Copy animations](../../src/avatar-copier.lua#L13158 "Also copy the avatar's idle, walk, run and jump animations.") | Off | Also copies the avatar's idle, walk, run, jump, fall, climb and swim animations. | [`App.applySnapshot`](../../src/avatar-copier.lua#L4851-L4860) |
| [Keep avatar after respawn](../../src/avatar-copier.lua#L13159 "Puts your avatar back on when you respawn.") | On | Puts the avatar back on every new character. | [`F.reapply`](../../src/avatar-copier.lua#L6675-L6679) |
| [Hide my avatar until the copy is on](../../src/avatar-copier.lua#L13160 "After a respawn, a teleport or Auto-load, your own avatar stays hidden on your screen") | On | After a respawn, a teleport or Auto-load your own avatar stays hidden on your screen until the copied one is on (a few seconds at most). | [`Cover.begin`](../../src/avatar-copier.lua#L3219-L3228) |
| [When the game changes your avatar](../../src/avatar-copier.lua#L13161 "Catalog games and morphs change your avatar themselves.") | Take mine off | What happens when a catalog game, a morph or an outfit loader changes your avatar: take the copied one off (Undo puts it back), put it back on, or do nothing. | [`Repair.gameChanged`](../../src/avatar-copier.lua#L3736-L3797) |
| [Keep the game's clothes](../../src/avatar-copier.lua#L13165 "A shirt, pants or T-shirt the game puts on you") | On | A uniform the game puts on you stays under the copied avatar, in place of the avatar's own shirt, pants or T-shirt. | [`Appearance.keepsClothing`](../../src/avatar-copier.lua#L3819-L3826) |
| [Keep the game's items](../../src/avatar-copier.lua#L13166 "Items the game puts on your character (a hammer on your back, a team hat)") | On | Items the game puts on your character stay on; only your own avatar's items come off. | [`Appearance.keepsItem`](../../src/avatar-copier.lua#L3827-L3835) |
| [Reset to the game's avatar](../../src/avatar-copier.lua#L13167 "Respawns your character so the game puts its own avatar back") | | Respawns you with the avatar the game gives you, with nothing from the copier left on it. The copied avatar stays in the timeline. | [`App.cleanReset`](../../src/avatar-copier.lua#L4967-L5002) |
| [Skin requests](../../src/avatar-copier.lua#L13171 "Script users in your server can ask for the skin you wear") | On | Only with a server (see [Server features](../features/server.md)). Script users in your server can ask for the skin you wear; you accept or decline each one. | [`Sync.requests`](../../src/avatar-copier.lua#L19380-L19410) |

The **Skin requests** switch only shows when `Config.ServerUrl` is set.

## Name and badge

| Setting | Default | What it does | Read by |
| --- | --- | --- | --- |
| [Name on your screen](../../src/avatar-copier.lua#L13173 "Copied: the name of the player whose avatar you wear. Custom: the names you type below.") | Off | **Copied** shows the name of the player whose avatar you wear; **Custom** the display name and username you type. Shown in the Roblox leaderboard, the Roblox menu, Roblox's avatar panel, the chat and over your head, on your screen only. | [`Ident.refresh`](../../src/avatar-copier.lua#L18566-L18589) |
| [Verified badge](../../src/avatar-copier.lua#L13192 "Roblox's verified badge next to your name.") | Off | Roblox's verified badge next to that name. **Copied** only when the player whose avatar you wear is verified. | [`Ident.refresh`](../../src/avatar-copier.lua#L18566-L18589) |

## Notifications

| Setting | Default | What it does | Read by |
| --- | --- | --- | --- |
| [Show notifications](../../src/avatar-copier.lua#L13198 "Small pop-ups in the bottom-right corner, such as avatar cycle switches.") | On | The small pop-ups in the bottom-right corner (cycle switches, the hidden-window hint…). Off hides them all. | [`App.toast`](../../src/avatar-copier.lua#L2931) |
| [Quick guide on Home](../../src/avatar-copier.lua#L13199 "Shows the 3 steps to copy an avatar on the Home page.") | On | The 3-step guide to a first copy on [Home](home.md). | [`UI.layoutHome`](../../src/avatar-copier.lua#L10524-L10574) |

## Starting the script

| Setting | Default | What it does | Read by |
| --- | --- | --- | --- |
| [Discord invite pop-up](../../src/avatar-copier.lua#L13201 "Shows the Lyra Discord invite at most twice.") | On | The Lyra Discord invite shows at most twice: 5 minutes into the first session, then a minute into the 10th run after that. Off: never. | [`UI.schedulePromo`](../../src/avatar-copier.lua#L15200-L15224) |
| [Run again after a teleport](../../src/avatar-copier.lua#L13202 "Starts the script by itself in the next server when a game or script teleports you") | Off | When a game or script teleports you (rejoin, server hop), the next server runs the script again by itself. Needs `queue_on_teleport`. | [`App.queueTeleport`](../../src/avatar-copier.lua#L2955-L2962) |

**Run again after a teleport** queues a line that loads `src/avatar-copier.lua` from this repository with `game:HttpGet` in the next server. Turning the switch off also cancels a run already queued: the line reads `LyraAvatarStudio_teleport.txt` first and does nothing when it says `auto_teleport=0`.

## Open & close

| Setting | Default | What it does | Read by |
| --- | --- | --- | --- |
| [Start hidden](../../src/avatar-copier.lua#L13209 "The window stays closed when the script runs. It is skipped if nothing could reopen the window.") | Off | The window stays closed when the script runs. Skipped when nothing could reopen it. | [`UI.buildShell`](../../src/avatar-copier.lua#L9387-L9548) |
| [Floating button](../../src/avatar-copier.lua#L13212 "Shows a draggable button while the window is closed.") | On | A draggable button that brings the window back while it is hidden. | [`UI.effects`](../../src/avatar-copier.lua#L9834-L9841), [`UI.closeHub`](../../src/avatar-copier.lua#L9925-L9943) |
| [Reopen with the Roblox menu](../../src/avatar-copier.lua#L13213 "While the window is hidden, open and close the Roblox menu 3 times in a row") | On | While the window is hidden, open and close the Roblox menu 3 times within 5 seconds (<kbd>Esc</kbd> on PC, the Roblox logo on phones). Works without chat or a keyboard. | [`UI.watchMenu`](../../src/avatar-copier.lua#L15129-L15147) |
| [Hub shortcut](../../src/avatar-copier.lua#L13214 "Tap, then press a key to change it. Esc cancels.") | <kbd>RightControl</kbd> | Shows or hides the window. Tap it, then press the new key. <kbd>Esc</kbd> cancels. | [`UI.inputs`](../../src/avatar-copier.lua#L15148-L15196) |

The **How to reopen the window** card shows, live, which ways back work on this device. See [The window](../features/window.md#hiding-and-reopening).

> [!NOTE]
> The shortcut refuses keys the script or most games already use: <kbd>L</kbd>, <kbd>R</kbd>, <kbd>K</kbd>, <kbd>W</kbd>, <kbd>A</kbd>, <kbd>S</kbd>, <kbd>D</kbd>, <kbd>Space</kbd>, <kbd>Return</kbd>, <kbd>Tab</kbd> and <kbd>Backspace</kbd>.

## Advanced options

Tap **Show advanced options** to see these.

| Setting | Default | What it does | Read by |
| --- | --- | --- | --- |
| [Keep avatar between rounds](../../src/avatar-copier.lua#L13224 "Puts your avatar items back if the game removes them when a round starts.") | On | Puts back avatar items the game removes when a round starts. | [`Repair.queue`](../../src/avatar-copier.lua#L3633-L3653) |
| [Reset character first](../../src/avatar-copier.lua#L13225 "Respawns you before applying, which gives the cleanest result.") | Off | Respawns you before applying, for the cleanest result. | [`App.applySnapshot`](../../src/avatar-copier.lua#L4851-L4860) |
| [Visual-only avatar](../../src/avatar-copier.lua#L13226 "Draws the avatar over your character instead of changing it, so the game's character stays exactly as the game made it.") | Off | Draws the avatar over your character instead of changing it. Always on in Evade, always off in Jujutsu Shenanigans and Muscle Legends. See [Visual-only mode](../features/visual-only.md). | [`Overlay.visualOnly`](../../src/avatar-copier.lua#L15234-L15237) |
| [Wear through Catalog Avatar Creator](../../src/avatar-copier.lua#L13227 "In Catalog Avatar Creator the avatar you apply is put on through the game's own outfit menu") | On | In Catalog Avatar Creator the avatar goes on through the game's own outfit menu, so everyone in the server sees it. Off: only you see it, as in other games. | [`CAC.enabled`](../../src/avatar-copier.lua#L4653) |
| [Glow when avatar changes](../../src/avatar-copier.lua#L13228 "A short glow when your avatar changes. Only you can see it.") | On | A short glow and a sparkle burst when your avatar changes. Only you see it. | [`F.Swap.begin`](../../src/avatar-copier.lua#L4272-L4285) |
| [Show my avatar in the Roblox menu](../../src/avatar-copier.lua#L13229 "Your picture in the Roblox menu and the Roblox leaderboard shows the avatar you are wearing") | On | Your picture in the Roblox menu and the leaderboard shows the avatar you wear, and Roblox's avatar panel lists its items as owned. With your own look on it keeps the last avatar you wore. Only you see it. | [`UI.patchMenuAvatar`](../../src/avatar-copier.lua#L14744-L14784) |
| [Show my avatar on the game's copies of me](../../src/avatar-copier.lua#L13230 "Lobby and menu previews, cutscenes, a first-person body and your picture in the game") | On | Lobby and menu previews, cutscenes, a first-person body and the game's pictures of you show the avatar you wear. Only you see it. | [`Mirror.refresh`](../../src/avatar-copier.lua#L17867-L17877) |
| [Background blur](../../src/avatar-copier.lua#L13232 "Blurs the game behind the window.") | On | Blurs the game behind the window. | [`UI.effects`](../../src/avatar-copier.lua#L9834-L9841) |
| [Reduced motion](../../src/avatar-copier.lua#L13233 "Turns off window animations.") | Off | Turns off window animations. | [`UI.motion`](../../src/avatar-copier.lua#L8867-L8871) |
| [Performance mode](../../src/avatar-copier.lua#L13234 "Turns off extra visual effects. Helps on slower devices.") | Off | Lighter animations, no blur, glass background or sparkle burst. | [`UI.motion`](../../src/avatar-copier.lua#L8867-L8871), [`UI.effects`](../../src/avatar-copier.lua#L9834-L9841) |

> [!TIP]
> **Visual-only avatar** applies the next time you wear an avatar, not to the one you have on.

## Under the hood

| Part | Code | What it does |
| --- | --- | --- |
| The page | [`UI.buildSettings`](../../src/avatar-copier.lua#L13129-L13236) | Every card on this tab, in order. |
| A switch | [`UI.toggle`](../../src/avatar-copier.lua#L13052-L13082) | Flips `Store.Settings[key]`, runs the setting's own callback and saves. |
| A stepper | [`UI.stepper`](../../src/avatar-copier.lua#L13276-L13295) | The **−** / **+** control used by Interface size and Text size. |
| A picker | [`UI.dropdown`](../../src/avatar-copier.lua#L8743-L8757) | Language, font, name and badge, and the game change options. |
| Advanced section | [`UI.collapsible`](../../src/avatar-copier.lua#L13112-L13128) | **Show advanced options** / **Hide advanced options**. |
| Reopen card | [`UI.reopenCard`](../../src/avatar-copier.lua#L13083-L13094), [`UI.refreshReopenCard`](../../src/avatar-copier.lua#L13095-L13111) | The live list of ways to reopen the window. |
| Defaults | [`Store.Settings`](../../src/avatar-copier.lua#L2549-L2556) | Every setting and its default value. |
| Ranges | [`Store.SettingRanges`](../../src/avatar-copier.lua#L2557) | Interface size 70 to 130, text size 80 to 130, window 300 to 4000 × 240 to 4000. |
| Choices | [`Store.SettingOptions`](../../src/avatar-copier.lua#L2558-L2562) | The values a picker setting may hold. |
| Loading | [`Store.load`](../../src/avatar-copier.lua#L2716-L2802) | Reads saved settings, ignores wrong types and clamps numbers. |
| Settings into `Config` | [`Store.sync`](../../src/avatar-copier.lua#L2803-L2807) | Copies three settings into the `Config` table that older parts of the script read. |

### Every switch works the same way

```lua excerpt
function UI.toggle(parent,title,description,key,onChange,store)
    store=store or Store.Settings
…
    local function flip() store[key]=not store[key]; refresh(); if onChange then onChange(store[key]) end; App.persist() end
```

### The defaults

```lua excerpt
Store.Settings = {AutoReset = false, CopyAnims = Config.CopyAnimation, AutoReapply = true, MapPersist = true,
    GlassBlur = true, MobileOrb = true, ReducedMotion = false, LowEffects = false, Keybind = "RightControl", HideOriginal = true,
```

Some settings have no control of their own: `HideTipSeen` remembers that you saw the "Hide Avatar Studio?" tip, `ScaleMigrated` that an old saved size was moved to 85% once, `WelcomeSeen` and `SeenNews` what you already read on [Home](home.md), `PictureRig` the body your pictures are drawn on (picked on Home), and `VerifiedCreator` what the server last said about you.

### Settings and `Config`

Three settings also exist as `Config` keys at the top of the script. Once the window loads, the Settings page wins:

```lua excerpt
function Store.sync()
    Config.CopyAnimation = Store.Settings.CopyAnims
    Config.AutoReapply = Store.Settings.AutoReapply
    Config.MapPersist = Store.Settings.MapPersist
end
```

`Config.CopyAnimation` is only the default for **Copy animations** before you change it. See [Configuration](../reference/configuration.md).

---

| ← Previous | Up | Next → |
| :--- | :---: | ---: |
| [Plugins](plugins.md) | [All docs](../README.md) | [Creator](creator.md) |
