These are variables in use by the UI.json files. They come in two types: $ and # (either variable types or global variables vs local).
So far, I have found that variables that begin with $ (tend to) be boolean (true/false), thus you can do this:
```
"visible": "$isosxedition"
```