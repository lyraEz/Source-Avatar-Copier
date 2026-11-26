[Docs](../README.md) / Tabs / **Customize**

# <img src="../assets/icons/customize.png" width="40" alt=""> Customize

Everything that edits the avatar you are wearing, in one place: the skin tone, the body size, single items (move, turn, resize or fade them) and the order of layered clothing. Only you see the changes, like everything else the copier does.

## Try it

1. Wear an avatar (from [Copy Avatar](copy-avatar.md), a [saved skin](saved-skins.md) or your own).
2. Open **Customize**, find a hat under **Items** and tap **Adjust**.
3. Drag **Size** down, or tap **Hide item, keep effects** to keep only its fire or sparkles.
4. Tap **Save as new skin** to keep the result.

## What every control does

### The avatar you wear

| Control | What it does |
| --- | --- |
| **Save as new skin** | Saves what you wear now, adjustments included, as a new skin in [Saved Skins](saved-skins.md). |
| **Update saved skin** | When the avatar you wear is a saved skin, saves the changes over it. |
| **Add or remove items in the Roblox Shop** | Opens the shop's **Wearing** view, with the items of the avatar you wear. See [Roblox Shop](roblox-shop.md). |
| **See it in Roblox's avatar panel** | Opens Roblox's own avatar panel on the items you are wearing. Prices and the owned mark come from your real inventory. |

### Skin tone

A row of skin colours. Tapping one recolours every body part. A saved skin keeps its look; only the colour changes.

### Body size

| Setting | Range | What it changes |
| --- | --- | --- |
| Height, Width, Depth, Head size | 50% to 200% | How tall, wide and thick the body is, and the size of the head. |
| Body type | 0% to 100% | From the classic shape (0%) to a more realistic one. |
| Proportions | 0% to 100% | Slender (0%) or broader (100%) with Body type. |

Pick the sizes, then tap **Apply body size**. A saved skin is rebuilt from its items for this, so custom details may change.

### Avatar rig (visual-only)

Your character's rig is set by the game. With [Visual-only](../features/visual-only.md) on, the avatar drawn over it can be **Same as the game**, **R15** or **R6**; the other rig moves with its own animations. Picking a rig the game doesn't use offers to turn Visual-only on.

### Items

Each accessory of the avatar you wear, with **Adjust**:

| Control | What it does |
| --- | --- |
| **Move left / right**, **Move up / down**, **Move back / front** | Moves the item up to 6 studs from where it hangs. |
| **Turn**, **Tilt**, **Roll** | Turns it up to 180° each way. |
| **Size** | 5% to 500% of its size. |
| **Fade** | Makes it see-through. |
| **Hide item, keep effects** / **Show item** | Hides the item but keeps its fire, sparkles or particles. |
| **Reset** | Puts the item back as it was. |

Effects such as fire and sparkles keep their own size, so a tiny or hidden item still shows its effect. Layered clothing is fitted to the body, so it can only fade.

Adjustments are kept: in the saved skin's data for a saved skin, and otherwise in your saved file for your own avatar and for every Roblox profile you copy. They come back after a respawn, a teleport, in the next server and when items are added or removed.

### Clothing layers

Layered clothing, outermost first. Move a layer up to wear it over the others.

## Under the hood

| Part | Code | What it does |
| --- | --- | --- |
| The page | [`UI.buildCustomize`](../../src/avatar-copier.lua#L12766-L12838) | Every card on this tab. |
| Refresh | [`UI.renderCustomize`](../../src/avatar-copier.lua#L12839-L12852), [`UI.renderCustomizeItems`](../../src/avatar-copier.lua#L12853-L12885), [`UI.renderCustomizeLayers`](../../src/avatar-copier.lua#L12922-L12949) | Redraws the page for the avatar you wear. |
| One change | [`Customize.edit`](../../src/avatar-copier.lua#L5788-L5809) | Puts a change on the avatar you wear as a new snapshot, so Undo and the timeline cover it. |
| Skin tone | [`Customize.skinTone`](../../src/avatar-copier.lua#L5810-L5819) | Recolours every body part. |
| Body size | [`Customize.setScales`](../../src/avatar-copier.lua#L5820-L5824) | Applies the six scale values. |
| Layers | [`Customize.layers`](../../src/avatar-copier.lua#L5832-L5850), [`Customize.moveLayer`](../../src/avatar-copier.lua#L5851-L5871) | Reads and reorders layered clothing. |
| Item adjustments | [`Tweaks.apply`](../../src/avatar-copier.lua#L1684-L1725), [`Tweaks.clean`](../../src/avatar-copier.lua#L1644-L1660) | Moves, turns, resizes or fades one accessory; checks saved values. |
| Keeping them | [`Tweaks.owner`](../../src/avatar-copier.lua#L3084-L3089), [`Tweaks.applySelf`](../../src/avatar-copier.lua#L3102-L3111) | Whose adjustments they are, and putting them back after a respawn. |

### The limits

```lua excerpt
local Tweaks = {Limits = {Move = 6, Turn = 180, SizeMin = 0.05, SizeMax = 5}}
```

An adjustment is stored by the accessory's name as `{P = {x, y, z}, R = {x, y, z}, S = size, T = fade}`. See [Data formats](../reference/data-formats.md#saved-file).

---

| ← Previous | Up | Next → |
| :--- | :---: | ---: |
| [Roblox Shop](roblox-shop.md) | [All docs](../README.md) | [Auto & Cycle](auto-cycle.md) |
