# Planetari 3D

Planetari interactiu fet amb three.js: del sistema solar a les galàxies, amb forats negres.

- Escenes: Sistema solar, TRAPPIST-1, estrelles properes, Via Làctia, galàxies i forats negres.
- Posicions reals dels planetes per a qualsevol data (elements de NASA/JPL), planetes nans i cometa Halley.
- Fitxes de cada cos, comparador, visita guiada, quiz i enllaços directes (`#solar/saturn?d=2030-05-17`).
- Pols de llum des del Sol amb els temps reals d'arribada.

## Executar en local
Cal servir la carpeta amb un servidor (les textures es carreguen per ruta):

    python3 -m http.server 8000

i obrir http://localhost:8000.

## Publicar amb GitHub Pages
A *Settings → Pages* tria *Deploy from a branch*, branca `main`, carpeta `/ (root)`. (Les pàgines de GitHub Pages en repositoris privats requereixen un pla de pagament.)

## Llicència
Codi sota MIT (`LICENSE`). Textures i dades: vegeu `CREDITS.md`.
