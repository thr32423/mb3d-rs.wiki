# Mise en place de l'essaim

<!-- languages:start -->
[[English|Swarm-setup]] · [[Deutsch|Swarm-setup-de]] · [[Español|Swarm-setup-es]] · **Français** · [[Bahasa Indonesia|Swarm-setup-id]] · [[Italiano|Swarm-setup-it]] · [[Nederlands|Swarm-setup-nl]] · [[Polski|Swarm-setup-pl]] · [[Português|Swarm-setup-pt]] · [[Kaszëbsczi|Swarm-setup-csb]] · [[العربية|Swarm-setup-ar]] · [[اردو|Swarm-setup-ur]] · [[हिन्दी|Swarm-setup-hi]] · [[日本語|Swarm-setup-ja]] · [[한국어|Swarm-setup-ko]] · [[简体中文|Swarm-setup-zh-CN]] · [[繁體中文|Swarm-setup-zh-TW]]
<!-- languages:end -->

Plusieurs ordinateurs calculent ensemble une image, une animation ou un lot
via un dossier partagé. Le programme n'ouvre aucune connexion réseau : c'est
le dossier qui assure le partage. Vue d'ensemble dans le README :
[Rendu sur plusieurs ordinateurs](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.fr.md#rendering-on-several-computers-the-swarm).

## Pas à pas

1. **Créez un dossier dans lequel chaque ordinateur peut écrire** : un
   partage sur un NAS, un partage Windows, Samba ou NFS.
2. **Sous Linux, montez-le comme un dossier**, par exemple
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`.
   Un partage seulement ouvert dans le gestionnaire de fichiers (`smb://…`)
   n'est pas un dossier que le programme peut utiliser.
3. **Installez la même version de mb3d-rs sur chaque ordinateur.** Un
   ordinateur avec une autre version est listé mais ne participe pas.
4. **Sur chaque ordinateur :** onglet Outils ▸ **Essaim**, choisissez le
   dossier partagé (son chemin peut différer d'un ordinateur à l'autre),
   donnez un nom à l'ordinateur et cochez **Partager cet ordinateur**.
5. **Lancez le rendu comme d'habitude** sur n'importe lequel d'entre eux :
   Calculer 3D, Grand rendu, Monte-Carlo, le Créateur d'animation ou un lot.
   La ligne d'état indique le partage, par exemple *Partage avec kitchen-pc :
   les rendus sont répartis entre les 2 ordinateurs*.

## En ligne de commande

`mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc` sur chaque
ordinateur qui aide, puis `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm`
(ou `animate`, `batch`, `montecarlo` avec `--swarm`). `mb3d swarm list FOLDER`
montre qui en fait partie et où en sont les tâches.

## Si ça ne fonctionne pas

- **Les autres ordinateurs restent inactifs :** l'ordinateur qui sert le
  dossier avec Samba et l'utilise lui-même laisse les autres garder une
  ancienne liste de son contenu. Dans `/etc/samba/smb.conf`, mettez
  `smb3 directory leases = no` dans `[global]` et `oplocks = no`,
  `level2 oplocks = no` dans le partage, redémarrez Samba
  (`sudo systemctl restart smb`) et remontez le partage sur les autres.
- **Un ordinateur est listé mais ne prend rien :** vérifiez qu'il utilise la
  même version.
- **Lent :** les tuiles voyagent sous forme de tampons d'image complets (des
  centaines de Mo pour les très grandes images) ; un partage rapide aide.
