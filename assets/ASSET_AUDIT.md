# Asset Audit

Inventario actualizado despues de renombrar los exports de Figma.

## Estructura final

```txt
assets/
  icons/
  img/
    about/
    backgrounds/
    brand/
    hero/
    partners/
    people/
    portfolio/
    services/
    statement/
```

## Mapa de imagenes usadas por `web/index.html`

| Origen | Destino | Uso |
| --- | --- | --- |
| `asset 0.png` | `assets/img/brand/logo.png` | Logo header/footer |
| `asset 1.png` | `assets/img/hero/hero-listening-girl.png` | Hero principal |
| `asset 2.jpeg` | `assets/img/people/avatar-redhead.jpg` | Avatar hero |
| `asset 3.jpeg` | `assets/img/people/avatar-journalist.jpg` | Avatar hero/testimonial |
| `asset 4.jpeg` | `assets/img/people/avatar-smiling-man.jpg` | Avatar hero |
| `asset 7.jpeg` | `assets/img/services/service-marketing-campaign.jpg` | Card de servicio |
| `asset 8.jpeg` | `assets/img/services/service-brand-strategy.jpg` | Card de servicio |
| `asset 9.jpeg` | `assets/img/services/service-digital-solution.jpg` | Card de servicio |
| `asset 12.png` | `assets/img/about/about-woman-smoothie.png` | About |
| `asset 13.jpeg` | `assets/img/about/about-laptop.jpg` | About |
| `asset 14.png` - `asset 21.png` | `assets/img/partners/partner-1.png` - `partner-8.png` | Partners |
| `asset 22.jpeg` | `assets/img/statement/statement-team.jpg` | Statement |
| `asset 23.jpeg` | `assets/img/statement/statement-smoothie.jpg` | Statement |
| `asset 24.jpeg` | `assets/img/portfolio/project-branding.jpg` | Portfolio |
| `asset 25.jpeg` | `assets/img/portfolio/project-campaign.jpg` | Portfolio |
| `asset 26.jpeg` | `assets/img/portfolio/project-web.jpg` | Portfolio |
| `asset 31.jpeg` | `assets/img/people/avatar-oliver.jpg` | Testimonial |

## Assets adicionales renombrados

| Origen | Destino |
| --- | --- |
| `asset 5.png` | `assets/icons/spark-lime.png` |
| `asset 6.png` | `assets/icons/arrow-up-right.png` |
| `asset 10.png` | `assets/icons/idea-brain.png` |
| `asset 11.png` | `assets/icons/megaphone-white.png` |
| `asset 27.jpeg` | `assets/img/portfolio/project-social-kit.jpg` |
| `asset 28.jpeg` | `assets/img/portfolio/project-packaging.jpg` |
| `asset 29.jpeg` | `assets/img/people/avatar-curly-smile.jpg` |
| `asset 30.jpeg` | `assets/img/people/avatar-blonde-phone.jpg` |
| `asset 32.jpeg` | `assets/img/statement/team-working-desktop.jpg` |
| `asset 33.jpeg` | `assets/img/portfolio/project-print-system.jpg` |
| `asset 34.jpeg` | `assets/img/people/portrait-office-woman.jpg` |
| `asset 48.jpeg` | `assets/img/backgrounds/blue-texture.jpg` |

## SVGs movidos a `assets/icons`

`phone-alt.svg`, `decorative-motion-a.svg`, `chevron-circle-right.svg`, `star-of-life.svg`,
`decorative-motion-b.svg`, `star.svg`, `decorative-motion-c.svg`, `social-pinterest.svg`,
`social-github.svg`, `social-linkedin.svg`, `social-behance.svg`, `social-dribbble.svg`,
`social-x-twitter.svg`.

## Compatibilidad con `components/creative-key`

Las paginas sueltas bajo `components/creative-key` ya apuntaban a nombres planos en
`components/creative-key/assets`. Se copiaron alli los assets usados por esas paginas para
mantener esas rutas sin editar cada HTML interno.
