[Docs](../README.md) / Features / **Themes and languages**

# <img src="../assets/icons/themes.png" width="40" alt=""> Themes and languages

The window can speak six languages and wear several colour themes, fonts and text sizes. All of them are in [Settings › Look](../tabs/settings.md#look) and change the open window in place, without closing it.

## Languages

<img src="../assets/icons/languages.png" width="32" alt="">

| Choice | Language |
| --- | --- |
| Automatic (default) | Follows your Roblox language, and English when it isn't one of these. |
| English | |
| Português | |
| Español | |
| Русский | |
| Bahasa Indonesia | |
| Tiếng Việt | |

Everything the window shows is translated: pages, settings, buttons, pop-ups and the status line. The script itself is written in English; the translations live in one table at the end of the file, `Lang.Data`, with one line per English text and a column per language, separated by tabs:

```text
Show notifications	Mostrar notificações	Mostrar notificaciones	Показывать уведомления	Tampilkan notifikasi	Hiện thông báo
```

A line that starts with `~` is a Lua pattern for texts with a changing part (a name, a number), and `%1` in a translation puts that part back. A text with no line stays in English.

### Adding or fixing a translation

1. Find the English text in `Lang.Data` (or add a line for a new one, with all six columns).
2. Change the column of your language. Keep the tabs between columns, and `\n` for a line break.
3. Run the [checks](../reference/development.md#checking-a-change).

## Themes

| Group | Themes |
| --- | --- |
| Classic | Lavender (default), Midnight, Rose, Mint, Ember |
| Seasonal | Halloween, Christmas |

**Settings › Look › Theme** is a gallery: every theme as a small picture of the window in its colours. The seasonal themes also dress the window up (pumpkins and bats, snow, a string of lights); **Theme decorations** turns those pieces off. **Performance mode** keeps them still, and **Reduced motion** stops them.

With a [server](server.md) set, the gallery also shows the verified creator themes (Gilded, Aurora and Prism), which only verified creators can keep and anyone can try for ten seconds. Without a server they are hidden.

### Adding a theme

A theme is a palette in `UI.Themes`: the colour of each role (`Base`, `Card`, `Raised`, `Line`, `Accent`, `AccentDark`, `Text`, `Muted`, `Green`, `Red`, `Gold`) and the two colours of the `Sheen`. Add it there, to `Store.SettingOptions.Theme` and to a group of `UI.ThemeGroups`.

## Fonts and text size

| Setting | Choices |
| --- | --- |
| Font | Builder Sans (default), Gotham, Nunito, Ubuntu, Fredoka One, Patrick Hand |
| Text size | 80% to 130% |

A font your Roblox version doesn't have is refused with a message, and the window keeps the one it had.

## Under the hood

| Part | Code | What it does |
| --- | --- | --- |
| Languages | [`Lang.Codes`](../../src/avatar-copier.lua#L2845), [`Lang.Names`](../../src/avatar-copier.lua#L2846) | The six languages and their names. |
| Automatic | [`Lang.detect`](../../src/avatar-copier.lua#L2847-L2852) | Your Roblox language, when it is one of the six. |
| Loading | [`Lang.load`](../../src/avatar-copier.lua#L2853-L2873) | Reads the column of the chosen language from `Lang.Data`. |
| Translating | [`Lang.text`](../../src/avatar-copier.lua#L2874-L2897) | Exact texts first, then patterns, then known pieces of longer messages. |
| Switching | [`UI.setLanguage`](../../src/avatar-copier.lua#L8425-L8433) | Relabels the open window. |
| Palettes | [`UI.Themes`](../../src/avatar-copier.lua#L6912-L6933), [`UI.palette`](../../src/avatar-copier.lua#L6939-L6944) | Every theme's colours. |
| Switching theme | [`UI.setTheme`](../../src/avatar-copier.lua#L19641-L19657), [`UI.restyle`](../../src/avatar-copier.lua#L19574-L19640) | Maps every colour of the old palette to the same role in the new one. |
| The gallery | [`UI.themeGallery`](../../src/avatar-copier.lua#L19682-L19704) | The pictures of the window in each theme. |
| Decorations | [`UI.Decor.apply`](../../src/avatar-copier.lua#L19852-L19961) | The pieces around and inside the window. |
| Fonts | [`UI.FontList`](../../src/avatar-copier.lua#L6945-L6952), [`UI.setFont`](../../src/avatar-copier.lua#L19658-L19669) | The fonts and switching between them. |

---

| ← Previous | Up | Next → |
| :--- | :---: | ---: |
| [Visual-only mode](visual-only.md) | [All docs](../README.md) | [Architecture](../reference/architecture.md) |
