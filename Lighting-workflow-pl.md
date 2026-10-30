# Praca z oświetleniem

<!-- languages:start -->
[[English|Lighting-workflow]] · [[Deutsch|Lighting-workflow-de]] · [[Español|Lighting-workflow-es]] · [[Français|Lighting-workflow-fr]] · [[Bahasa Indonesia|Lighting-workflow-id]] · [[Italiano|Lighting-workflow-it]] · [[Nederlands|Lighting-workflow-nl]] · **Polski** · [[Português|Lighting-workflow-pt]] · [[Kaszëbsczi|Lighting-workflow-csb]] · [[العربية|Lighting-workflow-ar]] · [[اردو|Lighting-workflow-ur]] · [[हिन्दी|Lighting-workflow-hi]] · [[日本語|Lighting-workflow-ja]] · [[한국어|Lighting-workflow-ko]] · [[简体中文|Lighting-workflow-zh-CN]] · [[繁體中文|Lighting-workflow-zh-TW]]
<!-- languages:end -->

Dobry sposób pracy: wyrenderuj obraz bez dodatków, potem wypróbuj
oświetlenie, a powolne elementy dodaj na końcu.

## 1. Renderowanie

Ustaw widok i formuły, potem **Oblicz 3D**. Gdy włączone są twarde cienie,
okluzja otoczenia lub odbicia, są one liczone po głównym renderowaniu;
wiersz obok paska pokazuje etap i czas pozostały dla całego obrazu.

## 2. Próby ze światłem

Otwórz **Oświetlenie** i zmieniaj ustawienia; każdą zmianę widać od razu:

- **Kolor, natężenie, połysk, rozproszenie:** obraz odświeża się natychmiast
  z twardymi cieniami takimi, jakie zostały policzone.
- **Przesuwanie światła** (Kąt X / Y światła albo światło pozycyjne):
  obraz zmienia się od razu; cienie tego światła na razie zostają tam,
  gdzie były.
- **Odbicia i głębia ostrości** są pomijane, dopóki coś zmieniasz.

Gdy przez półtorej sekundy nie ruszasz oświetlenia, program z powrotem
dodaje odbicia i głębię ostrości i ponownie liczy cienie przesuniętego
światła. Wiersz mówi, co nastąpi (*reflections next*, *shadows next*) i co
trwa (*adding reflections*, *redoing shadows*). Nowa zmiana to przerywa,
więc suwaki zawsze reagują.

## 3. Postprocessing

Okno **Postprocessing** liczy na żądanie twarde cienie (światła wybierasz
przez *HS*), okluzję otoczenia, odbicia i głębię ostrości, także tylko dla
zaznaczenia.

## 4. Zapis

Zapisz, gdy wiersz obok paska znów będzie pusty: wtedy odbicia i cienie
są już w obrazie. *Zapisz obraz* zapisuje obraz; *Save m3i* zachowuje cały
wynik, więc później możesz znów zmienić oświetlenie.

## Zatrzymane rendery

Render, który zatrzymasz (po jego pierwszych 10 sekundach), zostaje
zachowany. W międzyczasie możesz zmienić oświetlenie: następne **Oblicz 3D**
tego samego obrazu zapyta, czy go kontynuować, i będzie on liczony dalej od
miejsca, w którym stanął. Zob.
[niedokończone rendery](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.pl.md#good-to-know-1) w README.
