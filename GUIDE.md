# Portfolio — Rania Elache

Site statique (HTML, CSS et JavaScript dans un seul fichier), en français et en anglais.

## Contenu du dossier

```
rania-portfolio/
├── index.html                  ← tout le site (structure, style, animations, traductions FR/EN)
├── nous.html                   ← ♡ la page secrète (feu d'artifice + votre histoire)
├── .nojekyll                   ← indique à GitHub Pages de servir les fichiers tels quels
├── README.md                   ← ce fichier
└── assets/
    ├── cv-rania-elache.jpg     ← le CV affiché dans la fenêtre « Voir mon CV »
    ├── favicon.svg             ← l'icône de l'onglet (monogramme « RE »)
    ├── docs/                   ← les rapports et documents PDF à ajouter
    ├── img/                    ← les images des projets à ajouter
    ├── nous/                   ← ♡ vos photos à deux + la chanson (sweet.mp3)
    ├── ciel.js                 ← les étoiles pour « Notre ciel » (ne pas modifier)
    └── ciel-LICENSE.txt        ← licence des données d'étoiles (à garder)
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


## ♡ La page secrète (`nous.html`)

**Accès :** dans le menu, le petit cœur vide à côté de « Rania Elache » mène à `nous.html`.
La page demande d'abord une question secrète. Avec la bonne réponse, elle lance le feu d'artifice (un cœur, puis « Joyeux anniversaire », puis « Je t'aime »), puis affiche le compteur, la lettre, votre histoire en photos et les cartes « Pourquoi je t'aime ».

**Tout se modifie en haut du script de `nous.html`, dans le bloc `var NOUS = { ... }` :**
- `lui` : ton prénom.
- `question` : la question affichée à l'entrée (« C'est quand, la première fois que je t'ai offert des fleurs ? »).
- `reponseHash` : l'empreinte de la réponse (voir plus bas).
- `debut` : la date du début de votre histoire, au format `"2024-05-12"`, pour le compteur. Si elle est vide, le compteur est caché.
- `lettre` : la lettre, avec `a` (« Ma Rania, »), `texte` (un paragraphe par ligne) et `signature`.
- `histoire` : vos moments, **dans l'ordre chronologique**. Chaque moment a `date`, `titre`, `legende` (le texte manuscrit sous la photo), `photo` et `description`. Tu peux en mettre autant que tu veux.
- `raisons` : le texte des cartes à retourner.
- `lettres` : les lettres de la fin de la page. `principale` est la grande enveloppe du centre (son ouverture déclenche une pluie de pétales et des fleurs qui éclosent) ; `autres` sont les petites enveloppes autour. Pour chacune : `label` (texte sur l'enveloppe), `a` (première ligne, peut être vide), `texte` (un paragraphe par élément) et `signature`.
- `fin` : la phrase de la fin.
- `ciel` : le soir de votre rencontre, avec `date` (**vérifie l'année**), `heure`, `lieu`, `lat`/`lon` (Lyon par défaut ; pour Bourges : 47.0810 / 2.3988) et `fuseau` (2 en avril). Le ciel est calculé pour de vrai : vraies étoiles, constellations et Lune à sa vraie phase. La carte est interactive : au survol (ou au toucher sur téléphone), une constellation s'illumine et son nom s'affiche en français et en latin.
- `cadeau` : le texte révélé sous la carte à gratter.
- `musique` : la chanson qui se lance quand elle descend sous le feu d'artifice.

**La chanson.** Mets le fichier audio dans `assets/nous/` sous le nom `sweet.mp3`, ou change le chemin dans `musique.fichier`. Elle démarre en fondu dès qu'elle quitte le feu d'artifice, et un petit lecteur en bas à droite permet de la mettre en pause. S'il n'y a pas de fichier, le lecteur n'apparaît pas.
⚠️ Un MP3 de la chanson dans un dépôt public revient à le partager publiquement. Ça reste « toléré » pour un usage perso comme celui-ci, mais tu peux aussi garder le dépôt le temps de l'anniversaire, puis retirer le fichier.

**Les sons du feu d'artifice** sont fabriqués en direct par le navigateur : sifflement des fusées, détonation et crépitements, répartis à gauche ou à droite selon la position de la fusée. Il n'y a aucun fichier à ajouter. Le bouton « 🔊 Son », en haut à droite, les coupe. Ils s'arrêtent dès qu'elle descend dans la page, et c'est la chanson qui prend le relais.

**Les lys** poussent sur les côtés pendant qu'elle descend : la tige grandit, les feuilles sortent, puis les pétales s'ouvrent et les étamines apparaissent. S'il remonte, ils se referment.

**Ordre de la page :** feu d'artifice → prénoms et compteur → lettre (l'enveloppe s'ouvre toute seule) → notre ciel → notre histoire → pourquoi je t'aime → carte à gratter → fin.

**Photos :** mets-les dans `assets/nous/`, puis écris par exemple `photo: "assets/nous/01-rencontre.jpg"`.

**Changer la réponse secrète.** La réponse n'est jamais écrite en clair, seule son empreinte SHA-256 est stockée.
1. Ouvre `nous.html` dans le navigateur, puis la console (F12 → Console).
2. Tape `hashReponse("ta réponse")` et appuie sur Entrée.
3. Copie le texte affiché dans `reponseHash: "..."`.

Les majuscules, les accents, les espaces et la ponctuation sont ignorés. Les **dates** sont reconnues sous toutes leurs formes : « 3 décembre », « 3 decembre », « le 3 déc. », « 03/12 », « 3-12-2025 »… sont toutes acceptées.
Réponse actuelle : **3 décembre**.

**Bon à savoir :**
- La question décourage les visiteurs (et les recruteurs), mais ce n'est pas un coffre-fort. Le dépôt GitHub étant public, quelqu'un qui fouille le dépôt peut voir les fichiers, y compris les photos de `assets/nous/`. Ne mets rien de trop intime.
- La page est marquée `noindex`, donc Google ne la référence pas.
- La question est posée à chaque visite. C'est voulu : les navigateurs n'autorisent la musique qu'après un geste de la personne (taper la réponse et valider), ce qui permet à la chanson de se lancer toute seule ensuite.
- Le bouton « Revoir le feu d'artifice » en bas de la page relance l'animation.
