# Tropical Ecu — Catálogo

Catálogo digital de **Tropical Ecu** (Ecuador) con dos líneas: **Ropa** (pantalones baggy y cargo, conjuntos, polos) y **Calzado** (sneakers, botines y zuecos, tallas 36–44). Los pedidos se hacen por WhatsApp al **0980423367**, con pago contraentrega o anticipado con 5% de descuento.

## Archivos

| Ruta | Qué es |
|---|---|
| `index.html` | La página completa (HTML, CSS y JS en un solo archivo) |
| `img/` | Fotos de producto en WebP: completas, `md/` (tarjetas) y `sm/` (miniaturas) |
| `img/og-cover.jpg` | Imagen de vista previa al compartir el enlace |
| `img/brand/` | Logo (horizontal y apilado) y favicon en todos los tamaños |
| `manifest.webmanifest` | Nombre e íconos para "Agregar a pantalla de inicio" |
| `design-system/tropical-ecu/MASTER.md` | Colores, tipografía y reglas de diseño |
| `.claude/skills/ui-ux-pro-max/` | Skill de diseño [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (MIT) para Claude Code |

## Editar productos

En `index.html`, busca `const PRODUCTS=[`. Cada producto tiene `name`, `price`, `desc`, `colors` (`[nombre, color, [fotos]]`) y `sizes`. Los números de las fotos corresponden a los archivos de `img/`: del 1 al 42 son de ropa y del 101 al 136 de calzado.

El calzado usa `cat:'Calzado'` y puede llevar además `sub` (subtítulo), `specs` (ficha técnica), `gallery` y `caps` (fotos con su descripción) y `legal` (nota al pie). Todo producto con `cat:'Calzado'` aparece automáticamente en la línea Calzado y en su filtro.

El número de WhatsApp se cambia en una sola línea: `const WA_DISPLAY='0980423367';`.

## Publicar

Activa GitHub Pages en *Settings → Pages → Branch: `main` / root*. La página quedará en https://tabudenim6464-netizen.github.io/prueba-1/

## Navidad

La decoración navideña (franja de anuncio con luces, nieve, sección "Regalos de Navidad" y textos festivos) se activa con una sola línea al inicio de `index.html`:

```js
window.NAVIDAD=true;   // pon false para quitarla después de las fiestas
```

Para elegir otros productos de regalo, edita la lista `GIFTS` (usa los `id` de `PRODUCTS`).

