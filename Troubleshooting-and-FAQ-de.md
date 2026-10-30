# Fehlerbehebung und FAQ

<!-- languages:start -->
[[English|Troubleshooting-and-FAQ]] · **Deutsch** · [[Español|Troubleshooting-and-FAQ-es]] · [[Français|Troubleshooting-and-FAQ-fr]] · [[Bahasa Indonesia|Troubleshooting-and-FAQ-id]] · [[Italiano|Troubleshooting-and-FAQ-it]] · [[Nederlands|Troubleshooting-and-FAQ-nl]] · [[Polski|Troubleshooting-and-FAQ-pl]] · [[Português|Troubleshooting-and-FAQ-pt]] · [[Kaszëbsczi|Troubleshooting-and-FAQ-csb]] · [[العربية|Troubleshooting-and-FAQ-ar]] · [[اردو|Troubleshooting-and-FAQ-ur]] · [[हिन्दी|Troubleshooting-and-FAQ-hi]] · [[日本語|Troubleshooting-and-FAQ-ja]] · [[한국어|Troubleshooting-and-FAQ-ko]] · [[简体中文|Troubleshooting-and-FAQ-zh-CN]] · [[繁體中文|Troubleshooting-and-FAQ-zh-TW]]
<!-- languages:end -->

## Das erste Rendering mit neuen Formeln ist langsam

Die Shader der Grafikkarte für diese Formeln werden beim ersten Rendering
kompiliert; die Zeile sagt *Shader werden kompiliert* mit der Restzeit, und der
Prozessor rendert in der Zwischenzeit. Spätere Renderings mit denselben Formeln
starten sofort (der Treiber bewahrt die kompilierten Shader auf).

## Windows meldet „Der Computer wurde durch Windows geschützt“

Klicken Sie auf *Weitere Informationen* ▸ *Trotzdem ausführen*. Das Programm
ist nicht mit einem kostenpflichtigen Zertifikat signiert; wie Sie es selbst
prüfen können, steht im README:
[Ist es sicher?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.de.md#is-it-safe-to-run-check-it-yourself).

## macOS meldet, das Programm sei beschädigt oder könne nicht geöffnet werden

Führen Sie einmal `xattr -dr com.apple.quarantine .` im entpackten Ordner aus
(siehe [[Installation|Installing-de]]).

## Das Bild sieht etwas anders aus als in Mandelbulb3D

Dieselben Strukturen, nicht bitgenau: MB3D rechnete mit 80-Bit-Genauigkeit,
dieses Programm mit 64 Bit und die Grafikkarte mit einfacher Genauigkeit (tiefe
Zooms wechseln von selbst zu doppelter). Monte Carlo und MutaGen verwenden
eigene Zufallszahlen.

## „Not calculated: … memory“

Das Bild passt nicht in den freien Speicher. **Großes Bild** (Registerkarte
Tools) berechnet es in Kacheln, die einzeln gespeichert werden, ohne das ganze
Bild zu halten, auch auf mehreren Computern.

## Das Ändern der Beleuchtung ist langsam / Reflexionen verschwinden

Seit 0.2.64 zeigen sich Änderungen der Beleuchtung sofort, und Reflexionen
kommen nach einem Moment von selbst zurück; siehe
[[Arbeitsablauf Beleuchtung|Lighting-workflow-de]].

## Computer im Schwarm bleiben untätig

Siehe [[Schwarm einrichten|Swarm-setup-de]] ▸ *Wenn es nicht funktioniert*.

## Wo sind meine unfertigen Renderings, Einstellungen, Formeln?

Siehe [[Installation|Installing-de]] ▸ *Wo Ihre Dateien liegen*.

## Etwas anderes

Durchsuchen Sie die [Issues](https://github.com/thr32423/mb3d-rs/issues) oder eröffnen Sie ein neues, mit Ihrem
System, der mb3d-rs-Version (Fenstertitel) und der Parameterdatei, wenn Sie sie
teilen können.
