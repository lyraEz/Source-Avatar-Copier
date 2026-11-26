[Docs](../README.md) / Reference / **Architecture**

# <img src="../assets/icons/reference.png" width="40" alt=""> Architecture

Avatar Copier is one Luau file, [`src/avatar-copier.lua`](../../src/avatar-copier.lua). It has no build step and loads no code at run time; even the icon sheet, the logo, the seasonal artwork and the translations are embedded in it. The only code it ever runs besides itself is a [plugin](../tabs/plugins.md) you install. Each area of the script is a local table of functions, defined in this order:

| Table | Role |
| --- | --- |
| [`Config`](../../src/avatar-copier.lua#L8-L23) | Startup options, hotkeys and the server address ([Configuration](configuration.md)) |
| [`Rig`](../../src/avatar-copier.lua#L41) | The joint graph of a model: which parts are connected to `HumanoidRootPart`, posing a model from its joints, adding missing joints from rig attachments |
| [`API`](../../src/avatar-copier.lua#L116) | Roblox avatar calls with a fallback from the `Async` names to the older ones |
| [`S`](../../src/avatar-copier.lua#L164), [`F`](../../src/avatar-copier.lua#L165) | Shared state and helpers: animation reloading, tag visibility, the hotkey handler and a few older pieces that live code still reaches (see [Legacy code](development.md#legacy-code)) |
| `Cloak`, `Scale`, `Cover` | Following the game: invisibility, size changes, and hiding your own avatar until the copy is on |
| [`Appearance`](../../src/avatar-copier.lua#L456) | Changes a live character to look like a built avatar model |
| [`Fit`](../../src/avatar-copier.lua#L794), [`Coat`](../../src/avatar-copier.lua#L846) | Items the game joins to a reshaped body, and game coats (Haki) drawn on the copied body |
| [`Codec`](../../src/avatar-copier.lua#L1477) | `HumanoidDescription` to plain table and back |
| [`Tweaks`](../../src/avatar-copier.lua#L1639) | Item adjustments: move, turn, resize or fade single accessories ([Customize](../tabs/customize.md)) |
| [`Visual`](../../src/avatar-copier.lua#L1734) | Visual snapshots: the exact parts, meshes, attachments and effects of a character, validated and rebuilt |
| `Overlay`, `Sync`, `Presence`, `Mirror`, `Thumbs`, `Pose`, `Ident` | Declared early and filled in later: drawn avatars, the [server features](../features/server.md), stand-ins, pictures, poses and names |
| [`Store`](../../src/avatar-copier.lua#L2547-L2548) | The saved files: favorites, recent, skins, settings, auto and cycle options |
| [`Lang`](../../src/avatar-copier.lua#L2844) | The six languages of the window ([Themes and languages](../features/themes-and-languages.md)) |
| [`App`](../../src/avatar-copier.lua#L2921) | Session state, profile lookup, and `App.applySnapshot`, the one function that changes your character |
| [`EmoteSets`](../../src/avatar-copier.lua#L3249) | Saved emote wheels |
| [`Repair`](../../src/avatar-copier.lua#L3598) | Puts back avatar items the game removes and follows the game's own changes |
| [`Auto`](../../src/avatar-copier.lua#L4396-L4397) | Auto-load on start and the avatar cycle ([Auto & Cycle](../tabs/auto-cycle.md)) |
| [`CAC`](../../src/avatar-copier.lua#L4642) | Wearing through Catalog Avatar Creator's own outfit menu |
| [`Catalog`](../../src/avatar-copier.lua#L5005) | Catalog search, bundles and editing the worn avatar ([Roblox Shop](../tabs/roblox-shop.md)) |
| [`Customize`](../../src/avatar-copier.lua#L5787) | Skin tone, body size and clothing layers of the worn avatar ([Customize](../tabs/customize.md)) |
| [`Looks`](../../src/avatar-copier.lua#L5935), [`Share`](../../src/avatar-copier.lua#L5936), [`Community`](../../src/avatar-copier.lua#L5937), [`Chat`](../../src/avatar-copier.lua#L6123) | Saved skins, share codes, and the server's Community and Chat ([Saved Skins](../tabs/saved-skins.md)) |
| [`Toast`](../../src/avatar-copier.lua#L6715) | A self-contained notification component |
| [`UI`](../../src/avatar-copier.lua#L6903-L6904) | The window, its pages and every input that reaches them |
| [`CameraLift`](../../src/avatar-copier.lua#L16984) | Raises the camera with an animation pack that floats |
| [`Plugins`](../../src/avatar-copier.lua#L20048-L20050) | Installing, running and stopping [plugins](../tabs/plugins.md) |

`Overlay`, `Sync`, `Auto` and the other tables declared early exist before `App.applySnapshot`, because the apply path needs to reach them before their functions are defined. The translation table `Lang.Data` is the last thing in the file, before the start-up code.

```mermaid
flowchart TD
    UI["UI: window and tabs"] --> App["App.applySnapshot"]
    Auto["Auto: auto-load and cycle"] --> App
    Catalog["Catalog: shop edits"] --> App
    Looks["Looks: saved skins"] --> App
    App --> Visual["Visual.model: build the avatar"]
    Visual --> API["API.model: Roblox builds a model"]
    App -->|"normal"| Appearance["Appearance.apply: change the character"]
    App -->|"visual-only"| Overlay["Overlay: draw over the character"]
    App --> Repair["Repair: put back removed items"]
    Store["Store: saved file"] -.-> UI
    Sync["Sync: other users' skins"] --> Overlay
```

## Starting up

1. If a previous run left `_G.Copier_Cleanup`, it [runs first](../../src/avatar-copier.lua#L26 "pcall(_G.Copier_Cleanup)"), and `_G.Copier_ExecutionID` is incremented. Loops and delayed tasks check [`IsAlive`](../../src/avatar-copier.lua#L28) (their execution id is still the current one) or [`App.alive`](../../src/avatar-copier.lua#L2925) before doing anything, so a closed run stops on its own.
2. Connections left in `_G.Copier_Connections` are disconnected and a new list starts. Every long-lived connection goes through [`RegisterConnection`](../../src/avatar-copier.lua#L39) so cleanup can find it.
3. If `Config.TargetUsername` is `"restore"`, `"stop"` or your own name, [restore mode](../../src/avatar-copier.lua#L153-L161 "targetLower == lp.Name:lower()") runs and the script returns.
4. The hotkey handler, the camera lock and the character listeners are connected.
5. [`Store.load`](../../src/avatar-copier.lua#L2716-L2802) reads the saved file, then the one-time interface size migration runs and [`Store.sync`](../../src/avatar-copier.lua#L2803-L2807) copies the settings into `Config`.
6. The `CharacterAdded` handler (reapply or cycle) and the stand-in watcher on `workspace.DescendantAdded` are connected.
7. Inside an `xpcall`, [the window is built](../../src/avatar-copier.lua#L22093-L22158 "local built,buildError=xpcall(function()"): chat availability is asked first, then every page, the modal and the inputs. The status line and toasts are wired, the initial appearance is captured if a character exists, the window is laid out, and a load problem with the saved file is reported.
8. The `TargetUsername` preview runs if set, the cycle timer starts, the Start hidden hint shows, auto-load runs, the Discord invite is scheduled and skin sync starts.

If building the window fails, `cleanup()` runs and a Roblox notification says so.

## Snapshots

Everything that can be worn is a **snapshot**: a table with `Data` (an encoded description, see [Data formats](data-formats.md#description-codec)) and optional fields such as `Id` and `Name` (a profile), `LookKey` (a saved skin), `Original` (your initial appearance), `Animations` (exact `Animate` ids), `Catalog` and `Change` (a shop edit) and `ForceAnims`. When `Data.Visual` is present the snapshot also carries a visual snapshot of the real parts.

`App.Initial` is your appearance when the script started ([`App.captureInitial`](../../src/avatar-copier.lua#L3034-L3083)), `App.Current` is what you wear, and `App.History` holds the earlier snapshots of the session for Undo and the timeline.

## Applying a snapshot

[`App.applySnapshot`](../../src/avatar-copier.lua#L4851-L4860)`(snapshot, mode, readyChar)` is the only path that changes your character. `mode` is `apply`, `undo`, `restore`, `reapply`, `catalog`, `cycle` or `history`. Previews never use it.

1. It refuses to run while another apply is busy, and captures the initial appearance the first time.
2. It builds the avatar model: [`Codec.decode`](../../src/avatar-copier.lua#L1542-L1622), then [`Visual.model`](../../src/avatar-copier.lua#L2456-L2477), which asks Roblox for a model with the character's rig type and, when the snapshot has a visual snapshot for that rig, reshapes the model to match it. The last built model is cached per snapshot and rig, so a reapply after a respawn skips the rebuild.
3. With **Reset character first**, it kills the character and waits up to 12 s for the new one. If the game doesn't respawn you, it carries on with the current character when it is still alive.
4. It checks the character is still yours and alive and starts the swap glow (not on a reapply).
5. In visual-only mode, [`Overlay.showLocal`](../../src/avatar-copier.lua#L15604-L15610) draws the model over the character. Otherwise [`Appearance.apply`](../../src/avatar-copier.lua#L1137-L1263) changes the character.
6. Outside visual-only mode, it puts the description on the Humanoid (emotes live there), restores exact animation ids when the snapshot has them or copies the description's animations when **Copy animations** is on, and makes the head's name tags visible.
7. It updates the history, `App.Current` and the Repair watch, and gives automatic scaling back when restoring.
8. Finally it restores anchoring and `RequiresNeck`, ends the glow, frees the temporary instances and reports the result.

The checks in step 4 repeat after every wait, because you can die or respawn at any moment:

```lua excerpt
        assert(char == lp.Character and char.Parent and App.alive(), "Your character changed during the operation. Try again.")
        local hum = char:FindFirstChildOfClass("Humanoid")
        assert(hum and hum.Health > 0, "Wait for your character to respawn.")
```

### `Appearance.apply`

The live character is changed in place: its body parts, joints and Humanoid stay, and only meshes, sizes, joint offsets and avatar items change. That is why the game's tools, welds, tags and attachments survive.

1. [`Appearance.checkLiveRig`](../../src/avatar-copier.lua#L672-L674) stops when a body part is no longer jointed to the root.
2. Only body parts the character really has are changed; it fails only when none match.
3. Automatic scaling is paused (the original value is kept in the `Lyra_OriginalAutomaticScaling` attribute) because the source model is already scaled.
4. Clothing, body colours and the avatar's own accessories are removed. An accessory counts as the avatar's when it was added by the script (`Copier_CopiedItem`), or when it holds no script and matches one of your own avatar's accessories by name ([`Appearance.isAvatarAccessory`](../../src/avatar-copier.lua#L460-L464)). When the source is a visual snapshot, every accessory without a script is removed as well.
5. [`Appearance.copySurface`](../../src/avatar-copier.lua#L615-L640) copies each body part's mesh with `MeshPart:ApplyMesh`, its cosmetic children, colour, transparency and material, and then puts back the physical properties `ApplyMesh` may change. When a game's part rejects `ApplyMesh`, a non-colliding copy of the source part is welded on top and the real part is hidden ([`Appearance.visualFallback`](../../src/avatar-copier.lua#L656-L671)).
6. [`Appearance.fitGeometry`](../../src/avatar-copier.lua#L686-L790) copies sizes, attachment positions (updating attachments in place), joint offsets between changed parts and the scale values. The hip height follows only when every leg part took the new size.
7. Accessories, clothing and body colours are added ([`Appearance.item`](../../src/avatar-copier.lua#L609-L614)). Each added item is tagged `Copier_CopiedItem` and `Lyra_ItemKey`; accessories are attached with `Humanoid:AddAccessory` and, when that doesn't connect them, welded by hand ([`Appearance.attach`](../../src/avatar-copier.lua#L547-L607)).

The returned report lists the added items (for Repair), what was skipped and the body parts that were missing.

```lua excerpt
    -- Custom characters often miss parts. Apply what matches and only fail when nothing does.
    local expected, missing = {}, {}
    for _,source in ipairs(sourceModel:GetChildren()) do
        if Appearance.isBody(source,sourceModel) and source.Name~="HumanoidRootPart" and (not only or only[source.Name]) then
            if Appearance.isBody(character:FindFirstChild(source.Name),character) then expected[source.Name]=true
            else table.insert(missing,source.Name) end
        end
    end
    assert(next(expected) or options.Original,"This game's character has none of the expected body parts ("..table.concat(missing,", ")..").")
```

## Visual snapshots

[`Visual.capture`](../../src/avatar-copier.lua#L2142-L2212) walks your character and records each body part (class, size, colour, transparency, material, mesh and texture ids) with its children from an allowlist of classes ([`Visual.schemas`](../../src/avatar-copier.lua#L1753-L1763)), the accessories, clothing, colours, scale values, every body joint offset, the hip height and the animation ids. [`Visual.validate`](../../src/avatar-copier.lua#L1944-L1995) checks every value against fixed ranges before anything is built from it, whether it comes from your own file, a share code or another player.

[`Visual.overlay`](../../src/avatar-copier.lua#L2311-L2455) rebuilds a snapshot on a model from `API.model`: it replaces meshes (loaded with `AssetService:CreateMeshPartAsync` and cached, up to 64), restores the children, sets joint offsets, recreates accessories and clothing and sets the scale values and hip height. Old JSON backups have no joints, so their offsets are estimated from the size change.

## Overlays

`Overlay` draws a separate local model over a character and hides the real body on your screen. It is used for your own character in visual-only mode and for other players in skin sync. The overlay folder lives in the camera, which is local and out of reach of game scripts that scan the workspace.

Each overlay follows its character in one of two ways, chosen per character:

- **joints**, for standard rigs: the overlay root follows the real root, lifted by the difference in standing height, and each overlay joint takes the rotation of the matching real limb.
- **parts**, for everything else: each overlay part is placed on the visible part with the same name.

Every frame, the parts that move are placed with one `workspace:BulkMoveTo` call ([`Overlay.start`](../../src/avatar-copier.lua#L16902-L16946)).

Some games draw the visible body as a separate model named after the player (Evade keeps it in `workspace.Rigs`); the overlay follows and hides that model instead. About twice a second each overlay relinks rebuilt parts, hides what loaded late and keeps itself out of physics. If the game removes an overlay, it is rebuilt from a spare copy, up to 20 times. More in [Visual-only mode](../features/visual-only.md).

## Interface

The UI is built from plain Roblox instances in one `ScreenGui` named `CopierHubGUI` (in the executor's hidden container or `CoreGui`), plus a `BlurEffect` in Lighting. [`UI.buildShell`](../../src/avatar-copier.lua#L9387-L9548) makes the window, the side menu and the floating button; one `UI.build*` function per page makes each page (the [tab pages](../README.md#the-tabs) link each one). [`UI.layout`](../../src/avatar-copier.lua#L9593-L9722) sizes everything from the screen size, the interface scale and the saved window size, and switches between the side menu, the icon rail and the phone drawer. More in [The window](../features/window.md).

Lists that are rebuilt often (players, favorites, skins, shop cards, cycle rows, the timeline) keep their connections in `UI.Rows[key]`, so a rebuild disconnects the old rows first ([`UI.clearRows`](../../src/avatar-copier.lua#L10941-L10945), [`UI.rowConnect`](../../src/avatar-copier.lua#L10946-L10948)).

## Globals and names

The script keeps these keys in `_G`: `Copier_Cleanup`, `Copier_ExecutionID`, `Copier_Connections`, `Copier_UIHidden`, `Copier_ToolsGiverToggle`, `ToolsGiverActive`, `Copier_TargetID`, `Copier_Carry` (the avatar handed from one run to the next, for an instant reapply), `Copier_TeleportQueued`, `Copier_HookContext` and `Copier_UIAnnihilator` (a leftover that is only cleared).

Instances it creates are named `CopierHubGUI`, `CopierLiquidBlur`, `LyraCopierCommand` (a `TextChatCommand`), `LyraSkinOverlays`, `LyraSkinOverlay`, `LyraSwapGlow`, `LyraSwapBurst`, `LyraVisual_<part>`, `LyraMenuAvatar` and `LyraToasts`. Attributes start with `Copier_` or `Lyra_`.

## Cleanup

[`cleanup`](../../src/avatar-copier.lua#L22056-L22090) (also `_G.Copier_Cleanup`) stops Repair and the animation reloads, closes the app so every loop exits, stops the plugins, gives back the hidden interface, disconnects every registered connection and row connection, cancels tweens, removes the toasts, the menu avatar, the skin sync (telling the server you left, when one is set), every overlay, the window, the blur and the chat command, and destroys the cached models and descriptions. Avatar items already on your character stay; Restore is the way to remove them.

---

| ← Previous | Up | Next → |
| :--- | :---: | ---: |
| [Themes and languages](../features/themes-and-languages.md) | [All docs](../README.md) | [Lifecycle](lifecycle.md) |
