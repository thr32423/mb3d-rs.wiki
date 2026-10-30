# Werkwijze voor de belichting

<!-- languages:start -->
[[English|Lighting-workflow]] · [[Deutsch|Lighting-workflow-de]] · [[Español|Lighting-workflow-es]] · [[Français|Lighting-workflow-fr]] · [[Bahasa Indonesia|Lighting-workflow-id]] · [[Italiano|Lighting-workflow-it]] · **Nederlands** · [[Polski|Lighting-workflow-pl]] · [[Português|Lighting-workflow-pt]] · [[Kaszëbsczi|Lighting-workflow-csb]] · [[العربية|Lighting-workflow-ar]] · [[اردو|Lighting-workflow-ur]] · [[हिन्दी|Lighting-workflow-hi]] · [[日本語|Lighting-workflow-ja]] · [[한국어|Lighting-workflow-ko]] · [[简体中文|Lighting-workflow-zh-CN]] · [[繁體中文|Lighting-workflow-zh-TW]]
<!-- languages:end -->

Een goede manier van werken: render de afbeelding eerst zonder extra's, probeer dan de belichting
uit, en voeg de trage onderdelen pas aan het eind toe.

## 1. Renderen

Stel het beeld en de formules in en klik dan op **3D berekenen**. Met harde schaduwen,
ambient occlusion of reflecties aan worden die na
het hoofdrenderen berekend; de regel naast de balk toont de fase en de resterende
tijd voor de hele afbeelding.

## 2. Het licht uitproberen

Open **Belichting** en verander dingen; elke wijziging is meteen zichtbaar:

- **Kleur, intensiteit, specular, diffuus:** tekenen meteen opnieuw met de
  harde schaduwen zoals ze berekend waren.
- **Een licht verplaatsen** (Licht X-hoek / Y-hoek, of een positioneel licht): de
  afbeelding verandert meteen; de schaduwen van dat licht blijven voorlopig staan
  waar ze waren.
- **Reflecties en scherptediepte** worden weggelaten zolang u dingen verandert.

Wanneer u de belichting anderhalve seconde met rust laat, voegt het programma
de reflecties en scherptediepte weer toe en berekent het de schaduwen van een
licht dat u verplaatste opnieuw. De regel zegt wat er volgt (*reflections next*,
*shadows next*) en wat er loopt (*adding reflections*, *redoing shadows*). Een
nieuwe wijziging stopt dit, zodat de schuifregelaars altijd reageren.

## 3. Nabewerking

Het venster **Nabewerking** berekent harde schaduwen (kies de lichten met
*HS*), ambient occlusion, reflecties en scherptediepte expliciet, ook
voor alleen een selectie.

## 4. Opslaan

Sla op zodra de regel naast de balk weer leeg is: dan zitten de reflecties en
schaduwen in de afbeelding. *Afb. opslaan* slaat de afbeelding op; *Save m3i* bewaart
het hele resultaat, zodat u de belichting later opnieuw kunt veranderen.

## Gestopte renders

Een render die u stopt (na de eerste 10 seconden), blijft bewaard. U kunt intussen de
belichting veranderen: de volgende keer **3D berekenen** voor dezelfde afbeelding vraagt
of hij moet worden voortgezet, en hij gaat verder waar hij was. Zie
[onvoltooide renders](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.nl.md#good-to-know-1) in de README.
