# Cartes FR — vocabulaire C1

Une application de révision par répétition espacée, pour le vocabulaire et les
expressions françaises de niveau C1. Elle fonctionne hors ligne et s'installe sur
l'écran d'accueil d'un iPhone.

---

## Ajouter des mots : le seul fichier à connaître

Tout le contenu se trouve dans **`deck.js`**. Une carte = une ligne :

```js
["mot","justice","débouter","rejeter la demande de celui qui saisit le tribunal","to dismiss a claim"],
```

Les cinq champs, dans l'ordre :

| # | Champ | Ce que c'est |
|---|-------|--------------|
| 1 | **type** | `mot`, `expr`, `gap` ou `image` |
| 2 | **thème** | `politique`, `economie`, `travail`, `maison`, `justice`, `medias` |
| 3 | **question** | le mot, l'expression, la phrase à trous, ou l'emoji |
| 4 | **réponse** | la définition ou le mot manquant |
| 5 | **note** | la traduction anglaise, ou une précision d'usage |

### Les quatre types

```js
["mot","economie","la conjoncture","l'état de l'économie à un moment donné","the economic climate"],
["expr","politique","retourner sa veste","changer brusquement de camp par intérêt","to switch sides"],
["gap","medias","L'information n'a jamais été ___ par une seconde source.","recoupée","recouper = vérifier par ailleurs"],
["image","maison","🪠","une ventouse","a plunger"],
```

Pour une carte `gap`, les trois tirets bas `___` marquent le trou — ils sont
obligatoires.

### Pour ajouter une carte depuis le navigateur

1. Ouvrir `deck.js` sur github.com
2. Cliquer sur le crayon ✏️ (*Edit this file*)
3. Ajouter la ligne, **sans oublier la virgule finale**
4. *Commit changes*

Le site se met à jour tout seul en une minute environ. Sur le téléphone, fermer
et rouvrir l'application pour recharger le jeu.

---

## Ajouter un mot depuis l'application

Le bouton **＋ Ajouter un mot** cherche n'importe quel mot ou expression dans le
[Wiktionnaire](https://fr.wiktionary.org). L'application affiche **tous les sens**
trouvés : choisissez celui que vous voulez apprendre, corrigez le texte si besoin,
choisissez un thème, et la carte rejoint votre jeu.

Pourquoi tous les sens, et pas le premier ? Parce que le Wiktionnaire les classe
par ordre historique, pas par utilité. Le premier sens de *vachement* y est
« d'une manière vache, méchante », marqué *rare* ; celui de *débouter*, un sens
vieilli. Le bon sens est presque toujours là, mais rarement en tête.

- Les mots que vous ajoutez passent **en premier** parmi les nouvelles cartes du jour.
- Un mot tapé sans accents propose des suggestions : *enteriner* → **entériner**.
- Pour un nom, l'article est ajouté d'après le genre : *gouttière* → **une gouttière**.
- La recherche a besoin d'internet ; les cartes enregistrées, non.

### Rendre ses cartes permanentes

Les cartes ajoutées depuis l'application sont stockées dans le navigateur du
téléphone. Pour les sauvegarder et les retrouver sur tous vos appareils :

1. **Mes cartes** → **Copier les lignes**
2. Coller ces lignes dans `deck.js` sur GitHub (avant le `];` final)
3. *Commit changes*

Elles font alors partie du jeu de base. Le bouton **Importer** fait le chemin
inverse, et ignore les cartes déjà présentes.

---

## Ajouter un thème

Deux endroits, deux lignes.

Dans **`index.html`**, repérer `const TOPICS` et ajouter une entrée :

```js
const TOPICS = {
  politique:"Politique", economie:"Économie", travail:"Travail",
  maison:"Maison", justice:"Justice", medias:"Médias & débat",
  sante:"Santé"                      // ← la nouvelle
};
```

Puis, dans `deck.js`, écrire des cartes dont le deuxième champ est `sante`.
Le bouton de filtre apparaît tout seul.

---

## Comment fonctionne la révision

L'algorithme est un SM-2 simplifié, le même principe qu'Anki.

| Réponse | Effet |
|---------|-------|
| **Encore** | la carte revient dans la minute, et son intervalle repart de zéro |
| **Difficile** | intervalle augmenté de 20 % seulement |
| **Bien** | intervalle multiplié par la facilité de la carte (≈ 2,5) |
| **Facile** | intervalle fortement allongé, et la carte devient plus « facile » |

Quinze cartes nouvelles par jour au maximum — c'est le rythme tenable sur la
durée. Pour le changer, modifier `NEW_PER_DAY` dans `index.html`.

L'**entraînement libre** tire vingt cartes au hasard sans rien modifier du
calendrier : utile pour réviser sans conséquence.

---

## Les fichiers

| Fichier | Rôle |
|---------|------|
| `index.html` | toute l'application : interface, algorithme, styles |
| `deck.js` | le contenu — c'est ici qu'on ajoute des mots |
| `sw.js` | le fonctionnement hors ligne |
| `manifest.webmanifest` | le nom et les icônes de l'application installée |
| `icon-*.png` | les icônes |

Aucune dépendance, aucune compilation, aucun serveur. Ouvrir `index.html` dans
un navigateur suffit à faire tourner l'application.

## Où sont stockées mes révisions ?

Dans le navigateur du téléphone, en local. Rien n'est envoyé nulle part, et
personne d'autre n'y a accès. En contrepartie, effacer les données de Safari
efface aussi la progression.
