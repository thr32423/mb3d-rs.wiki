# Solução de problemas e FAQ

<!-- languages:start -->
[[English|Troubleshooting-and-FAQ]] · [[Deutsch|Troubleshooting-and-FAQ-de]] · [[Español|Troubleshooting-and-FAQ-es]] · [[Français|Troubleshooting-and-FAQ-fr]] · [[Bahasa Indonesia|Troubleshooting-and-FAQ-id]] · [[Italiano|Troubleshooting-and-FAQ-it]] · [[Nederlands|Troubleshooting-and-FAQ-nl]] · [[Polski|Troubleshooting-and-FAQ-pl]] · **Português** · [[Kaszëbsczi|Troubleshooting-and-FAQ-csb]] · [[العربية|Troubleshooting-and-FAQ-ar]] · [[اردو|Troubleshooting-and-FAQ-ur]] · [[हिन्दी|Troubleshooting-and-FAQ-hi]] · [[日本語|Troubleshooting-and-FAQ-ja]] · [[한국어|Troubleshooting-and-FAQ-ko]] · [[简体中文|Troubleshooting-and-FAQ-zh-CN]] · [[繁體中文|Troubleshooting-and-FAQ-zh-TW]]
<!-- languages:end -->

## O primeiro render com novas fórmulas é lento

Os shaders da placa de vídeo para essas fórmulas são compilados no primeiro
render; a linha diz *compilando shaders* com o tempo restante, e o
processador renderiza enquanto isso. Os renders seguintes com as mesmas fórmulas começam
na hora (o driver guarda os shaders compilados).

## O Windows diz "O Windows protegeu o computador"

Clique em *Mais informações* ▸ *Executar assim mesmo*. O programa não é assinado com um
certificado pago; como conferir você mesmo está no README:
[É seguro rodar?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.pt.md#is-it-safe-to-run-check-it-yourself).

## O macOS diz que o programa está danificado ou não pode ser aberto

Rode `xattr -dr com.apple.quarantine .` uma vez na pasta descompactada (veja
[[Instalação|Installing-pt]]).

## A imagem parece um pouco diferente da do Mandelbulb3D

Mesmas estruturas, não idênticas bit a bit: o MB3D calculava em precisão de 80 bits,
este programa em 64 bits, e a placa de vídeo em precisão simples (zooms
profundos passam sozinhos para precisão dupla). O Monte Carlo e o MutaGen usam os seus
próprios números aleatórios.

## "Not calculated: … memory"

A imagem não cabe na memória livre. O **Render grande** (aba Ferramentas)
a calcula em blocos salvos um a um, sem manter a imagem inteira,
também em vários computadores.

## Mudar a iluminação é lento / os reflexos somem

Desde a 0.2.64, as mudanças de iluminação aparecem na hora e os reflexos voltam
sozinhos depois de um instante; veja [[Fluxo de trabalho de iluminação|Lighting-workflow-pt]].

## Os computadores do enxame ficam ociosos

Veja [[Configuração do enxame|Swarm-setup-pt]] ▸ *Se não funcionar*.

## Onde estão os meus renders inacabados, configurações, fórmulas?

Veja [[Instalação|Installing-pt]] ▸ *Onde ficam os seus arquivos*.

## Outra coisa

Pesquise nas [issues](https://github.com/thr32423/mb3d-rs/issues) ou abra uma nova, com o seu sistema, a
versão do mb3d-rs (título da janela) e o arquivo de parâmetros, se puder compartilhá-lo.
