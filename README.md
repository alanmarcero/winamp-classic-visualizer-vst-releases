# Winamp Classic Visualizer

Spectrum analyzer and oscilloscope modeled on Winamp's classic 76 x 16 main-window visualizer as a VST3 plugin. Audio passes through untouched while the editor renders classic Winamp spectrum bars and oscilloscope traces.

[Download latest release](https://github.com/alanmarcero/winamp-classic-visualizer-vst-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![Winamp Classic Visualizer spectrum analyzer view](docs/screenshots/preview.png)

## Features

- Zero-latency audio passthrough for mono and stereo DAW tracks.
- Left-click the visualizer to cycle between Spectrum analyzer, Oscilloscope, and Disabled; right-click or press **Visualizer Options & Themes** to open the options menu.
- Spectrum analyzer with Normal, Fire, and Line coloring, Thick or Thin bars, Show peaks toggle, and 5-step bar and peak falloff speeds (Slowest to Fastest).
- Oscilloscope with Dots, Lines, and Solid trace styles.
- Selectable refresh rates of 70, 35, 23.3, and 17.5 fps, listed under Winamp's labels: Full (70 fps), Half (35 fps), Quarter (18 fps), and Eighth (9 fps).
- Custom `viscolor.txt` skin palette loading, default Winamp palette, integer window zoom from 1x to 10x, and DAW session recall plus host automation for display controls.

## Screenshots

Oscilloscope mode (Lines style):

![Winamp Classic Visualizer oscilloscope view](docs/screenshots/oscilloscope.png)

## Installation

Recommended: install and keep the plugin updated with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest).

Manual install on Windows x64:

1. Download `WinampClassicVisualizer-VST3-Windows.zip` from the [latest release](https://github.com/alanmarcero/winamp-classic-visualizer-vst-releases/releases/latest).
2. Extract `Winamp Classic Visualizer.vst3` into `C:\Program Files\Common Files\VST3\`.
3. Rescan VST3 plugins in your DAW.

Standard VST3 folders if installing on other platforms:

| Platform | Format | Default folder |
| --- | --- | --- |
| Windows | VST3 | `C:\Program Files\Common Files\VST3\` |
| macOS | VST3 | `~/Library/Audio/Plug-Ins/VST3/` |
| Linux | VST3 | `~/.vst3/` |

## Platform status

All plugins in this suite are in beta. Prebuilt release downloads currently ship Windows x64 VST3 binaries; macOS and Linux release builds are not kept up to date yet. Releases are unsigned, so Windows SmartScreen may ask for confirmation on first load. Features and UI layouts can change between releases.

Source code is available at [alanmarcero/winamp-classic-visualizer-vst](https://github.com/alanmarcero/winamp-classic-visualizer-vst).

## Provenance and private use notice

Ported from Winamp's classic visualizer behavior in the Winamp source release, which is licensed under the Winamp Collaborative License 1.0 (private use only; prohibits distribution of modified versions). Private use only. JUCE remains under its own license.
