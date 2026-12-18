# Tester checklist — Pocket Sampler

For iPhone, iPad, and Mac testers once the Cloudflare link is live.
Microphone recording needs the https link (or localhost) — it will not
work from a downloaded file in most browsers.

## First tap
- [ ] Page loads and the pads are tappable/clickable without zooming
- [ ] First tap/click unlocks audio (demo pattern is audible)
- [ ] No layout overflow in portrait and landscape (iPhone/iPad)

## Speak mode
- [ ] "Record" asks for microphone permission and the level meter moves
- [ ] Recorded voice plays back across all 16 pitch pads
- [ ] Each of the 8 character voices changes the sound audibly
- [ ] Drum kit, Delay / Grit / Space effects all audible
- [ ] 16-step sequencer plays Voice / Kick / Snare / Hat in time

## K.O. mode
- [ ] All 4 groups × 12 pads trigger; voice auto-chops appear after recording
- [ ] Per-pad pitch / filter / attack / decay change the sound
- [ ] Hold-to-perform punch-in effects (Stutter, Crush, Filter, Dub Echo,
      Reverse, 2nd Half) engage while held and release cleanly
- [ ] Pattern sequencer runs; BPM and swing changes take effect

## Mac keyboard
- [ ] Space = transport, Q–I / A–K = pads, Z–N = punch-in effects (K.O. mode)

## Report back
Device + browser + what you tapped + what you expected vs. heard.
Known unverified before first deploy: real microphone capture and
audible output on physical iPhone/iPad hardware.
