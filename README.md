# Technical Paper — HTML & CSS

## Abstract
- Succinct overview of HTML structure and semantics and CSS styling principles.
- Focus: practical rules, key concepts, minimal code examples for common patterns.

## Key Takeaways
- HTML defines document structure and meaning; CSS controls presentation.
- Use semantic HTML for accessibility and CSS for separation of concerns.
- Master the cascade, specificity, box model, and modern layout (Flexbox, Grid).
- Prioritize performance, accessibility, and maintainable CSS architecture.

## 1. HTML — Structure & Semantics

- Purpose: represent content and meaning, not appearance.
- Basic document skeleton:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <title>Document</title>
  </head>
  <body>
    <header>Site header</header>
    <main>Primary content</main>
    <footer>Site footer</footer>
  </body>
</html>
```

- Semantic elements: `header`, `nav`, `main`, `article`, `section`, `aside`, `footer`.
- Forms: keep inputs labelled; use `label for` or wrap input in `label` for accessibility.

Example (accessible form):

```html
<label for="email">Email</label>
<input id="email" type="email" name="email" required>
```

- Accessibility essentials:
  - Use correct semantics and ARIA only when semantics are insufficient.
  - Provide alt text for images, logical heading order, and keyboard-focusable controls.

## 2. CSS — Fundamentals

- Role: control visual presentation; keep styling separate from content.
- Stylesheet inclusion:

```html
<link rel="stylesheet" href="styles.css">
```

- Selectors (common): type `div`, class `.btn`, id `#id`, attribute `[type="text"]`, combinators, pseudo-classes `:hover`, pseudo-elements `::before`.
- Specificity (priority): inline (1,0,0,0) > IDs (0,1,0,0) > classes/attributes/pseudo-classes (0,0,1,0) > elements/pseudo-elements (0,0,0,1).
- Cascade order: later rules override earlier rules when specificity ties.

Example (specificity):

```css
/* lower specificity */ button { color: blue; }
/* higher specificity */ .form button { color: red; }
```

## 3. Box Model & Layout

- Box model: `content + padding + border + margin`. Use `box-sizing: border-box` widely.

```css
* { box-sizing: border-box; }
```

- Layout techniques:
  - Normal flow (block, inline)
  - Flexbox: one-dimensional layouts (row/column alignment, distribution)
  - Grid: two-dimensional layouts (explicit rows/columns, regions)

Flexbox example (center & spacing):

```css
.toolbar { display:flex; gap:12px; align-items:center; justify-content:space-between; }
```

Grid example (two-column):

```css
.layout { display:grid; grid-template-columns: 1fr 320px; gap:16px; }
```

## 4. Responsive Design

- Use fluid metrics (`%`, `vw`, `em`, `rem`) and `min()`/`max()` when needed.
- Media queries for breakpoints:

```css
@media (max-width: 720px) {
  .layout { grid-template-columns: 1fr; }
}
```

- Prefer mobile-first: base styles for small screens, add queries for larger screens.

## 5. CSS Variables & Theming

- Define tokens in `:root` for colors, spacing, and fonts; override in contexts.

```css
:root { --bg: #fff; --text: #111; --gap: 16px; }
body { background: var(--bg); color: var(--text); }
```

Advantages: runtime theming, DRY values, easier maintenance.

## 6. Performance & Bundle Strategy

- Minimize critical CSS (styles needed for above-the-fold) and defer non-critical.
- Use compressed assets, `preload` critical fonts, and avoid deep selector chains.
- Prefer modern image formats (`webp`, `avif`) and responsive `srcset`.

Example (preload):

```html
<link rel="preload" href="styles/critical.css" as="style">
```

## 7. Accessibility (A11Y) Best Practices

- Semantic HTML + meaningful link/button labels.
- Ensure color contrast meets WCAG AA; don't rely on color alone to convey meaning.
- Keyboard navigation: visible focus states, logical tab order.

Quick checks:
  - Run automated linters (axe, Lighthouse) and manual keyboard tests.

## 8. Maintainable CSS Architecture

- Strategies: BEM, utility-first (Tailwind), or component-scoped CSS (CSS Modules, Shadow DOM).
- Keep selectors shallow; prefer class-based styles over element-heavy rules.
- Use a design token system and a clear naming convention.

## 9. Tooling & Workflow

- Recommended tools:
  - Preprocessors: use Sass for variables/mixins when helpful.
  - PostCSS for autoprefixing and modern CSS transforms.
  - Linters: `stylelint` and HTML validators.
  - Build: bundle and minify via your existing pipeline (Vite/webpack/esbuild).

## 10. Security & Edge Cases

- Avoid inserting untrusted HTML via innerHTML; sanitize user content.
- CSS cannot access files or system resources, but be mindful of leaking information via resource URLs.

## 11. Minimal Checklist for Production

- Semantic markup and clear heading hierarchy.
- Responsive layouts with tested breakpoints.
- Accessible labels, alt text, and keyboard support.
- Optimized CSS delivery and images.
- Linted and version-controlled styles.

## Conclusion
- HTML and CSS together form the foundation of the web: structure + presentation.
- Focus on semantics, accessibility, maintainability, and modern layout tools.
- Keep CSS small, modular, and tokenized; prefer progressive enhancement and mobile-first design.

## References & Further Reading
- MDN Web Docs — HTML: https://developer.mozilla.org/en-US/docs/Web/HTML
- MDN Web Docs — CSS: https://developer.mozilla.org/en-US/docs/Web/CSS
- A11y Project: https://www.a11yproject.com/
- CSS-Tricks — Guides: https://css-tricks.com/guides/
