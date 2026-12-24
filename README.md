# Jaw Harp Keyboard

An interactive web app that shows how the harmonics of a jaw harp (Maultrommel, mouth harp, khomus, ooz komuz, Jew’s harp, vargan, vargāns, dambrelis, parmupill, doromb, drymba, Ozark harp, juice harp, đàn môi, morchang, murchunga, guimbarde, mungiga, trompe, isitolotolo, drumbľa, joodse, etc.) map to musical notes and frequencies, with synthesized drone and resonance audio.

**Live demo:** https://blaberus.github.io/jaw-harp-keyboard/

## Features

- **Two modes:**
  - **Notes** — a piano keyboard highlighting the major scale built from harmonics 8–16 of the selected fundamental.
  - **Harmonics** — a scrollable row of harmonics 1–32 (harmonics 8–16 shown by default), with thick dividers marking each new octave.
- **Adjustable fundamental** — pick a note from the dropdown or enter an exact frequency (40–200 Hz, default 98 Hz / G2) and audition it with the play button.
- **Simulated jaw harp sound** — built with the Web Audio API; toggle **No drone** to isolate the resonant overtone.
- **Lesson numbering & markers:**
  - Large numbers reference [Irina Bogatyryova’s jaw harp lessons](https://youtube.com/playlist?list=PLvCoqmSlNJVqqKYldDpgp_NtMvSWzs2ct&si=jIXFOMJlie2KulSb) (in Russian).
  - Small numbers indicate the harmonic number.
  - `~` marks an approximate pitch match.
  - `?` marks a noticeable deviation (more than 25 cents from the nearest equal-tempered note).
  - `×` above a number indicates a closed glottis.
- **Pitch readout** — shows the exact frequency, corresponding harmonic/lesson number, nearest note, and deviation in cents.
- **Bilingual UI** — instant switch between English and Russian.
- **Light & dark theme** — follows your system color scheme automatically.
- **No dependencies or build step** — runs as a single self-contained HTML file (`jaw-harp-keyboard.html`).
- **Installable PWA & offline support** — when opened over HTTPS (such as GitHub Pages), it can be installed as an app and used offline.

## Usage

Open the [live page](https://blaberus.github.io/jaw-harp-keyboard/) in any modern browser, or download and open `jaw-harp-keyboard.html` locally.

## Files

- `jaw-harp-keyboard.html` — the complete application (HTML, CSS, JS, and Web Audio synth).
- `index.html` — redirect to `jaw-harp-keyboard.html` for GitHub Pages.
- `manifest.webmanifest` — web app manifest for PWA installation.
- `sw.js` — Service Worker for offline caching.
- `icons/` — app icons (`icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`).
- `LICENSE` — MIT License.

## License

Released under the [MIT License](LICENSE).
