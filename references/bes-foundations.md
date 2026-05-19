# BES Foundations

## Purpose

Use this file when a Suunto design task needs exact BES foundation values instead of approximate shorthand.

This reference is derived from:
- color: `https://www.figma.com/design/kEYjrNwfV1KpjTkkm55dQI/BES-components-and-styles?node-id=14-113`
- spacing and grids: `https://www.figma.com/design/kEYjrNwfV1KpjTkkm55dQI/BES-components-and-styles?node-id=115-1399`
- radius: `https://www.figma.com/design/kEYjrNwfV1KpjTkkm55dQI/BES-components-and-styles?node-id=118-1584`
- icon size: `https://www.figma.com/design/kEYjrNwfV1KpjTkkm55dQI/BES-components-and-styles?node-id=118-2103`

When Figma contains an exact token or local variable, reuse that first. Use the values below when you need to recreate the system, document it, or sanity-check a new layout.

## Color Foundations

### BES UI colors

- `Black` = `#000000`
- `DarkestGrey` = `#252525`
- `DarkGrey` = `#353535`
- `MediumGrey` = `#666666`
- `LightGrey` = `#999999`
- `White` = `#FFFFFF`
- `Dark orange` = `#F57F3F`
- `Light orange` = `#FFBE3D`
- `Yellow` = `#FFF019`
- `Cream` = `#FFDC7F`
- `Lime` = `#BEFF7F`
- `Green` = `#3FF07F`
- `Dark green` = `#2E9E41`
- `Cyan` = `#3FF5EB`
- `Light blue` = `#3FBFF5`
- `Deep blue` = `#3F7FF5`
- `Dark blue` = `#143FAC`
- `Purple` = `#B57FFF`
- `Red` = `#FF3F64`
- `Alert red` = `#FF1E1E`
- `Dark red` = `#CC0033`

### BES sport mode colors

- `Winter sports` = `#047BFF`
- `Water sports` = `#16B4EA`
- `Diving` = `#47DBD3`
- `Running` = `#FFDA21`
- `Cycling` = `#FF7C3B`
- `Outdoor adventures` = `#3DCD6A`
- `Performance` = `#B0E442`
- `Indoor sports` = `#FC4044`
- `Team racket sports` = `#9A7DEA`
- `Unspecified` = `#ACAFB6`

### BES watchface theme colors

- `th_pale_blue` = `#91A8E4`
- `th_blue` = `#3F7FF5`
- `th_cyan` = `#3FF5EB`
- `th_copper` = `#FFBF7F`
- `th_light_orange` = `#FFBE3D`
- `th_white` = `#FFFFFF`
- `th_amber` = `#D0E300`
- `th_lime` = `#BEFF7F`
- `th_mint` = `#7FFFB0`
- `th_light_green` = `#3FF07F`
- `th_green` = `#22BB66`
- `th_sakura` = `#FF90B2`
- `th_rose` = `#FF467E`
- `th_red` = `#FF3322`
- `th_violet` = `#AF6BEF`
- `th_yellow` = `#FFF019`
- `th_orange` = `#F57F3F`
- `th_vibrant_orange` = `#FF6934`

### Misc

- `asset background` = `#FF00FF`

### Color usage rules

- Default to neutral UI surfaces and text for app structure, then apply only one dominant action or activity color.
- Treat `#16B4EA` as the strongest shared Suunto action/accent blue unless an activity-specific color is intentionally required.
- Reserve `Alert red` and `Dark red` for destructive, warning, or error semantics.
- Do not mix sport-mode colors freely in one screen. Use one activity family unless the screen explicitly compares activities.
- Treat watchface theme colors as theme presets, not general-purpose app UI accents.

## Spacing And Grid Foundations

### Grid

- Base grid rhythm: `4px`
- Use multiples of `4px` by default.
- `Spacing-0` is valid and is specifically used for boundary alignment.

### Canonical spacing tokens

