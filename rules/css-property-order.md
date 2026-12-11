# CSS Property Order Rules

## Core Principle

Write CSS properties in visual impact order

1. **Layout**: `display`, `position`, `top/right/bottom/left`, `z-index`
2. **Box Model**: `width`, `max-width`, `min-width`, `height`, `max-height`, `min-height`
3. **Flexbox/Grid**: `flex`, `grid`, `align-items`, `justify-content`, etc.
4. **Spacing**: `margin`, `padding`
5. **Border**: `border`, `border-radius`
6. **Background & Color**: `background`, `background-color`, `color`
7. **Typography**: `font-size`, `font-weight`, `line-height`, `text-align`, `letter-spacing`, `text-decoration`
8. **Others**: `opacity`, `cursor`, `overflow`
9. **Animation**: `transition`, `transform`, `animation`

## Examples

```css
.hoge {
  display: block;
  width: 100%;
  max-width: 200px;
  margin: 0 auto;
  padding: 15px;
  border: 3px solid #ccc;
  background-color: #aaa;
  color: #333;
  font-size: 16px;
  font-weight: 600;
  line-height: 1.6;
  text-align: center;
  letter-spacing: 0.02em;
  text-decoration: none;
  transition: 0.5s color;
}
```
