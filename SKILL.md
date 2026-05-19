---
name: suunto-app-design
description: Use when the user wants to design, extend, or restyle a Suunto demo, Suunto-style mobile flow, or SuuntoApp Figma screen. Trigger for requests like "design a Suunto demo", "make this match Suunto", "extend the Suunto app flow", or "create a screen using the Suunto design system". This skill turns the Suunto music reference into reusable rules for layout, typography, color, interaction, naming, and Figma file structure.
---

# Suunto App Design

## Overview

This skill helps Codex design new Suunto demo screens and flows in a way that stays consistent with the Suunto music reference work.

Use it when consistency matters more than novelty: white canvas, restrained visual language, list-first information architecture, disciplined action colors, and compact mobile hierarchy.

## References

Load [references/suunto-design-rules.md](references/suunto-design-rules.md) when you need the overall Suunto product language, component behavior, or layout principles.

Load [references/bes-foundations.md](references/bes-foundations.md) when you need canonical BES foundation tokens for:
- color
- spacing and grid rhythm
- radius
- icon and icon-background sizing
- available Proxima Nova font assets bundled with this skill

Source references used to derive the system:
- Music reference file: `https://www.figma.com/design/ZR6yPL27mnmwDv9tUiY7bS/Music-Management?node-id=5-139&m=dev`
- General design system file: `https://www.figma.com/design/ugh2WWcFFj6VEdqpZxEUD1/SuuntoApp_Design?node-id=7-3`
- BES colors: `https://www.figma.com/design/kEYjrNwfV1KpjTkkm55dQI/BES-components-and-styles?node-id=14-113`
- BES spacing and grids: `https://www.figma.com/design/kEYjrNwfV1KpjTkkm55dQI/BES-components-and-styles?node-id=115-1399`
- BES radius: `https://www.figma.com/design/kEYjrNwfV1KpjTkkm55dQI/BES-components-and-styles?node-id=118-1584`
- BES icon sizes: `https://www.figma.com/design/kEYjrNwfV1KpjTkkm55dQI/BES-components-and-styles?node-id=118-2103`

## Workflow

### 1. Start from system fidelity, not novelty

Default to preserving the established Suunto language unless the user explicitly asks for a new direction.

- Favor clean white surfaces, subtle borders, compact spacing, and one dominant action color.
- Prefer list-based flows, bottom sheets, and local editing states over dramatic navigation changes.
- Treat the music reference as the behavioral and visual baseline even when the feature is unrelated to music.

### 2. Inspect before writing

Before creating a new demo screen:
- Inspect the target Figma file for existing pages, variables, styles, and components.
- Reuse local assets first.
- Read `references/bes-foundations.md` before inventing any new token values.
- If the file is blank or incomplete, use the general design system page as the canonical starting point.

### 3. When editing in Figma

If the task requires writing to Figma:
- Load `figma:figma-use` before every `use_figma` call.
- Use `figma:figma-generate-library` when the work touches tokens, styles, component patterns, or system structure.
- Build incrementally and validate with `get_metadata` and `get_screenshot`.

### 4. What to build by default

When the user asks for a Suunto demo without giving a detailed UI brief, default to:
- mobile-first screen design
- 375pt canvas assumptions
- Proxima Nova typography
- BES foundation tokens for color, spacing, radius, and icon sizing
- semantic token use
- restrained components with minimal decoration
- explicit empty, disabled, selected, and destructive states

### 5. Handoff expectations

A finished Suunto demo should usually include:
- the design itself
- a short explanation of which Suunto rules were applied
- any new components or styles added
- any deviations from the baseline system and why they were necessary

## Trigger Examples

- "Design a Suunto-style onboarding demo"
- "Make this Figma flow look like the Suunto app"
- "Create a new Suunto screen for route sharing"
- "Extend the Suunto demo using the established design system"
- "Please use the Suunto design规范做一个新页面"

## Boundaries

- Do not invent a flashy new visual direction unless the user explicitly asks for one.
- Do not overuse gradients, oversized hero art, or multi-accent palettes.
- Do not create one-off tokens when an existing semantic token already fits.
- Do not turn every action into a full-page flow if a list row, inline edit, or bottom sheet would work.

## Resources

### references/
Use `references/suunto-design-rules.md` for the product-language rules and default interaction guidance.

Use `references/bes-foundations.md` for concrete token values and sizing defaults.

### assets/
Use `assets/fonts/Suunto Proxima/` for bundled Proxima Nova font files when a Figma workflow or export task needs the actual font assets.
