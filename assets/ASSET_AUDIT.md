# Asset Audit

Inventario inicial de `web/assets/img`. Los nombres actuales vienen del export y todavia no describen su uso. Antes de actualizar `index.html`, hay que identificar visualmente cada asset y moverlo/renombrarlo con un mapa claro.

## Referencias esperadas por `index.html`

Actualmente `web/index.html` apunta a `../assets/...`, pero estos nombres no existen en esa ruta:

| Uso | Ruta esperada actual |
| --- | --- |
| Logo header/footer | `../assets/logo.png` |
| Hero avatars | `../assets/avatar-redhead.jpg`, `../assets/avatar-journalist.jpg`, `../assets/avatar-smiling-man.jpg` |
| Hero principal | `../assets/hero-listening-girl.png` |
| Servicios | `../assets/service-brand-strategy.jpg`, `../assets/service-digital-solution.jpg`, `../assets/service-marketing-campaign.jpg` |
| About | `../assets/about-woman-smoothie.png`, `../assets/about-laptop.jpg` |
| Partners | `../assets/partner-1.png` a `../assets/partner-8.png` |
| Statement | `../assets/statement-team.jpg`, `../assets/statement-smoothie.jpg` |
| Portfolio | `../assets/project-branding.jpg`, `../assets/project-web.jpg`, `../assets/project-campaign.jpg` |
| Testimonials | `../assets/avatar-oliver.jpg`, `../assets/avatar-journalist.jpg` |

## Carpeta propuesta

```txt
assets/
  img/
    brand/
    hero/
    people/
    services/
    about/
    partners/
    statement/
    portfolio/
    testimonials/
  icons/
  archive/
```

## Inventario actual

| Archivo | Dimension | Tipo probable |
| --- | --- | --- |
| `asset 0.png` | 512x160 | branding/logo pendiente de verificar |
| `asset 1.png` | 900x900 | imagen cuadrada pendiente |
| `asset 2.jpeg` | 900x900 | imagen cuadrada pendiente |
| `asset 3.jpeg` | 900x900 | imagen cuadrada pendiente |
| `asset 4.jpeg` | 900x900 | imagen cuadrada pendiente |
| `asset 5.png` | 512x512 | icono/logo pendiente |
| `asset 6.png` | 512x512 | icono/logo pendiente |
| `asset 7.jpeg` | 1024x683 | foto horizontal pendiente |
| `asset 8.jpeg` | 1024x683 | foto horizontal pendiente |
| `asset 9.jpeg` | 1024x683 | foto horizontal pendiente |
| `asset 10.png` | 512x512 | icono/logo pendiente |
| `asset 11.png` | 512x512 | icono/logo pendiente |
| `asset 12.png` | 700x770 | retrato/hero pendiente |
| `asset 13.jpeg` | 1024x683 | foto horizontal pendiente |
| `asset 14.png` | 900x700 | partner/logo pendiente |
| `asset 15.png` | 900x700 | partner/logo pendiente |
| `asset 16.png` | 900x700 | partner/logo pendiente |
| `asset 17.png` | 900x700 | partner/logo pendiente |
| `asset 18.png` | 900x700 | partner/logo pendiente |
| `asset 19.png` | 900x700 | partner/logo pendiente |
| `asset 20.png` | 900x700 | partner/logo pendiente |
| `asset 21.png` | 900x700 | partner/logo pendiente |
| `asset 22.jpeg` | 600x900 | retrato pendiente |
| `asset 23.jpeg` | 1024x683 | foto horizontal pendiente |
| `asset 24.jpeg` | 1024x683 | foto horizontal pendiente |
| `asset 25.jpeg` | 1024x683 | foto horizontal pendiente |
| `asset 26.jpeg` | 1024x683 | foto horizontal pendiente |
| `asset 27.jpeg` | 1024x683 | foto horizontal pendiente |
| `asset 28.jpeg` | 1024x683 | foto horizontal pendiente |
| `asset 29.jpeg` | 900x900 | avatar/retrato pendiente |
| `asset 30.jpeg` | 900x900 | avatar/retrato pendiente |
| `asset 31.jpeg` | 900x900 | avatar/retrato pendiente |
| `asset 32.jpeg` | 1300x1280 | imagen grande pendiente |
| `asset 33.jpeg` | 1300x1280 | imagen grande pendiente |
| `asset 34.jpeg` | 1300x1280 | imagen grande pendiente |
| `asset 35.svg` | 512x512 viewBox | icono pendiente |
| `asset 36.svg` | 500x500 viewBox | icono pendiente |
| `asset 37.svg` | 512x512 viewBox | icono pendiente |
| `asset 38.svg` | 480x512 viewBox | icono pendiente |
| `asset 39.svg` | 500x500 viewBox | icono complejo pendiente |
| `asset 40.svg` | 576x512 viewBox | icono pendiente |
| `asset 41.svg` | 500x500 viewBox | icono pendiente |
| `asset 42.svg` | 496x512 viewBox | icono pendiente |
| `asset 43.svg` | 496x512 viewBox | icono pendiente |
| `asset 44.svg` | 448x512 viewBox | icono pendiente |
| `asset 45.svg` | 576x512 viewBox | icono pendiente |
| `asset 46.svg` | 512x512 viewBox | icono pendiente |
| `asset 47.svg` | 512x512 viewBox | icono pendiente |
| `asset 48.jpeg` | 1920x1280 | foto grande pendiente |

## Mapa de destino pendiente

Completar esta tabla despues de revisar miniaturas o abrir las imagenes:

| Origen | Destino propuesto | Uso en HTML | Estado |
| --- | --- | --- | --- |
| `asset 0.png` | `assets/img/brand/logo.png` | header/footer | pendiente de verificar |
| `asset 12.png` | `assets/img/hero/hero-listening-girl.png` | hero principal | pendiente de verificar |
| `asset 14.png` - `asset 21.png` | `assets/img/partners/partner-*.png` | partners | pendiente de verificar |
| `asset 29.jpeg` - `asset 31.jpeg` | `assets/img/people/avatar-*.jpg` | avatars/testimonials | pendiente de verificar |
