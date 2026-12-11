# CSS Stlying Basic Rules

## Core Principle

using **Design Tokens** (`styles/tokens.css`) and `styles/globals.scss`

## Design Tokens

use CSS custom properties (variables) from `styles/tokens.css`

- Verify each exists in `styles/tokens.css`
- If undefined property found → replace with valid token from tokens.css
- Never create new custom properties without explicit permission

## Global Styles

write global styles in `styles/globals.scss`

Most of the basic code are written already 😉

## CSS Writing Rules

- **Don't declare default values** — omit properties whose value equals the browser default (e.g. `font-weight: 400`, `font-style: normal`, `text-align: left`)
- **Design-first** — only add styles that are visible in the provided design; never add properties based on assumption (e.g. `font-family: serif` unless specified)
- **Use margin for single-axis spacing between siblings** — don't wrap elements in `display: flex; flex-direction: column; gap` just to add vertical spacing. Use `margin-bottom` on the element that needs it instead.

```scss
// ❌ BAD — flex just for spacing
.section {
  display: flex;
  flex-direction: column;
  gap: var(--sp-2xl);
}

// ✅ GOOD — margin where it's needed
.section-title {
  margin-bottom: var(--sp-2xl);
}
```
