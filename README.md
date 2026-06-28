# Pro54 — for Amorph

A **faithful, complete** port of the official Cmajor **Pro-54** (a Cmajor port of the
Native Instruments **Pro-53** / Prophet-5-style synth) so it runs as an **Amorph
instrument** plugin.

> Original source: <https://github.com/cmajor-lang/cmajor/tree/main/examples/patches/Pro54>

**Nothing in the synth was simplified or removed.** All **73 parameters**, the full
synthesis engine (dual oscillators with sync + PWM, mixer, noise, the multi-version
resonant filter, filter & amplifier envelopes, LFO, poly-mod, wheel-mod, glide,
unison, the built-in delay effect), and the entire **factory preset bank** (~140
programs) are preserved.

## Files

| File | What it is |
|---|---|
| `Pro54.cmajor` | The DSP — the original Cmajor engine, **verbatim**. All 73 parameters intact. |
| `Pro54UI.js` | The GUI — the original multi-file Cmajor GUI **bundled into one self-contained file** (Amorph's single-file UI rule). |
| `Pro54.cmajorpatch` | Amorph manifest linking DSP + UI, window `1143×537`, `isInstrument`. |
| `icon.png`, `thumbnail.png` | Original artwork, verbatim. |

## What changed — and only because Amorph requires it

The DSP is **unchanged**. The original GUI was a multi-file ES module with a worker
and loose image assets; Amorph loads exactly **one DSP file + one UI file** (no
imports, no worker, no loose assets), so the *packaging* was adapted — not the
behaviour:

1. **Single-file UI.** The image-strip control helper, the full factory preset bank,
   and the MIDI-CC mapper were **inlined** (no `import`/`export`). `Pro54UI.js` has
   zero external dependencies.
2. **Embedded artwork.** All 13 panel bitmaps are embedded as base64 data URIs, so the
   UI needs no separate asset files. `getResourceAddress()` was redirected to these.
3. **No worker.** Amorph runs no patch worker, so the worker's jobs now happen in the
   UI: applying a preset's parameter values, mapping incoming **MIDI CC** to
   parameters (built from the DSP's `cc:` annotations via the status listener), and
   handling **program-change** messages. Preset *selection* (dropdown, 7-seg display,
   bank/file/program buttons) is fully functional. "Record" snapshots the current
   values into the in-memory bank; cross-session persistence is left to Amorph's own
   `.amorph` presets.
4. **Light DOM, not Shadow DOM.** Amorph's own UI rules forbid `attachShadow()`
   (it breaks the host's body-level scroll suppression — see dev-kit
   `03_UI_WEBCOMPONENT.md`). The view now builds with `this.innerHTML`; the
   `:host` rule became a `pro54-patch-view` rule and `html, body { overflow: hidden }`
   was added.
5. **Dynamic CSS `zoom` instead of static `transform: scale()`.** The dev-kit's
   field-tested Amorph scaling recipe (`07_SCALING.md`): the 762×358 chassis is scaled
   with CSS `zoom` computed in JS to fit the window, the host element is sized from
   `innerWidth/innerHeight`, and the host's effective render scale (`eff` ≈ 0.9, which
   Amorph applies invisibly) is **measured live and compensated** — driven on
   `resize` + a 250 ms timer + a `ResizeObserver` on `<html>`. The original static
   `transform: scale(1.5)` clipped the panel and never adapted to the real WebView
   size. Host-wrapper scrollbars are killed (CSS + a walk-up that forces
   `overflow:hidden`).
6. **Keyboard fallback.** Uses `patchConnection.utilities.PianoKeyboard` when the host
   provides it (it does in Cmajor/Amorph), and falls back to a built-in on-screen
   keyboard otherwise — so the panel is always playable.
7. **Incoming-MIDI hook.** Wired to both the standard `addEndpointListener("midiIn")`
   and Amorph's `window.__amorphProcessMidi` global, so keyboard/wheel/MIDI-LED
   highlighting works either way.

The original GUI sources are **not vendored** here (the single-file rule) — clone the
upstream repo above to study them.

## Note on the parameter count

The Amorph dev kit documents 50 parameters as the *safe* number but explicitly says
it is **not a hard cap** ("a real shipped plugin runs 80+ parameters fine"). Pro54's
73 parameters are kept in full. They use the original descriptive endpoint names
(e.g. `FilterCutoff`, `OscAFreq`) rather than `param1..paramN`; the `param1..paramN`
scheme is a dev-kit *convention* for preset-contract stability, not an Amorph
requirement, and keeping the real names preserves the exact DSP↔UI wiring of the
original.

## Validation

- `preflight.py`: UI lint **0 errors**; DSP lint **0 errors** (8 stylistic warnings in
  the verbatim upstream engine, e.g. prefix `++` in `for` headers — left untouched for
  fidelity).
- The one UI warning (`has-request-value`) is a false positive: the controls *do*
  request values, via optional-call syntax (`requestParameterValue?.(id)`) that the
  linter's regex doesn't recognise.
- Cross-checked manually: **all 73 DSP parameters map 1:1 to a UI control**, no
  dangling bindings.
- The dev-kit endpoint parser reports "0 parameters" only because the params live in
  the `Engine` sub-processor exposed through `input engine.*`, which the static parser
  doesn't follow — Amorph's JIT compiler reads them correctly.

## Using it in Amorph

Load as an **Amorph Instrument** (MIDI in → audio out). Open Build mode, paste
`Pro54.cmajor` into the DSP tab and `Pro54UI.js` into the UI tab (or load the patch
folder), then **Compile**.
