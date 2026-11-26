[Docs](../README.md) / Features / **The window**

# <img src="../assets/icons/window.png" width="40" alt=""> The window

How to move, resize, hide and bring back the Avatar Studio window, and what each part of it is.

![Map of the Avatar Studio window](../assets/window.svg)

| # | Part | What it does |
| :-: | --- | --- |
| 1 | **Header** | The page's name, **Quick find** and the window buttons. Drag it to move the window. |
| 2 | **Minimize, maximize, close** | Minimize leaves only the header. Maximize fills the screen. Close **hides** the window (the script keeps running). |
| 3 | **Side menu** | Every [page](../README.md#the-tabs), in groups: Home; Avatars; Style; Automation; More. At the bottom, the Discord and you. |
| 4 | **Page** | The selected page. |
| 5 | **Status line** | The latest message. Its dot is green for success, gold for a warning, red for an error. |
| 6 | **Resize grip** | Drag it to change the window size. The size is saved. |
| 7 | **Floating button** | Shown while the window is hidden. Tap it to bring the window back, or drag it out of the way. |

> [!NOTE]
> The map shows the default window on a computer (880 × 680 at 100%). The real window uses the logo image, your theme and your interface size.

The window lives in the executor's hidden container when it has one (`gethui`), else in `CoreGui`, and in your `PlayerGui` only when neither can hold it. Games can't see or remove it there.

## On phones and small windows

The side menu changes with the width of the window:

| Window width | Side menu |
| --- | --- |
| 820 or more | Icons, names and group titles |
| 560 to 819 | A rail of icons; their names show when you point at them |
| Under 560 | Hidden. The **menu** button in the header opens it as a drawer. |

On screens smaller than 500 pixels the window starts 560 wide and takes the full height, and **Auto** interface size is a little smaller.

## Quick find

The search in the header (or <kbd>Ctrl</kbd>+<kbd>K</kbd>) searches every page and every setting, card and section of the window. Type a few letters in any language the window speaks (accents and case don't matter) and pick a result: its page opens, a folded group holding it unfolds, the page scrolls to it and a ring lights it up for a few seconds. The arrow keys move, <kbd>Enter</kbd> opens and <kbd>Esc</kbd> closes.

After a jump to another page, a **Back** chip at the bottom offers the way back for a few seconds. On a page scrolled far down, a round button brings it back to the top. Every page also remembers where it was scrolled to, the next time the script runs too.

## Hiding and reopening

Tap **close** (the X) to hide the window. To bring it back:

| Way | Works when |
| --- | --- |
| **Floating button** | [Floating button](../tabs/settings.md#open--close) is on (the default). |
| **Hub shortcut** (<kbd>RightControl</kbd>) | You have a keyboard. Pressing it again hides the window. |
| `/e copier` (or `/e hub`, `/copier`, `/hub`) in chat | Roblox lets your account chat. |
| Open and close the Roblox menu **3 times within 5 seconds** | [Reopen with the Roblox menu](../tabs/settings.md#open--close) is on (the default). |

The **How to reopen the window** card in [Settings](../tabs/settings.md) shows, live, which of these work on your device.

> [!IMPORTANT]
> The script never lets you lock yourself out. With the floating button off:
> - the first time you hide the window it tells you how to get it back, and asks to confirm;
> - if **nothing** could reopen it (no keyboard, no chat, menu shortcut off), it offers to turn the menu shortcut on before hiding;
> - **Start hidden** is skipped when nothing could reopen the window.

When the Roblox menu shortcut reopens the window, a notification says so and offers **Turn off shortcut**, in case it happened by accident.

## Notifications and dialogs

- **Notifications** slide in at the bottom-right corner, at most 4 at a time. A line under each one shows the time left. Tap one to close it. **Show notifications** in [Settings](../tabs/settings.md) turns them all off.
- **Dialogs** ask before anything that deletes data (removing a favorite, clearing a list, deleting a skin). Some count down and cancel themselves.

## Under the hood

| Part | Code | What it does |
| --- | --- | --- |
| Building the window | [`UI.buildShell`](../../src/avatar-copier.lua#L9387-L9548) | The `ScreenGui`, header, buttons, side menu, status line, floating button and blur. |
| Where it lives | [`UI.mount`](../../src/avatar-copier.lua#L8838-L8846), [`UI.guiParents`](../../src/avatar-copier.lua#L8832-L8837) | `gethui`, then `CoreGui`, then `PlayerGui`. |
| Quick find | [`UI.buildFind`](../../src/avatar-copier.lua#L9223-L9261), [`UI.findResults`](../../src/avatar-copier.lua#L9177-L9222), [`UI.openFind`](../../src/avatar-copier.lua#L9322-L9334) | The search over every page and setting. |
| Jumping to a setting | [`UI.spotlight`](../../src/avatar-copier.lua#L8955-L8986) | Opens the page, unfolds, scrolls and lights the target up. |
| Back and To the top | [`UI.buildBack`](../../src/avatar-copier.lua#L9074-L9087), [`UI.showBack`](../../src/avatar-copier.lua#L9088-L9102), [`UI.buildTop`](../../src/avatar-copier.lua#L9113-L9124) | The way back after a jump, and the button to the top of a long page. |
| Layout | [`UI.layout`](../../src/avatar-copier.lua#L9593-L9722) | Sizes everything from the screen, the interface size and the saved window size. |
| Interface size | [`UI.scale`](../../src/avatar-copier.lua#L9587-L9592) | The `UIScale` value. |
| Moving | [`UI.drag`](../../src/avatar-copier.lua#L9556-L9584) | Dragging the header and the floating button, kept inside the screen. |
| Resizing | [`UI.buildResizeGrip`](../../src/avatar-copier.lua#L9842-L9888) | The grip and the "820 × 600" badge while you drag. |
| Switching tabs | [`UI.selectTab`](../../src/avatar-copier.lua#L10023-L10058) | Shows one page and refreshes it. |
| Show / hide | [`UI.setVisible`](../../src/avatar-copier.lua#L9962-L10022) | The flight to and from the floating button. Calling it twice does nothing. |
| Close button | [`UI.closeHub`](../../src/avatar-copier.lua#L9925-L9943) | The lock-out checks described above. |
| Reopen methods | [`UI.reopenMethods`](../../src/avatar-copier.lua#L9899-L9905), [`UI.canReopen`](../../src/avatar-copier.lua#L9906) | Which ways back work right now. |
| Menu shortcut | [`UI.watchMenu`](../../src/avatar-copier.lua#L15129-L15147), [`UI.menuReopen`](../../src/avatar-copier.lua#L15117-L15128) | Counts menu open/close pairs while hidden. |
| Blur and glass | [`UI.effects`](../../src/avatar-copier.lua#L9834-L9841) | Background blur, transparency, floating button visibility. |
| Status line | [the status handler](../../src/avatar-copier.lua#L22119 "App.Notify=function(message,kind)") | Colours the dot and text by message kind. |
| Notifications | [`Toast.new`](../../src/avatar-copier.lua#L6728-L6754), [`Toast:Notify`](../../src/avatar-copier.lua#L6790-L6893) | A self-contained component; its options are in [Development](../reference/development.md#toast-notifier). |
| Dialogs | [`UI.buildModal`](../../src/avatar-copier.lua#L13668-L13679), [`UI.confirm`](../../src/avatar-copier.lua#L13698-L13713) | Title, text, Cancel and Confirm, with an optional countdown. |

### The side menu follows the window width

```lua excerpt
    UI.Narrow=w<560
    UI.Rail=not UI.Narrow and w<820
    local side=UI.Narrow and 0 or (UI.Rail and UI.RailW or UI.SideW)
```

### The menu shortcut only counts while the window is hidden

```lua excerpt
    -- A close only counts when its open was seen while the window was hidden and the shortcut was on.
    UI.connect(GuiService.MenuClosed,function()
        local opened=openedAt; openedAt=nil
        if not opened or UI.Visible or not Store.Settings.MenuReopen then table.clear(stamps); return end
        local now=os.clock()
        table.insert(stamps,now)
        while #stamps>0 and now-stamps[1]>5 do table.remove(stamps,1) end
        if #stamps>=3 then table.clear(stamps); UI.menuReopen() end
    end)
```

### Roblox APIs used

| API | Used for |
| --- | --- |
| `ScreenGui`, `Frame`, `CanvasGroup`, `UIScale`, `UICorner`, `UIStroke`, `UIGradient` | The window itself |
| `gethui` (executor, optional), `CoreGui` | Where the window lives |
| `BlurEffect` in `Lighting` | The background blur |
| `TweenService` | Every animation |
| `GuiService.MenuOpened`, `MenuClosed` | The menu shortcut |
| `UserInputService` | Dragging, resizing and the shortcut key |

---

| ← Previous | Up | Next → |
| :--- | :---: | ---: |
| [Creator](../tabs/creator.md) | [All docs](../README.md) | [Hotkeys and chat](hotkeys-and-chat.md) |
