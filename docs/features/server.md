[Docs](../README.md) / Features / **Server features**

# <img src="../assets/icons/skin-sync.png" width="40" alt=""> Server features

Some features need a server that the script talks to: **skin sync** (script users in the same Roblox server see each other's skins), **shared names**, **skin requests**, **short share codes**, the **Community** and **Chat** pages, **verified creators** and **presence** (who is playing, and notices from the server).

> [!IMPORTANT]
> **All of them are off in this repository.** `Config.ServerUrl` is empty and no server is included, so the script sends nothing to any server of its own. Without it the window hides what can't work: Community, Chat, Post, the **Skin requests** switch and the verified creator themes. Share gives the full `LYRA3:` code. Everything else works as usual.

## Turning them on

1. Run a server that answers the requests below (see [What a server must do](#what-a-server-must-do)).
2. Put its address in the `Config` table at the top of the script, without a path:

   ```lua
   ServerUrl = "https://your-server.example",
   ```
3. Everyone who wants to see each other needs the same address.

The script then uses these paths of that address:

| Path | Used by |
| --- | --- |
| `/v1/sync` | Skin sync, shared names and skin requests |
| `/v1/sync/ws` | The optional live connection of skin sync (WebSocket; `https` becomes `wss`) |
| `/v1/share` | Short share codes |
| `/v1/community` | The Community page, posts and verified creator requests |
| `/v1/chat` | The Chat page |
| `/v1/presence` | Presence and notices |

Requests only go out when the executor has `request` (or `http_request` / `syn.request`) and, for skin sync, in a live server (Roblox Studio has no `JobId`).

## What gets sent

| Feature | What it sends | When |
| --- | --- | --- |
| Skin sync | Your user ID, the server's `JobId`, a hash of the skin you wear and, when it changed, the skin itself | About every 8 s (every 2 minutes on a live connection, plus whenever the server pokes) |
| Shared names | The display name, username and badge you chose in [Settings › Name and badge](../tabs/settings.md#name-and-badge) | With a beat, when it changes and every two minutes |
| Skin requests | Who you ask, and your answer | When you tap **Ask skin**, accept or decline |
| Short codes | The skin you share, your user ID and username | When you tap **Share** |
| Community | A skin you post, its description, your Discord username if you type it, and a key made on your device | When you post, delete, report or use a post |
| Chat | Your message, user ID, username and the same key | While the Chat page is open |
| Presence | Your user ID and username, the game, the script version and the profile you copied last | About once a minute, inside a sync beat when sync answers |

A skin over 60,000 characters is shared as its avatar description only, so a phone on mobile data never uploads hundreds of KB. A skin over 250,000 characters is never shared.

> [!NOTE]
> The server learns your Roblox user ID (which anyone can turn into a username), the Roblox server you are in and the skin you wear, so it knows you use the script there. It never gets your saved skins, favorites or settings. The Community key is a random id kept in `Copier_CommunityKey.txt`; it lets you delete your own posts and keeps anyone else from chatting as you.

## What you receive

Skins and names of the other users in the same Roblox server, which are:

- **checked like an imported share code** ([`Visual.validate`](../../src/avatar-copier.lua#L1944-L1995) and [`Codec.decode`](../../src/avatar-copier.lua#L1542-L1622)), and refused when anything is out of range; names are cleaned like one you type;
- **drawn as a separate local model** over the player's character ([Overlay](../reference/architecture.md#overlays)), so nobody's real character is ever changed;
- seen **only by you**. Players without the script see nothing different.

A synced skin also shows where the game shows that player's avatar (leaderboards, their card in the Roblox menu, Roblox's avatar panel) while **Show my avatar on the game's copies of me** is on.

Notices from the server are text only and show on your screen as a card, a notification or confetti; the newest one you saw is kept in `Copier_LyraNotices.txt` so it isn't shown twice.

## How one round of skin sync works

```mermaid
sequenceDiagram
    participant You as Your script
    participant S as Server
    participant Other as Other user's script
    You->>S: beat (job, user, hash, data if new, name)
    S-->>You: ok, peers: [{user, hash}], names
    You->>S: get (peer)
    S-->>You: ok, hash, data
    Note over You: Sync.decode checks the skin<br/>Overlay draws it on their character
    Other->>S: beat …
    S--)You: poke (live connection only)
    You->>S: leave (script closed)
```

Where the executor has `WebSocket.connect`, the script also opens `/v1/sync/ws` and beats as soon as the server sends `poke`, so another user's new skin shows in about a second. Every failure falls back to polling every 8 s.

## What a server must do

A compatible server keeps the latest `hash` and `data` per `job` and `user`, lists the other users of the same `job` in `peers`, and forgets users who stop sending beats. Because **any client can post anything**, it should also:

- rate-limit by IP address, not only by the user ID the client sends;
- cap the size of each skin (the client never sends more than 250,000 characters) and the number of users per job;
- clean names and messages, and check the Community key before deleting a post or sending a message;
- keep the data in storage of its own, separate from anything else, and delete old rows on a schedule;
- answer `{"ok": false}` to anything it refuses.

The request and reply formats are in [Data formats](../reference/data-formats.md#server-protocol).

## Under the hood

| Part | Code | What it does |
| --- | --- | --- |
| The address | [`ServerUrl`](../../src/avatar-copier.lua#L24 "local ServerUrl = type(Config.ServerUrl)") | Read from `Config.ServerUrl`, without a trailing `/`. Every path is built from it, and is empty when it is. |
| Skin sync on or off | [`Sync.enabled`](../../src/avatar-copier.lua#L18892-L18894) | A server, a live server and `request`. |
| One request | [`Sync.call`](../../src/avatar-copier.lua#L18895-L18901) | POSTs JSON with the executor's `request`; ignores anything that isn't JSON. |
| Your skin | [`Sync.mine`](../../src/avatar-copier.lua#L18910-L18930), [`Sync.hash`](../../src/avatar-copier.lua#L18903-L18907) | The JSON of what you wear and its FNV-1a hash. |
| Heartbeat | [`Sync.beat`](../../src/avatar-copier.lua#L18945-L19003) | Sends your hash, name and presence, resends with data when asked, reads the peers, names and requests. |
| Drawing others | [`Sync.draw`](../../src/avatar-copier.lua#L19077-L19119) | Fetches new skins and attaches overlays. |
| Checking a skin | [`Sync.decode`](../../src/avatar-copier.lua#L18932-L18942) | Size limit, JSON, `Visual.validate`, `Codec.decode`. |
| Live connection | [`Sync.pushLoop`](../../src/avatar-copier.lua#L19242-L19252) | Opens the WebSocket, pings every 25 s, falls back to polling. |
| The loop | [`Sync.start`](../../src/avatar-copier.lua#L19263-L19295) | Does nothing without a server. |
| Leaving | [`Sync.stop`](../../src/avatar-copier.lua#L19296-L19309), [`Sync.close`](../../src/avatar-copier.lua#L19310) | Clears the overlays and sends `leave`. |
| Skin requests | [`Sync.ask`](../../src/avatar-copier.lua#L19317-L19337), [`Sync.answer`](../../src/avatar-copier.lua#L19345-L19365) | Ask for a skin, accept or decline one. |
| Names | [`Ident.shared`](../../src/avatar-copier.lua#L18470-L18474), [`Ident.setPeers`](../../src/avatar-copier.lua#L18439-L18457) | The name you share and the ones you receive. |
| Short codes | [`Share.publishPacket`](../../src/avatar-copier.lua#L6072-L6078), [`Share.fetch`](../../src/avatar-copier.lua#L6083-L6090) | Store and read a shared skin. |
| Community | [`Community.list`](../../src/avatar-copier.lua#L6222-L6233), [`Community.post`](../../src/avatar-copier.lua#L6207-L6221) | Read and post skins. |
| Chat | [`Chat.fetch`](../../src/avatar-copier.lua#L6163-L6183), [`Chat.send`](../../src/avatar-copier.lua#L6190-L6200) | Read and send messages while the page is open. |
| Presence | [`Presence.beat`](../../src/avatar-copier.lua#L20679-L20690), [`Presence.start`](../../src/avatar-copier.lua#L20753-L20773) | The minute beat; does nothing without a server. |

### Nothing runs without an address

```lua excerpt
local ServerUrl = type(Config.ServerUrl) == "string" and Config.ServerUrl:gsub("/+$", "") or ""
…
Sync.Url = ServerUrl ~= "" and ServerUrl .. "/v1/sync" or ""
…
function Sync.enabled()
    return App.alive() and not Sync.Closed and Sync.Url ~= "" and game.JobId ~= "" and Sync.requestFn() ~= nil
end
```

### Another user's skin is untrusted

```lua excerpt
-- Another user's skin is untrusted: it goes through the same checks as an imported skin code.
function Sync.decode(text)
```

---

| ← Previous | Up | Next → |
| :--- | :---: | ---: |
| [Hotkeys and chat](hotkeys-and-chat.md) | [All docs](../README.md) | [Visual-only mode](visual-only.md) |
