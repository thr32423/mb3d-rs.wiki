# Problemen oplossen en FAQ

<!-- languages:start -->
[[English|Troubleshooting-and-FAQ]] · [[Deutsch|Troubleshooting-and-FAQ-de]] · [[Español|Troubleshooting-and-FAQ-es]] · [[Français|Troubleshooting-and-FAQ-fr]] · [[Bahasa Indonesia|Troubleshooting-and-FAQ-id]] · [[Italiano|Troubleshooting-and-FAQ-it]] · **Nederlands** · [[Polski|Troubleshooting-and-FAQ-pl]] · [[Português|Troubleshooting-and-FAQ-pt]] · [[Kaszëbsczi|Troubleshooting-and-FAQ-csb]] · [[العربية|Troubleshooting-and-FAQ-ar]] · [[اردو|Troubleshooting-and-FAQ-ur]] · [[हिन्दी|Troubleshooting-and-FAQ-hi]] · [[日本語|Troubleshooting-and-FAQ-ja]] · [[한국어|Troubleshooting-and-FAQ-ko]] · [[简体中文|Troubleshooting-and-FAQ-zh-CN]] · [[繁體中文|Troubleshooting-and-FAQ-zh-TW]]
<!-- languages:end -->

## De eerste render met nieuwe formules is traag

De shaders van de grafische kaart voor die formules worden bij de eerste
render gecompileerd; de regel zegt dan *shaders compileren* met de resterende tijd, en de
processor rendert intussen. Latere renders met dezelfde formules beginnen meteen
(de driver bewaart de gecompileerde shaders).

## Windows zegt "Windows heeft uw pc beschermd"

Klik op *Meer info* ▸ *Toch uitvoeren*. Het programma is niet ondertekend met een betaald
certificaat; hoe u het zelf kunt controleren, staat in de README:
[Is het veilig om uit te voeren?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.nl.md#is-it-safe-to-run-check-it-yourself).

## macOS zegt dat het programma beschadigd is of niet kan worden geopend

Voer `xattr -dr com.apple.quarantine .` eenmaal uit in de uitgepakte map (zie
[[Installeren|Installing-nl]]).

## De afbeelding ziet er iets anders uit dan in Mandelbulb3D

Dezelfde structuren, niet bit voor bit gelijk: MB3D rekende in 80-bits precisie,
dit programma in 64 bit, en de grafische kaart in enkele precisie (diepe
zooms schakelen zelf over op dubbele). Monte Carlo en MutaGen gebruiken hun
eigen willekeurige getallen.

## "Not calculated: … memory"

De afbeelding past niet in het vrije geheugen. **Grote render** (tabblad Extra)
berekent haar in tegels die een voor een worden opgeslagen, zonder de hele afbeelding vast te houden,
ook op meerdere computers.

## Het veranderen van de belichting is traag / reflecties verdwijnen

Sinds 0.2.64 zijn wijzigingen van de belichting meteen zichtbaar en komen reflecties na een moment
vanzelf terug; zie [[Werkwijze voor de belichting|Lighting-workflow-nl]].

## Computers in de zwerm doen niets

Zie [[Zwerm instellen|Swarm-setup-nl]] ▸ *Als het niet werkt*.

## Waar zijn mijn onvoltooide renders, instellingen, formules?

Zie [[Installeren|Installing-nl]] ▸ *Waar uw bestanden staan*.

## Iets anders

Doorzoek de [issues](https://github.com/thr32423/mb3d-rs/issues) of open een nieuwe, met uw systeem, de
mb3d-rs-versie (venstertitel) en het parameterbestand als u dat kunt delen.
