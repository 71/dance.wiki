The vscode back/forward is quite clumsy, as every single movement counts as a point, and the history is way too short.

There is an extension called `Sensible back and forward navigation`, which is better, not perfect, at doing back/forward.

```
  {
    "key": "ctrl+o",
    "command": "sensible-back-forward-navigation.goBack"
  },
  {
    "key": "ctrl+i",
    "command": "sensible-back-forward-navigation.goForward"
  },
  {
    "key": "alt+h",
    "command": "-sensible-back-forward-navigation.goBack"
  },
  {
    "key": "alt+l",
    "command": "-sensible-back-forward-navigation.goForward"
  },
```

Better solutions appreciated. The back/forward is a thing that often gets in one's way. Related issue: https://github.com/71/dance/issues/200 .