# Configurare lo sciame

<!-- languages:start -->
[[English|Swarm-setup]] · [[Deutsch|Swarm-setup-de]] · [[Español|Swarm-setup-es]] · [[Français|Swarm-setup-fr]] · [[Bahasa Indonesia|Swarm-setup-id]] · **Italiano** · [[Nederlands|Swarm-setup-nl]] · [[Polski|Swarm-setup-pl]] · [[Português|Swarm-setup-pt]] · [[Kaszëbsczi|Swarm-setup-csb]] · [[العربية|Swarm-setup-ar]] · [[اردو|Swarm-setup-ur]] · [[हिन्दी|Swarm-setup-hi]] · [[日本語|Swarm-setup-ja]] · [[한국어|Swarm-setup-ko]] · [[简体中文|Swarm-setup-zh-CN]] · [[繁體中文|Swarm-setup-zh-TW]]
<!-- languages:end -->

Più computer renderizzano insieme un'immagine, un'animazione o un batch
tramite una cartella condivisa. Il programma non apre alcuna connessione di
rete: la condivisione la fa la cartella. Panoramica nel README:
[Rendering su più computer](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.it.md#rendering-on-several-computers-the-swarm).

## Passo per passo

1. **Crea una cartella in cui ogni computer può scrivere**: una condivisione
   su un NAS, una condivisione Windows, Samba o NFS.
2. **Su Linux, montala come cartella**, per esempio
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`.
   Una condivisione aperta solo nel file manager (`smb://…`) non è una
   cartella che il programma possa usare.
3. **Installa la stessa versione di mb3d-rs su ogni computer.** Un computer
   con un'altra versione compare nell'elenco ma non partecipa.
4. **Su ogni computer:** scheda Strumenti ▸ **Sciame**, scegli la cartella
   condivisa (il suo percorso può essere diverso su ogni computer), dai un
   nome al computer e attiva **Condividi questo computer**.
5. **Renderizza come al solito** su uno qualsiasi di essi: Calcola 3D, Render
   grande, Monte Carlo, Creazione animazioni o un batch. La riga di stato
   mostra la condivisione, per esempio *Condiviso con kitchen-pc: i render
   sono suddivisi tra i 2 computer*.

## Dalla riga di comando

`mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc` su ogni computer
che aiuta, poi `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm`
(oppure `animate`, `batch`, `montecarlo` con `--swarm`). `mb3d swarm list FOLDER`
mostra chi partecipa e a che punto sono i lavori.

## Se non funziona

- **Gli altri computer restano inattivi:** il computer che serve la cartella
  con Samba e la usa esso stesso fa sì che gli altri ne tengano un elenco
  vecchio. In `/etc/samba/smb.conf` imposta `smb3 directory leases = no` in
  `[global]` e `oplocks = no`, `level2 oplocks = no` nella condivisione,
  riavvia Samba (`sudo systemctl restart smb`) e rimonta la condivisione
  sugli altri.
- **Un computer compare nell'elenco ma non prende nulla:** controlla che
  esegua la stessa versione.
- **Lento:** i riquadri viaggiano come buffer d'immagine completi (centinaia
  di MB per immagini molto grandi); una condivisione veloce aiuta.
