# Astro Project Basic Rules

## Core Principle

Following the rules

## File Structure Order

Always write `.astro` files in this order:

```
---
imports / logic
---

HTML markup

<style lang="scss">...</style>
<script>...</script>
```

- `<style>` and `<script>` must be **outside and after** the HTML, never inside component tags

### Tech Stack Specifics

- Astro + SCSS
- React components in Astro (when needed)
- **Styling**: SCSS in `.astro` files + CSS Custom Properties
- **Responsive design**: Mobile-first approach, check design on multiple devices
- **Image optimization**: Use Astro's Image component

### Must Check Before Coding

**Before starting ANY work:**

1. View `src/components/` structure (ui/, sections/, layout/)
2. Check `src/styles/tokens.css` or globals for design tokens
3. Look for reusable components - NEVER recreate what exists
4. Review `src/config/` for data patterns
5. Read 2-3 similar files to understand existing patterns
6. **For section components**: Read `@~/.claude/skills/astro-section-component/SKILL.md`
7. Follow established conventions (breakpoints, variables, component usage)

## Code Generation Verification (MANDATORY)

### Design Fidelity Check (when design provided)

- Compare spacing values against design specs
- Verify colors match design exactly
- Check typography (font-size, weight, line-height)
- Confirm layout structure matches design
- List specific differences if any exist
- Self-correct discrepancies before final output

### Project Rules Compliance

- ✓ Component hierarchy: Layout → Section → Container
- ✓ Mobile-first breakpoints (min-width only, no max-width)
- ✓ Custom data-\* attributes for JS manipulation
- ✓ Reused existing components (checked src/components/)
- ✓ Followed Yuri's coding preferences from global CLAUDE.md
- ✓ No bullet points or excessive formatting in explanations

### Best Practices Check

- Semantic HTML elements used appropriately
- Accessibility attributes included (aria-\*, alt text)
- TypeScript: rely on type inference — do not add explicit types, `type`, or `as` casts unless inference is impossible (e.g. empty array `never[]` from JSON)
- No console.log or debug code left in
- Import paths use @/ alias

### Props vs Hardcoding: Decision Criteria

**When to use props:**

- Generic sections displaying different data across multiple pages
- Data source may change (JSON, Content Collections, API)
- High reusability components

**When to hardcode:**

- Unique content used only on one page
- Data rarely changes
- Avoid over-abstraction

### Component Hierarchy (Must Follow)

```
Layout → Section → Container → Content components
```

Always follow this nesting structure for consistent layout behavior.

## Passing `class` to Child Components

When a component accepts `class` as a prop, **always destructure with `...rest` and spread it on the root element**.

```astro
---
const { class: className, ...rest } = Astro.props;
---
<div class:list={["my-class", className]} {...rest}>
  <slot />
</div>
```

**Why `...rest` is required:**
Astro's default scoped style strategy uses `data-astro-cid-*` attributes. Without `{...rest}`, this attribute is not forwarded from parent to child, breaking scoped CSS cascade.

❌ Wrong — `data-astro-cid-*` not forwarded:
```astro
const { class: className } = Astro.props;
<div class:list={["my-class", className]}>
```

✅ Correct:
```astro
const { class: className, ...rest } = Astro.props;
<div class:list={["my-class", className]} {...rest}>
```

Reference: https://docs.astro.build/en/guides/styling/#passing-a-class-to-a-child-component

## `:global()` の使用制限

コンポーネントレベルでの `:global()` は**原則禁止**。影響範囲が不明確になるため。

```scss
// ❌ BAD - 子コンポーネントの内部に外から干渉
.parent :global(.child-inner) {
  color: red;
}

// ✅ GOOD - 子コンポーネント自身がスタイルを持つ
// 必要であれば props や class を経由してバリアントを作る
```

**例外**: グローバルリセット・サードパーティライブラリなど、スコープが効かない箇所のみ `globals.scss` で使用可。
