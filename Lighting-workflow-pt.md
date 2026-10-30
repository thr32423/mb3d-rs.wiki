# Fluxo de trabalho de iluminação

<!-- languages:start -->
[[English|Lighting-workflow]] · [[Deutsch|Lighting-workflow-de]] · [[Español|Lighting-workflow-es]] · [[Français|Lighting-workflow-fr]] · [[Bahasa Indonesia|Lighting-workflow-id]] · [[Italiano|Lighting-workflow-it]] · [[Nederlands|Lighting-workflow-nl]] · [[Polski|Lighting-workflow-pl]] · **Português** · [[Kaszëbsczi|Lighting-workflow-csb]] · [[العربية|Lighting-workflow-ar]] · [[اردو|Lighting-workflow-ur]] · [[हिन्दी|Lighting-workflow-hi]] · [[日本語|Lighting-workflow-ja]] · [[한국어|Lighting-workflow-ko]] · [[简体中文|Lighting-workflow-zh-CN]] · [[繁體中文|Lighting-workflow-zh-TW]]
<!-- languages:end -->

Um bom jeito de trabalhar: renderize a imagem de forma simples, depois
experimente a iluminação, e acrescente as partes lentas no final.

## 1. Renderizar

Defina a vista e as fórmulas, depois **Calcular 3D**. Com sombras duras,
oclusão de ambiente ou reflexos ativados, eles são calculados depois da
renderização principal; a linha ao lado da barra mostra a etapa e o tempo
restante para a imagem inteira.

## 2. Experimentar a luz

Abra **Iluminação** e mude as coisas; cada mudança aparece na hora:

- **Cor, intensidade, especular, difusa:** repintam imediatamente com as
  sombras duras como foram calculadas.
- **Mover uma luz** (Ângulo X da luz / Yangle, ou uma luz posicional): a
  imagem muda na hora; as sombras dessa luz ficam onde estavam por
  enquanto.
- **Reflexos e profundidade de campo** ficam de fora enquanto você faz
  mudanças.

Quando você deixa a iluminação em paz por um segundo e meio, o programa
acrescenta de novo os reflexos e a profundidade de campo e recalcula as
sombras de uma luz que você moveu. A linha diz o que vem a seguir
(*reflections next*, *shadows next*) e o que está rodando (*adding
reflections*, *redoing shadows*). Uma nova mudança interrompe isso, então os
controles deslizantes sempre respondem.

## 3. Pós-processamento

A janela **Pós-proc.** calcula explicitamente sombras duras (escolha as
luzes com *SD*), oclusão de ambiente, reflexos e profundidade de campo,
também só para uma seleção.

## 4. Salvar

Salve quando a linha ao lado da barra estiver vazia de novo: então os
reflexos e as sombras estão na imagem. *Salvar img.* salva a imagem;
*Salvar m3i* guarda o resultado inteiro, para você poder mudar a
iluminação de novo mais tarde.

## Renders parados

Um render que você para (depois dos seus primeiros 10 segundos) é guardado.
Você pode mudar a iluminação enquanto isso: o próximo **Calcular 3D** da
mesma imagem pergunta se deve continuá-lo, e ele segue de onde estava. Veja
[renders inacabados](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.pt.md#good-to-know-1) no README.
