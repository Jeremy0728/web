---
name: templatestrecture
description: Audit, design, or refactor frontend template structure for static HTML/CSS/SCSS projects, landing pages, componentized templates, and exported design-to-code builds. Use when Codex needs to organize template architecture from reference SCSS patterns, separate design tokens from base/layout/components/sections, avoid one-use aliases and over-tokenizing, improve clarity and usability, preserve existing visual output, and produce maintainable Markdown guidance or SCSS structure rules.
---

# Template Structure

Use this skill to reason about how a frontend template should be assembled, not to copy project-specific values. Prioritize logic, clarity, usability, maintainability, and visual preservation.

When a reference template is provided, copy its architecture logic, not its literal values. Preserve the reference's clarity: selectors should show their own size, color, spacing, and state decisions when those values are local to that selector.

## Operating Rules

- Do not change HTML unless the user explicitly asks.
- Do not rename existing classes unless the user explicitly asks.
- Do not change visual output when the task is an architecture audit or cleanup.
- Preserve the existing framework, naming convention, and folder shape unless it is clearly broken.
- Keep generated guidance reusable: describe responsibilities and decisions, not one project's literal colors or copy.
- Prefer small, reversible moves: relocate rules, extract tokens, remove duplication, then verify.
- Avoid abstraction for its own sake. Do not create a token, Sass variable, mixin, or helper for a value that is only used once and is clearer inside its owning selector.
- Keep visual decisions close to their owner unless they are repeated, semantic, or part of a real system primitive.

## Template Architecture Model

Use this structure when a project has SCSS partials or can reasonably support them:

```txt
assets/scss/
  abstracts/
    _tokens.scss
    _mixins.scss
  base/
    _reset.scss
    _typography.scss
    _global.scss
  layout/
    _container.scss
    _header.scss
    _footer.scss
  components/
    _buttons.scss
    _cards.scss
    _forms.scss
    _section-heading.scss
  sections/
    _hero.scss
    _about.scss
    _services.scss
    _portfolio.scss
    _testimonials.scss
    _contact.scss
  style.scss
```

Do not add folders just to look organized. Add files only when a real responsibility exists.

## Responsibility Boundaries

### abstracts

Put system primitives here:

- Colors and semantic color aliases
- Font families and only truly global typography aliases
- Spacing scale
- Border radii
- Shadows
- Z-index layers
- Breakpoint mixins with the project sizes defined directly when a separate map adds no clarity
- Reusable mixins

Do not put rendered selectors here except token scopes such as `:root`, `body`, or a project wrapper when tokens must be scoped.

Do not move every pixel value into tokens. Heading sizes, one-off line heights, one-off gaps, local states, and section-specific sizing usually belong in the selector that owns them.

Use `abstracts/_variables.scss` only for readable Sass aliases that are genuinely reused across files, such as:

```scss
$font-body: var(--font-body);
$font-heading: var(--font-heading);
$color-heading: var(--color-heading);
```

Avoid one-use aliases such as `$h2-font-size: 75px;` followed by `h2 { font-size: $h2-font-size; }`. In that case, write `font-size: 75px;` directly in `h2`.

### base

Put document-level defaults here:

- Reset: box sizing, margin reset, media defaults, form inheritance, list/link base reset
- Typography: body text, headings, paragraphs, text links, strong, small
- Global: html/body/main/wrapper behavior, scroll behavior, selection, site background

Do not put component or section-specific selectors in base.

Write typography like a clear reference template:

- Declare font-family and color through shared aliases only when they are global.
- Keep `body`, grouped headings, `h1` through `h6`, `p`, `a`, `strong`, and `small` in this file.
- Put each heading's `font-size`, `font-weight`, `line-height`, and responsive overrides directly inside that heading.
- Do not place reset or form rules here; `ul`, `button`, `input`, `textarea`, `select`, and `img` belong in reset or forms.
- Do not create local Sass variables for values used only by one selector.

### layout

Put persistent page structure here:

- Containers and page width primitives
- Header
- Footer
- Navigation layout when it belongs to header/footer

Do not put one-off hero or campaign layout here.

### components

