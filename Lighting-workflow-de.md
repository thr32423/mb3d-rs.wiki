# Arbeitsablauf Beleuchtung

<!-- languages:start -->
[[English|Lighting-workflow]] · **Deutsch** · [[Español|Lighting-workflow-es]] · [[Français|Lighting-workflow-fr]] · [[Bahasa Indonesia|Lighting-workflow-id]] · [[Italiano|Lighting-workflow-it]] · [[Nederlands|Lighting-workflow-nl]] · [[Polski|Lighting-workflow-pl]] · [[Português|Lighting-workflow-pt]] · [[Kaszëbsczi|Lighting-workflow-csb]] · [[العربية|Lighting-workflow-ar]] · [[اردو|Lighting-workflow-ur]] · [[हिन्दी|Lighting-workflow-hi]] · [[日本語|Lighting-workflow-ja]] · [[한국어|Lighting-workflow-ko]] · [[简体中文|Lighting-workflow-zh-CN]] · [[繁體中文|Lighting-workflow-zh-TW]]
<!-- languages:end -->

Eine gute Arbeitsweise: das Bild schlicht rendern, dann die Beleuchtung
ausprobieren und die langsamen Teile am Ende hinzufügen.

## 1. Rendern

Stellen Sie die Ansicht und die Formeln ein, dann **3D berechnen**. Sind harte
Schatten, Umgebungsverdeckung oder Reflexionen eingeschaltet, werden diese
nach dem Hauptrendering berechnet; die Zeile neben dem Balken zeigt die Stufe
und die Restzeit für das ganze Bild.

## 2. Das Licht ausprobieren

Öffnen Sie **Beleuchtung** und ändern Sie etwas; jede Änderung zeigt sich sofort:

- **Farbe, Intensität, Glanz, Diffus:** werden sofort neu gezeichnet, mit den
  harten Schatten, so wie sie berechnet wurden.
- **Ein Licht verschieben** (Licht X-Winkel / Y-Winkel, oder ein Positionslicht): das
  Bild ändert sich sofort; die Schatten dieses Lichts bleiben vorerst, wo sie
  waren.
- **Reflexionen und Tiefenschärfe** werden weggelassen, während Sie etwas ändern.

Wenn Sie die Beleuchtung anderthalb Sekunden lang in Ruhe lassen, fügt das
Programm die Reflexionen und die Tiefenschärfe wieder hinzu und berechnet die
Schatten eines verschobenen Lichts neu. Die Zeile sagt, was folgt
(*reflections next*, *shadows next*) und was läuft (*adding reflections*,
*redoing shadows*). Eine neue Änderung hält das an, sodass die Regler immer
reagieren.

## 3. Nachbearbeitung

Das Fenster **Nachbearbeitung** berechnet harte Schatten (wählen Sie die Lichter mit
*HS*), Umgebungsverdeckung, Reflexionen und Tiefenschärfe ausdrücklich, auch
nur für eine Auswahl.

## 4. Speichern

Speichern Sie, sobald die Zeile neben dem Balken wieder leer ist: dann sind die
Reflexionen und Schatten im Bild. *Bild speichern* speichert das Bild; *Save m3i*
bewahrt das ganze Ergebnis auf, sodass Sie die Beleuchtung später erneut ändern
können.

## Angehaltene Renderings

Ein Rendering, das Sie anhalten (nach seinen ersten 10 Sekunden), bleibt
erhalten. Sie können die Beleuchtung inzwischen ändern: das nächste
**3D berechnen** desselben Bildes fragt, ob es fortgesetzt werden soll, und es
geht dort weiter, wo es war. Siehe
[unfertige Renderings](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.de.md#good-to-know-1) im README.
