# Configurar el enjambre

<!-- languages:start -->
[[English|Swarm-setup]] · [[Deutsch|Swarm-setup-de]] · **Español** · [[Français|Swarm-setup-fr]] · [[Bahasa Indonesia|Swarm-setup-id]] · [[Italiano|Swarm-setup-it]] · [[Nederlands|Swarm-setup-nl]] · [[Polski|Swarm-setup-pl]] · [[Português|Swarm-setup-pt]] · [[Kaszëbsczi|Swarm-setup-csb]] · [[العربية|Swarm-setup-ar]] · [[اردو|Swarm-setup-ur]] · [[हिन्दी|Swarm-setup-hi]] · [[日本語|Swarm-setup-ja]] · [[한국어|Swarm-setup-ko]] · [[简体中文|Swarm-setup-zh-CN]] · [[繁體中文|Swarm-setup-zh-TW]]
<!-- languages:end -->

Varios equipos renderizan juntos una imagen, una animación o un lote a
través de una carpeta compartida. El programa no abre ninguna conexión de
red: la carpeta se encarga de compartir. Visión de conjunto en el README:
[Renderizar en varios equipos](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.es.md#rendering-on-several-computers-the-swarm).

## Paso a paso

1. **Cree una carpeta en la que todos los equipos puedan escribir**: un
   recurso compartido en un NAS, un recurso compartido de Windows, Samba o NFS.
2. **En Linux, móntela como carpeta**, por ejemplo
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`.
   Un recurso compartido abierto solo en el gestor de archivos (`smb://…`) no es
   una carpeta que el programa pueda usar.
3. **Instale la misma versión de mb3d-rs en todos los equipos.** Un equipo con
   otra versión aparece en la lista pero no participa.
4. **En cada equipo:** pestaña Herramientas ▸ **Enjambre**, elija la carpeta
   compartida (su ruta puede ser distinta en cada equipo), dé un nombre al
   equipo y marque **Compartir este equipo**.
5. **Renderice como siempre** en cualquiera de ellos: Calcular 3D, Render
   grande, Monte Carlo, el Creador de animaciones o un lote. La línea de estado
   muestra el reparto, por ejemplo *Compartiendo con kitchen-pc: los renders se reparten entre los 2 equipos*.

## En la línea de comandos

`mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc` en cada equipo que ayude,
después `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm` (o
`animate`, `batch`, `montecarlo` con `--swarm`). `mb3d swarm list FOLDER`
muestra quién participa y cuánto han avanzado las tareas.

## Si no funciona

- **Los demás equipos se quedan ociosos:** el equipo que sirve la carpeta con
  Samba y la usa él mismo hace que los demás conserven un listado antiguo. En
  `/etc/samba/smb.conf` ponga `smb3 directory leases = no` en `[global]` y
  `oplocks = no`, `level2 oplocks = no` en el recurso compartido, reinicie Samba
  (`sudo systemctl restart smb`) y vuelva a montar el recurso compartido en los demás.
- **Un equipo aparece en la lista pero no toma nada:** compruebe que ejecuta la
  misma versión.
- **Lento:** las teselas viajan como búferes de imagen completos (cientos de MB
  para imágenes muy grandes); un recurso compartido rápido ayuda.
