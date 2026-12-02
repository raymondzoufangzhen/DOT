**English** | [简体中文](README.md)

# DOT — Directly Optimized TactileDots

[![DOT presentation preview — cover / machine profiles / closing (EN)](docs/assets/presentation_preview_en.jpg)](https://raymondzoufangzhen.github.io/DOT/DOT_Swiss_EN.html)

**Want a quick overview first?** Click the cover to open the [16-page bilingual presentation](https://raymondzoufangzhen.github.io/DOT/DOT_Swiss_EN.html) — navigate with ←/→ arrow keys, switch EN/CN at the bottom-right corner.

> The name is the structure:
> **Directly** — help itself becomes effortless. Volunteers need no braille or slicing expertise: pick a printer, type text, get a printable file — the act of helping is low-barrier too.
> **Optimized** — for the fingertips of the helped. Purpose-built slicing makes the braille dots form and read better under 3D printing; this layer serves the blind reader's experience.
> **TactileDots** — the direct carrier. Touchable braille dot labels, one by one.

Turns text into braille G-code that can go straight to a 3D printer — English letters, digits and common symbols are supported, and even Chinese characters, so you can print braille labels in English or Chinese. Built for Klipper and Bambu Lab platforms, with 239 printer profiles included, so volunteers without braille or slicing experience can help produce touchable labels for blind readers.

Type text → preview the dots live → export G-code → send it to the printer.

---

## Download

**Browse [Releases](https://github.com/raymondzoufangzhen/DOT/releases) for all builds.** DOT is updated release by release; each version keeps its own build and documentation.

| Product line | Version | Download and notes | Use |
|---|---|---|---|
| Web app | V1.3 | [Use it online](https://dot-web-358202-4-1318478150.sh.run.tcloudbase.com/) · [Release notes](https://github.com/raymondzoufangzhen/DOT/releases/tag/v1.3) | Browser access; dictionaries and rules are updated centrally on the server, ready to use in the browser. |
| Windows desktop | V1.25 | [Release notes](https://github.com/raymondzoufangzhen/DOT/releases/tag/v1.25) · [Download DOTv1.25.exe](https://github.com/raymondzoufangzhen/DOT/releases/download/v1.25/DOTv1.25.exe) | Offline transcription and G-code/STL export; more consistent difficult terms and better long-label fitting. |
| Windows desktop | V1.23 | [Notes](docs/README-v1.23.en.md) · [Download](https://github.com/raymondzoufangzhen/DOT/releases/download/v1.23/DOTv1.23.exe) | Editable pinyin labels and reading choices. |
| Windows desktop | V1.22 | [Notes](docs/README-v1.22.en.md) · [Download](https://github.com/raymondzoufangzhen/DOT/releases/download/v1.22/DOTv1.22.exe) | 239 printer profiles and broader compatibility. |
| Windows desktop | V1.21 | [Notes](docs/README-v1.21.en.md) · [Download](https://github.com/raymondzoufangzhen/DOT/releases/download/v1.21/DOTv1.21.exe) | Faster startup and pre-export checks, more consistent dots. |
| Windows desktop | V1.2 | [Notes](docs/README-v1.2.en.md) · [Download](https://github.com/raymondzoufangzhen/DOT/releases/download/v1.2/DOTv1.2.exe) | Available for users who need this build. |

Both editions are checked against multiple current official standards and related guidelines, with dictionaries expanded and reviewed through authoritative references and real-world feedback. In repeated checks, word division and reading choices for common difficult terms became more consistent, and the printed dots matched expectations more closely. V1.3 updates are delivered through the online service, while V1.25 remains fully offline and does not include this server-side update. See the release notes for each version.

> **V1.3 interface update**: the web app's controls and preview have been thoroughly refined. The input field tells you up front how many characters, cells and millimetres the current printer can print; when the label is too wide, it shows a printable prefix marked "[over limit]" while keeping your full text intact. Hanzi and pinyin are enlarged together, set at equal height and aligned cell by cell; ambiguous polyphonic readings are marked in yellow and readings you've changed by hand in a green dashed outline. Pinyin can be edited in place, character by character, and invalid readings are rejected. The printer picker is now two-pane (brands on the left, models on the right, searchable and auto-scrolled to your current machine); cell counts, dimensions and the legend sit beside the Settings button; and the settings dialog uses a frosted-glass background with horizontal pinyin options in a more compact layout. Longer labels shrink only the dot matrix — text stays readable and can be scrolled inside the preview card when needed. Light and dark themes follow the system. No installer or page files are needed for the web app.

> **V1.23 notes**: the dot preview now has editable pinyin labels. Polyphonic characters with competing readings always show full pinyin plus a numeric tone; other Chinese characters stay hidden until clicked. Click again to cycle through **all** candidate readings of a polyphonic character (e.g. 长 zhǎng → cháng); single-reading characters do not cycle — click the pinyin itself to type a reading. A new setting offers *minimal* vs *full* annotation, where full mode shows every pinyin while keeping ambiguous polyphonic characters highlighted in yellow. Once a reading is chosen, the preview, G-code and STL stay in sync. See the [V1.23 notes](docs/README-v1.23.en.md).

Single-file portable build. No installer and no extra runtime libraries. Copy it anywhere and double-click.

> If Windows SmartScreen blocks the first launch, click *More info* → *Run anyway*. The executable is not code-signed, which is the normal prompt for unsigned binaries.

---

## Features

- **Braille conversion for mixed text**: English letters (a–z with capital/small signs), digits (number sign + a–j) and common punctuation / math symbols map directly; even Chinese characters are supported, following the current national braille standard with tones applied by rule and polyphonic characters using their most common reading — English and Chinese labels are both supported, including mixed text.
- **Dome-shaped dots**: each dot is a dome rather than a cylinder, which forms reliably under a 0.4 mm nozzle, gives a crisp tactile feel and does not slip under the finger.
- **Two size presets**: the standard preset for everyday reading; a *jumbo* preset with roughly 1.4× larger dot spacing and dot diameter for teaching, demonstrations, or wherever a larger cell is needed.
- **Base plate and nozzle wipe included**: the base plate, inter-layer wipe path and object-exclusion commands are generated together, so the export is already a complete printable file.
- **G-code export, STL optional**: print the G-code directly; export STL when you need further processing.
- **"6 processes" test coupon**: a built-in calibration part for comparing forming quality on your own machine and dialling in its parameters.
- **GUI**: live dot preview, character limit computed from the current machine's printable width, Chinese/English interface, light/dark theme following the system.
- **Editable pinyin labels**: polyphonic characters with competing readings always show full pinyin plus a numeric tone. Other Chinese characters keep a transparent placeholder until clicked; click again to cycle through **all** candidate readings of a polyphonic character (e.g. 长 zhǎng → cháng). Single-reading characters do not cycle tones — edit the pinyin itself when needed. The dot pattern, G-code and STL all follow the selected reading.

---

## Supported printers

**239 machines across 47 brands**, including Creality, Elegoo, Voron, Sovol, Anycubic, Flashforge, Snapmaker, Bambu Lab, QIDI, RatRig, TwoTrees, FLSun, Cubicon and Vivedino.

Prerequisites:

| Item | Requirement |
|---|---|
| Firmware | Klipper firmware (relies on `SET_VELOCITY_LIMIT`, `EXCLUDE_OBJECT`, G2/G3 arcs, M83 relative extrusion); Marlin / RRF are not supported yet |
| Build volume | Printable width and depth both ≥ 150 mm |
| Nozzle | 0.4 mm |

Bambu Lab P1P / X1 / A1 / A1 mini / H2D go through the vendor's own channel: raw G-code can be submitted via Bambu Connect or LAN developer mode.

Marlin, RepRapFirmware and Repetier machines are not supported.

---

## Usage

1. Double-click the Windows desktop build you downloaded (for example, `DOTv1.25.exe`)
2. **Settings → Printer** → pick your machine in the dialog that opens (brands on the left, models on the right, with search)
3. Type your text and check the dot layout and line count in the preview; click a Hanzi to reveal its pinyin (polyphonic: cycle readings), or click the pinyin itself to edit it
4. Export, then copy the G-code to the printer

**For a first run, print the "6 processes" test coupon first** and confirm Z-offset and flow before printing real content; braille dots are far more sensitive to first-layer height than ordinary models.

---

## Default temperatures

The program ships with **240 °C nozzle / 75 °C bed**, and those values are set up **for PETG**.

| Material | Nozzle | Bed |
|---|---|---|
| **PETG** (default) | 240 °C | 75 °C |
| PLA | 200–210 °C | 55–60 °C |

**Lower the temperature before printing PLA.** At 240 °C PLA strings and oozes, and a 75 °C bed makes it elephant-foot and cling to the plate. Both values are editable in the settings window; the accepted range is 180–260 °C nozzle and 0–100 °C bed.

### Why PETG is the default

This program outputs **thin, small braille labels with little text**: typically signage in outdoor public areas, and also labels stuck up in everyday indoor settings. Outdoors, resistance to sun and moisture matters; indoors, low odour and easy availability matter more. The labels are thin, small and quick to print, so reliability takes priority over material cost. PETG is the default on a "widest coverage" basis: it resists water and weathers better than PLA, is tough enough to bend rather than snap under impact, and hard enough for repeated fingertip contact; it prints without warping, gives off little odour, and needs neither an enclosure nor extra ventilation. The 240 °C / 75 °C default sits in its normal range, so it works out of the box — covering both outdoor and indoor use.

That does not make PETG the best choice in every situation. For specific needs, other materials have real advantages:

- **PLA** is the easiest to print and comes in the widest range of colours, good for indoor household labels and quick prototypes; but it is brittle — it tends to split along layer lines or shatter on impact — and weathers poorly, with sunlight and humidity accelerating hydrolysis. It is a poor fit for labels left outdoors in public areas.
- **TPU** is elastic in a way PETG cannot be, suited to labels that must bend or stick to uneven surfaces; but it is demanding on the feed mechanism. This program targets standard Klipper machines and does not adapt the feeder.
- **ABS** is stronger and more heat-resistant than PETG, but has largely given way to it in the consumer market, with fewer brands and colours, and its fumes require ventilation or an enclosure in both public and indoor spaces.
- **ASA** beats PETG on UV and heat resistance, making it the best match for labels under long-term outdoor sun — which is exactly the public-area use case; but it usually needs a 90–110 °C bed, at or beyond this program's 100 °C ceiling, plus an enclosure and ventilation. The material fits the scene, but the program's temperature range cannot reach it; if you do need ASA, tune the settings yourself and mind the ventilation.

Since no single material suits every situation, the program defaults to PETG for the common case while leaving the nozzle and bed temperatures editable, so you can set them to the normal range of whatever material you choose (see the PLA example above). Other materials (wood-fill, carbon-fill and so on) are likewise only exposed through the temperature fields, to be set by yourself.

---

## Caveats

1. `printer.cfg` must enable `[gcode_arcs]` and `[exclude_object]`. This is a hard prerequisite — the program can only warn, it cannot set this for you.
2. Seven profiles were manually checked against a real `printer.cfg`. A further **68 profiles** have their start/end macros cross-checked across two or more independent vendor presets (21 of those match the macros the program emits line for line; 5 overlap with the manually checked set), for a combined coverage of 70 profiles. The printer picker shows the check level. **Cross-checking only proves agreement between presets — it does not replace checking your actual `printer.cfg`**, since macro signatures differ between firmware versions.
3. The nozzle is fixed at 0.4 mm. Switching to 0.6 / 0.8 mm would ruin the dot shape, so the option is not offered.
4. The built-in self-check only guarantees internal consistency of structure, temperature, coordinates and extrusion budget. **It does not replace calibration on the machine.**
5. Bambu's `.gcode.3mf` packaging has not been tested on hardware. Confirm with the vendor slicer that the file channel accepts raw G-code before relying on it.

---

## Version

**V1.23**

- Preview pinyin labels are now clickable: polyphonic characters cycle through every candidate reading on each Hanzi click; single-reading characters only reveal their pinyin and are edited by hand.
- A new **Minimal / Show all** setting controls pinyin visibility: Show all keeps every reading visible while ambiguous polyphonic characters stay yellow-highlighted. The selected reading flows through the same conversion path for preview, G-code and STL.
- Eleven regression tests bring the automated suite to **67 passing tests**; all seven EXE self-check samples pass.

**V1.22**

- Printer pool grows to **239 machines across 47 brands**: fixed the printable-area string parser that silently dropped 12 Klipper machines, and added 13 more machine profiles
- Every new profile passes the built-in self-check (239/239). When a converted start block is empty, a neutral heating/homing skeleton is used instead of sending `START_PRINT` to machines that do not define it
- Printer support now covers more platforms. Existing Klipper workflows stay unchanged; compatibility differences are reported clearly instead of producing files that might not be supported.
- Output for the original 214 machines remains unchanged. Window title reports V1.22
- Verification coverage grows from 7 to **70 machines**, using several official manufacturer references. The printer picker shows the verification level; the information is for reference before printing.

Other versions:

| Version | Notes | Docs | Build |
|---|---|---|---|
| **V1.23** | Editable pinyin labels in the preview | [README-v1.23.en.md](docs/README-v1.23.en.md) | `DOTv1.23.exe` |
| V1.22 | 239 printer profiles, broader compatibility | [README-v1.22.en.md](docs/README-v1.22.en.md) | `DOTv1.22.exe` |
| V1.21 | Faster first key and pre-export checks, more consistent dots | [README-v1.21.en.md](docs/README-v1.21.en.md) | `DOTv1.21.exe` |
| V1.2 | 214-printer pool, dynamic character limit, dedicated printer window, Chinese/English UI | [README-v1.2.en.md](docs/README-v1.2.en.md) | `DOTv1.2.exe` |

---

## Feedback

If something fails, a machine profile doesn't fit, or a macro doesn't match, please open an [issue](https://github.com/raymondzoufangzhen/DOT/issues) and include the machine name plus the corresponding `START_PRINT` / `PRINT_END` macro definitions from your `printer.cfg` so it can be traced.

---

## License

Closed source, all rights reserved. Free to use for personal, teaching and other non-commercial purposes; unmodified copies may be shared free of charge; redistributing modified versions, decompilation, reverse engineering and any commercial use are not permitted.

See [LICENSE](LICENSE) for the full terms, which govern.

Dot positions follow the current national braille standard and related guidelines; dictionaries and transcription results are reviewed and expanded through authoritative references and real-world feedback.
