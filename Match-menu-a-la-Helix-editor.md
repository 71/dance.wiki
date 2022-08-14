This adds something similar to Helix's [match menu](https://docs.helix-editor.com/keymap.html#match-mode). Useful for macOS users, since [Alt+i doesn't work](https://github.com/71/dance/issues/220).

```json

    {
        "key": "m",
        "command": "dance.openMenu",
        "when": "editorTextFocus && dance.mode == 'normal'",
        "args": {
            "menu": {
                "items": {
                    "i": {
                        "text": "select inside",
                        "command": "dance.seek.askObject.inner",
                    },
                    "a": {
                        "text": "select around",
                        "command": "dance.seek.askObject",
                    },
                    "m": {
                        "text": "goto matching bracket",
                        "command": "dance.seek.enclosing"
                    }
                }
            }
        }
    },
```