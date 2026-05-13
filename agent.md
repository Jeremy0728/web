# AGENTS.md

## Project Context

This workspace contains a static HTML/CSS implementation of the Aurelia / Creative Key agency template. The `web/` folder is the current working area for the cleaned one-page template.

Primary files in this folder:

- `web/index.html`: semantic HTML for the homepage.
- `web/assets/scss/style.scss`: SCSS entrypoint and source of truth for styling.
- `web/assets/scss/**/_*.scss`: modular SCSS partials organized by responsibility.
- `web/style.css`: compiled browser-facing CSS. Do not edit directly during SCSS work.
- `web/agent.md`: local working instructions for Codex.

Related reference files outside `web/`:

- `components/creative-key/`: multi-page/static component copy of the same template.
- `components/creative-key/assets/README.md`: expected asset names.
- `components/creative-key/home/`: close reference for the homepage.

Important asset note:

- `web/index.html` currently references images as `../assets/...`.
- There is no root-level `assets/` folder in the current workspace.
- Real exported images are currently in `web/assets/img/` with generic names such as `asset 0.png`.
- Use `web/assets/ASSET_AUDIT.md` as the working map before moving, renaming, or relinking images.
- Do not silently rewrite asset paths unless the task is specifically about asset organization or visual QA.

## Current Template Scope

The homepage is not a small proof of concept. It includes these blocks:

- Global wrapper: `.creative-key`
- Page body class: `.creative-key-page`
- Header/navigation: `.ck-header`
- Hero with layered title, people preview, stats, image, CTA and video button: `.ck-hero`
- Service ticker/marquee: `.ck-service-ticker`
- Services cards: `.ck-services`, `.ck-service-card`
- About section with feature list, portrait, metrics and progress bars: `.ck-about`, `.ck-progress`
- Partner logo panel: `.ck-partners`
- Large editorial statement with inline images/pills: `.ck-statement`
- Portfolio/project grid: `.ck-portfolio`, `.ck-project-card`
- Testimonials: `.ck-testimonials`, `.ck-testimonial`
- Contact CTA panel: `.ck-contact`
- Footer with brand, navigation, social links, direct contact, marquee and legal row: `.ck-footer`

The implementation uses:

- Project prefix: `ck-`
- BEM-style selectors: `.ck-block__element--modifier`
- CSS custom properties scoped under `.creative-key`
- Display typography via Anton and body typography via Poppins
- Responsive breakpoints around `1180px`, `860px`, and `560px`

## Main Objective

When asked to work on this folder, preserve the current visual result and progressively make the codebase easier to maintain.

For SCSS work, edit the modular files under `web/assets/scss/` and compile back to `web/style.css` without changing the HTML structure unless the user explicitly asks for markup changes.

Do not redesign the page. Do not replace the template with a new layout. The goal is controlled refactoring and faithful implementation.

## Framework Decision

Do not add Bootstrap by default. This template already has a custom visual system, `ck-*` BEM classes, custom tokens, editorial layout, and responsive behavior. Bootstrap may be considered later only for a clearly scoped need, but the current path is custom SCSS plus small reusable utilities/components.

## HTML Rules

- Keep `web/index.html` semantic and readable.
- Preserve existing `ck-*` class names unless a change is necessary and coordinated with CSS updates.
- Keep accessibility attributes that already exist, such as `aria-label`, `aria-labelledby`, `aria-hidden`, `alt`, and semantic landmarks.
- Avoid inline styles in new work. Existing inline widths on progress bars may remain unless specifically refactored.
- Do not add JavaScript unless the user asks for behavior that requires it.
- Do not change copy, nav links, image filenames, or section order during SCSS-only work.

## CSS / SCSS Naming Rules

- Use the existing `ck-` prefix for all project classes.
- Use BEM naming:
  - Block: `.ck-service-card`
  - Element: `.ck-service-card__title`
  - Modifier: `.ck-service-card--featured`
- Keep component and section selectors shallow. Avoid selector chains that depend on deep DOM nesting.
- Keep tokens as CSS custom properties under `.creative-key` so the static site continues to work without a build-time token system.
- Use SCSS variables only for compile-time helpers such as breakpoint names, maps, or repeated numeric constants.

## SCSS Architecture

When creating SCSS, use this structure:

```txt
web/
  assets/
    scss/
      style.scss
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
        _spark.scss
        _section-heading.scss
        _service-card.scss
        _project-card.scss
        _testimonial.scss
        _progress.scss
      sections/
        _hero.scss
        _service-ticker.scss
        _services.scss
        _about.scss
        _partners.scss
        _statement.scss
        _portfolio.scss
        _testimonials.scss
        _contact.scss
        _responsive.scss
```

`style.scss` should only orchestrate imports/uses. It should not become another large stylesheet.

Recommended ordering, matching the original cascade as closely as possible:

