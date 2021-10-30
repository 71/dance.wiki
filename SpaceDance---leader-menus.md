This section covers options to create your own leader menus, ala [Spacemacs](https://www.spacemacs.org/).

## which-key

[which-key](https://github.com/VSpaceCode/vscode-which-key) is a menu system used by [VSpaceCode](https://github.com/VSpaceCode/VSpaceCode). This is an easy way to add a leader menu system to Dance. Just add this extension, and assign `whichkey.show` to a launching key.

## Assigning the leader key

Which key do you assign the leader menu to? `space` is the obvious choice, but the space key is a useful Kakoune / Dance key. That needs to be remapped if you want to use the space key as the main leader. Here is an example:

```json
      {
        "key": "'",
        "command": "dance.selections.clear.secondary",
        "when": "!inputFocus || editorTextFocus && dance.mode == 'normal'"
      },
      {
        "key": "Alt+'",
        "command": "dance.selections.clear.main",
        "when": "!inputFocus || editorTextFocus && dance.mode == 'normal'"
      },
      {
        "key": "space",
        "command": "whichkey.show",
        "when": "editorTextFocus && dance.mode == 'normal'",
      },
      {
        "key": "space",
        "command": "whichkey.show",
        "when": "sideBarFocus && !inputFocus && !whichkeyActive"
      },
      {
        "key": "f1",
        "command": "whichkey.show",
      },
```

This example also includes a global key for launching the main menu (F1).
