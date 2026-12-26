# ZL Spectrum Equalizer

A WCLAP port of [ZL Spectrum Equalizer](https://github.com/ZL-Audio/ZLSpectrumEqualizer) by zsliu98 (AGPL-3.0, release 0.1.2).
It is not an official build.

Build: `scripts/build-port.sh ../zl-spectrum-equalizer` in `circuit-forge`. It needs the submodules `highway` and `zldsp_fft`, not `JUCE`.

## What works

Tried by script in the kit's test page, in Chromium, WebKit and Firefox:

- adding and dragging bands, solo, dynamic bands, the external sidechain
- the resolutions, the smoothing and its settings, the output panel with loudness match
- presets: saving, groups, importing, loading, also after reopening
- the settings with colours, and the size, also after reopening
- loading a state with the editor open, also while the host runs no audio

The sound of the unchanged original with its own JUCE and of these sources with the kit's JUCE is identical to the bit in 678 renders:
all resolutions, static and dynamic bands, sidechain connected, silent and missing, mono and stereo. So it is in 294 more from 44.1 to 192 kHz. `module.wasm` differs from the
original on ARM by up to 0.000007, because WebAssembly has no fused multiply-add.

## What doesn't

- The original keeps settings and presets in files for all its instances. Here they are kept as long as the plugin is loaded, and
  beyond that only if the host gives the plugin a folder. A setting changed less than a second before the editor closes may be lost.
- The folder button of the presets imports files, as there is no folder to show. The folder button of the settings does nothing.
- Names of presets show gaps for characters outside of the fonts: these have Latin, Greek and Cyrillic, but of Chinese and Japanese
  only the characters in the tooltips. The names themselves are kept.
- While the host runs no audio, the curve of dynamic bands stands still: it comes from the audio.
- As in the original, the latency is the length of the resolution, 85 ms at "Medium" and 683 ms at "Extreme High".

- High load at high sample rates, natively too: with 24 dynamic bands at "Extreme High", the longest block of 128 frames took 1.55 ms at
  96 kHz (1.33 ms available) and 2.55 ms at 192 kHz (0.67 ms available). Changing the resolution with 24 bands takes one block of
  about 16 ms at 48 kHz, 31 ms at 96 kHz and 61 ms at 192 kHz: a short dropout.

Not tested: the page in a native host, long sessions, touch.

## What was changed

- `PluginProcessor.cpp`: no editor with `ZLSPECTRUMEQUALIZER_HEADLESS`. `module.wasm` plays and has no editor, `ui.wasm` holds a
  second processor that is only edited and shown.
- `controller.cpp`: a square of the FFT's size is calculated in `float`. In 32 bits it wrapped to 0, and without bands or bypassed the
  plugin was silent from 88.2 kHz on at the highest resolutions.
- `controller.hpp`, `lufs_matcher.hpp`: access to the values that the editor shows and to the controls that it sets, to pass them
  between the two processors.
- `worker_thread.hpp`, `curve_panel`, `response_panel`: the threads that calculate the curves run from the message loop with
  `ZLSPECTRUMEQUALIZER_NO_THREADS`.
- `logo_panel.cpp`: the name in place of the logos with `ZLSPECTRUMEQUALIZER_TEXT_LOGO`.
- `preset_browser`: importing files with `ZLSPECTRUMEQUALIZER_IMPORT_PRESETS`. Presets and groups whose name starts with `~` were
  written outside of the presets' folder.
- `compact_combobox`, `item_tooltip.hpp`: tooltips of menu items without the author's changes to JUCE.

## Licences

- The logos of ZL Audio and of ZL Spectrum Equalizer aren't covered by the AGPL, says the README. They are left out.
- Inter is under the OFL. Its subset is ASCII only: the translated tooltips use a subset of Noto Sans SC (OFL).
- The README credits Material Symbols (Apache-2.0) without saying for which icons.
