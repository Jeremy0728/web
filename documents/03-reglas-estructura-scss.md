# Reglas de estructura SCSS del proyecto

Estas reglas resumen cómo debe pensar la IA antes de generar código.

## Principio general

La referencia visual guía la composición, pero la estructura final debe vivir en SCSS modular.

No se busca crear muchos archivos por estética. Se crea un archivo cuando existe una responsabilidad real.

## `abstracts`

Va aquí:

- Colores globales.
- Familias tipográficas globales.
- Espaciados de sistema realmente compartidos.
- Radios globales.
- Layers/z-index compartidos.
- Breakpoints.
- Mixins reutilizables.

No va aquí:

- Tamaños locales de un hero.
- Gaps de una sola sección.
- Offsets decorativos.
- Medidas de imágenes específicas.
- Aliases Sass que solo renombran una custom property sin aclarar intención.

Regla práctica:

Si el valor tiene un dueño claro, déjalo en el selector dueño.

## `base`

Va aquí:

- Reset.
- Tipografía base.
- `html`, `body`, `main`, wrapper global.
- Defaults de elementos nativos.

No va aquí:

- Clases de sección.
- Cards.
- Botones.
- Layouts específicos.

## `layout`

Va aquí:

- Container.
- Section padding/layout común.
- Header.
- Footer.
- Animaciones globales reutilizables.

Ejemplo:

- `ck-container`.
- `ck-section-padding`.
- `ck-animation--rotate`.
- `ck-ripple`.

No va aquí:

- Layout específico de awards, portfolio, hero, about, etc.

## `components`

Va aquí:

- Botones.
- Cards reutilizables.
- Spark/iconos reutilizables.
- Progress.
- Testimonial card.
- Section heading si se usa entre varias secciones.

No va aquí:

- Un bloque visual usado solo una vez dentro de una sección.

## `sections`

Va aquí:

- Hero.
- About.
- Services.
- Statement.
- Portfolio.
- Awards.
- Testimonials.
- Contact.

Cada sección puede tener valores locales propios: tamaños, colores específicos, gaps, composición editorial, offsets y responsive local.

## `style.scss`

Solo debe tener `@use`.

No debe contener reglas CSS renderizadas.

## Nombres

- Prefijo general: `ck-`.
- Usar BEM:
  - `ck-awards`
  - `ck-awards__header`
  - `ck-awards__item`
  - `ck-awards__item--featured`

Evitar nombres genéricos globales como:

- `.section`
- `.button`
- `.card`
- `.title`

## Validación

Después de cada implementación:

```bash
npm.cmd run build
npm.cmd run lint:scss
```

Si se agregan o eliminan tokens, auditar:

- tokens definidos;
- tokens usados;
- tokens muertos;
- usos indefinidos.
