Any time background color is set without also setting a foreground color, the risk of invisible text increases.

## Rule Details

Rule ID: `background-color`

This rule is aimed at keeping your website accessible by warning whenever background color is specified without a foreground color.

The following patterns will trigger warnings

```css
.highlight {
    background-color: #ccc;
}
.active {
    background: #000 url("metal.gif") no-repeat fixed center;
}
```

The following patterns will not trigger a warning
```css
.highlight {
    background-color: #ccc;
    color: #000;
}
.active {
    background: #000 url("metal.gif") no-repeat fixed center;
    color: #fff;
}
```
