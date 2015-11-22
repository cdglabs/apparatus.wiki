Here's a dependency graph for much of the back-end part of Apparatus:

![Dependency graph for Apparatus modules](http://i.imgur.com/DXJEut8.png)

It can be generated with [MaDGe](https://github.com/pahen/madge) and these commands:

```
madge --dot src --exclude ".*node_modules.*|View/.*|Util/.*|index" > graph.gv
dot graph.gv -Tpng > graph.png
```

Crude, but helpful.