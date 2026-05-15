# Flujo ligero para Figma MCP

Figma MCP puede consumir bastante ancho de banda si se pide todo el nodo de una vez. La idea es inspeccionar por fases y pedir solo lo necesario.

## Fase 1: mapa estructural

Pide solo una lectura de alto nivel:

```md
Inspecciona el nodo de Figma solo a nivel estructural.

Devuélveme:

- Nombre del frame.
- Tamaño del frame.
- Lista de secciones o grupos principales.
- Jerarquía resumida de nodos importantes.
- Componentes repetidos.
- Textos visibles principales.
- Assets/imágenes detectadas.

No extraigas todavía CSS completo ni todos los estilos nodo por nodo.
```

## Fase 2: estilos globales detectados

Después pide únicamente los estilos que podrían ser sistema:

```md
Ahora extrae solo los estilos globales o repetidos:

- Colores recurrentes.
- Familias tipográficas.
- Pesos tipográficos.
- Tamaños de texto repetidos.
- Radios repetidos.
- Espaciados repetidos con intención de sistema.
- Sombras o layers repetidos.

Clasifica cada valor como:

- sistema reutilizable;
- componente reutilizable;
- local de sección;
- accidental/no tokenizar.

No generes código todavía.
```

## Fase 3: assets

Pide el listado de exportación:

```md
Lista los assets que debo exportar desde Figma.

Para cada asset indica:

- Nombre sugerido de archivo.
- Formato recomendado: svg, png, jpg o webp.
- Carpeta destino dentro de `web/assets`.
- Dónde se usa.
- Si es decorativo o requiere `alt`.
```

## Fase 4: implementación por sección

Implementa en bloques pequeños:

```md
Implementa solo la primera sección detectada.

Antes de editar:

- Dime si requiere nuevo partial en `sections`.
- Dime si necesita componente reutilizable.
- Dime si reutiliza tokens/componentes existentes.

Luego escribe el HTML y SCSS dentro de la estructura actual.
```

## Fase 5: si el MCP devuelve CSS plano

No pegas ese CSS como definitivo. Usa el prompt `04-prompt-refactor-css-a-scss.md`.
