# ¡Que no caiga!

Torre de bloques para 1 o 2 jugadores. El juego se ve en el ordenador y cada móvil hace de mando.

## Publicarlo en GitHub Pages
1. Crea un repositorio **público** (por ejemplo `que-no-caiga`).
2. *Add file → Upload files*: sube **todos los archivos de esta carpeta** (sueltos, sin meterlos en otra carpeta) y pulsa *Commit changes*.
3. *Settings → Pages → Build and deployment*: Source **Deploy from a branch**, Branch **main**, carpeta **/(root)**, *Save*.
4. En un par de minutos estará en `https://TU-USUARIO.github.io/que-no-caiga/`

## Jugar
1. Abre esa dirección en el ordenador y elige 1 o 2 jugadores.
2. Escanea cada QR con la cámara de un móvil.
3. En el móvil: **Activar movimiento**, apunta a la pantalla y **Centrar puntero**.
4. Apunta a un bloque, mantén **AGARRAR** y mueve el móvil para sacarlo.

## A tener en cuenta
- Hace falta internet: las librerías se cargan de CDN y el emparejamiento usa el servidor público gratuito de PeerJS.
- Si un móvil no conecta, usa la misma wifi que el ordenador (algunas redes de empresa o de datos lo bloquean).

## Créditos
- Fotografía 360º: *Relax Inn Seaview Suite*, Poly Haven (CC0).
- Texturas de madera: ejemplos de [three.js](https://github.com/mrdoob/three.js) (repositorio con licencia MIT, Copyright © three.js authors). El origen de estas imágenes no está detallado.
- three.js, cannon.js, PeerJS y qrcode-generator (licencia MIT).
