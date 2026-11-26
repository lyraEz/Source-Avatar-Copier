[Docs](../README.md) / Tabs / **Saved Skins**

# <img src="../assets/icons/saved-skins.png" width="40" alt=""> Saved Skins

Your own library of looks. **Save** takes a picture-perfect copy of what your character looks like right now, so you can wear it again later, in any game, or send it to a friend as a code. Inside the window the list is titled **Catalog saves**.

> [!IMPORTANT]
> A saved skin records the **real parts** of your character (meshes, sizes, colours, effects, joints), not just a list of catalog items. That is why a skin built in a "Catalog Creator" game still looks the same in other games.

With a server set in `Config.ServerUrl`, a bar at the top switches between **My skins**, **Community** and **Chat** (see [Server features](../features/server.md)). Without one, which is how this repository ships, the page only shows your own skins.

## Try it

1. Join a Catalog Creator game (or any game) and dress your character the way you want.
2. Open **Saved Skins**, type a name in **Name the skin you're wearing** and tap **Save**.
3. Later, in any game, tap **Wear** on that skin.

The **How it works** link on the page shows the same three steps.

## What every control does

### Saving

| Control | What it does |
| --- | --- |
| **Name the skin you're wearing** | The name of the new skin (up to 48 characters). Empty names become "New skin". |
| **Save** | Captures what your character looks like now, item adjustments, gear and background included, and adds it to the top of the library. |

### Your library

| Control | What it does |
| --- | --- |
| **Search your saved skins** | Filters by name or by where the skin came from ("My character · R15", "Shared code"…). |
| Count | "4/100 saved": the library holds up to 100 skins. |
| Picture | A small 3D render of the skin, made one at a time in the background. |
| **Wear** | Puts the skin on your character. A skin worn a moment ago goes back on at once. |
| Box button | Opens the skin in the [Copy Avatar](copy-avatar.md) 3D preview. **Apply avatar** then wears the saved skin. |
| Pencil | Opens the edit panel below the row (tap again to close it). |
| **Select skins** | Pick several skins, then **Share** them in one code (a pack, up to 20 skins) or **Delete** them. **All** picks every skin; **Delete all** empties the library. Both ask first, and **Undo** in the message brings the deleted skins back while the script runs. |

The row says **Wearing now** when that skin is on you.

### The edit panel (pencil)

| Control | What it does |
| --- | --- |
| Name field + **Rename** | Changes the name. |
| **Update** | Captures your current look **over** this skin (same name, new content). |
| **Copy** | Duplicates the skin as "<name> copy". |
| **Share** | Makes a share code, copies it to the clipboard and shows it in **Share & import**. |
| **Cycle** | Adds the skin to the avatar cycle in [Auto & Cycle](auto-cycle.md). |
| **Delete** | Removes it from the library, after you confirm. |
| **Post** | Only with a server: posts the skin to the Community, with an optional description and your Discord username. |

### Share & import

| Control | What it does |
| --- | --- |
| Top box | Shows the last share code (read-only). Select it and copy it when the clipboard doesn't work. |
| Bottom box | Paste a code that starts with `LYRA3:` (or the older `LYRA2:`), the full text of an old JSON backup or, with a server, a short code (`username \| skin name`). |
| **Import code / JSON** | Checks the code and adds it to the library. A pack adds all of its skins. An old JSON backup is named after the text in the name field at the top. |

Without a server, **Share** always gives the full `LYRA3:` code. With one, it gives a short code kept on the server, and the full code when the server can't be reached.

> [!TIP]
> Full codes are long. Chat apps and some text boxes cut them, which makes them fail with "Code not recognized." Send them as a file or through a site that keeps the whole text.

> [!WARNING]
> **Save** records every accessory you are wearing, including items the game put on you (a holster, a weapon). Wearing the skin later adds static copies of them. Save where the game hasn't added anything.

## Saved on R15, worn on R6?

Skins are rig specific. When your character uses the other rig, the skin is rebuilt from its avatar description instead, and the status line says:

> This skin was saved on R15 but your character is R6; it was rebuilt from its avatar description, so custom details may differ.

With [Visual-only](../features/visual-only.md) on, an R15 skin is drawn as R15 over an R6 character instead.

## What Save records

```mermaid
flowchart TD
    A["Save"] --> B["Looks.capture"]
    B --> C["Codec.encode: the avatar description"]
    B --> D["Visual.capture: the real parts"]
    D --> D1["Body parts: mesh, texture, colour, size, material"]
    D --> D2["Effects on them: particles, fire, lights, trails…"]
    D --> D3["Accessories, clothes, body colours, scales"]
    D --> D4["Joint offsets, hip height, animation ids, a pose kept apart"]
    B --> G["Item adjustments, gear and background"]
    C --> E["Visual.validate checks every value"]
    D --> E
    E --> F["Saved in Copier_SavedProfiles.json"]
```

