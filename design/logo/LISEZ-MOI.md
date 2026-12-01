# Le logo d'Ely Facade

Dessiné par Claudiu Popadiuc pour l'entreprise, en même temps que le site.

## Comment il est fait

- **La maison** : un toit à deux pentes et des murs droits, remplis de briques posées en quinconce, comme sur une vraie façade. Les briques sont des rectangles noirs, séparés par des joints vides.
- **La brique rouge** : une seule brique est rouge, au milieu de la façade. C'est la signature de la marque : le site la reprend en petites touches (point final des titres, soulignements, repères sur la carte).
- **Le nom** : « ELY FACADE » en capitales épaisses, « ELY » en noir et « FACADE » en rouge, sans cédille.
- **Les couleurs** : noir `#141414`, rouge brique `#C8202B`, blanc `#FFFFFF`. Le rouge reste une touche, jamais un grand aplat.

## Les fichiers

| Fichier | Usage |
|---|---|
| `logo.svg` | Le logo horizontal, la maison et le nom : source de tous les autres fichiers |
| `icone.svg` | La maison seule, pour l'icône du site, les réseaux et les petits formats |
| `impression/` | Pour l'imprimeur ou la broderie : logo et icône en couleur, sur fond sombre, en noir et en blanc, en SVG, PDF vectoriel et PNG |

Pour refaire les fichiers d'impression après une retouche du logo : `node scripts/exporter-logo-impression.mjs` (Google Chrome requis pour les PDF). En une seule couleur, la brique rouge devient un vide pour rester lisible.
