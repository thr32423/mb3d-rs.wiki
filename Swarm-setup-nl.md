# Zwerm instellen

<!-- languages:start -->
[[English|Swarm-setup]] · [[Deutsch|Swarm-setup-de]] · [[Español|Swarm-setup-es]] · [[Français|Swarm-setup-fr]] · [[Bahasa Indonesia|Swarm-setup-id]] · [[Italiano|Swarm-setup-it]] · **Nederlands** · [[Polski|Swarm-setup-pl]] · [[Português|Swarm-setup-pt]] · [[Kaszëbsczi|Swarm-setup-csb]] · [[العربية|Swarm-setup-ar]] · [[اردو|Swarm-setup-ur]] · [[हिन्दी|Swarm-setup-hi]] · [[日本語|Swarm-setup-ja]] · [[한국어|Swarm-setup-ko]] · [[简体中文|Swarm-setup-zh-CN]] · [[繁體中文|Swarm-setup-zh-TW]]
<!-- languages:end -->

Meerdere computers renderen samen één afbeelding, animatie of batch via een
gedeelde map. Het programma opent geen netwerkverbinding: de map regelt het
delen. Overzicht in de README:
[Renderen op meerdere computers](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.nl.md#rendering-on-several-computers-the-swarm).

## Stap voor stap

1. **Maak een map waarin elke computer kan schrijven**: een share op een NAS, een
   Windows-share, Samba of NFS.
2. **Koppel hem op Linux aan als map**, bijvoorbeeld
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`.
   Een share die alleen in de bestandsbeheerder is geopend (`smb://…`), is geen map die het
   programma kan gebruiken.
3. **Installeer dezelfde versie van mb3d-rs op elke computer.** Een computer met
   een andere versie wordt vermeld maar doet niet mee.
4. **Op elke computer:** tabblad Extra ▸ **Zwerm**, kies de gedeelde map (het
   pad mag per computer verschillen), geef de computer een naam en vink
   **Deze computer delen** aan.
5. **Render zoals gewoonlijk** op een van de computers: 3D berekenen, Grote render, Monte Carlo,
   de Animatiemaker of een batch. De statusregel toont het delen, bijvoorbeeld
   *Gedeeld met kitchen-pc: renderingen worden over de 2 computers verdeeld*.

## Op de opdrachtregel

`mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc` op elke helper,
daarna `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm` (of
`animate`, `batch`, `montecarlo` met `--swarm`). `mb3d swarm list FOLDER`
toont wie er meedoet en hoe ver de taken zijn.

## Als het niet werkt

- **Andere computers doen niets:** de computer die de map met Samba aanbiedt
  en hem zelf gebruikt, laat de andere een oude lijst bewaren. Zet in
  `/etc/samba/smb.conf` `smb3 directory leases = no` in `[global]` en
  `oplocks = no`, `level2 oplocks = no` in de share, herstart Samba
  (`sudo systemctl restart smb`) en koppel de share opnieuw aan op de andere computers.
- **Een computer wordt vermeld maar neemt niets:** controleer of hij dezelfde
  versie draait.
- **Traag:** tegels reizen als volledige afbeeldingsbuffers (honderden MB voor zeer grote
  afbeeldingen); een snelle share helpt.
