[Docs](../README.md) / Reference / **Configuration**

# <img src="../assets/icons/reference.png" width="40" alt=""> Configuration

The [`Config`](../../src/avatar-copier.lua#L8-L23) table at the top of `src/avatar-copier.lua` holds the startup options and the hotkeys. Most people never need to touch it: everything a player changes lives in the [Settings](../tabs/settings.md) tab and is saved there.

To change a value, edit the script before running it:

```lua
local Config = {
    ...
    HideUIKey = Enum.KeyCode.J,   -- hide the game's interface with J instead of K
    ...
}
```

## Every key

| Key | Default | What it does |
| --- | --- | --- |
| `TargetUsername` | `""` | A username or user ID to open in the 3D preview when the script starts (needs `CopyAvatar` or `CopyAvatarHD`). `"restore"`, `"stop"` or your own username start **restore mode** instead (see below). Auto-load is skipped while this is set. |
| `CopyAvatar`, `CopyAvatarHD` | `true`, `false` | Either one enables the `TargetUsername` preview. |
| `AutoReapply` | `true` | Follows **Keep avatar after respawn** once the window loads. |
| `MapPersist` | `true` | Follows **Keep avatar between rounds** once the window loads. |
| `CopyAnimation` | `false` | The default for **Copy animations** before you change it in Settings. |
| `AnimResync` | `true` | Repeats the animation swap once, 1.2 s after applying, so other players load the new animations completely. |
| `ToolsGiverKey` | `L` | ToolsGiver on or off. |
| `HideUIKey` | `K` | Hide the game's interface. |
| `ServerUrl` | `""` | The address of the server for skin sync, shared names, skin requests, short share codes, Community, Chat and presence, without a path (`"https://your-server.example"`). Empty keeps all of them off. See [Server features](../features/server.md). |

The hub shortcut (<kbd>RightControl</kbd>) isn't in `Config`; change it in [Settings](../tabs/settings.md#open--close).

## Restore mode

With `TargetUsername = "restore"` (or `"stop"`, or your own username), the script doesn't open the window. It gives back the camera, the top bar and Roblox's interface, resets your character so the game gives you a fresh one, and stops. Use it when something went wrong and you want a clean start.

[The restore mode block](../../src/avatar-copier.lua#L153-L161 "targetLower == lp.Name:lower()") is near the top of the script.

## Under the hood

```lua excerpt
-- AutoReapply, MapPersist and CopyAnimation follow the Settings page once the hub loads.
-- CopyAnimation is only the default for "Copy animations".
local Config = {
    AutoReapply = true,
    MapPersist = true,
…
    -- Server for skin sync, shared names, short share codes, Community and Chat, see docs/features/server.md.
    -- Empty keeps all of them off.
    ServerUrl = "",
}
```

| Part | Code | What it does |
| --- | --- | --- |
| Settings into `Config` | [`Store.sync`](../../src/avatar-copier.lua#L2803-L2807) | Copies three settings into `Config` on every save. |
| The preview on start | [the startup block](../../src/avatar-copier.lua#L22093-L22158 "local built,buildError=xpcall(function()") | Searches `TargetUsername` once the window is built. |
| Hotkeys | [the `InputBegan` handler](../../src/avatar-copier.lua#L1466-L1470 "RegisterConnection(UIS.InputBegan:Connect(function(input, processed)") | Reads the two `Config` keys. |
| The server | [`ServerUrl`](../../src/avatar-copier.lua#L24 "local ServerUrl = type(Config.ServerUrl)") | `Config.ServerUrl` without a trailing `/`; every server path is built from it. |

---

| ← Previous | Up | Next → |
| :--- | :---: | ---: |
| [Data formats](data-formats.md) | [All docs](../README.md) | [Development](development.md) |
