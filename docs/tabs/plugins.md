[Docs](../README.md) / Tabs / **Plugins**

# <img src="../assets/icons/plugins.png" width="40" alt=""> Plugins

Extra tools for your games, made by Lyra or by other players. A plugin is one Lua file that adds its own switches and buttons to this tab. Each one can be turned on or off, and the ones that are on start by themselves every time the script runs.

> [!WARNING]
> **A plugin runs code with your executor's full access**, like any script you run. Only install plugins from people you trust. Nothing is downloaded or run until you install a plugin yourself.

## Try it

1. Open **Plugins** and tap **Install Lyra Tools**: the official plugin (anti-fling, anti-kick, anti-AFK, an FPS limit, low graphics, an FPS and ping counter, rejoin and server hop).
2. Turn on the tools you want on its card.
3. To install someone else's plugin, paste its raw GitHub link in **Paste a plugin link** and tap **Install**.

## What every control does

| Control | What it does |
| --- | --- |
| **Paste a plugin link** + **Install** | Downloads a plugin from a `raw.githubusercontent.com` link (a `github.com/…/blob/…` page link is turned into its raw link) or a gist's raw link, checks it and turns it on. Installing a link that is already installed updates it. |
| **Check the folder** | Plugins can also be put by hand in the executor's workspace, in the `Avatar-copier plugins` folder, as `.lua` or `.luau` files. This lists the new ones (on, since you put them there). |
| **Install Lyra Tools** | Shown until the official plugin is installed. |
| A plugin's card | Its name, version, author and description, its own controls, and **Options** / **Hide** to fold them. |
| **Update** / **Reload** | Downloads the plugin again from its link, or reloads a file from the folder. |
| **Remove** | Turns the plugin off and deletes its file. |
| **Copy the guide's link** | Copies the link of the guide for writing plugins, with Lyra Tools' code as a commented example. |

A plugin that fails shows its error on its card; the rest of the script and the other plugins carry on. At most 30 plugins, each up to 500 KB. Lyra Tools 1.0.1 and older are updated once by themselves before they start, because their anti-fling pulled the character back at high walk speeds.

## Writing a plugin

A plugin is a Lua file that returns a table:

```lua
return {
    Name = "My plugin", Version = "1.0", Author = "me", Description = "What it does.",
    Load = function(api)
        api.section("My plugin")
        api.toggle({Title = "Do the thing", Changed = function(on) end})
    end,
    Unload = function() end,
}
```

`Load` receives an `api` table. What a plugin connects, starts or creates through it is stopped and destroyed when the plugin is turned off.

| `api.` | What it does |
| --- | --- |
| `alive()` | Whether the plugin is still on and the script still running. |
| `notify(text, kind)` | Shows a message in the window (`info`, `success`, `warning` or `error`). |
| `get(name, default)`, `set(name, value)` | Reads and saves a setting of the plugin (true/false, a number or a short text). |
| `connect(signal, fn)`, `spawn(fn, ...)`, `every(seconds, fn)` | A connection, a thread, or `fn` run every few seconds (0: every frame), stopped when the plugin is turned off. |
| `onCharacter(fn)` | `fn(character)` now and after every respawn. |
| `onUnload(fn)`, `track(instance)` | Runs `fn`, or destroys the instance, when the plugin is turned off. |
| `section`, `label`, `button`, `toggle`, `number` (or `slider`), `input`, `dropdown` | Controls on the plugin's card. |

The full guide is in [lyraEz/Avatar-Studio-Plugins](https://github.com/lyraEz/Avatar-Studio-Plugins).

## Under the hood

| Part | Code | What it does |
| --- | --- | --- |
| The page | [`UI.buildPlugins`](../../src/avatar-copier.lua#L20490-L20524), [`UI.renderPlugins`](../../src/avatar-copier.lua#L20626-L20643) | The install card, the folder check and the list. |
| One card | [`UI.pluginCard`](../../src/avatar-copier.lua#L20572-L20625) | A plugin's details, controls and buttons. |
| Install | [`UI.installPlugin`](../../src/avatar-copier.lua#L20534-L20556) → [`Plugins.install`](../../src/avatar-copier.lua#L20215-L20231) | Checks the link, downloads, compiles and starts the plugin. |
| Links | [`Plugins.normalizeUrl`](../../src/avatar-copier.lua#L20076-L20081), [`Plugins.validUrl`](../../src/avatar-copier.lua#L20082-L20085) | Only raw GitHub and gist links. |
| Download | [`Plugins.download`](../../src/avatar-copier.lua#L20141-L20159) | A Lua file of at most 500 KB that compiles. |
| Running | [`Plugins.start`](../../src/avatar-copier.lua#L20181-L20214), [`Plugins.api`](../../src/avatar-copier.lua#L20296-L20483) | Runs the file with `loadstring` and gives it the api. |
| Stopping | [`Plugins.unload`](../../src/avatar-copier.lua#L20160-L20173) | Its `Unload`, connections, loops, instances and controls. |
| On start | [`Plugins.boot`](../../src/avatar-copier.lua#L20280-L20295) | Starts the plugins that are on. |
| The folder | [`Plugins.scan`](../../src/avatar-copier.lua#L20241-L20266), [`Plugins.read`](../../src/avatar-copier.lua#L20096-L20118), [`Plugins.save`](../../src/avatar-copier.lua#L20119-L20129) | Files put in by hand, and `plugins.json`: the list and the plugins' settings. |

### Only raw GitHub links

```lua excerpt
    return url:match("^https://raw%.githubusercontent%.com/[^/]+/[^/]+/.+") ~= nil or url:match("^https://gist%.githubusercontent%.com/[^/]+/.+") ~= nil
```

---

| ← Previous | Up | Next → |
| :--- | :---: | ---: |
| [Auto & Cycle](auto-cycle.md) | [All docs](../README.md) | [Settings](settings.md) |
