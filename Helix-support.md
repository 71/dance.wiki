Dance has limited support for [Helix](https://github.com/helix-editor/helix) features.

Some of the features below are only available if the [`tree-sitter-api` extension](
https://github.com/71/vscode-tree-sitter-api) (currently only available as a [`.vsix`](
https://github.com/71/vscode-tree-sitter-api/releases)) is installed.

## Tree-Sitter based queries

- `dance.seek.askObject` (typically invoked through `a-i` or `a-a`) now accepts a custom pattern: `(?#textobject=...)` with `...` a [supported capture](https://github.com/helix-editor/helix/blob/master/book/src/guides/textobject.md#adding-textobject-queries) without the `.inside` / `.around` suffix.

  <details>
  <summary>Usage with <code>a-i</code> and <code>a-a</code></summary>

  Add this to `settings.json` to add new entries to the `object` menu, used by `a-i` and `a-a`:

  ```jsonc
    "dance.menus": {
        "object": {
            "items": {
                "t": {
                    "text": "class",
                    "command": "dance.seek.object",
                    "args": [{
                        "input": "(?#textobject=class)"
                    }],
                },
                "f": {
                    "text": "function",
                    "command": "dance.seek.object",
                    "args": [{
                        "input": "(?#textobject=function)"
                    }],
                },
                "A": {
                    "text": "parameter",
                    "command": "dance.seek.object",
                    "args": [{
                        "input": "(?#textobject=parameter)"
                    }],
                },
                "c": {
                    "text": "comment",
                    "command": "dance.seek.object",
                    "args": [{
                        "input": "(?#textobject=comment)"
                    }],
                },
                "T": {
                    "text": "test",
                    "command": "dance.seek.object",
                    "args": [{
                        "input": "(?#textobject=test)"
                    }],
                },
            }
        },
    },
  ```

  Note that `A` is assigned to `parameter` rather than `a` since `a` is already defined by the default Dance config.

  </details>

- `dance.seek.syntax.{next,previous,parent,child}.experimental` can be used to navigate the Tree Sitter syntax tree. Unlike the `textobject` query above, however, this command does not use Helix textobjects and therefore navigates in very small increments.

## Tree-Sitter based commands

- [`v`](https://docs.helix-editor.com/keymap.html#select--extend-mode) can be defined in `keybindings.json` using the following configuration:

  ```jsonc
  {
    "key": "v",
    "command": "dance.modes.set.select",
    "when": "editorTextFocus && dance.mode == 'normal'",
  },
  ```

## Other differences

- Helix uses the "old" definition of [`x`](https://docs.helix-editor.com/keymap.html#selection-manipulation) (and co.), while Dance uses the new one. Refer to these issues for more information: https://github.com/helix-editor/helix/issues/165, https://github.com/71/dance/issues/319, https://github.com/71/dance/issues/281.