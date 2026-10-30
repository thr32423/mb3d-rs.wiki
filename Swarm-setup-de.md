# Schwarm einrichten

<!-- languages:start -->
[[English|Swarm-setup]] · **Deutsch** · [[Español|Swarm-setup-es]] · [[Français|Swarm-setup-fr]] · [[Bahasa Indonesia|Swarm-setup-id]] · [[Italiano|Swarm-setup-it]] · [[Nederlands|Swarm-setup-nl]] · [[Polski|Swarm-setup-pl]] · [[Português|Swarm-setup-pt]] · [[Kaszëbsczi|Swarm-setup-csb]] · [[العربية|Swarm-setup-ar]] · [[اردو|Swarm-setup-ur]] · [[हिन्दी|Swarm-setup-hi]] · [[日本語|Swarm-setup-ja]] · [[한국어|Swarm-setup-ko]] · [[简体中文|Swarm-setup-zh-CN]] · [[繁體中文|Swarm-setup-zh-TW]]
<!-- languages:end -->

Mehrere Computer rendern ein Bild, eine Animation oder einen Stapel gemeinsam
über einen gemeinsamen Ordner. Das Programm öffnet keine Netzwerkverbindung:
das Teilen erledigt der Ordner. Übersicht im README:
[Rendern auf mehreren Computern](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.de.md#rendering-on-several-computers-the-swarm).

## Schritt für Schritt

1. **Legen Sie einen Ordner an, in den jeder Computer schreiben kann**: eine
   Freigabe auf einem NAS, eine Windows-Freigabe, Samba oder NFS.
2. **Unter Linux binden Sie ihn als Ordner ein**, zum Beispiel
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`.
   Eine Freigabe, die nur im Dateimanager geöffnet ist (`smb://…`), ist kein
   Ordner, den das Programm nutzen kann.
3. **Installieren Sie auf jedem Computer dieselbe Version von mb3d-rs.** Ein
   Computer mit einer anderen Version wird aufgelistet, macht aber nicht mit.
4. **Auf jedem Computer:** Registerkarte Tools ▸ **Schwarm**, wählen Sie den
   gemeinsamen Ordner (sein Pfad darf sich je Computer unterscheiden), geben
   Sie dem Computer einen Namen und setzen Sie das Häkchen bei
   **Diesen Computer teilen**.
5. **Rendern Sie wie gewohnt** auf einem beliebigen davon: 3D berechnen, großes
   Rendering, Monte Carlo, der Animationseditor oder ein Stapel. Die Statuszeile
   zeigt das Teilen, zum Beispiel *Geteilt mit kitchen-pc: Renderings werden auf die 2 Computer aufgeteilt*.

## Auf der Kommandozeile

`mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc` auf jedem Helfer,
dann `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm` (oder
`animate`, `batch`, `montecarlo` mit `--swarm`). `mb3d swarm list FOLDER`
zeigt, wer dabei ist und wie weit die Aufträge sind.

## Wenn es nicht funktioniert

- **Andere Computer bleiben untätig:** der Computer, der den Ordner per Samba
  bereitstellt und ihn selbst nutzt, lässt die anderen eine alte Auflistung
  behalten. Setzen Sie in `/etc/samba/smb.conf` `smb3 directory leases = no` in
  `[global]` sowie `oplocks = no`, `level2 oplocks = no` in der Freigabe,
  starten Sie Samba neu (`sudo systemctl restart smb`) und binden Sie die
  Freigabe auf den anderen neu ein.
- **Ein Computer wird aufgelistet, nimmt aber nichts:** prüfen Sie, ob er
  dieselbe Version ausführt.
- **Langsam:** Kacheln werden als vollständige Bildpuffer übertragen (bei sehr
  großen Bildern Hunderte MB); eine schnelle Freigabe hilft.
