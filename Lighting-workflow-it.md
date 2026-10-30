# Flusso di lavoro dell'illuminazione

<!-- languages:start -->
[[English|Lighting-workflow]] · [[Deutsch|Lighting-workflow-de]] · [[Español|Lighting-workflow-es]] · [[Français|Lighting-workflow-fr]] · [[Bahasa Indonesia|Lighting-workflow-id]] · **Italiano** · [[Nederlands|Lighting-workflow-nl]] · [[Polski|Lighting-workflow-pl]] · [[Português|Lighting-workflow-pt]] · [[Kaszëbsczi|Lighting-workflow-csb]] · [[العربية|Lighting-workflow-ar]] · [[اردو|Lighting-workflow-ur]] · [[हिन्दी|Lighting-workflow-hi]] · [[日本語|Lighting-workflow-ja]] · [[한국어|Lighting-workflow-ko]] · [[简体中文|Lighting-workflow-zh-CN]] · [[繁體中文|Lighting-workflow-zh-TW]]
<!-- languages:end -->

Un buon modo di lavorare: renderizza l'immagine in modo semplice, poi prova
l'illuminazione, e aggiungi le parti lente alla fine.

## 1. Renderizza

Imposta la vista e le formule, poi **Calcola 3D**. Con ombre nette,
occlusione ambientale o riflessi attivati, questi vengono calcolati dopo il
rendering principale; la riga accanto alla barra mostra la fase e il tempo
rimanente per l'intera immagine.

## 2. Prova la luce

Apri **Illuminazione** e cambia le cose; ogni modifica si vede subito:

- **Colore, intensità, speculare, diffusa:** ridisegnano immediatamente con
  le ombre nette così come sono state calcolate.
- **Spostare una luce** (Angolo X luce / Angolo Y luce, o una luce
  posizionale): l'immagine cambia subito; le ombre di quella luce per il
  momento restano dov'erano.
- **Riflessi e profondità di campo** vengono tralasciati mentre fai le
  modifiche.

Quando lasci stare l'illuminazione per un secondo e mezzo, il programma
aggiunge di nuovo i riflessi e la profondità di campo e ricalcola le ombre di
una luce che hai spostato. La riga dice cosa segue (*reflections next*,
*shadows next*) e cosa è in corso (*adding reflections*, *redoing shadows*).
Una nuova modifica lo interrompe, così i cursori rispondono sempre.

## 3. Postproduzione

La finestra **Postelaborazione** calcola esplicitamente ombre nette
(scegli le luci con *HS*), occlusione ambientale, riflessi e profondità di
campo, anche solo per una selezione.

## 4. Salva

Salva quando la riga accanto alla barra è di nuovo vuota: allora i riflessi
e le ombre sono nell'immagine. *Salva img* salva l'immagine; *Save m3i*
conserva l'intero risultato, così puoi cambiare di nuovo l'illuminazione più
tardi.

## Render fermati

Un render che fermi (dopo i suoi primi 10 secondi) viene conservato. Nel
frattempo puoi cambiare l'illuminazione: il successivo **Calcola 3D** della
stessa immagine chiede se continuarlo, e riprende da dove era. Vedi
[render non terminati](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.it.md#good-to-know-1) nel README.
