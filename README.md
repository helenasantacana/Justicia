# JusticIA

Prototip web de **JusticIA**, el repositori de recursos crítics sobre intel·ligència artificial d'ONGAWA (projecte amb l'Apòstrof).

Fet a partir del disseny **V3** del Figma JUSTIC-IA (pàgina «Finals»: Home · ordenada, Repositorio · ordenada, Ficha · ordenada i V3 · Mobile).

## Què funciona

- **Home** amb el termòmetre de 4 posicions: en moure'l canvia la frase. Recorda la posició triada.
- **Repositori** (`#repositorio`, `#repositorio-2`…): les categories i els filtres de Formato, Tiempo i Mirada filtren de debò. Tornar a clicar una categoria mostra tot el repositori.
- **Fitxa de recurs** (`#recurso-1`…): engrunes, dades, «Ir al recurso» i «Más en esta categoría».
- Newsletter amb validació (encara no envia res).
- Responsive: a partir de 760 px es fa servir el disseny mòbil.

## Com veure-ho

Obre `index.html` al navegador. Les fonts (Plus Jakarta Sans i IBM Plex Mono) es carreguen de Google Fonts.

## Com editar el contingut

Tot el contingut provisional és al principi del `<script>` d'`index.html`:

- `CATS`: les 5 categories (nom curt i títol llarg).
- `RES`: els recursos (títol, autoria, formato, minuts, mirada, categoria principal, categories, data, imatge i enllaç).
- `TERMO`: les 4 frases del termòmetre.
- `REFS`: les persones referents.

Les imatges són a `img/` i ja porten el tractament groc del Figma.

## Pendent

- Textos provisionals (resums, dates, any, referents, peu, títols llargs de les categories 01, 03, 04 i 05).
- Imatges en més resolució per a les fitxes.
