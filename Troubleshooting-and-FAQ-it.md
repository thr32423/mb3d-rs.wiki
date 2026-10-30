# Risoluzione dei problemi e FAQ

<!-- languages:start -->
[[English|Troubleshooting-and-FAQ]] · [[Deutsch|Troubleshooting-and-FAQ-de]] · [[Español|Troubleshooting-and-FAQ-es]] · [[Français|Troubleshooting-and-FAQ-fr]] · [[Bahasa Indonesia|Troubleshooting-and-FAQ-id]] · **Italiano** · [[Nederlands|Troubleshooting-and-FAQ-nl]] · [[Polski|Troubleshooting-and-FAQ-pl]] · [[Português|Troubleshooting-and-FAQ-pt]] · [[Kaszëbsczi|Troubleshooting-and-FAQ-csb]] · [[العربية|Troubleshooting-and-FAQ-ar]] · [[اردو|Troubleshooting-and-FAQ-ur]] · [[हिन्दी|Troubleshooting-and-FAQ-hi]] · [[日本語|Troubleshooting-and-FAQ-ja]] · [[한국어|Troubleshooting-and-FAQ-ko]] · [[简体中文|Troubleshooting-and-FAQ-zh-CN]] · [[繁體中文|Troubleshooting-and-FAQ-zh-TW]]
<!-- languages:end -->

## Il primo render con nuove formule è lento

Gli shader della scheda grafica per quelle formule vengono compilati al primo
render; la riga dice *compilazione degli shader* con il tempo rimanente, e
nel frattempo renderizza il processore. I render successivi con le stesse
formule partono subito (il driver conserva gli shader compilati).

## Windows dice "Windows ha protetto il PC"

Clicca *Ulteriori informazioni* ▸ *Esegui comunque*. Il programma non è
firmato con un certificato a pagamento; come verificarlo da solo è spiegato
nel README:
[È sicuro da eseguire?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.it.md#is-it-safe-to-run-check-it-yourself).

## macOS dice che il programma è danneggiato o non può essere aperto

Esegui una volta `xattr -dr com.apple.quarantine .` nella cartella estratta
(vedi [[Installazione|Installing-it]]).

## L'immagine è leggermente diversa da Mandelbulb3D

Stesse strutture, non identiche al bit: MB3D calcolava in precisione a 80
bit, questo programma a 64 bit, e la scheda grafica in precisione singola
(gli zoom profondi passano da soli alla doppia). Monte Carlo e MutaGen usano
i propri numeri casuali.

## "Not calculated: … memory"

L'immagine non entra nella memoria libera. **Render grande** (scheda
Strumenti) la calcola a riquadri salvati uno per uno, senza tenere in
memoria l'intera immagine, anche su più computer.

## Cambiare l'illuminazione è lento / i riflessi scompaiono

Dalla 0.2.64 le modifiche all'illuminazione si vedono subito e i riflessi
tornano da soli dopo un momento; vedi
[[Flusso di lavoro dell'illuminazione|Lighting-workflow-it]].

## I computer dello sciame restano inattivi

Vedi [[Configurare lo sciame|Swarm-setup-it]] ▸ *Se non funziona*.

## Dove sono i miei render non terminati, le impostazioni, le formule?

Vedi [[Installazione|Installing-it]] ▸ *Dove si trovano i tuoi file*.

## Altro

Cerca tra le [issue](https://github.com/thr32423/mb3d-rs/issues) o aprine
una nuova, indicando il tuo sistema, la versione di mb3d-rs (titolo della
finestra) e il file di parametri, se puoi condividerlo.
