[Docs](../README.md) / Features / **Hotkeys and chat**

# <img src="../assets/icons/hotkeys.png" width="40" alt=""> Hotkeys and chat commands

Keyboard shortcuts and chat commands that work while the script runs, even with the window hidden.

## Keys

| Key | What it does |
| --- | --- |
| <kbd>RightControl</kbd> | Shows or hides the window. Change it in [Settings](../tabs/settings.md#open--close). |
| <kbd>Ctrl</kbd>+<kbd>K</kbd> | Opens **Quick find** while the window is open. See [The window](window.md#quick-find). |
| <kbd>L</kbd> | **ToolsGiver** on or off. Every 1.5 s it looks for tools you don't have in the workspace, `Lighting`, `ReplicatedStorage`, `ReplicatedFirst`, `StarterPack` and `Players`, and puts a copy in your backpack. |
| <kbd>K</kbd> | Hides the game's interface (everything except this window and the touch controls) plus Roblox's own interface. Press again to bring back exactly what was visible. |

> [!NOTE]
> Keys are ignored while you type in a text box or the chat. <kbd>L</kbd> and <kbd>K</kbd> need a keyboard; they have no touch buttons. You can change them in the `Config` table at the top of the script ([Configuration](../reference/configuration.md)).

Earlier versions also had a free camera on <kbd>V</kbd> and a left-hand tool copy on <kbd>R</kbd>. Both were removed: games that reload on <kbd>R</kbd> flipped the character or dropped it under the map.

> [!WARNING]
> ToolsGiver copies exist **on your client only**. Whether a copied tool does anything depends on the game; most games check tools on the server.

## Chat commands

| Command | What it does |
| --- | --- |
| `/e copier`, `/e hub`, `/copier`, `/hub` | Shows the window. (`/e dance1` and `/dance1` do too.) |
| `/e next` | Next avatar in the [cycle](../tabs/auto-cycle.md). |
| `/e prev` | Previous avatar in the cycle. |
| `/e cycle` | Turns the cycle on or off. |

`/e` commands go through Roblox's emote command, so they don't show up in the chat window.

> [!TIP]
> A message can reach the script through more than one chat event. The script acts on it once: the cycle commands are ignored when the same one arrived less than a second ago, and showing a window that is already open does nothing.

## Under the hood

| Part | Code | What it does |
| --- | --- | --- |
| The key handler | [the `InputBegan` handler](../../src/avatar-copier.lua#L1466-L1470 "RegisterConnection(UIS.InputBegan:Connect(function(input, processed)") | <kbd>L</kbd> and <kbd>K</kbd>. |
| Hide interface | [`F.ToggleUI`](../../src/avatar-copier.lua#L272-L295) | Remembers which interfaces were on and restores exactly those. |
| ToolsGiver | [`F.startToolsGiverLoop`](../../src/avatar-copier.lua#L298), [the toggle](../../src/avatar-copier.lua#L6710 "ToolsGiver enabled.") | The 1.5 s scan, and the on/off switch with its status message. |
| Window key and chat | [`UI.inputs`](../../src/avatar-copier.lua#L15148-L15196) | The hub shortcut, the key capture in Settings and every chat command. |

### One function reads every chat message

```lua excerpt
    local function chat(message)
        local normalized=message:lower():gsub("%s+","")
        if normalized=="/ecopier" or normalized=="/ehub" or normalized=="/copier" or normalized=="/hub" or normalized=="/edance1" or normalized=="/dance1" then
            UI.Minimized=false; UI.setVisible(true); UI.layout(false); App.report("Hub opened.","info")
            return
        end
        -- The same message can arrive through more than one chat event; act on it once.
        local command=normalized:gsub("^/e","/")
        if command~="/next" and command~="/prev" and command~="/cycle" then return end
        if UI.LastChatCommand==command and os.clock()-(UI.LastChatAt or 0)<1 then return end
```

It is connected to the old chat (`Player.Chatted`), the new chat (`TextChatService.MessageReceived`), Roblox's emote command and a `TextChatCommand` named `LyraCopierCommand` for `/copier` and `/hub`.

### Hiding the interface remembers what was visible

```lua excerpt
            for _, gui in ipairs(pg:GetChildren()) do
                if gui:IsA("ScreenGui") and gui.Name ~= "CopierHubGUI" and gui.Name ~= "TouchGui" then
                    HiddenGuis[gui] = gui.Enabled
                    gui.Enabled = false
                end
            end
```

### Roblox APIs and executor functions used

| Name | Used for |
| --- | --- |
| `UserInputService.InputBegan`, `InputEnded`, `InputChanged` | Keys, mouse and touch |
| `StarterGui:SetCoreGuiEnabled` | Hiding Roblox's interface |
| `Player.Chatted`, `TextChatService`, `TextChatCommand` | Chat commands |
| `firetouchinterest` (executor, optional) | ToolsGiver touching tools lying in the workspace |

---

| ← Previous | Up | Next → |
| :--- | :---: | ---: |
| [The window](window.md) | [All docs](../README.md) | [Server features](server.md) |
