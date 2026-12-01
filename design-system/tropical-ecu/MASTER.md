# Tropical Ecu — Design System (Master)

> Fuente de verdad del diseño de `index.html`. Si existe `design-system/tropical-ecu/pages/<pagina>.md`, sus reglas tienen prioridad sobre este archivo.
> Creado con la skill **ui-ux-pro-max** (instalada en `.claude/skills/ui-ux-pro-max`) y ajustado a la marca real.

**Producto:** catálogo de streetwear (e-commerce) con pedidos por WhatsApp · Ecuador
**Estilo:** oscuro, bold y urbano, con acentos tropicales. Las fotos de producto son las protagonistas.
**Patrón de página:** Hero → ventajas (prueba de confianza) → catálogo con filtros → fichas de producto → cómo comprar → footer. La llamada a la acción principal es **Hacer pedido**, que abre la ventana de pedido.

## Colores (tokens en `:root`)

| Token | Hex | Uso |
|---|---|---|
| `--bg` | `#0B0F0D` | Fondo de la página |
| `--surface` | `#121815` | Tarjetas, paneles |
| `--surface-2` | `#19211D` | Estados seleccionados, fondos de iconos |
| `--line` / `--line-strong` | `#27312C` / `#3A4640` | Bordes |
| `--text` | `#F4F1EA` | Texto principal |
| `--muted` | `#A9B3AD` | Texto secundario (8,9:1 sobre el fondo) |
| `--subtle` | `#7F8A84` | Etiquetas pequeñas (5,4:1 sobre el fondo) |
| `--mango` | `#FFB23F` | Color de marca: precios, eyebrows, selección, foco |
| `--leaf` | `#2BD47D` | WhatsApp, confirmación, pago seleccionado |
| `--photo` | `#E7E5E0` | Fondo detrás de las fotos de producto |

Reglas: el mango no se usa para texto largo y el verde solo para acciones de WhatsApp o estados de éxito. Todo texto debe tener un contraste de al menos 4,5:1.

## Tema claro / oscuro

- `data-theme="dark|light"` va en `<html>`. Un script en el `<head>` lo aplica **antes de pintar**, así la página no parpadea. Si el usuario no ha elegido, se sigue el tema del sistema (`prefers-color-scheme`); la elección se guarda en `localStorage` (`tropicalecu.theme`).
- **Tokens del modo claro:** `--bg #F6F4EF`, `--surface #FFFFFF`, `--text #151916` (16:1), `--muted #4A544E` (7,2:1), `--mango #9A5500` (5,2:1, para texto), `--leaf #0B6E3C` (5,8:1). Los botones mantienen sus fondos brillantes (`--mango-bg #FFB23F`, `--wa-bg #2BD47D`) con tinta oscura.
- **Transición:** se usa View Transitions, con un círculo que se expande desde el botón en 420 ms. Es una sola animación sobre una captura de la página, así que no repinta cada elemento. En navegadores sin soporte, se usa una transición de colores de 250 ms. Con `prefers-reduced-motion`, el cambio es instantáneo.
- **Controles:** un botón con sol y luna en el header y un selector "Apariencia: Claro / Oscuro" en el footer.
- Lo que va sobre las fotos (flechas, contador, etiquetas) siempre lleva fondo oscuro y texto claro, en los dos temas.

## Logo y favicon

- **Logo:** "Tropical EC" en serif. Se usa como máscara CSS pintada con `--text`, de modo que cambia de color con el tema. En el header va la versión horizontal y en el footer la versión apilada completa (con "Creative Studio · Since 2025"). Las fuentes están en `img/brand/logo-h.png` y `img/brand/logo-stack.png`, y van incrustadas en el CSS.
- **Favicon:** la "T" blanca sobre negro. Archivos: `img/brand/favicon.ico`, `favicon-32.png`, `apple-touch-icon.png`, `icon-192.png` e `icon-512.png`, más `manifest.webmanifest`.

## Tipografía

- **Títulos:** Anton, siempre en mayúsculas (pairing "Gen Z Brutal", recomendado para streetwear).
- **Texto:** Manrope 400–800.
- Texto base de 16 px con interlineado 1,6. Mínimo de 12 px, y solo para etiquetas en mayúsculas. Los inputs van a 16 px para evitar el zoom en iOS.

## Componentes

- **Botones:** píldora con alto mínimo de 48 px (44 px en el header). Variantes `btn-mango` (primario), `btn-wa` (WhatsApp) y `btn-ghost`.
- **Chips de color / tallas / filtros:** alto mínimo de 44 px, con `aria-pressed` para el estado. El seleccionado lleva borde mango o fondo invertido.
- **Galería:** foto principal en proporción 4/5 con `object-fit: contain` y miniaturas de 64–72 px. Si el producto tiene una sola foto, no se muestran miniaturas.
- **Ventana de pedido (`<dialog>`):** en celular es una hoja inferior y en escritorio va centrada. Pagos: contraentrega o anticipado con −5%. Valida en línea y, al enviar, muestra un resumen de errores con enlaces.

## Líneas de producto

- La página tiene dos líneas, **Ropa** (`#ropa`) y **Calzado** (`#calzado`), cada una con un encabezado grande en Anton y su propia numeración (01–09).
- La ficha de calzado agrega un subtítulo, una ficha técnica (`<dl class="specs">`) y una nota legal pequeña al pie (`.legal`).
- Los textos del pedido y del pago son genéricos ("producto", "pedido") para servir a las dos líneas. En el mensaje de WhatsApp se usa 👟 para calzado y 👕 para ropa.

## Celular (menos de 900 px)

- **Portada:** las fotos van primero, en una franja de 3, y debajo el título.
- **Header:** se esconde al bajar y reaparece al subir.
- **Barra fija inferior** con nombre, precio, color y **Hacer pedido**. Aparece cuando estás dentro de un producto y su botón no está a la vista. Respeta `safe-area-inset-bottom`.
- **Galería:** se desliza con el dedo para cambiar de foto o color, con flechas, contador y botón para ampliar.
- **Visor a pantalla completa** con deslizamiento nativo (scroll-snap) y zoom con dos dedos.
- **Formulario:** `inputmode`, `enterkeyhint` y `autocapitalize` para que el teclado sea el correcto.
- `viewport-fit=cover`, márgenes con `env(safe-area-inset-*)` y `touch-action: manipulation` para quitar el retraso al tocar.
- Pruebas hechas en 320, 375 y 390 px y en horizontal (740×375).

## Movimiento

Transiciones de 200–280 ms con `cubic-bezier(.2,.7,.2,1)` y escala 0,97 al tocar. Con `prefers-reduced-motion`, todas las animaciones se desactivan.

## Imágenes

`img/<n>.webp` (completa, máx. 1200 px) · `img/md/<n>.webp` (600 px, tarjetas) · `img/sm/<n>.webp` (180 px, miniaturas). Las imágenes fuera de la primera pantalla llevan `loading="lazy"`. Para compartir, `img/og-cover.jpg` (1200×630).

## Evitar

Emojis como iconos en la interfaz (se usan SVG; en los mensajes de WhatsApp sí se permiten), textos de menos de 12 px, gris sobre gris, scroll horizontal y precios inventados.