Put reusable UI pieces here:

- Buttons
- Cards
- Forms and fields
- Progress indicators
- Section headings
- Testimonials as individual cards
- Icons/sparks/badges

A selector belongs in components when it can appear in more than one section without carrying section-specific meaning.

Inside components, keep local visual choices directly in the component selector unless they are repeated or part of a shared system. For example, a card title's one-off size belongs in `.card__title`; a shared brand color belongs in tokens.

### sections

Put full page blocks here:

- Hero
- About
- Services
- Partners
- Statement
- Portfolio
- Testimonials section wrapper/grid
- Contact CTA

A selector belongs in sections when it describes a full content block or a section-specific layout.

Inside sections, write section-specific layout values directly where they are used. Move a value to tokens only when it is repeated across sections or represents a meaningful site-wide primitive such as section padding.

## Responsive Rules

Avoid a catch-all `_responsive.scss` unless the project is legacy and the user wants no refactor. Prefer this:

- Header responsive rules go in `layout/_header.scss`.
- Footer responsive rules go in `layout/_footer.scss`.
- Hero responsive rules go in `sections/_hero.scss`.
- Section grid responsive rules go in that section file.
- Card responsive rules go in the component file.
- Shared media query syntax should use a breakpoint mixin.

If moving responsive rules, keep cascade order equivalent. Compile before and after, and verify no visual drift.

## Token Extraction Heuristics

Create tokens only when a value is:

- Repeated in multiple files
- Semantically meaningful, such as brand color, text color, panel color, section padding, pill radius, overlay, or z-index layer
- Likely to change globally
- Hard to understand inline, such as `rgba(...)` overlays or background patterns

Do not tokenize every one-off value. Over-tokenizing makes templates harder to read and separates the decision from the selector where it matters.

Prefer semantic aliases over raw export names:

```scss
--brand-blue: var(--export-color-abc123);
--surface-dark: #252525;
--text-muted: #646464;
--section-y: 100px;
--radius-pill: 999px;
--z-content: 5;
```

Keep raw design-export variables only when useful for traceability. Build readable project tokens on top of them.

Prefer direct declarations for local decisions:

```scss
h2 {
  font-size: 75px;
  font-weight: 400;
  line-height: 1.13;

  @include mixins.down("tablet") {
    font-size: 60px;
  }
}
```

Avoid unnecessary indirection:

```scss
$h2-font-size: 75px;

h2 {
  font-size: $h2-font-size;
}
```

Use Sass variables when they improve readability across files, not when they merely rename a literal once.

## Import Order

Keep `style.scss` as imports only:

```scss
@use "abstracts/tokens";
@use "abstracts/mixins";
@use "base/reset";
@use "base/typography";
@use "base/global";
@use "layout/container";
@use "layout/header";
@use "layout/footer";
@use "components/buttons";
@use "components/cards";
@use "components/forms";
@use "sections/hero";
@use "sections/about";
@use "sections/contact";
```

Order components before sections when sections depend on component styling. Keep layout before components when headers/footers define persistent page structure.

## Audit Workflow

1. Read `style.scss` and the SCSS tree.
2. Map selectors to responsibility buckets: abstracts, base, layout, components, sections.
3. Find catch-all responsive files and move rules to owners.
4. Identify repeated values and extract only useful tokens.
5. Separate section wrappers from reusable component cards.
6. Remove one-use Sass variables, one-use custom properties, and helper abstractions that obscure simple declarations.
7. Keep local sizes, colors, states, and responsive overrides in their owning base/component/section selector when they are not reused.
8. Remove duplicate declarations that produce the same output.
9. Compile CSS.
10. Run lint if available.
11. Verify rendered output when feasible.
12. Summarize what moved, what stayed direct, what tokens were kept or removed, and each section's source file.

## Markdown Deliverable Pattern

When asked to produce a `.md` guide, include:

- Purpose of the template architecture
- Folder responsibilities
- Token policy
- Direct declaration policy for one-off values
- Component vs section rules
- Responsive policy
- Import order
- Validation checklist
- Do/don't examples

Keep the guide project-agnostic unless the user asks for project-specific documentation.
