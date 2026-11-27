# Patch Companion

**[▶ Open the app](https://shoogaze.github.io/patch-companion/)**  ·  works in the browser, installs to the Home Screen

[Producer Companion](https://github.com/SHOOGAZE/producer-companion) &nbsp;·&nbsp; [Sequential Companion](https://github.com/SHOOGAZE/sequential-companion) &nbsp;·&nbsp; **Patch Companion** &nbsp;·&nbsp; [Chord Companion](https://github.com/SHOOGAZE/chord-companion)

A single-file mobile web app that writes patch recipes for hardware synths as a card of knob positions from 0 to 10, in the Companion look: Braun-notebook monochrome, one orange lamp, IBM Plex type, dot-matrix logo.

It does not play the patch and it is not an editor. It gives you a starting position for every knob of the real panel, which you set by hand on your own synth.

<!-- Demo: in the GitHub editor, drag extras/demo.mp4 here; it is uploaded and plays inline. -->

## Features

- **Models**: 50 synths from 10 brands (Sequential, Dreadbox, Moog, Korg, Roland, Behringer, Arturia, Novation, Elektron, Yamaha). Each card follows the real panel layout of that machine: its oscillators, filter, envelopes, LFOs and effects, with the control names printed on the synth
- **FM mode**: Digitone II, Volca FM2, opsix, reface DX and DX7 get an FM card with algorithm, operator ratios, levels and envelopes instead of a filter
- **Sound types**: pad, bass, lead, pluck, keys, drone and FX, each with its own rules for envelopes, filter and modulation
- **Moods**: warm, dark, bright, dreamy, dirty, aggressive, calm, evolving, dry. A mood bends the recipe on four sliders (brightness, movement, grit, space)
- **Locks and drift**: pin the oscillators, filter, envelopes, LFO or effects, then Mutate the rest at SOFT, MID or WILD drift
- **Seed codes**: every card has a code like `T5-1000015SN`. Paste it on any device to get the same patch back; −1 / +1 step through neighbours
- **Card**: knob dials with values, drawn envelope shapes, LFO routing, a text version to copy
- **Share and print**: every card exports as a **PNG picture** (on a phone it opens the system Share sheet) and prints as a clean one-page A4 sheet
- **Saved**: keep cards on the device and reload them later
- **Fidget**: triple-tap the logo for the Filter Fidget, a cutoff and resonance toy: drag a finger over the XY pad and hold a saw note through the low-pass, or patch cables to jacks
- **Installable**: add to the Home Screen and it works offline (PWA)

On tablets and desktops the card spreads its rails over two columns and opens the text version below it, so the whole patch fits on one screen.

Interface in RU / EN · light, grey and dark skins · scope-style boot screen · phone, tablet and desktop layouts.

The values are starting points built from public panel specs, not measured against the real instruments. Your ears decide.

## Screenshots

<p align="center">
  <img src="screenshots/01-boot.png" alt="Boot" width="23%">
  <img src="screenshots/02-generator.png" alt="Generator" width="23%">
  <img src="screenshots/03-card-take5.png" alt="Take 5" width="23%">
  <img src="screenshots/04-card-juno.png" alt="Juno-106" width="23%">
</p>
<p align="center"><sub>Boot &nbsp;·&nbsp; Generator &nbsp;·&nbsp; Take 5 &nbsp;·&nbsp; Juno-106</sub></p>

<p align="center">
  <img src="screenshots/05-card-fm.png" alt="FM card" width="23%">
  <img src="screenshots/06-moods-locks.png" alt="Moods and locks" width="23%">
  <img src="screenshots/07-dark.png" alt="Dark skin" width="23%">
  <img src="screenshots/12-fidget.png" alt="Fidget" width="23%">
</p>
<p align="center"><sub>FM card &nbsp;·&nbsp; Moods and locks &nbsp;·&nbsp; Dark skin &nbsp;·&nbsp; Fidget</sub></p>

### Share as a picture, print on A4

<p align="center">
  <img src="screenshots/08-share-png.png" alt="Shared PNG" width="28%">
  <img src="screenshots/10-print-a4.png" alt="A4 print" width="31%">
</p>

### Desktop and tablet

<p align="center">
  <img src="screenshots/09-desktop.png" alt="Desktop" width="65%">
  <img src="screenshots/11-tablet.png" alt="Tablet" width="29%">
</p>

## The Companion family

Four single-file apps in one design language. Each answers one question about a track and works on its own.

| App | Question | What it does | Live |
|---|---|---|---|
| [Producer Companion](https://github.com/SHOOGAZE/producer-companion) | What is the track? | genre, tempo and mood → concept, structure, names | [open](https://shoogaze.github.io/producer-companion/) |
| [Sequential Companion](https://github.com/SHOOGAZE/sequential-companion) | What is the beat? | pattern cards for 16-step sequencers | [open](https://shoogaze.github.io/sequential-companion/) |
| **Patch Companion** (this one) | What is the sound? | knob-position cards for 50 hardware synths | [open](https://shoogaze.github.io/patch-companion/) |
| [Chord Companion](https://github.com/SHOOGAZE/chord-companion) | What are the chords? | chord and harmony teacher to keep next to a synth | [open](https://shoogaze.github.io/chord-companion/) |

### How they link

Every app has a row at the bottom, `PRODUCER · SEQUENTIAL · PATCH · CHORD`. Following it carries the current choice along:

| From | To Producer | To Sequential | To Patch | To Chord |
|---|---|---|---|---|
| **Producer** | — | genre | mood, sound type | genre, tempo, key, mode |
| **Sequential** | genre, tempo | — | mood, sound type | genre, tempo |
| **Patch** | — | — | — | sound type |
| **Chord** | progression's genre, tempo | progression's genre | mood or sound type | — |

Chord sends this from its Harmony screen (the sound type from the Synthesis lab). A dash means the app simply opens.

## Run

Live build: https://shoogaze.github.io/patch-companion/

Open `index.html` in a browser. No build step. For GitHub Pages: Settings → Pages → deploy from branch `main`, root.

**Install on iPhone:** open the site in Safari → Share → Add to Home Screen. It then runs full-screen and offline. Keep `manifest.webmanifest`, `sw.js` and the `icons/` folder next to `index.html`.

## License

[MIT](LICENSE) © 2026 Kirill Kinderhart
