Among several named colors is the value `transparent`. This value can be used anywhere a color can be used, including text color (`color`). Although its effect is identical to matching the background color, the advantage it offers is that the background color need not be known. Unfortunately, while use of `transparent` can be helpful to prevent jank when used in some instances, such as border color, its use with the `color` property can cause a few issues-specifically, invisible (inaccessible) content.

## Rule Details

Rule ID: `transparent-color`

This rule is aimed at keeping your website accessible by warning whenever the value provided for the `color` property is `transparent`.

The following will trigger a warning
```css
.transparent-text {
    color: transparent;
}
```

The following will not trigger a warning
```css
.color-matching {
    background-color: #000;
    color: #000;
}
```

