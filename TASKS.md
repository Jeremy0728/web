# Plan

Vamos a continuar la plantilla como sitio HTML/SCSS propio, sin meter Bootstrap por ahora. Bootstrap resolveria grillas y utilidades, pero tambien meteria nombres, resets y decisiones visuales que chocan con la template actual; primero conviene estabilizar nuestra arquitectura `ck-*`, assets y QA visual.

## Scope

- In: ordenar SCSS, auditar assets, renombrar imagenes con sentido, corregir rutas del `index.html`, compilar y revisar responsive.
- Out: redisenar la web, cambiar el HTML completo, instalar Bootstrap, agregar JavaScript innecesario o mover assets sin inventario.

## Skills instaladas

Estas skills ya estan copiadas en `C:\Users\JEREMY\.codex\skills`:

- `codebase-migrate`: para hacer refactors por lotes pequenos y verificables.
- `file-organizer`: para auditar, proponer carpetas y mover/renombrar assets con control.
- `webapp-testing`: para QA visual con servidor local y capturas.
- `create-plan`: para convertir tareas grandes en checklist.

Nota: reinicia Codex para que las skills nuevas aparezcan automaticamente en la lista de skills activas.

## Tooling actual

- `npm run dev`: compila SCSS en watch y levanta `http://localhost:5173`.
- `npm run build`: compila `assets/scss/style.scss` hacia `style.css` con sourcemap.
- `npm run build:prod`: compila CSS sin sourcemap.
- `npm run lint:scss`: revisa los partials SCSS.
- `npm run lint:scss:fix`: aplica fixes automaticos de Stylelint.

## Action items

[x] Instalar tooling minimo: Sass, http-server, concurrently y Stylelint.
[x] Agregar scripts de `build`, `watch`, `serve`, `dev` y lint SCSS en `package.json`.
[x] Hacer que `npm run build` y `npm run lint:scss` pasen.
[x] Instalar skills locales necesarias para migracion, assets y QA.
[x] Crear inventario inicial de imagenes en `assets/ASSET_AUDIT.md`.
[ ] Revisar visualmente los assets para identificar cuales corresponden a logo, hero, servicios, about, partners, statement, portfolio y testimonios.
[ ] Crear estructura final de carpetas: `assets/img/brand`, `hero`, `people`, `services`, `about`, `partners`, `statement`, `portfolio`, `testimonials` y `assets/icons`.
[ ] Renombrar/copiar assets con nombres semanticos, manteniendo una tabla de origen y destino.
[ ] Actualizar `index.html` para usar rutas locales `assets/...` en vez de `../assets/...`.
[ ] Probar la web en `http://localhost:5173` y confirmar que no hay imagenes rotas.
[ ] Revisar responsive en anchos cercanos a `1440px`, `1180px`, `860px` y `560px`.
[ ] Migrar reglas responsive desde `_responsive.scss` hacia sus partials duenos cuando sea seguro conservar la cascada.

## Riesgos

- `index.html` todavia apunta a `../assets/...`, pero los archivos reales estan en `web/assets/img/`.
- Los archivos actuales se llaman `asset 0.png`, `asset 1.png`, etc.; no se debe adivinar su uso sin revisarlos.
- La seccion hero usa capas, posiciones absolutas y z-index; cualquier cambio de responsive necesita QA visual.
- La seccion statement mezcla texto grande con imagenes inline; pequenos cambios de CSS pueden romper el wrap.
