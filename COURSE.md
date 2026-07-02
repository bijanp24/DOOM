# Doom, Determinism & Data: Statistical Cheat Detection in C

A Pluralsight-style course recorded from this repo. Concept slides narrated over PowerPoint;
all code work done live in Vim, in C, in this fork (github.com/bijanp24/DOOM).

**The pitch:** Doom (1993) is a perfectly deterministic simulation, so every playthrough can be
reduced to a stream of 4-byte input records. That makes "did this player cheat?" a statistics
problem: we can never prove a run is clean — we can only fail to reject the null hypothesis
that a human produced it. Same math, same philosophy as detecting AI-generated text.

**What the viewer builds:** `lmpstat`, a C program that parses Doom demo (.LMP) files and runs
a battery of hypothesis tests against them.

---

## Format

- 7 modules, ~25–40 min each, broken into 3–6 clips of 3–8 min (one idea per clip — LMS-friendly cut points).
- Each module gets a PowerPoint deck; speaker notes double as the narration script for the pro-mic pass.
- Screen capture and narration recorded separately: capture Vim/terminal sessions in long takes first, narrate over slides later.

## Module plan

### Module 1 — The Question You Can't Prove (slides only, ~20 min)
1. Hook: "I beat Episode 1 on Nightmare. Nobody can verify that." (Bethesda port records no demos → no data, no test.)
2. Null-hypothesis primer: you never prove clean, you fail to reject at α = 0.05/0.01. Type I vs Type II error.
3. The modern analogy: detecting AI slop. Every token locally plausible; the tell is distributional.
4. Roadmap: the 1997 source → the demo format → signatures vs anomalies → build lmpstat → validate it.

### Module 2 — Reading Carmack: A Tour of the 1997 Source (Vim-heavy, ~30 min)
1. Fork + clone on camera; repo layout (linuxdoom-1.10, sndserv, ipx, sersrc); why it won't build on Windows (X11 i_* layer) and why that doesn't matter for us.
2. Vim-for-C setup clip: ctags, :grep/quickfix, jumping the codebase by subsystem prefix (r_ p_ g_ i_ w_ st_). This clip doubles as standalone Vim content.
3. `m_random.c` — the RNG that isn't random: a fixed 256-byte table, index reset to 0 at every `G_InitNew` (g_game.c:1414). The whole game is a pure function of inputs.
4. The 35 Hz tic loop and `ticcmd_t` (d_ticcmd.h): forwardmove, sidemove, angleturn, buttons — the atom of gameplay.
5. Nightmare mode in code: g_game.c:1416–1436 (respawn, halved monster tics, doubled projectile speed), p_enemy.c:719/738 (no attack cooldown), p_inter.c:96 (double ammo). It's brutal by design — and provably beatable.

### Module 3 — The Demo File: A Complete Record of a Game (mixed, ~25 min)
1. LMP format from the source: `G_BeginRecording` (13-byte header: version, skill, episode, map, flags, players), `G_WriteDemoTiccmd` (4 bytes/tic; note the dropped low byte of angleturn).
2. Live hexdump of a real LMP next to the source in a Vim split. First data: the shareware doom1.wad's built-in attract-mode demos (DEMO1–DEMO3 lumps) — recorded by id themselves in 1993.
3. Determinism → the replay oracle: playback re-simulates from inputs alone (`G_ReadDemoTiccmd`).
4. Tier-1 detection: cheat keystrokes are eaten by ST_Responder and never enter the ticcmd stream — a demo cannot carry IDDQD. Tampered runs desync on honest replay. You detect effects, not tools.

### Module 4 — Signatures vs. Anomalies (slides + short code looks, ~25 min)
1. Doom ships its own SecLists: scrambled cheat sequences (am_map.c:287 — `iddt` as {0xb2,0x26,0x26,0x2e}), the SCRAMBLE macro as 1993 anti-`strings` obfuscation. It leaked anyway; signature lists always do.
2. id's own anomaly detector: TURBOTHRESHOLD (g_game.c:671) — "[player] is turbo!"
3. Closed world vs open world: security must enumerate badness; we can enumerate goodness because the spec is executable (the engine itself).
4. What lists we DO need: labeled corpora, not signatures. Known-legit demos (DSDA archive) to fit H0; known-TAS demos (DSDA's labeled TAS category) to measure power (1−β). Detection vs validation.

### Module 5 — Building lmpstat: Parsing Binary Files in C (live Vim coding, ~40 min)
1. Project scaffold: lmpstat/ dir, Makefile, main.c skeleton. (gcc via MinGW/w64devkit on this laptop.)
2. The header struct: reading bytes safely, signed char pitfalls (forwardmove is signed!), why we don't fread into a packed struct.
3. Streaming the tic records; first output: tic count, run length in seconds (÷35), header report (flag skill mismatches, -nomonsters).
4. Run it on DEMO1–3 from the shareware WAD (mini-clip: WAD directory format from w_wad.c, extracting a lump).
5. C teaching beats along the way: pointers, bounds checking, endianness, hexdump-driven debugging.

### Module 6 — Building lmpstat: The Statistics (live coding, ~40 min)
1. Feature extraction pass: angleturn histogram, forwardmove/sidemove distributions, button-press run lengths.
2. The hard tells: SR50-while-turning counter (near-impossible on real hardware), keyboard-vs-mouse turn signatures (±320/±640/±1280 from the angleturn table vs continuous mouse values).
3. Chi-square goodness-of-fit in C, from scratch (no libs — it's ~30 lines and great teaching material).
4. Input entropy and autocorrelation: humans jitter, tools don't.
5. Fitting null distributions from a reference corpus; emitting per-test p-values.

### Module 7 — Validation, Power, and the Limits of Proof (mixed, ~25 min)
1. Run the battery on labeled data: DSDA verified demos vs DSDA TAS demos. Confusion matrix on screen.
2. Multiple comparisons: Bonferroni / Fisher's method — running 5 tests at α=0.05 isn't α=0.05 anymore.
3. Power analysis: our false-positive rate is α by construction; only labeled positives tell us the detection rate.
4. Closing: a sufficiently humanized TAS is undetectable in principle. We never proved anyone clean — including me. That's not a bug in statistics; that's what statistics is.

---

## Repo layout for the course

```
COURSE.md          this file
linuxdoom-1.10/    the 1997 source (tour target — read-only, we don't modify it)
lmpstat/           the analyzer we build (Modules 5–6)
slides/            one .pptx per module, speaker notes = narration script
demos/             LMP corpus: extracted id demos, DSDA legit + TAS samples
notes/             per-clip shot lists / talking points
```

## Production checklist (before first capture)

- [ ] OBS scene: terminal + Vim, font large enough for 1080p downscale; hide personal info from prompt
- [ ] Vim on-camera config: big font, minimal statusline, `:set nonumber` off/on decision, ctags built for linuxdoom-1.10
- [ ] gcc toolchain on Windows (w64devkit or MSYS2) — verify `make` works before camera
- [ ] doom1.wad (shareware, freely distributable) in demos/; extract DEMO1–3
- [ ] Download 5–10 DSDA verified E1 Nightmare demos + 3–5 labeled TAS demos
- [ ] Chocolate Doom installed for recording our own reference LMPs on Windows
- [ ] Slide decks generated and reviewed (narration script in speaker notes)
