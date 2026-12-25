# Reprise du projet Glisse Tour

Ce fichier résume l'état du projet pour le reprendre plus tard, seul ou avec un assistant.
Dernière mise à jour : 23 décembre 2026.

## Où on en est
- **Lot 1 terminé et sur `main`** : sauts plus faciles, riders MammyDo et Papy, nouveau rendu visuel.
- **Fluidité**, sur `main` : décors, textes et boutons mis en cache, résolution automatique, MammyDo et Papy corrigés.
- **Téléphone** (sur `main`) : bouton son, aide lisible debout, invitation à tourner l'écran, écran d'arrivée adapté.
- **Rappel des figures** (branche `feat/rappel-figures`, à valider) : salto arrière, grab et salto avant expliqués pendant les premiers sauts de chaque rider, au doigt comme au clavier (`trickHint()`).
- **Prochaine étape : lot 2** (voir plus bas), pas encore commencé.

## Reprendre le travail
1. `git clone https://github.com/Doktom/snowboard-family-game`, ou `git pull` si le dossier existe déjà.
2. Ouvrir `index.html` dans un navigateur : rien à installer, rien à compiler.
3. Modifier `index.html`, recharger la page, tester.

Façon de travailler : discuter des idées, préparer une version de test, puis passer sur `main` après validation.

## Organisation de `index.html`
Tout le jeu est dans ce fichier, dessiné sur un canvas, sans image ni bibliothèque.

| Élément | Rôle |
|---|---|
| `LV` | Les 3 pistes : pentes, obstacles, couleurs, médailles |
| `DIFF` | Les 3 difficultés |
| `CH` | Les 6 riders : apparence et caractéristiques |
| `EVT` | Les événements surprise (parapente, isard, sanglier…) |
| `build()` | Construit la piste : tremplins, crevasses, rails, objets |
| `tryJump()`, `land()`, `crash()` | Saut, atterrissage, chute |
| `act()` | Clavier dans les menus et en jeu |
| `update()` | Physique et règles |
| `background()`, `drawGround()`, `weather()` | Décors, sol, neige et poussières |
| `drawBody()` | Dessin des riders |
| `drawMenu()`, `drawChar()`, `draw()` | Menu, choix du rider, jeu et écran d'arrivée |

## Fluidité
- `spr()` garde en mémoire une image déjà dessinée (texte, bouton, nuage, objet fixe) : tout ce qui change son aspect doit figurer dans sa clé.
- `hill()` prépare chaque relief sur 1,4 écran, puis le recopie.
- `txt(..., slot)` : pour un texte qui change sans arrêt (chrono, vitesse).
- `adapt()` baisse la résolution (`QL`) si le jeu passe sous 45 images/s.

## Réglages utiles
- `GAME_SPEED` (0.8, en bas du fichier) : vitesse globale.
- `COURSE_LEN` (2.2) : longueur des courses.
- `RS` (1.3) : taille d'affichage des riders.
- Dans `DIFF` :
  - `win:[verte, verte+jaune]` : zones de saut, en pixels avant le bord du tremplin (110 au maximum).
  - `late` : délai pendant lequel un saut en retard compte encore.
  - `tol` : tolérance d'angle à l'atterrissage. `pen` : secondes perdues par chute.
  - `kid` : mode enfant, sans chute, avec l'aide « SAUTE ! ».
- Dans `CH` : `spin` rotation, `jump` saut, `drag` freinage (plus haut = plus lent), `tol` stabilité, `mag` distance d'attraction des bonus (MammyDo), `st` barres affichées.

Ajouter un rider : l'ajouter **à la fin** de `CH`, car le choix du joueur est enregistré par numéro. L'écran de choix est prévu pour 6 riders.

La progression est enregistrée dans le navigateur (`localStorage`, clé `glisse_tour`) : elle ne suit pas d'un appareil à l'autre.

## Points à vérifier
- Fluidité sur un vrai téléphone et une vraie tablette (testé seulement en simulation).
- Apparence de MammyDo : inventée (chignon gris, lunettes, bandeau), à ajuster.

## Idées pour la suite
**Lot 2**
- Cagnotte d'objets ramassés pour débloquer planches, bonnets et tenues.
- Musique par piste, sons plus doux.

**Lot 3**
- Course contre son fantôme ou contre le record d'un autre rider.
- Nouvelles pistes (nuit, forêt).
- Petit tutoriel jouable de 30 secondes.
