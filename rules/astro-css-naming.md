# Astro Project CSS/SCSS Class Naming Rules

> **Scope**: This rule applies ONLY to Astro projects or projects using CSS/SCSS modules.
> Do NOT apply to React projects using CSS-in-JS (Emotion, styled-components).

## Core Principle

Component-based naming without prefixes. Maximum 3 levels deep.

```scss
// Pattern 1: Single element
.component

// Pattern 2: Parent-child
.component-element

// Pattern 3: Grandchild (max 3 levels)
.component-element-detail
```

## Naming Priority

1. **Start with component/section name** (hero, card, templates, navigation)
2. **Clarify element role** (header, body, image, title, button)
3. **Maximum 3 levels** (component-element-detail)

## Practical Examples

### Section Naming

```html
<!-- Templates Section -->
<section class="templates">
  <div class="container">
    <div class="templates-header">
      <h2 class="section-title">Our Templates</h2>
      <p class="section-description">Choose from our collection</p>
    </div>

    <div class="templates-grid">
      <article class="template-item">
        <div class="item-container">
          <div class="item-image">
            <img src="..." alt="..." />
          </div>
          <div class="item-content">
            <h3 class="item-title">Template Name</h3>
            <p class="item-description">Description</p>
          </div>
        </div>
      </article>
    </div>
  </div>
</section>

<!-- Hero Section -->
<section class="hero">
  <div class="container">
    <h1 class="hero-title">Welcome</h1>
    <p class="hero-description">Subtitle text</p>
    <button class="hero-button">Get Started</button>
  </div>
</section>
```

### Component Naming

```html
<!-- Card Component -->
<article class="card">
  <div class="card-header">
    <img class="card-image" src="..." />
  </div>
  <div class="card-body">
    <h3 class="card-title">Card Title</h3>
    <p class="card-text">Card description</p>
  </div>
  <div class="card-footer">
    <button class="card-button">Action</button>
  </div>
</article>

<!-- Navigation Component -->
<nav class="navigation">
  <div class="container">
    <div class="navigation-logo">
      <img src="..." />
    </div>
    <ul class="navigation-menu">
      <li class="menu-item">
        <a class="menu-link is-active">Home</a>
      </li>
    </ul>
    <button class="navigation-toggle">
      <span class="toggle-icon"></span>
    </button>
  </div>
</nav>
```

### Button Variants

```html
<button class="button -primary">Primary</button>
<button class="button -secondary">Secondary</button>
<button class="button -ghost">Ghost</button>
```

```scss
.button {
  // Base styles

  &.-primary {
  }
  &.-secondary {
  }
  &.-ghost {
  }
}
```

### Card Variants

```html
<article class="card -featured">...</article>
<article class="card -compact">...</article>
```

```scss
.card {
  // Base styles

  &.-featured {
  }
  &.-compact {
  }
}
```

## Special Cases

### 1. State Classes

Use `is-` prefix for states:

```scss
.is-active
.is-loading
.is-disabled
.is-hidden
.is-visible
.is-open
.is-closed
.is-error
.is-success
```

### 2. Variant Classes

Use `-` prefix for element variants (modifiers):

```scss
// Button variants
.button {
  &.-primary {
  }
  &.-secondary {
  }
  &.-ghost {
  }
}

// Card variants
.card {
  &.-featured {
  }
  &.-compact {
  }
}

// Input variants
.input {
  &.-error {
  }
  &.-success {
  }
}
```

**Usage in HTML**:

```html
<button class="button -primary">Submit</button>
<article class="card -featured">...</article>
<input class="input -error" />
```

### 3. Utility Classes (Minimal Use)

```scss
// Accessibility
.visually-hidden

// Responsive visibility
.mobile-only
.desktop-only

// Text alignment
.text-center
.text-right
```

### 4. Layout Containers (Global)

```scss
.container
.wrapper
.grid
.flex
```

## Naming Decision Flow

```
1. Which component/section is this?
   → hero, card, templates, navigation

2. Which element within it?
   → title, image, button, header, body

3. Need more detail? (3rd level)
   → image-wrapper, button-icon, header-logo
```

## Common Patterns

```scss
// Section structure
.section-name
.section-name-header
.section-name-content
.section-name-footer

// Component structure
.component
.component-header
.component-body
.component-footer

// Element variants (use hyphen prefix)
.button {
  &.-primary { }
  &.-secondary { }
}
.card {
  &.-featured { }
  &.-compact { }
}

// Nested elements
.navigation-menu
.menu-item
.menu-link
```

## Prohibited Practices

### 1. ID Selectors

```scss
// ❌ BAD
#header {
  color: red;
}

// ✅ GOOD
.header {
  color: red;
}
```

