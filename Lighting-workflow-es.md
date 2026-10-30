# Flujo de trabajo de iluminación

<!-- languages:start -->
[[English|Lighting-workflow]] · [[Deutsch|Lighting-workflow-de]] · **Español** · [[Français|Lighting-workflow-fr]] · [[Bahasa Indonesia|Lighting-workflow-id]] · [[Italiano|Lighting-workflow-it]] · [[Nederlands|Lighting-workflow-nl]] · [[Polski|Lighting-workflow-pl]] · [[Português|Lighting-workflow-pt]] · [[Kaszëbsczi|Lighting-workflow-csb]] · [[العربية|Lighting-workflow-ar]] · [[اردو|Lighting-workflow-ur]] · [[हिन्दी|Lighting-workflow-hi]] · [[日本語|Lighting-workflow-ja]] · [[한국어|Lighting-workflow-ko]] · [[简体中文|Lighting-workflow-zh-CN]] · [[繁體中文|Lighting-workflow-zh-TW]]
<!-- languages:end -->

Una buena forma de trabajar: renderizar la imagen sin más, después probar la
iluminación y añadir al final las partes lentas.

## 1. Renderizar

Ajuste la vista y las fórmulas y después pulse **Calcular 3D**. Si están
activadas las sombras duras, la oclusión ambiental o los reflejos, se
calculan después del render principal; la línea junto a la barra muestra la
etapa y el tiempo que falta para toda la imagen.

## 2. Probar la luz

Abra **Iluminación** y cambie cosas; cada cambio se ve al instante:

- **Color, intensidad, especular, difusa:** se repinta de inmediato con las
  sombras duras tal como se calcularon.
- **Mover una luz** (Ángulo X luz / Ángulo Y luz, o una luz posicional): la
  imagen cambia al instante; las sombras de esa luz se quedan por el momento
  donde estaban.
- **Los reflejos y la profundidad de campo** se omiten mientras hace cambios.

Cuando deja la iluminación quieta durante un segundo y medio, el programa
vuelve a añadir los reflejos y la profundidad de campo y recalcula las
sombras de una luz que haya movido. La línea dice lo que viene a
continuación (*reflections next*, *shadows next*) y lo que se está haciendo
(*adding reflections*, *redoing shadows*). Un cambio nuevo lo detiene, así
que los deslizadores siempre responden.

## 3. Posprocesado

La ventana **Posprocesado** calcula expresamente las sombras duras (elija
las luces con *SD*), la oclusión ambiental, los reflejos y la profundidad de
campo, también solo para una selección.

## 4. Guardar

Guarde cuando la línea junto a la barra vuelva a estar vacía: entonces los
reflejos y las sombras están en la imagen. *Guardar imagen* guarda la imagen;
*Guardar m3i* conserva el resultado completo, para que pueda volver a cambiar
la iluminación más adelante.

## Renders detenidos

Un render que detenga (después de sus primeros 10 segundos) se conserva.
Mientras tanto puede cambiar la iluminación: el siguiente **Calcular 3D** de
la misma imagen pregunta si quiere continuarlo, y sigue donde estaba. Véase
[renders sin terminar](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.es.md#good-to-know-1) en el README.
