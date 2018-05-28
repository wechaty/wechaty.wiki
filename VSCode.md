## EXTENSION

### Better Align

Install `Better Align` from the Marketplace, then `Shift + Command + p` -> `>Preferences: Open Keyboard Shortcuts File` -> `keybindings.json`, put the following json to it:

```json
// Place your key bindings in this file to overwrite the defaults
[
  { "key": "ctrl+cmd+=",  "command": "wwm.aligncode",
                        "when": "editorTextFocus && !editorReadonly" }
]
```
