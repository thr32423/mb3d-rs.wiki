# Méthode de travail pour l'éclairage

<!-- languages:start -->
[[English|Lighting-workflow]] · [[Deutsch|Lighting-workflow-de]] · [[Español|Lighting-workflow-es]] · **Français** · [[Bahasa Indonesia|Lighting-workflow-id]] · [[Italiano|Lighting-workflow-it]] · [[Nederlands|Lighting-workflow-nl]] · [[Polski|Lighting-workflow-pl]] · [[Português|Lighting-workflow-pt]] · [[Kaszëbsczi|Lighting-workflow-csb]] · [[العربية|Lighting-workflow-ar]] · [[اردو|Lighting-workflow-ur]] · [[हिन्दी|Lighting-workflow-hi]] · [[日本語|Lighting-workflow-ja]] · [[한국어|Lighting-workflow-ko]] · [[简体中文|Lighting-workflow-zh-CN]] · [[繁體中文|Lighting-workflow-zh-TW]]
<!-- languages:end -->

Une bonne façon de travailler : rendre l'image simplement, puis essayer
l'éclairage, et ajouter les parties lentes à la fin.

## 1. Rendre

Réglez la vue et les formules, puis **Calculer 3D**. Si les ombres franches,
l'occlusion ambiante ou les réflexions sont activées, elles sont calculées
après le rendu principal ; la ligne à côté de la barre indique l'étape et le
temps restant pour l'image entière.

## 2. Essayer la lumière

Ouvrez **Éclairage** et modifiez ce que vous voulez ; chaque modification
s'affiche aussitôt :

- **Couleur, intensité, spéculaire, diffus :** l'image est redessinée tout de
  suite avec les ombres franches telles qu'elles ont été calculées.
- **Déplacer une lumière** (Angle X lumière / Angle Y lumière, ou une lumière
  positionnelle) : l'image change aussitôt ; les ombres de cette lumière
  restent pour l'instant là où elles étaient.
- **Les réflexions et la profondeur de champ** sont laissées de côté pendant
  que vous faites des modifications.

Quand vous laissez l'éclairage tranquille pendant une seconde et demie, le
programme ajoute de nouveau les réflexions et la profondeur de champ, et
recalcule les ombres d'une lumière que vous avez déplacée. La ligne indique
ce qui va suivre (*reflections next*, *shadows next*) et ce qui est en cours
(*adding reflections*, *redoing shadows*). Une nouvelle modification
l'interrompt, si bien que les curseurs répondent toujours.

## 3. Post-traitement

La fenêtre **Post-traitement** calcule explicitement les ombres franches
(choisissez les lumières avec *HS*), l'occlusion ambiante, les réflexions et
la profondeur de champ, aussi pour une sélection seulement.

## 4. Enregistrer

Enregistrez une fois que la ligne à côté de la barre est de nouveau vide :
les réflexions et les ombres sont alors dans l'image. *Enreg. image*
enregistre l'image ; *Save m3i* conserve le résultat complet, pour que vous
puissiez modifier l'éclairage plus tard.

## Rendus arrêtés

Un rendu que vous arrêtez (après ses 10 premières secondes) est conservé.
Vous pouvez modifier l'éclairage entre-temps : le prochain **Calculer 3D**
de la même image demande s'il faut le continuer, et il reprend là où il en
était. Voir
[rendus inachevés](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.fr.md#good-to-know-1) dans le README.
