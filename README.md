# Tropical Ecu — Catálogo

Catálogo digital de streetwear de **Tropical Ecu** (Ecuador): pantalones baggy, cargo, conjuntos y polos. Los pedidos se hacen por WhatsApp al **0980423367**, con pago contraentrega o anticipado con 5% de descuento.

## Archivos

| Ruta | Qué es |
|---|---|
| `index.html` | La página completa (HTML, CSS y JS en un solo archivo) |
| `img/` | Fotos de producto en WebP: completas, `md/` (tarjetas) y `sm/` (miniaturas) |
| `img/og-cover.jpg` | Imagen de vista previa al compartir el enlace |
| `design-system/tropical-ecu/MASTER.md` | Colores, tipografía y reglas de diseño |
| `.claude/skills/ui-ux-pro-max/` | Skill de diseño [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (MIT) para Claude Code |

## Editar productos

En `index.html`, busca `const PRODUCTS=[`. Cada producto tiene `name`, `price`, `desc`, `colors` (`[nombre, color, [fotos]]`) y `sizes`. Los números de las fotos corresponden a los archivos de `img/`.

El número de WhatsApp se cambia en una sola línea: `const WA_DISPLAY='0980423367';`.

## Publicar

Activa GitHub Pages en *Settings → Pages → Branch: `main` / root*. La página quedará en https://tabudenim6464-netizen.github.io/prueba-1/
