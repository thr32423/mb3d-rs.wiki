# Solución de problemas y preguntas frecuentes

<!-- languages:start -->
[[English|Troubleshooting-and-FAQ]] · [[Deutsch|Troubleshooting-and-FAQ-de]] · **Español** · [[Français|Troubleshooting-and-FAQ-fr]] · [[Bahasa Indonesia|Troubleshooting-and-FAQ-id]] · [[Italiano|Troubleshooting-and-FAQ-it]] · [[Nederlands|Troubleshooting-and-FAQ-nl]] · [[Polski|Troubleshooting-and-FAQ-pl]] · [[Português|Troubleshooting-and-FAQ-pt]] · [[Kaszëbsczi|Troubleshooting-and-FAQ-csb]] · [[العربية|Troubleshooting-and-FAQ-ar]] · [[اردو|Troubleshooting-and-FAQ-ur]] · [[हिन्दी|Troubleshooting-and-FAQ-hi]] · [[日本語|Troubleshooting-and-FAQ-ja]] · [[한국어|Troubleshooting-and-FAQ-ko]] · [[简体中文|Troubleshooting-and-FAQ-zh-CN]] · [[繁體中文|Troubleshooting-and-FAQ-zh-TW]]
<!-- languages:end -->

## El primer render con fórmulas nuevas es lento

Los shaders de la tarjeta gráfica para esas fórmulas se compilan en el primer
render; la línea dice *compilando shaders* con el tiempo restante, y mientras
tanto renderiza el procesador. Los renders posteriores con las mismas fórmulas
empiezan de inmediato (el controlador conserva los shaders compilados).

## Windows dice "Windows protegió su PC"

Pulse *Más información* ▸ *Ejecutar de todas formas*. El programa no está
firmado con un certificado de pago; cómo comprobarlo usted mismo está en el
README: [¿Es seguro ejecutarlo?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.es.md#is-it-safe-to-run-check-it-yourself).

## macOS dice que el programa está dañado o no se puede abrir

Ejecute `xattr -dr com.apple.quarantine .` una vez en la carpeta
descomprimida (véase [[Instalación|Installing-es]]).

## La imagen se ve ligeramente distinta que en Mandelbulb3D

Las mismas estructuras, pero no idénticas bit a bit: MB3D calculaba con
precisión de 80 bits, este programa con 64 bits, y la tarjeta gráfica con
precisión simple (los zooms profundos pasan solos a doble precisión). Monte
Carlo y MutaGen usan sus propios números aleatorios.

## "Not calculated: … memory"

La imagen no cabe en la memoria libre. **Render grande** (pestaña
Herramientas) la calcula en teselas guardadas una a una, sin mantener toda la
imagen, también en varios equipos.

## Cambiar la iluminación es lento / los reflejos desaparecen

Desde la 0.2.64 los cambios de iluminación se ven al instante y los reflejos
vuelven solos al cabo de un momento; véase [[Flujo de trabajo de iluminación|Lighting-workflow-es]].

## Los equipos del enjambre se quedan ociosos

Véase [[Configurar el enjambre|Swarm-setup-es]] ▸ *Si no funciona*.

## ¿Dónde están mis renders sin terminar, ajustes y fórmulas?

Véase [[Instalación|Installing-es]] ▸ *Dónde están sus archivos*.

## Otra cosa

Busque en los [issues](https://github.com/thr32423/mb3d-rs/issues) o abra uno nuevo, indicando su sistema, la
versión de mb3d-rs (título de la ventana) y el archivo de parámetros si puede compartirlo.