A skin saved in a posing game is saved standing; the pose is kept apart and only shows in your pictures (the Roblox menu and the game's pictures of you).

## Under the hood

| Part | Code | What it does |
| --- | --- | --- |
| The page | [`UI.buildLooks`](../../src/avatar-copier.lua#L11383-L11460) | Save, the guide, the search, Select, the list and Share & import. |
| The list | [`UI.renderLooks`](../../src/avatar-copier.lua#L11365-L11382) | Filters `Store.Looks` and draws a row (plus the edit panel for the selected skin). |
| One row | [`UI.lookRow`](../../src/avatar-copier.lua#L11138-L11174) | Picture, name, detail, Wear, preview and pencil. |
| Edit panel | [`UI.lookManage`](../../src/avatar-copier.lua#L11175-L11250) | Rename, Update, Copy, Share, Cycle, Delete and Post. |
| Select | [`UI.setPicking`](../../src/avatar-copier.lua#L11279-L11283), [`UI.sharePicked`](../../src/avatar-copier.lua#L11342-L11364), [`UI.deletePicked`](../../src/avatar-copier.lua#L11336) | Picks several skins and shares or deletes them together. |
| Save / Update | [`UI.captureLook`](../../src/avatar-copier.lua#L11058-L11074) → [`Looks.capture`](../../src/avatar-copier.lua#L5956-L6000) | Refuses while an avatar is being applied, reads the description, captures the parts, saves. |
| Reading the parts | [`Visual.capture`](../../src/avatar-copier.lua#L2142-L2212) | Walks your character and records everything listed above. |
| Checking values | [`Visual.validate`](../../src/avatar-copier.lua#L1944-L1995) | The same limits for your file, share codes and synced skins. See [Limits](../reference/data-formats.md#limits). |
| Share code | [`Looks.share`](../../src/avatar-copier.lua#L6051-L6053), [`Looks.packPacket`](../../src/avatar-copier.lua#L6046-L6050) | `LYRA3:` followed by the JSON of one skin, or of a pack. |
| Short code | [`Share.publishPacket`](../../src/avatar-copier.lua#L6072-L6078) | Only with a server; `nil` and `"no_server"` without one. |
| Import | [`Looks.import`](../../src/avatar-copier.lua#L6001-L6035) | Reads `LYRA3:`, `LYRA2:`, plain JSON, packs, old JSON backups and short codes. |
| Old backups | [`Visual.legacy`](../../src/avatar-copier.lua#L2213-L2239) | Converts the old Portuguese-keyed format. |
| Wear | [`UI.wearLook`](../../src/avatar-copier.lua#L11134-L11137) | Applies the skin through `App.applySnapshot`. |
| Preview | [`UI.previewLook`](../../src/avatar-copier.lua#L11102-L11133) | Builds the skin with its own rig in the 3D preview. |
| Building the model | [`Visual.model`](../../src/avatar-copier.lua#L2456-L2477) | Asks Roblox for a model and reshapes it to match the saved parts. |
| Thumbnails | [`UI.lookThumb`](../../src/avatar-copier.lua#L13437-L13465), [`UI.runThumbQueue`](../../src/avatar-copier.lua#L13398-L13436) | Renders skins one at a time and caches them until the skin is updated. |

### A skin can only be saved from your own, settled character

```lua excerpt
function Looks.capture(model, name, existingKey)
    assert(App.alive() and not App.Busy and not App.Dirty, "Wait for the application to finish or restore your character before saving.")
    assert(model == lp.Character, "Capture only accepts your current character.")
```

### What a share code is

```lua excerpt
function Looks.packPacket(rows)
    local skins = {}
    for _, row in ipairs(rows) do table.insert(skins, {Name = row.Name, Data = row.Data}) end
    return HttpService:JSONEncode({Version = 3, Name = tostring(#rows) .. " skins", Skins = skins})
end
function Looks.share(row)
    return "LYRA3:" .. HttpService:JSONEncode({Version = 2, Name = row.Name, Data = row.Data})
end
```

### Imports are checked before anything is built

A code from someone else is outside data. It goes through `Visual.validate` and `Codec.decode`, and is re-encoded, so only known, in-range fields are kept:

```lua excerpt
function Looks.readData(raw)
    assert(type(raw) == "table", "Code not recognized.")
    if raw.Visual then Visual.validate(raw.Visual) end
    local valid, desc = pcall(Codec.decode, raw)
    assert(valid and desc, "Incompatible description.")
```

The full format is in [Data formats](../reference/data-formats.md#share-codes).

### Roblox APIs used

| API | Used for |
| --- | --- |
| `Humanoid:GetAppliedDescription` | Your description when the Humanoid has none attached |
| `HttpService:JSONEncode`, `JSONDecode`, `GenerateGUID` | Share codes, the saved file and skin ids |
| `AssetService:CreateMeshPartAsync` | Rebuilding saved meshes (cached, up to 64) |
| `setclipboard` / `toclipboard` (executor) | Copying the share code |

## Messages you may see

| Message | Meaning |
| --- | --- |
| "Skin saved using the character's real appearance." | Saved. |
| "Skin saved without 1 item built from several parts (…)" | Accessories made of several parts can't be recorded; the rest of the skin is saved. |
| "Wait for the application to finish or restore your character before saving." | An avatar is being applied, or the last one failed halfway. |
| "Limit of 100 skins." / "Not enough room in your library (100 skins at most)." | Delete some skins first. |
| "Paste a LYRA code or the full contents of the old JSON." / "Code not recognized." | The code is cut short or changed. |
| "Short codes need a server (Config.ServerUrl). Ask for the full LYRA code instead." | You pasted a short code, and no server is set. |
| "These skins are too big for one code. Pick fewer skins." | A pack over the size limit. |
| "Skin kept for this session only; the executor could not save the file." | Your executor can't write files. |

More in [Troubleshooting](../troubleshooting.md#restore-and-saved-skins).

---

| ← Previous | Up | Next → |
| :--- | :---: | ---: |
| [Favorites & Recent](favorites-recent.md) | [All docs](../README.md) | [Roblox Shop](roblox-shop.md) |
