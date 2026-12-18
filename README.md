# Pocket Sampler

A browser-based pocket sampler with two instruments in one app, inspired by
classic pocket hardware samplers. Original code and design — an homage, not a
port or a copy of any commercial product.

**Live demo:** https://speak-ko-sampler.pages.dev (tester deployment).
Note: `pocket-sampler.pages.dev` already
serves a different song-import sampler app (checked Dec 18, 2026), so this
app needs a different Cloudflare Pages project name — `speak-ko-sampler`
was unresolving when checked and is the proposed name. Do not deploy over
the existing `pocket-sampler` project without confirming whose it is.

## The two modes

- **Speak mode** — a voice sampler in the spirit of the PO-35. Record your
  voice with the microphone (or use the built-in demo voice), play it back
  across 16 chromatic pitch pads, and reshape it with 8 character voices
  (Neutral, Child, Elder, Robot, Helium, Giant, Ghost, Circuit) built from
  formant-style filtering, ring modulation, and vibrato. Includes a
  synthesized drum kit, Delay / Grit / Space effects, and a 16-step
  sequencer (Voice / Kick / Snare / Hat).
- **K.O. mode** — a pad sampler in the spirit of the EP-133 K.O. II.
  4 groups × 12 pads (drums, bass, keys, and auto-chops of your own voice
  sample), per-pad pitch / filter / attack / decay shaping, six
  hold-to-perform punch-in effects (Stutter, Crush, Filter, Dub Echo,
  Reverse, 2nd Half), and its own pattern sequencer.

Both modes share one Web Audio engine and one microphone sample, with
BPM / swing / volume transport and demo patterns pre-loaded.

## Running it

It is a single self-contained page: `index.html`. No build step, no server.

- Open the live demo URL above, or
- serve the folder locally: `python3 -m http.server` then open
  `http://localhost:8000`, or
- just open `index.html` in a browser (microphone recording needs a secure
  context — https or localhost — in most browsers).

Works on iPhone and iPad (touch-first pads, iOS Safari audio unlock on first
tap) and on Mac in Safari or Chrome (full keyboard play: Space for
transport, Q–I / A–K for pads, Z–N for punch-in effects in K.O. mode).

## Roadmap: native Mac app

The web app is the prototype. The path to a proper Mac application:

1. **Wrap (fast):** package the existing web app as a native Mac shell with
   [Tauri](https://tauri.app) (small footprint, WKWebView) — same code,
   real .app bundle, mic permissions via the app entitlement.
2. **Native (full):** reimplement the audio engine in Swift with AVAudioEngine
   for lower latency and Core Audio / AUv3 integration, reusing the mode
   designs and UI layout from this prototype.

## License / attribution

Original work by Jason Brelsford and Muse. Inspired by Teenage
Engineering's pocket operator and EP series hardware; not affiliated with or
endorsed by Teenage Engineering. Product names of the original hardware are
mentioned for descriptive reference only.
