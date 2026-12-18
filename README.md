# Taza Mágica Navideña

Sitio de **Taza Mágica Navideña**: tazas con fotos y un código QR que abre un video sorpresa.

Dirección del sitio: https://hector18-rgb.github.io/taza-magica/

## Qué hay en cada carpeta

| Carpeta / archivo | Qué es |
|---|---|
| `index.html` | Página de inicio (landing navideña con la taza 3D, el video de ejemplo, paquetes y WhatsApp) |
| `taza.jpg` | Imagen de la taza (se ve mientras carga la 3D y al compartir el enlace) |
| `ejemplo/` | Página que abre el QR: video sorpresa de ejemplo (familia Ramírez) |
| `3d/` | Taza en 3D a pantalla completa (girar, ver fotos, ver QR) |

## Agregar un cliente nuevo

1. Copia la carpeta `ejemplo/` y ponle el nombre del cliente, por ejemplo `familia-garcia/`.
2. Reemplaza `video.mp4` y `poster.jpg` por los del cliente (máximo 25 MB por archivo al subir desde la web).
3. En `index.html` de esa carpeta cambia el texto "Familia Ramírez · Navidad 2026".
4. Su QR debe apuntar a `https://hector18-rgb.github.io/taza-magica/familia-garcia/`.

## WhatsApp

El número (55 3681 8690) está en `index.html` y en `ejemplo/index.html`. Búscalo como `525536818690` si quieres cambiarlo.
