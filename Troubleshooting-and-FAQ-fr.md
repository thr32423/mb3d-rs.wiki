# Dépannage et FAQ

<!-- languages:start -->
[[English|Troubleshooting-and-FAQ]] · [[Deutsch|Troubleshooting-and-FAQ-de]] · [[Español|Troubleshooting-and-FAQ-es]] · **Français** · [[Bahasa Indonesia|Troubleshooting-and-FAQ-id]] · [[Italiano|Troubleshooting-and-FAQ-it]] · [[Nederlands|Troubleshooting-and-FAQ-nl]] · [[Polski|Troubleshooting-and-FAQ-pl]] · [[Português|Troubleshooting-and-FAQ-pt]] · [[Kaszëbsczi|Troubleshooting-and-FAQ-csb]] · [[العربية|Troubleshooting-and-FAQ-ar]] · [[اردو|Troubleshooting-and-FAQ-ur]] · [[हिन्दी|Troubleshooting-and-FAQ-hi]] · [[日本語|Troubleshooting-and-FAQ-ja]] · [[한국어|Troubleshooting-and-FAQ-ko]] · [[简体中文|Troubleshooting-and-FAQ-zh-CN]] · [[繁體中文|Troubleshooting-and-FAQ-zh-TW]]
<!-- languages:end -->

## Le premier rendu avec de nouvelles formules est lent

Les shaders de la carte graphique pour ces formules sont compilés lors du
premier rendu ; la ligne indique *compilation des shaders* avec le temps
restant, et le processeur calcule pendant ce temps. Les rendus suivants avec
les mêmes formules démarrent aussitôt (le pilote garde les shaders compilés).

## Windows affiche « Windows a protégé votre ordinateur »

Cliquez sur *Informations complémentaires* ▸ *Exécuter quand même*. Le
programme n'est pas signé avec un certificat payant ; la façon de le vérifier
vous-même se trouve dans le README :
[Peut-on l'exécuter sans risque ?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.fr.md#is-it-safe-to-run-check-it-yourself).

## macOS dit que le programme est endommagé ou ne peut pas être ouvert

Lancez une fois `xattr -dr com.apple.quarantine .` dans le dossier
décompressé (voir [[Installation|Installing-fr]]).

## L'image est légèrement différente de celle de Mandelbulb3D

Mêmes structures, mais pas identiques au bit près : MB3D calculait en
précision de 80 bits, ce programme en 64 bits, et la carte graphique en simple
précision (les zooms profonds passent d'eux-mêmes en double précision).
Monte-Carlo et MutaGen utilisent leurs propres nombres aléatoires.

## « Not calculated: … memory »

L'image ne tient pas dans la mémoire libre. **Grand rendu** (onglet Outils)
la calcule en tuiles enregistrées une à une, sans garder l'image entière,
aussi sur plusieurs ordinateurs.

## Modifier l'éclairage est lent / les réflexions disparaissent

Depuis la 0.2.64, les modifications de l'éclairage s'affichent aussitôt et
les réflexions reviennent d'elles-mêmes après un instant ; voir
[[Méthode de travail pour l'éclairage|Lighting-workflow-fr]].

## Les ordinateurs de l'essaim restent inactifs

Voir [[Mise en place de l'essaim|Swarm-setup-fr]] ▸ *Si ça ne fonctionne pas*.

## Où sont mes rendus inachevés, mes réglages, mes formules ?

Voir [[Installation|Installing-fr]] ▸ *Où se trouvent vos fichiers*.

## Autre chose

Cherchez dans les [issues](https://github.com/thr32423/mb3d-rs/issues) ou
ouvrez-en une nouvelle, avec votre système, la version de mb3d-rs (titre de
la fenêtre) et le fichier de paramètres si vous pouvez le partager.
