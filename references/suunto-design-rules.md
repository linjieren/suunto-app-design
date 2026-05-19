# Suunto Design Rules

## Core Direction

The Suunto system derived from the music management work is:
- clean
- mobile-first
- compact but readable
- list-led
- low-noise
- action-disciplined

Default mood:
- white primary surfaces
- light grey separators and borders
- dark neutral text
- one strong brand blue
- red reserved for destructive or error states

## Canonical Sources

- Music reference node: `ZR6yPL27mnmwDv9tUiY7bS` / `5:139`
- General design system page: `ugh2WWcFFj6VEdqpZxEUD1` / `7:3`
- BES foundations file: `kEYjrNwfV1KpjTkkm55dQI`

Use the general design system file first for future work. Fall back to the music reference when interaction details or component intent are unclear.

Use `references/bes-foundations.md` for canonical BES token values before inventing any local color, spacing, radius, or icon-size override.

## Visual Principles

### 1. Clarity over decoration

- Prefer hierarchy through spacing, type weight, and grouping.
- Avoid decorative color blocks unless they communicate state.
- Shadows should be rare and purposeful.

### 2. Action hierarchy must stay restrained

- Brand blue `#16B4EA` is the primary product action color.
- Native iOS blue `#007AFF` is acceptable for system-like local actions.
- Red is only for delete, remove, destructive confirm, or strong error.

### 3. Lists are first-class

- Most Suunto flows should feel like structured lists, not marketing pages.
- Use rows to carry state, metadata, and trailing actions.
- Prefer editing in place or near the current context.

## Token Defaults

These defaults remain useful shorthand when working quickly, but the BES foundations file is now the source of truth for exact values and token names.

### Color

- `surface/default` = `#FFFFFF`
- `surface/subtle` = `#F5F5F6`
- `surface/strong` = `#CDCFD3`
- `text/primary` = `#303030`
- `text/secondary` = `#67696D`
- `text/disabled` = `#ACAFB6`
- `action/brand` = `#16B4EA`
- `action/native-ios` = `#007AFF`
- `border/default` = `#E8E9EB`
- `status/danger` = `#FF3B30`
- `overlay/scrim` = `#00000066`

### Typography

Use Proxima Nova by default.

- `Heading/XXL` = 40 / 45 Bold
- `Heading/M` = 18 / 22 Bold
- `Heading/S` = 16 / 20 Bold
- `Heading/XS` = 14 / 16 Bold
- `Body/L` = 16 / 20 Regular
- `Body/M` = 14 / 18 Regular
- `Body/S` = 12 / 16 Regular
- `Body/M Strong` = 14 / 18 Semibold

### Spacing and Size

- Base rhythm: `4 / 8 / 12 / 16 / 24 / 32`
- Standard mobile content width: `343`
- iOS top bar base height: `96`
- Common row heights: `56 / 64 / 70`
- Common radii: `12 / 16 / 20 / 24 / full`

## Component Guidance

### Top Bar + Header

- Keep this area stable and infrastructural.
- Do not overload with decorative content.
- Use it to orient, not to sell.

### List Row

- Primary component family for most demos.
- Left side carries meaning.
- Right side carries state or action.
- Use separators more than elevation.

### Input Field

Support these states at minimum:
- empty
- focused
- populated
- error

### Bottom Sheet / Confirmation

- Prefer for lightweight decisions and destructive confirmation.
- Keep the user grounded in context.
- Maintain clear cancel and confirm separation.

### Empty State

- Icon + short explanation + single clear action.
- Avoid visual drama.
- The empty state should feel calm, not broken.

## Interaction Rules

- Prefer local editing over deep navigation.
- Use swipe, inline edit, trailing actions, or action sheets before creating a new screen.
- Destructive actions must feel explicit and reversible up to the confirm step.
- Show state changes clearly, often with before/after logic when documenting.

## Accessibility and QA

- Keep common body content at 14pt when possible.
- Do not let blue text become too low-contrast on white.
- Keep touch targets at or above 44pt when practical.
- Before shipping, check token reuse, spacing consistency, destructive action discipline, and empty-state usefulness.

## Naming Rules

- Variables: semantic slash naming such as `text/primary`
- Dimensions: `spacing/16`, `size/row-md`, `radius/20`
- Text styles: `Heading/S`, `Body/M`
- Components: noun-first, then variants

## Default Build Order For New Suunto Demos

1. Inspect target file assets.
2. Reuse existing variables and styles.
3. Lay out the screen with stable mobile structure.
4. Apply component patterns.
5. Add explicit states.
6. Validate spacing, hierarchy, and action color discipline.
