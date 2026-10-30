# Problemë ë FAQ

<!-- languages:start -->
[[English|Troubleshooting-and-FAQ]] · [[Deutsch|Troubleshooting-and-FAQ-de]] · [[Español|Troubleshooting-and-FAQ-es]] · [[Français|Troubleshooting-and-FAQ-fr]] · [[Bahasa Indonesia|Troubleshooting-and-FAQ-id]] · [[Italiano|Troubleshooting-and-FAQ-it]] · [[Nederlands|Troubleshooting-and-FAQ-nl]] · [[Polski|Troubleshooting-and-FAQ-pl]] · [[Português|Troubleshooting-and-FAQ-pt]] · **Kaszëbsczi** · [[العربية|Troubleshooting-and-FAQ-ar]] · [[اردو|Troubleshooting-and-FAQ-ur]] · [[हिन्दी|Troubleshooting-and-FAQ-hi]] · [[日本語|Troubleshooting-and-FAQ-ja]] · [[한국어|Troubleshooting-and-FAQ-ko]] · [[简体中文|Troubleshooting-and-FAQ-zh-CN]] · [[繁體中文|Troubleshooting-and-FAQ-zh-TW]]
<!-- languages:end -->

## Pierszi render z nowima fòrmùłama je pòwòlny

Shaderë graficzny kartë dlô tëch fòrmùłów są kòmpilowóné przë pierszim
renderze; linijka gôdô *kòmpilacjô shaderów* z òstôwającym czasã, a
procesor w tim czasu renderëje. Pòzniészé renderë z tima samima
fòrmùłama zaczinają zarô (drajwer trzimô skòmpilowóné shaderë).

## Windows gôdô "Windows protected your PC"

Klikni *More info* ▸ *Run anyway*. Programa nie je pòdpisónô płaconym
certifikatã; jak to sóm sprawdzëc, je w README:
[Czë ji ùżëcé je bezpieczné?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.csb.md#is-it-safe-to-run-check-it-yourself).

## macOS gôdô, że programa je zepsëtô abò nie mòże bëc òtemkłô

Pùscë rôz `xattr -dr com.apple.quarantine .` w rozpakòwónym katalogù
(òbaczë [[Instalacjô|Installing-csb]]).

## Òbrôzk wëzdrzi czësto jinaczi jak w Mandelbulb3D

Te same strukturë, nié bit w bit: MB3D rechòwało w 80-bitowi precyzje,
ta programa w 64-bitowi, a graficznô karta w pòjedinczi precyzje (głãbòczé
zoomë przełączają sã same na dëbeltną). Monte Carlo ë MutaGen brëkùją
swòjich gwôsnëch przëtrôfkòwëch lëczbów.

## "Not calculated: … memory"

Òbrôzk nie wlézie do wòlny pamiãcë. **Wiôldżi render** (karta Nôrzãdła)
rechùje gò w kachlach zapisywónëch jedna pò drëdżi, bez trzëmaniô całégò
òbrôzka, téż na wielu kòmpùtrach.

## Zmiana òswieceniô je pòwòlnô / òdbicô znikają

Òd wersje 0.2.64 zmianë òswieceniô są widzec zarô, a òdbicô wrôcają same
pò chwili; òbaczë [[Robòta z òswiecenim|Lighting-workflow-csb]].

## Kòmpùtrë w roju stoją bez robòtë

Òbaczë [[Nastôw roju|Swarm-setup-csb]] ▸ *Czej to nie dzejô*.

## Dze są mòje nieskùńczoné renderë, nastawë, fòrmùłë?

Òbaczë [[Instalacjô|Installing-csb]] ▸ *Dze są twòje lopczi*.

## Cos jinégò

Przeszëkôj [zgłoszenia](https://github.com/thr32423/mb3d-rs/issues) abò òtemkni nowé, z twòjim systemã,
wersją mb3d-rs (title òkna) ë lopkã parametrów, jeżlë mòżesz gò ùdostãpnic.
