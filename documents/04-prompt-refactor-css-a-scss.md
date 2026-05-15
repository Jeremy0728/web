# Prompt de segunda línea: CSS plano a SCSS modular

Usa este prompt cuando Figma MCP o una IA haya generado solo HTML/CSS plano.

```md
Tengo este HTML/CSS plano generado desde Figma.

No lo pegues como resultado final.

Primero refactorízalo a la estructura SCSS actual del proyecto:

assets/scss/
  abstracts/
  base/
  layout/
  components/
  sections/
  style.scss

Tareas:

1. Lee el CSS generado.
2. Clasifica cada regla:
   - reset/base;
   - layout;
   - componente reutilizable;
   - sección específica;
   - token/variable/mixin real;
   - valor local que debe quedarse en su selector.
3. Elimina wrappers innecesarios generados por Figma o Elementor.
4. Convierte nombres de clases a BEM con prefijo `ck-`.
5. No crees tokens para valores usados una sola vez.
6. No crees mixins para declaraciones triviales.
7. Mantén el resultado visual.
8. Integra los partials en `assets/scss/style.scss` con `@use`.
9. Ejecuta build y lint.

Entrega:

- HTML final.
- SCSS separado por archivo.
- Lista de assets requeridos.
- Lista de valores que decidiste no tokenizar y por qué.
```

## Criterio clave

El CSS plano puede servir como extracción visual, pero no como arquitectura final.

La arquitectura final debe responder a:

- qué es sistema;
- qué es base;
- qué es layout;
- qué es componente;
- qué es sección;
- qué es local y no merece abstracción.
