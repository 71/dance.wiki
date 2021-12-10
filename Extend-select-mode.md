This mode helps reduce the use of the shift key. When in this mode, all movement keys extend the current selection. It's an interesting twist on the Kakoune approach.

It's more like visual mode in Vim. [This extension](https://gitlab.com/dead10ck/visual-mode.kak) does the same for Kakoune. Some of the new Kakoune-like editors like [helix](https://docs.helix-editor.com/keymap.html#select--extend-mode) and [pepper](https://vamolessa.github.io/pepper/pepper/rc/bindings.html) provide something similar.

The first step is to add the custom mode to `settings.json`. Here's the addition of `extend-select`:

```json
    "dance.modes": {
        "extend-select": {
            "cursorStyle": "block",
        },
        "normal": {
            "cursorStyle": "block",
            "selectionBehavior": "character",
        }
    },
```

Here's a giant set of keys for `keybindings.json`. `v` toggles between `normal` and `extend-select` modes.

```json
      {
        "key": "v",
        "command": "dance.modes.set",
        "args": {"input": "extend-select"},
        "when": "editorTextFocus && dance.mode == 'normal'"
      },
      {
        "key": "escape",
        "command": "dance.modes.set.normal",
        "when": "editorTextFocus && dance.mode == 'extend-select'"
      },
      {
        "key": "v",
        "command": "dance.modes.set",
        "args": {"input": "normal"},
        "when": "editorTextFocus && dance.mode == 'extend-select'"
      },
      {
        "command": "dance.ignore",
        "key": "'",
        "when": "editorTextFocus && dance.mode == 'extend-select'"
      },
      {
        "command": "dance.ignore",
        "key": ",",
        "when": "editorTextFocus && dance.mode == 'extend-select'"
      },
      {
        "command": "dance.ignore",
        "key": "Shift+6",
        "when": "editorTextFocus && dance.mode == 'extend-select'"
      },
      {
        "command": "dance.ignore",
        "key": "Shift+3",
        "when": "editorTextFocus && dance.mode == 'extend-select'"
      },
      {
        "command": "dance.ignore",
        "key": "Shift+2",
        "when": "editorTextFocus && dance.mode == 'extend-select'"
      },
      {
        "command": "dance.ignore",
        "key": "Shift+Y",
        "when": "editorTextFocus && dance.mode == 'extend-select'"
      },
      {
        "command": "dance.ignore",
        "key": "Shift+D",
        "when": "editorTextFocus && dance.mode == 'extend-select'"
      },
      {
        "key": "Shift+Alt+0",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Rotate selections counter-clockwise (selections only)",
        "command": "dance.selections.rotate.selections.reverse"
      },
      {
        "key": "Shift+Alt+9",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Rotate selections clockwise (selections only)",
        "command": "dance.selections.rotate.selections"
      },
      {
        "key": "Shift+0",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Rotate selections counter-clockwise",
        "command": "dance.selections.rotate.both.reverse"
      },
      {
        "key": "Shift+9",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Rotate selections clockwise",
        "command": "dance.selections.rotate.both"
      },
      {
        "key": "Shift+-",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Trim whitespace",
        "command": "dance.selections.trimWhitespace"
      },
      {
        "key": "Shift+Alt+X",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Trim lines",
        "command": "dance.selections.trimLines"
      },
      {
        "key": "Enter",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Toggle selection indices",
        "command": "dance.selections.toggleIndices"
      },
      {
        "key": "Alt+S",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Split selections at line boundaries",
        "command": "dance.selections.splitLines"
      },
      {
        "key": "Shift+S",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Split selections",
        "command": "dance.selections.split"
      },
      {
        "key": "S",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Select within selections",
        "command": "dance.selections.select"
      },
      {
        "key": "Y",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Copy selections text",
        "command": "dance.selections.saveText"
      },
      {
        "key": "Shift+Z",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Save selections",
        "command": "dance.selections.save"
      },
      {
        "key": "Shift+Alt+Z",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "command": "dance.selections.restore.withCurrent",
        "args": {
          "reverse": true
        }
      },
      {
        "key": "Alt+Z",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Combine register selections with current ones",
        "command": "dance.selections.restore.withCurrent"
      },
      {
        "key": "Z",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Restore selections",
        "command": "dance.selections.restore"
      },
      {
        "key": "Shift+Alt+S",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Reduce selections to their ends",
        "command": "dance.selections.reduce.edges"
      },
      {
        "key": ";",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Reduce selections to their cursor",
        "command": "dance.selections.reduce"
      },
      {
        "key": "Shift+\\",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Pipe and replace",
        "command": "dance.selections.pipe.replace"
      },
      {
        "key": "Shift+Alt+1",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Pipe and prepend",
        "command": "dance.selections.pipe.prepend"
      },
      {
        "key": "Shift+1",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Pipe and append",
        "command": "dance.selections.pipe.append"
      },
      {
        "key": "Shift+Alt+\\",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Pipe selections",
        "command": "dance.selections.pipe"
      },
      {
        "key": "Shift+Alt+-",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Merge contiguous selections",
        "command": "dance.selections.merge"
      },
      {
        "key": "Shift+Alt+K",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Clear matching selections",
        "command": "dance.selections.filter.regexp.inverse"
      },
      {
        "key": "Alt+K",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Keep matching selections",
        "command": "dance.selections.filter.regexp"
      },
      {
        "key": "Shift+4",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Filter selections",
        "command": "dance.selections.filter"
      },
      {
        "key": "Shift+Alt+;",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Forward selections",
        "command": "dance.selections.faceForward"
      },
      {
        "key": "Alt+X",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Expand to lines",
        "command": "dance.selections.expandToLines"
      },
      {
        "key": "Shift+Alt+C",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Copy selections above",
        "command": "dance.selections.copy.above"
      },
      {
        "key": "Shift+C",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Copy selections below",
        "command": "dance.selections.copy"
      },
      {
        "key": "Space",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Clear secondary selections",
        "command": "dance.selections.clear.secondary"
      },
      {
        "key": "Alt+Space",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Clear main selections",
        "command": "dance.selections.clear.main"
      },
      {
        "key": "Alt+;",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Change direction of selections",
        "command": "dance.selections.changeDirection"
      },
      {
        "key": "Ctrl+U",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "command": "dance.select.vertically",
        "args": {
          "direction": -1,
          "by": "halfPage"
        }
      },
      {
        "key": "Ctrl+B",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "command": "dance.select.vertically",
        "args": {
          "direction": -1,
          "by": "page"
        }
      },
      {
        "key": "Ctrl+D",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "command": "dance.select.vertically",
        "args": {
          "direction": 1,
          "by": "halfPage"
        }
      },
      {
        "key": "Ctrl+F",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "command": "dance.select.vertically",
        "args": {
          "direction": 1,
          "by": "page"
        }
      },
      {
        "key": "Up",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend up",
        "command": "dance.select.up.extend"
      },
      {
        "key": "Shift+Up",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend up",
        "command": "dance.select.up.extend"
      },
      {
        "key": "K",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend up",
        "command": "dance.select.up.extend"
      },
      {
        "key": "Shift+K",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend up",
        "command": "dance.select.up.extend"
      },
      {
        "key": "G",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to",
        "command": "dance.select.to.extend"
      },
      {
        "key": "Shift+G",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to",
        "command": "dance.select.to.extend"
      },
      {
        "key": "Right",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend right",
        "command": "dance.select.right.extend"
      },
      {
        "key": "Shift+Right",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend right",
        "command": "dance.select.right.extend"
      },
      {
        "key": "L",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend right",
        "command": "dance.select.right.extend"
      },
      {
        "key": "Shift+L",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend right",
        "command": "dance.select.right.extend"
      },
      {
        "key": "Home",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to line start",
        "command": "dance.select.lineStart.extend"
      },
      {
        "key": "Shift+Home",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to line start",
        "command": "dance.select.lineStart.extend"
      },
      {
        "key": "Alt+H",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to line start",
        "command": "dance.select.lineStart.extend"
      },
      {
        "key": "Shift+Alt+H",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to line start",
        "command": "dance.select.lineStart.extend"
      },
      {
        "key": "Home",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Select to line start",
        "command": "dance.select.lineStart"
      },
      {
        "key": "End",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to line end",
        "command": "dance.select.lineEnd.extend"
      },
      {
        "key": "Shift+End",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to line end",
        "command": "dance.select.lineEnd.extend"
      },
      {
        "key": "Alt+L",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to line end",
        "command": "dance.select.lineEnd.extend"
      },
      {
        "key": "Shift+Alt+L",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to line end",
        "command": "dance.select.lineEnd.extend"
      },
      {
        "key": "End",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Select to line end",
        "command": "dance.select.lineEnd"
      },
      {
        "key": "X",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to line below",
        "command": "dance.select.line.below.extend"
      },
      {
        "key": "Shift+X",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to line below",
        "command": "dance.select.line.below.extend"
      },
      {
        "key": "Left",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend left",
        "command": "dance.select.left.extend"
      },
      {
        "key": "Shift+Left",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend left",
        "command": "dance.select.left.extend"
      },
      {
        "key": "H",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend left",
        "command": "dance.select.left.extend"
      },
      {
        "key": "Shift+H",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend left",
        "command": "dance.select.left.extend"
      },
      {
        "key": "Down",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend down",
        "command": "dance.select.down.extend"
      },
      {
        "key": "Shift+Down",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend down",
        "command": "dance.select.down.extend"
      },
      {
        "key": "J",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend down",
        "command": "dance.select.down.extend"
      },
      {
        "key": "Shift+J",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend down",
        "command": "dance.select.down.extend"
      },
      {
        "key": "Shift+5",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Select whole buffer",
        "command": "dance.select.buffer"
      },
      {
        "key": "Alt+E",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to next non-whitespace word end",
        "command": "dance.seek.wordEnd.ws.extend"
      },
      {
        "key": "Shift+Alt+E",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to next non-whitespace word end",
        "command": "dance.seek.wordEnd.ws.extend"
      },
      {
        "key": "E",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to next word end",
        "command": "dance.seek.wordEnd.extend"
      },
      {
        "key": "Shift+E",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to next word end",
        "command": "dance.seek.wordEnd.extend"
      },
      {
        "key": "Alt+B",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to previous non-whitespace word start",
        "command": "dance.seek.word.ws.extend.backward"
      },
      {
        "key": "Shift+Alt+B",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to previous non-whitespace word start",
        "command": "dance.seek.word.ws.extend.backward"
      },
      {
        "key": "Alt+W",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to next non-whitespace word start",
        "command": "dance.seek.word.ws.extend"
      },
      {
        "key": "Shift+Alt+W",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to next non-whitespace word start",
        "command": "dance.seek.word.ws.extend"
      },
      {
        "key": "B",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to previous word start",
        "command": "dance.seek.word.extend.backward"
      },
      {
        "key": "Shift+B",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to previous word start",
        "command": "dance.seek.word.extend.backward"
      },
      {
        "key": "W",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to next word start",
        "command": "dance.seek.word.extend"
      },
      {
        "key": "Shift+W",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to next word start",
        "command": "dance.seek.word.extend"
      },
      {
        "key": "Alt+F",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to character (included, backward)",
        "command": "dance.seek.included.extend.backward"
      },
      {
        "key": "Shift+Alt+F",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to character (included, backward)",
        "command": "dance.seek.included.extend.backward"
      },
      {
        "key": "F",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to character (included)",
        "command": "dance.seek.included.extend"
      },
      {
        "key": "Shift+F",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to character (included)",
        "command": "dance.seek.included.extend"
      },
      {
        "key": "Alt+T",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to character (excluded, backward)",
        "command": "dance.seek.extend.backward"
      },
      {
        "key": "Shift+Alt+T",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to character (excluded, backward)",
        "command": "dance.seek.extend.backward"
      },
      {
        "key": "T",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to character (excluded)",
        "command": "dance.seek.extend"
      },
      {
        "key": "Shift+T",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to character (excluded)",
        "command": "dance.seek.extend"
      },
      {
        "key": "Alt+M",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to previous enclosing character",
        "command": "dance.seek.enclosing.extend.backward"
      },
      {
        "key": "Shift+Alt+M",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to previous enclosing character",
        "command": "dance.seek.enclosing.extend.backward"
      },
      {
        "key": "M",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to next enclosing character",
        "command": "dance.seek.enclosing.extend"
      },
      {
        "key": "Shift+M",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to next enclosing character",
        "command": "dance.seek.enclosing.extend"
      },
      {
        "key": "[",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to whole object start",
        "command": "dance.seek.askObject.start.extend"
      },
      {
        "key": "Shift+[",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to whole object start",
        "command": "dance.seek.askObject.start.extend"
      },
      {
        "key": "Alt+[",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to inner object start",
        "command": "dance.seek.askObject.inner.start.extend"
      },
      {
        "key": "Shift+Alt+[",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to inner object start",
        "command": "dance.seek.askObject.inner.start.extend"
      },
      {
        "key": "Alt+]",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to inner object end",
        "command": "dance.seek.askObject.inner.end.extend"
      },
      {
        "key": "Shift+Alt+]",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to inner object end",
        "command": "dance.seek.askObject.inner.end.extend"
      },
      {
        "key": "Alt+I",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Select inner object",
        "command": "dance.seek.askObject.inner"
      },
      {
        "key": "]",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to whole object end",
        "command": "dance.seek.askObject.end.extend"
      },
      {
        "key": "Shift+]",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Extend to whole object end",
        "command": "dance.seek.askObject.end.extend"
      },
      {
        "key": "Alt+A",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Select whole object",
        "command": "dance.seek.askObject"
      },
      {
        "key": "T",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Select to character (excluded)",
        "command": "dance.seek"
      },
      {
        "key": "Shift+8",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Search current selection (smart)",
        "command": "dance.search.selection.smart"
      },
      {
        "key": "Shift+Alt+8",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Search current selection",
        "command": "dance.search.selection"
      },
      {
        "key": "Alt+N",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Add previous match",
        "command": "dance.search.previous.add"
      },
      {
        "key": "Shift+Alt+N",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Add previous match",
        "command": "dance.search.previous.add"
      },
      {
        "key": "N",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Add next match",
        "command": "dance.search.next.add"
      },
      {
        "key": "Shift+N",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Add next match",
        "command": "dance.search.next.add"
      },
      {
        "key": "/",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Search (extend)",
        "command": "dance.search.extend"
      },
      {
        "key": "Shift+/",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Search (extend)",
        "command": "dance.search.extend"
      },
      {
        "key": "Alt+/",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Search backward (extend)",
        "command": "dance.search.backward.extend"
      },
      {
        "key": "Shift+Alt+/",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Search backward (extend)",
        "command": "dance.search.backward.extend"
      },
      {
        "key": "Ctrl+V",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Temporary Insert mode",
        "command": "dance.modes.set.temporarily.insert"
      },
      {
        "key": "Shift+I",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Insert at line start",
        "command": "dance.modes.insert.lineStart"
      },
      {
        "key": "Shift+A",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Insert at line end",
        "command": "dance.modes.insert.lineEnd"
      },
      {
        "key": "I",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Insert before",
        "command": "dance.modes.insert.before"
      },
      {
        "key": "A",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Insert after",
        "command": "dance.modes.insert.after"
      },
      {
        "key": "Shift+;",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "command": "workbench.action.showCommands"
      },
      {
        "key": "9",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Add the digit 9 to the counter",
        "command": "dance.updateCount",
        "args": {
          "addDigits": 9
        }
      },
      {
        "key": "8",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Add the digit 8 to the counter",
        "command": "dance.updateCount",
        "args": {
          "addDigits": 8
        }
      },
      {
        "key": "7",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Add the digit 7 to the counter",
        "command": "dance.updateCount",
        "args": {
          "addDigits": 7
        }
      },
      {
        "key": "6",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Add the digit 6 to the counter",
        "command": "dance.updateCount",
        "args": {
          "addDigits": 6
        }
      },
      {
        "key": "5",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Add the digit 5 to the counter",
        "command": "dance.updateCount",
        "args": {
          "addDigits": 5
        }
      },
      {
        "key": "4",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Add the digit 4 to the counter",
        "command": "dance.updateCount",
        "args": {
          "addDigits": 4
        }
      },
      {
        "key": "3",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Add the digit 3 to the counter",
        "command": "dance.updateCount",
        "args": {
          "addDigits": 3
        }
      },
      {
        "key": "2",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Add the digit 2 to the counter",
        "command": "dance.updateCount",
        "args": {
          "addDigits": 2
        }
      },
      {
        "key": "1",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Add the digit 1 to the counter",
        "command": "dance.updateCount",
        "args": {
          "addDigits": 1
        }
      },
      {
        "key": "0",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Add the digit 0 to the counter",
        "command": "dance.updateCount",
        "args": {
          "addDigits": 0
        }
      },
      {
        "key": "Shift+'",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Select register for next command",
        "command": "dance.selectRegister"
      },
      {
        "key": "Alt+U",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Undo a change of selections",
        "command": "dance.history.undo.selections"
      },
      {
        "key": "U",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Undo",
        "command": "dance.history.undo"
      },
      {
        "key": "Alt+.",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Repeat last seek",
        "command": "dance.history.repeat.seek"
      },
      {
        "key": ".",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Repeat last edit without a command",
        "command": "dance.history.repeat.edit"
      },
      {
        "key": "Shift+Alt+U",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Redo a change of selections",
        "command": "dance.history.redo.selections"
      },
      {
        "key": "Shift+U",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Redo",
        "command": "dance.history.redo"
      },
      {
        "key": "Escape",
        "when": "editorTextFocus && dance.mode == 'extend-select' && dance.isRecording",
        "title": "Stop recording",
        "command": "dance.history.recording.stop"
      },
      {
        "key": "Shift+Q",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Start recording",
        "command": "dance.history.recording.start"
      },
      {
        "key": "Q",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Replay recording",
        "command": "dance.history.recording.play"
      },
      {
        "key": "Shift+R",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Copy and replace",
        "command": "dance.edit.yank-replace"
      },
      {
        "key": "C",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Copy, delete and switch to Insert",
        "command": "dance.edit.yank-delete-insert"
      },
      {
        "key": "D",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Copy and delete",
        "command": "dance.edit.yank-delete"
      },
      {
        "key": "Ctrl+R",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Pick register and replace",
        "command": "dance.edit.selectRegister-insert"
      },
      {
        "key": "R",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Replace characters",
        "command": "dance.edit.replaceCharacters"
      },
      {
        "key": "Shift+Alt+P",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Paste before and select",
        "command": "dance.edit.paste.before.select"
      },
      {
        "key": "Shift+P",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Paste before",
        "command": "dance.edit.paste.before"
      },
      {
        "key": "Alt+P",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Paste after and select",
        "command": "dance.edit.paste.after.select"
      },
      {
        "key": "P",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Paste after",
        "command": "dance.edit.paste.after"
      },
      {
        "key": "O",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Insert new line below and switch to insert",
        "command": "dance.edit.newLine.below.insert"
      },
      {
        "key": "Alt+O",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Insert new line below each selection",
        "command": "dance.edit.newLine.below"
      },
      {
        "key": "Shift+O",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Insert new line above and switch to insert",
        "command": "dance.edit.newLine.above.insert"
      },
      {
        "key": "Shift+Alt+O",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Insert new line above each selection",
        "command": "dance.edit.newLine.above"
      },
      {
        "key": "Shift+Alt+J",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Join lines and select inserted separators",
        "command": "dance.edit.join.select"
      },
      {
        "key": "Alt+J",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Join lines",
        "command": "dance.edit.join"
      },
      {
        "key": "Shift+Alt+R",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Insert contents of register",
        "command": "dance.edit.insert"
      },
      {
        "key": "Shift+Alt+.",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Indent selected lines (including empty lines)",
        "command": "dance.edit.indent.withEmpty"
      },
      {
        "key": "Shift+.",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Indent selected lines",
        "command": "dance.edit.indent"
      },
      {
        "key": "Alt+C",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Delete and switch to Insert",
        "command": "dance.edit.delete-insert"
      },
      {
        "key": "Alt+D",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Delete",
        "command": "dance.edit.delete"
      },
      {
        "key": "Shift+,",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Deindent selected lines (including incomplete indent)",
        "command": "dance.edit.deindent.withIncomplete"
      },
      {
        "key": "Shift+Alt+,",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Deindent selected lines",
        "command": "dance.edit.deindent"
      },
      {
        "key": "Shift+Alt+7",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Copy indentation",
        "command": "dance.edit.copyIndentation"
      },
      {
        "key": "Shift+`",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Transform to upper case",
        "command": "dance.edit.case.toUpper"
      },
      {
        "key": "`",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Transform to lower case",
        "command": "dance.edit.case.toLower"
      },
      {
        "key": "Alt+`",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Swap case",
        "command": "dance.edit.case.swap"
      },
      {
        "key": "Shift+7",
        "when": "editorTextFocus && dance.mode == 'extend-select'",
        "title": "Align selections",
        "command": "dance.edit.align"
      },

```