# Troubleshooting and FAQ

<!-- languages:start -->
**English** · [[Deutsch|Troubleshooting-and-FAQ-de]] · [[Español|Troubleshooting-and-FAQ-es]] · [[Français|Troubleshooting-and-FAQ-fr]] · [[Bahasa Indonesia|Troubleshooting-and-FAQ-id]] · [[Italiano|Troubleshooting-and-FAQ-it]] · [[Nederlands|Troubleshooting-and-FAQ-nl]] · [[Polski|Troubleshooting-and-FAQ-pl]] · [[Português|Troubleshooting-and-FAQ-pt]] · [[Kaszëbsczi|Troubleshooting-and-FAQ-csb]] · [[العربية|Troubleshooting-and-FAQ-ar]] · [[اردو|Troubleshooting-and-FAQ-ur]] · [[हिन्दी|Troubleshooting-and-FAQ-hi]] · [[日本語|Troubleshooting-and-FAQ-ja]] · [[한국어|Troubleshooting-and-FAQ-ko]] · [[简体中文|Troubleshooting-and-FAQ-zh-CN]] · [[繁體中文|Troubleshooting-and-FAQ-zh-TW]]
<!-- languages:end -->

## The first render with new formulas is slow

The graphics card's shaders for those formulas are compiled on the first
render; the line says *shaders compiling* with the time left, and the
processor renders meanwhile. Later renders of the same formulas start at
once (the driver keeps the compiled shaders).

## Windows says "Windows protected your PC"

Click *More info* ▸ *Run anyway*. The program is not signed with a paid
certificate; how to check it yourself is in the README:
[Is it safe to run?](https://github.com/thr32423/mb3d-rs#is-it-safe-to-run-check-it-yourself).

## macOS says the program is damaged or cannot be opened

Run `xattr -dr com.apple.quarantine .` once in the unpacked folder (see
[[Installing]]).

## The picture looks slightly different from Mandelbulb3D

Same structures, not bit-identical: MB3D calculated in 80-bit precision,
this program in 64-bit, and the graphics card in single precision (deep
zooms switch to double by themselves). Monte Carlo and MutaGen use their
own random numbers.

## "Not calculated: … memory"

The picture does not fit into the free memory. **Big render** (Tools tab)
calculates it in tiles saved one by one, without holding the whole picture,
also on several computers.

## Changing the lighting is slow / reflections disappear

Since 0.2.64 lighting changes show at once and reflections come back by
themselves after a moment; see [[Lighting workflow]].

## Computers in the swarm stay idle

See [[Swarm setup]] ▸ *If it does not work*.

## Where are my unfinished renders, settings, formulas?

See [[Installing]] ▸ *Where your files are*.

## Something else

Search the [issues](https://github.com/thr32423/mb3d-rs/issues) or open a new one, with your system, the
mb3d-rs version (window title) and the parameter file if you can share it.
