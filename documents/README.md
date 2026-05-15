# Documentos para prompts Figma a SCSS

Estos documentos sirven para pedir conversiones desde Figma sin caer en una salida plana de HTML/CSS difícil de mantener.

La intención del proyecto es construir dentro de la arquitectura actual:

```txt
web/assets/scss/
  abstracts/
  base/
  layout/
  components/
  sections/
  style.scss
```

Usa estos documentos como contexto del prompt:

- `01-prompt-principal.md`: prompt base para pedir la primera iteración.
- `02-flujo-figma-mcp-ligero.md`: cómo inspeccionar Figma sin gastar ancho de banda de más.
- `03-reglas-estructura-scss.md`: reglas de separación para tokens, base, layout, components y sections.
- `04-prompt-refactor-css-a-scss.md`: segunda línea si Figma MCP o una IA devuelve CSS plano.

Orden recomendado:

1. Pasar `03-reglas-estructura-scss.md` como contexto de arquitectura.
2. Pasar `02-flujo-figma-mcp-ligero.md` para controlar cómo se inspecciona Figma.
3. Usar `01-prompt-principal.md` como prompt principal.
4. Si la salida viene como HTML/CSS plano, usar `04-prompt-refactor-css-a-scss.md`.
