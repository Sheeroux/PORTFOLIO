# Portfolio — Rania Elache

Site statique (HTML, CSS et JavaScript dans un seul fichier), en français et en anglais.

## Contenu du dossier

```
rania-portfolio/
├── index.html                  ← tout le site (structure, style, animations, traductions FR/EN)
├── tierlist-bien-etre/         ← tier list participative (projet Nature et bien-être)
├── .nojekyll                   ← indique à GitHub Pages de servir les fichiers tels quels
├── README.md                   ← ce fichier
└── assets/
    ├── cv-rania-elache.jpg     ← le CV affiché dans la fenêtre « Voir mon CV »
    ├── favicon.svg             ← l'icône de l'onglet (monogramme « RE »)
    ├── docs/                   ← les rapports et documents PDF à ajouter
    └── img/                    ← les images des projets à ajouter
```

Les polices (Cormorant Garamond et Jost) se chargent depuis Google Fonts : rien à installer.

## Voir le site sur son ordinateur

Double-clique sur `index.html` : il s'ouvre dans le navigateur.

## Mettre le site en ligne avec GitHub Pages

1. Crée un compte sur https://github.com (ou connecte-toi).
2. Clique sur **New repository**, nomme-le `rania-portfolio`, coche **Public**, puis **Create repository**.
3. Sur la page du dépôt, clique sur **uploading an existing file**.
4. Glisse **le contenu** du dossier `rania-portfolio` (le fichier `index.html`, le dossier `assets`, `README.md` et `.nojekyll`), puis clique sur **Commit changes**.
   - `index.html` doit être à la racine du dépôt, pas dans un sous-dossier.
   - `.nojekyll` est un fichier caché : s'il n'apparaît pas, ce n'est pas grave, le site marche sans.
5. Va dans **Settings → Pages**. Sous **Build and deployment**, choisis **Deploy from a branch**, puis la branche **main** et le dossier **/ (root)**, et clique sur **Save**.
6. Attends 1 à 2 minutes et recharge la page : l'adresse du site s'affiche en haut,
   sous la forme `https://PSEUDO.github.io/rania-portfolio/`.

Astuce : si le dépôt s'appelle exactement `PSEUDO.github.io`, l'adresse sera simplement `https://PSEUDO.github.io/`.

## Ajouter un rapport, un mémoire ou des images (« Voir le détail »)

Chaque stage, le mémoire et chaque projet ont un bouton **Voir le détail**. Il ouvre un panneau avec le contexte, les missions, les méthodes, une galerie et des documents.
Tout ce contenu se trouve dans `index.html`, dans le bloc `var DETAILS = { ... }` (en bas du fichier, après la ligne « DÉTAILS DES STAGES ET PROJETS »).

**Ajouter un PDF** (par exemple le rapport de stage ECLA) :
1. Copie le fichier dans `assets/docs/`, par exemple `assets/docs/rapport-stage-ecla.pdf`. Évite les espaces et les accents dans le nom.
2. Dans `index.html`, trouve le bloc `"stage-ecla"` et remplace
   `docs: [ { fr: "Rapport de stage", en: "Internship report", file: "" } ]`
   par
   `docs: [ { fr: "Rapport de stage", en: "Internship report", file: "assets/docs/rapport-stage-ecla.pdf" } ]`
3. Les boutons **Lire** et **Télécharger** apparaissent. Tant que `file` est vide, le site affiche « Disponible sur demande ».

On peut mettre plusieurs documents, séparés par une virgule :
`docs: [ { fr: "Rapport", en: "Report", file: "assets/docs/rapport.pdf" }, { fr: "Annexes", en: "Appendices", file: "assets/docs/annexes.pdf" } ]`

**Ajouter des images** : copie-les dans `assets/img/`, puis remplis par exemple
`images: [ { src: "assets/img/duchere-1.jpg", fr: "Vue du quartier", en: "View of the district" } ]`

**Ajouter un lien** (Wikimedia, article, carte en ligne…) :
`links: [ { fr: "Voir sur Wikimedia Commons", en: "View on Wikimedia Commons", url: "https://..." } ]`

**Compléter les textes** : `context` (paragraphes), `missions` (liste) et `tools` (étiquettes) existent en `fr` et en `en`.

Les noms des blocs : `stage-ecla`, `stage-segapal`, `stage-gadagne`, `memoire`, `atelier-meyzieu`, `zi-meyzieu`, `la-duchere`, `lyon-confluence`, `part-dieu`, `jean-mace`, `logement-etudiant`.

Bonus : chaque panneau a son propre lien, par exemple `https://PSEUDO.github.io/rania-portfolio/#detail-memoire`, pour envoyer directement le mémoire à quelqu'un.

## Modifier le site

Tout se trouve dans `index.html` :

- **Textes en français** : directement dans le HTML.
- **Textes en anglais** : dans le bloc `var EN = { ... }` du script, en bas du fichier. Chaque clé, par exemple `"about.p1"`, correspond à l'attribut `data-i18n="about.p1"` d'un élément du HTML.
- **Couleurs** : variables en haut du `<style>` (`--terra`, `--rose`, `--sage`…).
- **Nouveau CV** : remplace `assets/cv-rania-elache.jpg` par une image qui porte le même nom.

Après une modification sur GitHub (en éditant le fichier ou en le renvoyant), le site se met à jour tout seul en 1 à 2 minutes.