- `Spacing-0` = `0`
  Use for edge alignment and flush boundaries.
- `Spacing-4` = `4`
  Use for micro-spacing inside components, such as icon-to-text gaps.
- `Spacing-8` = `8`
  Use between small paired elements, such as two compact tags or chips.
- `Spacing-12` = `12`
  Use for list-row internal padding or compact card padding.
- `Spacing-16` = `16`
  Use for standard card padding and default component-to-component spacing.
- `Spacing-20` = `20`
  Use when a layout needs slightly more breathing room than the standard gap.
- `Spacing-24` = `24`
  Use between larger components or between sections inside the same page.
- `Spacing-32` = `32`
  Use between page-level content blocks.
- `Spacing-48` = `48`
  Use for large page padding or major inset from the screen edge.
- `Spacing-64` = `64`
  Use only in special layouts that need unusually large whitespace.

### Spacing usage rules

- Start with `16`, then move down to `12` for dense mobile lists or up to `24` for section separation.
- Prefer `24` and `32` for vertical rhythm between sections instead of inventing values like `28`.
- Use `48` as page padding only when the composition is intentionally airy; do not default mobile screens to `48`.
- Avoid ad hoc values that break the `4px` rhythm.

## Radius Foundations

- `Radius-XS` = `4px`
- `Radius-S` = `8px`
- `Radius-M` = `16px`
- `Radius-L` = `24px`
- `Radius-XL` = `32px`
- `Radius-XXL` = `48px`
- `Radius-XXXL` = `64px`
- `Radius-Circle` = `999px`

### Radius usage rules

- Use `4` or `8` for small controls or subtle chips.
- Use `16` as the default rounded-card and input feel unless the component library already defines a local variant.
- Use `24` and above for prominent panels, bottom sheets, or large graphic containers.
- Use `999` only for fully pill-shaped or circular treatments.
- Avoid mixing many radius sizes on one screen; pick one primary radius and one secondary radius at most.

## Icon Foundations

### Icon glyph sizes

- `icon-24` = `24 x 24px`
- `icon-38` = `38 x 38px`
- `icon-46` = `46 x 46px`
- `icon-62` = `62 x 62px`
- `icon-124` = `124 x 124px`
- `Sports icon-86` = `86 x 86px`

### Icon background sizes

- `bg-62` = `62 x 62px`
- `bg-86` = `86 x 86px`
- `bg-172` = `172 x 172px`

### Icon usage rules

- Use `24` for standard UI controls and navigation icons.
- Use `38` and `46` for medium emphasis states where the icon remains part of a control rather than a hero element.
- Use `62` when the icon becomes the main anchor of a compact module or empty state.
- Use `86` only for sports-mode icon treatments or larger illustrative emphasis.
- Use `124` and `172` for hero-scale or showcase compositions; do not introduce them into dense list UI.
- Match icon and background families intentionally. For example, `icon-62` pairs naturally with `bg-62`, and sports illustrations often align to the `86` family.

## Font Assets

Bundled font files are available in `assets/fonts/Suunto Proxima/`:

- `proximanova-regular.otf`
- `proximanova-regularit.otf`
- `proximanova-bold.otf`
- `proximanova-boldit.otf`
- `Proxima Nova Semibold.ttf`

### Font usage rules

- Default app UI copy to Proxima Nova Regular.
- Use Semibold for emphasized body copy and compact UI labels.
- Use Bold for headings or stronger callouts, but keep the overall visual tone restrained.
- Prefer documenting the intended weight in text styles even when the receiving environment may need font substitution.

## Practical Defaults For New Suunto Work

- Colors: neutral base plus one accent color, usually `#16B4EA` unless the feature clearly belongs to a sport-color family.
- Spacing: `16` inside cards, `24` between sections, `32` between page blocks.
- Radius: `16` as the default component radius, `24` for larger surfaces, `999` for pills or circles.
- Icons: `24` for standard controls, `62` for featured icon moments, `86` for sports-mode visuals.
