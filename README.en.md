**English** | [简体中文](README.md)

# DOT — Directly Optimized TactileDots

DOT turns text into raised braille labels for 3D printing. Enter Chinese characters, Latin letters, digits, or common symbols, review the dots and readings, then export G-code or STL.

| Edition | How to use it | Download and notes |
|---|---|---|
| **Windows desktop V1.25** | Download and double-click. Runs offline on 64-bit Windows 10 or 11 without installing Python. | [Download DOTv1.25.exe](https://github.com/raymondzoufangzhen/DOT/releases/download/v1.25/DOTv1.25.exe) · [Release notes](https://github.com/raymondzoufangzhen/DOT/releases/tag/v1.25) |
| **Python web V1.3** | Open a deployed DOT web service. The GitHub archive contains the browser client; translation and export require the same-origin Python backend. | [Separate web release](https://github.com/raymondzoufangzhen/DOT/releases/tag/v1.3) · WorkBuddy URL pending verification |

## Print your first label

1. Open Settings, choose your actual printer, and check both temperatures. The defaults of **240 °C / 75 °C** are for PETG; adjust for other materials.
2. Enter text and review the live dots and any ambiguous readings. The desktop edition supports manual pinyin entry; the web edition offers candidate readings. If the label exceeds the bed, check the text retained in the preview.
3. Export **G-code** for the selected printer or **STL** for further work in a slicer.
4. Before the first print, verify the start and end macros against your firmware, then print a small sample and check that its dots are legible by touch.

## What changed

- **V1.25 desktop** retains the original settings dialog, printer selector, and editable pinyin. It brings over verified GF 0019-2018 §12 word boundaries. When the label is too long, DOT retranslates from the longest possible prefix and checks both printable width and depth.
- **V1.3 web** uses a Python service for translation and export. It has automatic dot preview, a settings dialog, and a confirmation before exporting clipped text. The GitHub ZIP contains browser files and a usage note. Opening `index.html` directly does not provide translation. The online URL will be added after verification.

## Printers and limits

- Includes **239 printer profiles**, primarily for Klipper and the documented Bambu Lab models. Klipper requires `[gcode_arcs]` and `[exclude_object]` in `printer.cfg`; the design assumes a 0.4 mm nozzle. Marlin and RepRapFirmware are outside the current support scope.
- Profile checks and generated-file validation do not replace a physical test print. Verify macros and printable area when changing printer or firmware. Standard and jumbo dot sizes are available.
- To report a problem, open an [issue](https://github.com/raymondzoufangzhen/DOT/issues) with the version, printer, firmware, steps to reproduce, and any relevant macros.

## Project material and earlier versions

- [Bilingual project presentation](https://raymondzoufangzhen.github.io/DOT/DOT_Swiss_EN.html)
- [V1.23 pinyin controls](docs/README-v1.23.en.md) · [V1.22 printer and macro checks](docs/README-v1.22.en.md) · [All releases](https://github.com/raymondzoufangzhen/DOT/releases)

## License

DOT is closed source, all rights reserved. Free for personal, teaching, and other non-commercial use; unmodified copies may be shared free of charge. Modified redistribution, decompilation, reverse engineering, and commercial use are not permitted. See [LICENSE](LICENSE) for the full terms.
