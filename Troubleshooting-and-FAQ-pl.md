# Rozwiązywanie problemów i FAQ

<!-- languages:start -->
[[English|Troubleshooting-and-FAQ]] · [[Deutsch|Troubleshooting-and-FAQ-de]] · [[Español|Troubleshooting-and-FAQ-es]] · [[Français|Troubleshooting-and-FAQ-fr]] · [[Bahasa Indonesia|Troubleshooting-and-FAQ-id]] · [[Italiano|Troubleshooting-and-FAQ-it]] · [[Nederlands|Troubleshooting-and-FAQ-nl]] · **Polski** · [[Português|Troubleshooting-and-FAQ-pt]] · [[Kaszëbsczi|Troubleshooting-and-FAQ-csb]] · [[العربية|Troubleshooting-and-FAQ-ar]] · [[اردو|Troubleshooting-and-FAQ-ur]] · [[हिन्दी|Troubleshooting-and-FAQ-hi]] · [[日本語|Troubleshooting-and-FAQ-ja]] · [[한국어|Troubleshooting-and-FAQ-ko]] · [[简体中文|Troubleshooting-and-FAQ-zh-CN]] · [[繁體中文|Troubleshooting-and-FAQ-zh-TW]]
<!-- languages:end -->

## Pierwszy render z nowymi formułami jest wolny

Shadery karty graficznej dla tych formuł są kompilowane przy pierwszym
renderze; wiersz pokazuje *kompilowanie shaderów* z pozostałym czasem, a
procesor w tym czasie renderuje. Kolejne rendery z tymi samymi formułami
startują od razu (sterownik zachowuje skompilowane shadery).

## Windows pokazuje „System Windows ochronił ten komputer”

Kliknij *Więcej informacji* ▸ *Uruchom mimo to*. Program nie jest podpisany
płatnym certyfikatem; jak samodzielnie go sprawdzić, opisuje README:
[Czy uruchamianie jest bezpieczne?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.pl.md#is-it-safe-to-run-check-it-yourself).

## macOS mówi, że program jest uszkodzony lub nie można go otworzyć

Uruchom raz `xattr -dr com.apple.quarantine .` w rozpakowanym folderze
(zob. [[Instalacja|Installing-pl]]).

## Obraz wygląda nieco inaczej niż w Mandelbulb3D

Te same struktury, ale nie identyczne co do bitu: MB3D liczył w 80-bitowej
precyzji, ten program w 64-bitowej, a karta graficzna w pojedynczej
precyzji (głębokie przybliżenia same przełączają się na podwójną). Monte
Carlo i MutaGen używają własnych liczb losowych.

## „Not calculated: … memory”

Obraz nie mieści się w wolnej pamięci. **Duży render** (zakładka Narzędzia)
liczy go w kafelkach zapisywanych jeden po drugim, bez trzymania całego
obrazu, także na kilku komputerach.

## Zmiana oświetlenia jest powolna / odbicia znikają

Od wersji 0.2.64 zmiany oświetlenia widać od razu, a odbicia po chwili
wracają same; zob. [[Praca z oświetleniem|Lighting-workflow-pl]].

## Komputery w roju pozostają bezczynne

Zob. [[Konfiguracja roju|Swarm-setup-pl]] ▸ *Jeśli to nie działa*.

## Gdzie są moje niedokończone rendery, ustawienia, formuły?

Zob. [[Instalacja|Installing-pl]] ▸ *Gdzie są Twoje pliki*.

## Coś innego

Przeszukaj [zgłoszenia](https://github.com/thr32423/mb3d-rs/issues) lub otwórz nowe, podając swój system,
wersję mb3d-rs (tytuł okna) i plik parametrów, jeśli możesz go udostępnić.
