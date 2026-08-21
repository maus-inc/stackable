# UI source assessment

_Researched 2026-08-21. This is a source register, not permission to add arbitrary components._

## Primary component source

Watermelon UI is the first source for application components, layouts, interaction patterns, and motion. Its public registry describes 260+ copy-paste React components for Tailwind, Radix UI, and Motion, including dashboard blocks, tables, charts, dialogs, navigation, forms, and feedback components.

- [Watermelon UI registry](https://github.com/WatermelonCorp/watermellon-registry)
- [Watermelon UI platform](https://github.com/WatermelonCorp/watermelon-platform)

Watermelon examples may import Lucide internally. Stackable must replace those icon imports with Iconoir equivalents. Do not introduce Lucide.

## Discovery sources

- [Shoogle](https://shoogle.dev/) is a discovery directory rather than a component system. Use it to find source components only when Watermelon lacks the needed primitive.
- ReactBits and Aceternity UI remain named fallback sources in the initial brief. Verify component quality, license, accessibility, and dependency fit before use.
- Canvas UI appeared in Shoogle results. Its heavy canvas/WebGL effects are a poor default for an operational CI dashboard. Use only if a specific, accessible interaction needs it.

## Design and motion review sources

- [Emil Kowalski's skills](https://github.com/emilkowalski/skills) now has a preserved local copy at [[skills/emil-design-eng.txt]]. Apply its motion rules: animation must clarify state or feedback, use transform/opacity, remain short, respect reduced motion, and never slow high-frequency operations.
- Cursor's [[skills/unslop.txt]] applies to user-facing copy. Keep copy concrete, plain, and free of generic AI phrasing.

## Current visual constraints

- Purple, onyx, silver, and black.
- Geist and Satoshi.
- Iconoir only for icons.
- No decorative AI-generated SVGs. A deterministic SVG rendered from current state is required for the live PR status visualization.
