CSS is case insensitive; however, the commonly accepted style is to use lowercase for properties and functions.

## Rule Details

Rule ID: `lowercase`

This rule is aimed at keeping your stylesheets consistent for readability. Any use of uppercase in a property or function (values that are not functions are excluded) is a warning.

The following patterns will trigger warnings

```css
.warning {
    BACKGROUND-COLOR: rgb(255, 255, 153);
    color: RGB(0, 0, 0);
}
```

The following patterns will not trigger warnings
```css
.no-warning {
    background-color: rgb(0, 0, 0);
    color: #FFF;
}
```
