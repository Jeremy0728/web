# Prompt principal: Figma a estructura SCSS modular

Usa este prompt cuando quieras convertir una selección de Figma al proyecto actual.

```md
Usa Figma MCP para inspeccionar esta selección:
[PEGAR_URL_DE_FIGMA]

Quiero convertir este diseño dentro de mi proyecto actual `web`, siguiendo la estructura SCSS modular que ya existe.

Antes de escribir código, haz una primera iteración obligatoria de análisis:

1. Analiza la estructura visual del diseño.
2. Identifica secciones, componentes reutilizables, layout, imágenes, tipografías, colores, espaciados y estados.
3. Decide en qué archivo debe vivir cada regla según esta arquitectura:

   - `assets/scss/abstracts/`: tokens, variables Sass, mixins y breakpoints solo si son valores de sistema reutilizables.
   - `assets/scss/base/`: reset, tipografía global, body/html/main/wrapper.
   - `assets/scss/layout/`: container, header, footer, section layout, animaciones globales.
   - `assets/scss/components/`: botones, cards, headings, progress, sparks u otros elementos reutilizables.
   - `assets/scss/sections/`: estilos específicos de cada sección de página.
   - `assets/scss/style.scss`: solo `@use`, sin reglas renderizadas.

4. Propón la estructura de archivos antes de implementar.
5. Dime qué imágenes debo exportar desde Figma, con nombre sugerido, formato y carpeta destino.

Reglas de implementación:

- Trabaja dentro de `web`.
- No crees CSS plano como resultado final si el proyecto ya usa SCSS.
- No modifiques HTML global ni clases existentes salvo que sea necesario y lo expliques.
- Usa HTML semántico.
- Usa clases con prefijo `ck-` y BEM coherente.
- No crees tokens nuevos para valores locales de una sola sección.
- Mantén valores locales dentro del selector dueño cuando no sean reutilizables.
- Reutiliza tokens, variables, mixins y componentes existentes cuando ya existan.
- Si una regla pertenece a una sección nueva, crea `assets/scss/sections/_nombre.scss` e impórtala en `assets/scss/style.scss`.
- Si una pieza será reutilizable entre secciones, colócala en `components`.
- Si un valor es sistema real, colócalo en `abstracts`.
- Si Figma MCP solo devuelve CSS plano, no lo copies directamente: primero mapéalo a la estructura SCSS.
- Hazlo responsive usando los mixins/breakpoints existentes.

Después de implementar:

- Ejecuta `npm.cmd run build`.
- Ejecuta `npm.cmd run lint:scss`.
- Resume archivos modificados y cualquier asset pendiente de exportar.
```

## Variante para sandbox temporal

Si todavía no quieres tocar el sitio principal, usa esta variante:

```md
Crea una versión aislada en:

components/creative-key/
  index.html
  style.css

Pero antes de escribir código, igualmente separa mentalmente la estructura como si fuera a migrarse a:

assets/scss/abstracts
assets/scss/base
assets/scss/layout
assets/scss/components
assets/scss/sections

Incluye al final un mapa de migración: qué reglas del CSS plano deberían terminar en cada partial SCSS.
```