### 2. Element + Class Combination

```scss
// ❌ BAD
div.card {
  padding: 16px;
}

// ✅ GOOD
.card {
  padding: 16px;
}
```

### 3. Excessive Nesting (4+ levels)

```scss
// ❌ BAD - Too deep
.header {
  .nav {
    .list {
      .item {
        .link {
          color: blue;
        }
      }
    }
  }
}

// ✅ GOOD - Flat structure
.header {
}
.header-nav {
}
.header-nav-list {
}
.header-nav-link {
  color: blue;
}
```

### 4. !important Abuse

```scss
// ❌ BAD - Use only for emergencies
.text {
  color: red !important;
}

// ✅ GOOD - Use specificity
.card-text {
  color: red;
}
```

### 5. Meaningless Abbreviations

```scss
// ❌ BAD - Hard to read
.btn {
}
.txt {
}
.img {
}

// ✅ GOOD - Clear naming
.button {
}
.text {
}
.image {
}

// Exception: Common abbreviations OK
.nav {
} // navigation
.desc {
} // description
```

### 6. camelCase

```scss
// ❌ BAD
.cardHeader {
}
.newsItem {
}

// ✅ GOOD - Use kebab-case
.card-header {
}
.news-item {
}
```

### 7. BEM Notation

```scss
// ❌ BAD - BEM is hard to refactor
.card__header {
}
.button--primary {
}
.card__body__text {
}

// ✅ GOOD - Simple kebab-case
.card-header {
}
.button-primary {
}
.card-body-text {
}
```

### 8. SCSS Nesting for Element Names

```scss
// ❌ BAD - Using & for element names
.card {
  padding: 16px;

  &-header {
    font-size: 18px;
  }

  &-body {
    padding: 8px;
  }

  &-title {
    font-weight: bold;
  }
}

// ✅ GOOD - Flat structure, explicit class names
.card {
  padding: 16px;
}

.card-header {
  font-size: 18px;
}

.card-body {
  padding: 8px;
}

.card-title {
  font-weight: bold;
}
```

**When & is allowed:**

```scss
// ✅ GOOD - Pseudo-classes and pseudo-elements
.button {
  background: blue;

  &:hover {
    background: darkblue;
  }

  &:focus {
    outline: 2px solid blue;
  }

  &::before {
    content: "";
  }
}

// ✅ GOOD - Variant modifiers (with - prefix)
.button {
  padding: 8px 16px;

  &.-primary {
    background: blue;
  }

  &.-secondary {
    background: gray;
  }
}

// ✅ GOOD - State classes
.menu {
  display: none;

  &.is-open {
    display: block;
  }
}

// ✅ GOOD - Parent hover affects child: write on the TARGET element using &
.item-arrow {
  svg {
    stroke: var(--c-text-light);

    .item-link:hover & {
      stroke: var(--c-primary);
    }
  }
}

// ❌ BAD - Hover written on parent, targeting child inside
.item-link {
  &:hover {
    .item-arrow svg {
      stroke: var(--c-primary);
    }
  }
}
```

**Why flat structure is better:**

1. **Easy to search** - Find `.card-header` by exact string match
2. **Clear ownership** - No mental parsing of nesting
3. **Copy-paste friendly** - Move classes without context loss
4. **Refactor-safe** - Change parent name without breaking children

## Complete Example

```html
<!-- Works Page -->
<div class="works">
  <!-- Hero Section -->
  <section class="hero">
    <div class="container">
      <h1 class="hero-title">Our Works</h1>
      <p class="hero-description">Explore our portfolio</p>
    </div>
  </section>

  <!-- Works Grid Section -->
  <section class="works-grid">
    <div class="container">
      <!-- Filter -->
      <div class="works-filter">
        <button class="filter-button is-active">All</button>
        <button class="filter-button">Web</button>
        <button class="filter-button">Mobile</button>
      </div>

      <!-- Grid -->
      <div class="grid">
        <article class="card -featured">
          <div class="card-header">
            <img class="card-image" src="..." alt="..." />
          </div>
          <div class="card-body">
            <h2 class="card-title">Project Name</h2>
            <p class="card-text">Description</p>
            <div class="card-tags">
              <span class="tag">React</span>
              <span class="tag">TypeScript</span>
            </div>
          </div>
          <div class="card-footer">
            <button class="button -primary">View Details</button>
          </div>
        </article>
      </div>
    </div>
  </section>
</div>
```

## Why This Approach?

1. **Component-based**: Aligns with Astro/React component architecture
2. **No collisions**: Component scope prevents naming conflicts
3. **Easy to understand**: Clear hierarchy without prefix memorization
4. **Scalable**: Works for small and large projects
5. **Refactor-friendly**: Simple to rename and restructure