```scss
@use "abstracts/tokens";
@use "abstracts/mixins";
@use "base/reset";
@use "base/typography";
@use "base/global";
@use "layout/container";
@use "layout/header";
@use "sections/hero";
@use "components/buttons";
@use "sections/service-ticker";
@use "components/spark";
@use "sections/services";
@use "components/section-heading";
@use "components/service-card";
@use "sections/about";
@use "components/progress";
@use "sections/partners";
@use "sections/statement";
@use "sections/portfolio";
@use "components/project-card";
@use "sections/testimonials";
@use "components/testimonial";
@use "sections/contact";
@use "layout/footer";
@use "sections/responsive";
```

`sections/_responsive.scss` is a transitional partial that keeps the existing breakpoint overrides at the end of the compiled CSS. As sections mature, responsive rules may move closer to their owning partials only if the compiled cascade is preserved.

## Breakpoints

Keep the current breakpoint behavior unless the user asks for a responsive redesign:

- `desktop-narrow`: `max-width: 1180px`
- `tablet`: `max-width: 860px`
- `mobile`: `max-width: 560px`

Define these directly in `abstracts/_mixins.scss` when a separate breakpoint map would only add dead indirection:

```scss
@mixin breakpoint($point) {
  @if $point == max-desktop-narrow {
    @media (max-width: 1180px) {
      @content;
    }
  }
}
```

## Token Rules

The current visual language depends on these tokens:

- Blue: `--ck-blue`
- Bright blue: `--ck-blue-bright`
- Lime: `--ck-lime`
- Dark surface/text: `--ck-dark`
- Panel: `--ck-panel`
- Lines: `--ck-line`
- White: `--ck-white`
- Muted backgrounds/text: `--ck-muted`, `--ck-text-muted`, `--ck-soft`
- Layout: `--ck-max`, `--ck-gutter`, `--ck-radius`
- Fonts: `--ck-font-display`, `--ck-font-body`

Do not rename these tokens during modularization. If adding tokens, use the `--ck-*` prefix and keep them scoped to `.creative-key`.

## Migration Workflow

When converting CSS to SCSS:

1. Read the relevant section in `web/index.html`.
2. Find all matching selectors in `web/style.css`.
3. Move related CSS into the correct SCSS partial.
4. Preserve selector names, declarations, cascade order, and media query behavior.
5. Compile SCSS back to `web/style.css`.
6. Compare the generated CSS against the previous behavior before making additional changes.

Work in small vertical slices. For example, migrate `buttons + spark + section-heading` before migrating an entire page section.

## Local Skill Guidance

The repository includes a downloaded skill collection at `web/awesome-codex-skills-master/`. These skills are not automatically loaded by Codex unless installed into `$CODEX_HOME/skills` and Codex is restarted, but their workflows can be used manually in this project.

Use these local skills for this website:

- `codebase-migrate`: use its batch discipline for SCSS work. Define one precise transform, apply it to a small group of files, compile, verify, then continue.
- `webapp-testing`: use its static HTML / Playwright workflow when visual or responsive QA is needed.

Do not use Composio automation skills for this static website unless the user explicitly asks to connect external services.

Current SCSS migration approach:

1. Keep each batch small and reviewable.
2. Prefer BEM nesting inside component/section partials.
3. Extract repeated idioms into `abstracts/_mixins.scss` only when the duplication is real.
4. Compile after every batch with `sass.cmd web\assets\scss\style.scss web\style.css --style=expanded --no-source-map`.
5. Treat `sections/_responsive.scss` as transitional until responsive rules can be safely moved into owning partials.

## Build / Compile Expectations

The `web/` folder has a minimal npm toolchain for SCSS and static serving.

Use these commands from `web/`:

```powershell
npm run dev
npm run build
npm run build:prod
npm run lint:scss
```

`npm run dev` starts the Sass watcher and serves the page at `http://localhost:5173`.

`npm run build` writes `style.css` and `style.css.map`, so browser devtools can map generated CSS rules back to SCSS partials.

Keep this setup small. Do not introduce a larger bundler only to compile SCSS unless the project requirements change.

## Visual QA Rules

Before considering a refactor complete:

- Open or inspect `web/index.html` in a browser when possible.
- Check desktop width around `1440px`.
- Check breakpoints near `1180px`, `860px`, and `560px`.
- Confirm no horizontal overflow is introduced.
- Confirm the hero layering still works.
- Confirm cards, statement inline images, portfolio grid, contact panel, and footer remain readable.
- Confirm missing assets are documented rather than mistaken for CSS regressions.

## Editing Constraints

- Keep edits scoped to `web/` unless the user asks to touch `components/creative-key/` or shared assets.
- Do not delete `web/style.css` during migration. It remains the browser-facing CSS.
- Do not format unrelated files.
- Do not convert the whole template in one large risky rewrite unless explicitly requested.
- Preserve the current design density, colors, typography, and section proportions.

## Known Risks

- Image assets are expected but not present at the root-level path used by `web/index.html`.
- The hero relies on absolute positioning and z-index layering, so breakpoint changes must be tested carefully.
- The statement section uses inline images/pills inside large text; small CSS changes can affect wrapping significantly.
- The footer marquee uses very large text and can easily create overflow if adjusted incorrectly.
