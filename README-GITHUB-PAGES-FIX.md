# RETS Chromebook — GitHub Pages

Este paquete contiene los archivos del proyecto listos para publicarse en la raíz de la rama `main` del repositorio `ariel56LoL/rets-chromebook`.

## Correcciones aplicadas
- Rutas de CSS, JavaScript, favicon, manifiesto y Service Worker relativas al proyecto.
- `start_url`, `scope`, `id` e iconos del manifiesto PWA configurados para funcionar bajo `/rets-chromebook/`.
- Service Worker limitado a la carpeta del proyecto para no interferir con otros sitios del mismo dominio.
- Se conservan los archivos originales de `assets/`, `icons/` y `__grok/`.

## Publicación
1. Haz una copia de seguridad de los archivos actuales del repositorio.
2. Sube el CONTENIDO de este ZIP a la raíz del repositorio `rets-chromebook` (no subas la carpeta contenedora del ZIP).
3. Confirma que `index.html` quede directamente en la raíz, al mismo nivel que `assets/`, `icons/` y `sw.js`.
4. En GitHub, revisa Settings → Pages y confirma que publica desde `main` y `/ (root)`.
5. Espera el despliegue y abre `https://ariel56lol.github.io/rets-chromebook/`.

Si ya habías abierto una versión anterior, prueba una recarga forzada (Ctrl+Shift+R) o borra los datos del sitio para retirar el Service Worker/caché anterior.
