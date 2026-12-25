# Dead Code Market

Projet de fin de module HTML / CSS / Bootstrap, réalisé à TEK-UP.

Dead Code Market est une boutique fictive qui vend des objets inspirés des bugs, des crashs et des logiciels qui n'existent plus. Le slogan du site c'est : *We sell the beautiful corpses of software*.

J'ai choisi ce thème parce que c'est un humour que les développeurs comprennent tout de suite (le fameux "Segmentation Fault", la page 404, Internet Explorer...). Et le style sombre avec du vert fluo, comme un terminal, se prêtait bien à un site statique.

## Les pages

- **index.html** : la page d'accueil, avec le titre qui "glitch", un carousel et une petite présentation de la boutique
- **collection.html** : les produits (hoodie, stickers, poster, carnet, pins, bougie) avec leurs photos, et un fond d'écran à télécharger
- **obituaries.html** : les "nécrologies" de logiciels disparus (Windows Vista, Flash, Google+, Internet Explorer, MSN, Clippy)
- **contact.html** : un formulaire de contact et mes infos

## Technologies utilisées

- HTML5
- CSS3
- Bootstrap 5.3 (avec le CDN)
- Git et GitHub

Je n'ai pas écrit de JavaScript. Le seul JS du site est celui de Bootstrap (pour le carousel, le modal et le menu sur mobile).

## Les composants Bootstrap utilisés

| Composant | Où |
|---|---|
| Boutons | Un peu partout |
| Carousel | Page d'accueil |
| Card | Produits, obituaries, contact |
| Alert | Accueil, obituaries, contact |
| Modal | Page collection, quand on clique sur "Add to cart" |

Comme le jumbotron n'existe plus dans Bootstrap 5, j'ai fait mon propre bloc `.hero` en CSS.

## Ce que j'ai fait moi-même en CSS

- Le thème sombre (fond noir, texte gris clair, vert fluo)
- L'effet glitch du titre avec `@keyframes` et `text-shadow`
- Le curseur qui clignote après le slogan
- Le centrage du texte du carousel avec flexbox
- Les photos de fond avec un voile noir (`linear-gradient`) pour que le texte reste lisible
- Mes classes personnalisées (`.hero`, `.title`, `.btn-green`, `.price`...)

## Structure du projet

```
deadcodemarket/
├── index.html
├── collection.html
├── obituaries.html
├── contact.html
├── style.css
└── images/
```

Le dossier `images` contient les photos des produits.

## Pour voir le site

1. Télécharger ou cloner le projet
2. Ouvrir `index.html` dans le navigateur

Il faut une connexion internet, parce que Bootstrap est chargé depuis un CDN.

```bash
git clone https://github.com/farahbenhamida/deadcodemarket.git
```

## Ce que je pourrais améliorer

- Faire une page 404 personnalisée
- Faire un vrai formulaire qui envoie un mail (là il utilise juste `mailto`)
- Ajouter une page "Manifesto" plus longue

## Auteur

Farah Ben Hamida, étudiante en ingénierie informatique à TEK-UP.