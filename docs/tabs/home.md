[Docs](../README.md) / Tabs / **Home**

# <img src="../assets/icons/home.png" width="40" alt=""> Home

The first page of the window: who you are, this server and this session at a glance, what's new in this version, the players around you and a short guide for a first copy. Every card on it is a shortcut to another page.

## Try it

1. Open the window. Home is the page it opens on, unless you left another one open last time.
2. Tap **Copy an avatar** to jump to the search box of [Copy Avatar](copy-avatar.md).
3. Tap **Wear** next to a player under **Players here** to put their avatar on in one tap.

## What every card does

### You

| Control | What it does |
| --- | --- |
| Picture | The avatar you are wearing: the copied profile's own Roblox picture when it is worn as it is, else a 3D picture of it. Your own avatar shows your own picture. |
| **R15** / **R6** | The body your pictures are drawn on (here, in the Roblox menu, the leaderboard and the game's pictures of you). Saved for the next servers. |
| **Copy an avatar** | Opens [Copy Avatar](copy-avatar.md) with the search box lit up. |
| **Quick find** | Searches every page, setting, card and section of the window (also <kbd>Ctrl</kbd>+<kbd>K</kbd>). See [The window](../features/window.md#quick-find). |

### Server overview and session

| Row | What it shows |
| --- | --- |
| Players | How many players are in this server, of how many it holds. |
| Ping | Your ping to this server. |
| Uptime | How long this server has been running. |
| Executor | The executor's name, when it says (`identifyexecutor` or `getexecutorname`). |
| Build | `Source`: this script, run from this repository. |
| Version | The script's version. |

The numbers refresh every second while Home is open.

### Join the Lyra Discord

**Copy invite** copies the author's Discord invite. When the executor has `request`, the card also shows how many members the server has and how many are online, read once from Discord's public invite API (`discord.com/api/v10/invites/…?with_counts=true`).

### What's new

The changes of this version, grouped as **New features**, **Improvements** and **Fixes**. Each has a **Show me** button that opens the page with that setting, card or section lit up. A dot marks the changes you haven't opened yet. Changes to the [server features](../features/server.md) are left out when no server is set.

### Players here

Up to a few players in this server, each with **Wear** (their Roblox avatar, in one tap) and a preview button. **See all** opens the [Server](server.md) tab.

### Copy an avatar in 3 steps

A short guide for a first copy. **Hide** folds it away; [Settings › Quick guide on Home](settings.md#notifications) brings it back.

## Under the hood

| Part | Code | What it does |
| --- | --- | --- |
| The page | [`UI.buildHome`](../../src/avatar-copier.lua#L10226-L10336) | Every card on Home. |
| Layout | [`UI.layoutHome`](../../src/avatar-copier.lua#L10524-L10574) | Places the cards by hand for the window's width, so each can appear with the reveal. |
| Numbers | [`UI.updateHomeStats`](../../src/avatar-copier.lua#L10447-L10466) | Players, ping, uptime, executor, build and version. |
| Players here | [`UI.renderHomePlayers`](../../src/avatar-copier.lua#L10398-L10434) | The players of this server with Wear and preview. |
| What's new | [`UI.News`](../../src/avatar-copier.lua#L10060-L10094), [`UI.openNews`](../../src/avatar-copier.lua#L10379-L10382) | The list of changes and the **Show me** jump. |
| Discord members | [`UI.loadDiscordCounts`](../../src/avatar-copier.lua#L10467-L10483) | One request to Discord's public invite API. |
| Show me | [`UI.spotlight`](../../src/avatar-copier.lua#L8955-L8986) | Opens a page, unfolds what holds the target, scrolls to it and lights it up. |

### The changes of this version

```lua excerpt
UI.News={Version="v28.1.0",Items={
```

Each item has a `Key` (remembered in `SeenNews` once opened), a `Kind` (`new`, `better` or `fixed`), a `Title`, a `Text` and a `Target`: the anchor that **Show me** lights up.

---

| ← Previous | Up | Next → |
| :--- | :---: | ---: |
| [Getting started](../getting-started.md) | [All docs](../README.md) | [Copy Avatar](copy-avatar.md) |
