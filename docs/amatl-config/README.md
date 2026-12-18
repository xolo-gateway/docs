# Thème amatl « xolo-gateway »

Thème [amatl](https://forge.cadoles.com/Cadoles/amatl) pour produire une documentation
aux couleurs de Xolo, en PDF ou en HTML. Il reprend l'identité de la documentation
officielle ([xolo-gateway.org](https://xolo-gateway.org)) : IBM Plex Sans et Mono,
bleu Xolo, en-têtes de chapitre sur la grille de points de l'éditeur de pipelines,
code en terminal sombre, tableaux et encadrés arrondis.

Ces fichiers viennent de la branche `feat/theme-xolo-gateway` du dépôt
[amatl-config](https://forge.cadoles.com/Cadoles/amatl-config).

## Contenu

```
xolo-gateway.yml                  configuration amatl (marges, mise en page)
xolo-gateway/html-layout.gohtml   gabarit HTML et feuille de style
resources/fonts/                  IBM Plex Sans et Mono (woff2) et leur licence
resources/img/xolo-gateway-logo.svg
```

Le gabarit charge les polices et le logo par des chemins relatifs
(`../resources/...`) : garder cette arborescence telle quelle.

## Utilisation

Depuis la racine du dépôt :

```
amatl render --config docs/amatl-config/xolo-gateway.yml pdf  -o mondoc.pdf  ./mondoc.md
amatl render --config docs/amatl-config/xolo-gateway.yml html -o mondoc.html ./mondoc.md
```

Le thème reprend la structure et les directives du layout `booklet` d'amatl-config :
un document écrit pour `booklet` se rend tel quel.

Variables de l'en-tête YAML du document, avec leur valeur par défaut :

| Variable | Par défaut |
|---|---|
| `brand` | Xolo |
| `baseline` | passerelle LLM souveraine |
| `footer` | Xolo · Documentation |

L'encadré `:::callout` est bleu, avec les variantes `.cyan` (vert), `.amber` et `.purple`.

## Licence des polices

Les polices IBM Plex sont sous licence SIL Open Font License 1.1
([`resources/fonts/IBMPlex-LICENSE.txt`](./resources/fonts/IBMPlex-LICENSE.txt)).
