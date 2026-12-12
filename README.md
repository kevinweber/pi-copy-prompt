# @kevinweber/pi-copy-prompt

Copy your current Pi draft to the clipboard with **⌘Y** on macOS (`super+y`). Collapsed pasted text is copied in full, and the editor briefly shows `prompt copied`.

## Install

```bash
pi install npm:@kevinweber/pi-copy-prompt
```

## Behavior

- Copies draft text without submitting it, preserving whitespace and expanding collapsed pastes.
- Does not copy system instructions, conversation history or attachments.
- Leaves the clipboard unchanged when the draft is empty or whitespace-only.
- Reports clipboard errors.

## Keybinding setup

The `⌘Y` shortcut requires your IDE or terminal to forward `super+y` as the escape sequence `[121;9u`. Whether this works out of the box depends on your environment.

**VS Code (integrated terminal):** VS Code sends this sequence automatically from version 1.86 onwards via the kitty keyboard protocol. If `⌘Y` does not trigger the extension, add this rule to `~/Library/Application Support/Code/User/keybindings.json`:

```json
{
  "key": "cmd+y",
  "command": "workbench.action.terminal.sendSequence",
  "args": { "text": "\u001b[121;9u" },
  "when": "terminalFocus"
}
```

**Antigravity IDE:** Same JSON format as VS Code, but keybindings live at `~/Library/Application Support/Antigravity IDE/User/keybindings.json`.

**Other environments:** Consult your terminal emulator's documentation for binding a key to a custom escape sequence. The sequence Pi listens for is `[121;9u`.

## Compatibility and privacy

Requires Node.js >=22.19.0 and Pi with custom-editor and expanded-paste support.

Your terminal must support the Super/Command modifier, typically through the Kitty keyboard protocol, and pass the shortcut through to Pi. `ctrl+y` keeps its usual yank behavior.

Do not combine this package with another custom-editor extension or a local copy of this extension. Pi supports only one custom editor at a time.

Remote clipboard copying requires terminal support for OSC 52; the confirmation cannot guarantee that the terminal accepted it. Copied text may be saved in clipboard history or synced to other devices.

## Contributing

See [CONTRIBUTING.md](https://github.com/kevinweber/pi-copy-prompt/blob/main/CONTRIBUTING.md) for development checks.

## License

MIT © Kevin Weber
