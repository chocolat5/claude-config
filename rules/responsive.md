# Responsive Rules

## Core Principle

always **mobile-first**

```scss
.hoge {
  // styles for mobile

  @media (min-width: 600px) {
    // styles for 600px ~
    // mostly adjust for tablet
  }

  @media (min-width: 900px) {
    // styles for 900px ~
    // mostly adjust for laptop
  }

  @media (min-width: 1200px) {
    // styles for 1200px ~
    // mostly adjust for desktop
  }
}
```

## Breakpoints

using the following three breakpoints

- sm: 600px
- md: 900px
- lg: 1200px

## Scattered Media Queries

```scss
// ❌ BAD - Media queries in separate location
.header-nav {
  display: none;
}

// ... other styles ...

@media (min-width: 900px) {
  .header-nav {
    display: block;
  }
}

// ✅ GOOD - Nested inside selector
.header-nav {
  display: none;

  @media (min-width: 900px) {
    display: block;
  }
}
```
