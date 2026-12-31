---
title: Layout
description: Options and usage for the Layout module in mangobar.
---

Shows the current layout symbol from mangowm IPC.

```jsonc
"modules-left": ["layout"],

"layout": {
    "format": "{}"
}
```

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `format` | string | `{}` | Format; `{}` is replaced with the layout symbol |

## Layout panel

`"on-click": "@panel:layout"` opens a panel to pick the layout. Click a tag to
switch to it; the panel stays open. It uses the
`#panel`, `#panel-header`, `#panel-subheader`, `#panel-tag` (tag boxes) and
`#panel-layout` (layout boxes) style rules. The boxes take `.active` and
`:hover`; `.active` wins where both set the same property.

```css
#panel-tag, #panel-layout { border-radius: 8px; }
#panel-tag:hover, #panel-layout:hover { background: #393552; }
#panel-layout.active { background: #8b5cf6; color: #ffffff; }
```

## Styling

```css
#layout {
    min-width: 37px;
    background: linear-gradient(to top, #bd788a, mix(#bd788a, #fbf1c7, 0.3));
    color: #111111;
}
```
