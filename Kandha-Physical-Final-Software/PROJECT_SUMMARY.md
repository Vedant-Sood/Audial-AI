# Kandha: project summary for writing the Stage 2 portfolio

**As of 29 November 2026. The Stage 2 portfolio is due 30 November 2026, 5 pm IST.**

This document is self-contained. It's meant for a person or an AI assistant writing or
updating the Kandha design portfolio, who may not have the code. Every number here says how
it was obtained:
- **Measured:** by a script or instrument.
- **Reported:** by the team member who built and tested the hardware, not measured with
  instruments.
- **Simulated:** synthetic audio, a mock stole, or the virtual stole.
- **Estimate:** from datasheets or arithmetic.

Never present a simulated or estimated number as measured.

The sources are in the Audial-AI repository (`github.com/Vedant-Sood/Audial-AI`), branch
**`kandha-demo`**:
- `docs/kandha/FINAL_SUMMARY.pdf` (19 Nov 2026), the source of truth for what Kandha does;
- `docs/kandha/VALIDATION.md` for every measurement;
- `docs/kandha/V2_DESIGN.md` and `docs/kandha/decisions/` for the design and the choices;
- `Kandha-Physical-Final-Software/PORTFOLIO_CHANGES.md` for the sentences that must change.

---

## 1. What Kandha is (unchanged from the Final Project Summary)

**What it is.** Kandha (कंधा, "shoulder") is a cotton or khadi stole that taps the wearer's
shoulder on the side of whoever is speaking. A deaf student who lip-reads can then turn to
the right face in time. A laptop app adds captions in each speaker's colour, notes, and
voice-change cues.

**Context.**
- **Competition:** Hackcessible India 2026 (University of Sheffield, with AssisTech
  Foundation).
- **Team:** Team Resonance, Dhirubhai Ambani International School, Mumbai.
- **Case study:** Vikram, a 21-year-old deaf psychology student who lip-reads and uses
  Indian Sign Language.

**Rules that decide every choice:**
- **Vikram's eyes stay on faces.** What he needs without looking goes to his shoulders as a
  tap. Screens are only for captions he chooses to glance at, and for notes afterwards.
- **Equal access, not extra access.** He gets the notes a hearing classmate could take, never:
  - a full record of what others said;
  - a profile of anyone's emotions;
  - a list of who said what.
- **Law wording:** Kandha is "**designed in line with**" India's Digital Personal Data
  Protection Act, 2023. Never write "complies with". The Rights of Persons with Disabilities
  Act, 2016 makes reasonable accommodation a duty (s. 2(h), s. 3(5)).

**How it works** (final design):
- **Taps:** four tap zones (left shoulder, right shoulder, back of the neck, collarbone at the
  front) from six coin motors.
- **Pads:** five touch pads:
  - L, R, B and F reassign the person speaking now to that side;
  - Q bookmarks what was just said.
- **Modes:** Seminar, Practicum and Do not disturb. Lecture mode was scrapped.
- **Scheduler rules:**
  - speaker taps beat tone cues;
  - at most one tone cue per 3 s, and the same cue at most once per 8 s;
  - a tap older than 1.5 s is dropped;
  - turns shorter than 0.6 s are never tapped;
  - the same voice is never tapped twice in a row;
  - "This is me" is never tapped.

---

## 2. Status at a glance

| Part | Status | Evidence |
|---|---|---|
| Captions (Whisper on the laptop, English and Hindi) | **Built** | Default model is now large-v3-turbo (§5) |
| Who is speaking, tone cues (voice engine) | **Built** | Unchanged |
| Tap scheduler | **Built, unit-tested** | 1.5 s stale drop, rate limits, priorities |
| App window (HTML/JS in Qt WebEngine) | **Built** | UI reworked (§7) |
| Bluetooth link to the stole (bleak, protocol v1) | **Built; paired with the real bench stole** (reported) | §4 |
| Stole firmware (ESP32-S3) | **Built; flashed and running on the bench stole** (reported) | §3 |
| **No full transcript is ever saved** | **Built and proven by test** (new, 22 Nov) | §6 |
| Direction from microphones (audio modes) | **Built** on branch `kandha-demo`: stereo laptop mics working (reported); 4-mic only simulated | §8 |
| Automatic seat map from direction, pad overrides | **Partly built:** direction seats voices in stereo/quad/recorded modes; the default (Mono) is unchanged | §8 |
| Privacy layer (5-minute caption memory, Q-pad bookmarks, redaction, encrypted notes, "off the record") | **Designed, not built** | V2_DESIGN §5–7 |
| Part A (F pad, crosstalk and off-the-record patterns, remove queue and Lecture from the code) | **Designed, not built.** Scrapped features are only *hidden* in the UI | V2_DESIGN §3 |
| Mic pod (4 × INMP441 + MPU-6050) | **Designed, not built.** Pins reserved; algorithm tested on synthetic audio | §3, §8 |
| Phone website, desktop installers, demo/recording mode | **Planned, not built** | `docs/kandha/DEMO_BUILD.md` |
| Native Android app | **Deferred** (decision 0026) | |
| Co-design or evaluation with deaf participants | **Planned, not done** | |

---

## 3. Hardware: the bench stole as built (November 2026)

The Final Summary's hardware table describes the reference design. The bench build differs.

| Item | Final Summary | As built |
|---|---|---|
| Board | ESP32-S3 | **Waveshare ESP32-S3-Zero** (4 MB flash, 2 MB PSRAM); onboard RGB LED (GPIO 21) is the status light |
| Motor switch | AO3400 MOSFET, 100 Ω gate | **2N2222A NPN transistor**, 330 Ω base resistor, 10 kΩ base pull-down; 1N5819 diode across each motor; 47 µF across the supply |
| Motor pins | GPIO 5–8 | **GPIO 8, 9, 10, 11** |
| Battery sense / charge sense | GPIO 9 / — | **GPIO 5 / GPIO 6** |
| Touch pads | L, R, B, F, Q | L, R, B, Q on GPIO 1–4; **F pad not wired yet** |
| Mic pod, 1,200 mAh battery | In the design | **Not built / not fitted** |

**Pins reserved for the mic pod** (decision 0014; not yet proven on hardware):
- F pad: GPIO 7;
- shared I2S clock: 12 and 13;
- microphone data: 14 and 15;
- motion sensor: 44 and 43.

**Motor map, found on the stole with the firmware's `identify` command** (reported, 22 Nov):
- left shoulder = GPIO 10;
- right = GPIO 8;
- back = GPIO 11;
- front = GPIO 9.

So the wiring doesn't follow the default order. The firmware stores the map in flash.
**The front motor (GPIO 9) did not buzz** when last checked. Its repair has not been
confirmed.

**Firmware 0.11:**
- compiles for the S3-Zero at 79% of program space (measured, arduino-cli);
- runs on the bench stole (reported);
- bench tools: `identify` (finds which pin drives which motor and saves it), `hold <gpio>`
  (keeps one motor on, for measuring), `test` (5-second countdown, then taps every zone);
- one-command flashing scripts for Linux, macOS and Windows.

**Not measured on hardware:**
- tap latency;
- whether taps can be told apart;
- battery life;
- weight;
- washing.

These are the Phase 1–3 gates, still to come.

---

## 4. Bluetooth

The real Bluetooth link was first tried on the bench stole on 22 Nov. Two app bugs were found
and fixed:
- the screen kept saying "simulated" after switching to real Bluetooth;
- scan errors were hidden.

The Bluetooth library was also added to the requirements. **After that, the app paired with
the stole and taps reached it** (reported).

The Bluetooth link still carries **only** tap commands, pad presses, battery/status, config
and (later) direction angles: **never audio or words.** The approved wording is "**the stole's
Bluetooth link** carries no audio or words".

---

## 5. Captions: model comparison (measured, 22 Nov)

**Method:**
- a 4-core cloud computer, CPU only;
- 20 English clips (LibriSpeech) and 20 Hindi clips (Google FLEURS);
- the app's own decoding settings.

Each cell is the word error rate, with speed in brackets. Speed is processing time ÷ audio
time; below 1 keeps up with live speech. "Whole" means a full clip at once; "4 s" and "8 s"
are the chunks the app feeds Whisper live.

| Model | English, whole | English, 4 s | English, 8 s | Hindi, whole | Hindi, 4 s | Hindi, 8 s |
|---|---|---|---|---|---|---|
| tiny (old default) | 11.8% (0.04) | 24.6% (0.09) | — | 146.5% (0.05) | 284.3% (0.13) | — |
| small | 8.0% (0.14) | 12.9% (0.28) | 12.5% (0.20) | 71.3% (0.28) | 319.4% (0.93) | 154.6% (0.53) |
| medium | 5.8% (0.33) | 10.7% (0.69) | — | 43.8% (0.61) | 163.9% (1.74) | — |
| **large-v3-turbo (new default)** | **4.2% (0.36)** | 8.9% (0.92) | **5.8% (0.55)** | **29.6% (0.35)** | 105.9% (1.04) | **51.0% (0.62)** |

**Decision:** large-v3-turbo with 8-second chunks is now the default. Speech still splits
earlier at natural pauses.

**Honest limits:**
- **Hindi live captions are still weak:** about one word in two is wrong or extra. Tiny wrote
  Hindi in Latin letters.
- **Indian-accented English was not tested.** The Svarah test set needs a login.
- **No real classroom audio,** and no laptop other than the test computer.

---

## 6. Privacy: no full transcript is ever saved (built 22 Nov, before the deadline)

**The gap found:** the app still had a consent checkbox that saved the whole session and
exported it as web page, text, VTT, SRT or JSON. Also, Audial's desktop window quietly
collected Kandha's captions and offered to save them when it closed. That contradicted the
portfolio's "no full transcript is ever saved".

**Fixed:**
- the consent box, save and every export are removed;
- the server refuses to save or export a Kandha session;
- the desktop window no longer receives Kandha's captions.

**Proven by test (measured):**
- A test runs a whole Kandha session with a marker sentence, while watching every file write
  and network connection. The sentence never reached a file, temporary file, log or
  non-local connection.
- A control test proves the watcher does catch an ordinary save.
- Switching the fix off on purpose makes the tests fail.

**Not built yet:** the 5-minute automatic wipe, bookmarks, redaction, encrypted notes and
"off the record". Until then, captions stay on screen, in memory, for the session.

---

## 7. App screens (built 28 Nov, branch `kandha-demo`)

**Fixes, measured with an automatic layout check:**
- 72 views: every screen and dialog at 1280 × 720, 1920 × 1080, 390 × 844 and 360 × 640,
  with normal fonts and with only Kandha's own fonts;
- **0 views with overlapping text, missing-character boxes or sideways spill.** Before: 51
  of 64;
- Hindi no longer turns into boxes (the Hindi font now ships with the app);
- no flicker: before, the room diagram was rebuilt on every caption, 891 page elements in
  20 s;
- the phone layout fits;
- the accessibility audit (keyboard, focus, contrast, both themes) still passes.

**Changes:**
- **Hidden everywhere in the UI:** Lecture mode, "I want to speak", named emotion estimates,
  and an unverified "98% right speaker" sentence.
- **The Seats screen is now "Who is where?":**
  - a top-down room with You in the middle;
  - a card per voice (colour, shape, name, and how its seat was set);
  - four big side buttons;
  - This is me, rename and Join voices.
- **The live stole display** is visible without scrolling.
- **New Audio test panel:**
  - level meters;
  - a direction dial;
  - "Tap the zone I hear", which taps the heard side every 5 seconds.

---

## 8. Direction from microphones (built 28–29 Nov, branch `kandha-demo`)

**How it works:**
- One method for every microphone setup: GCC-PHAT, comparing arrival times between
  microphones, 300–4,000 Hz.
- The direction finder ignores audio during a tap and for 100 ms after.
- Modes:
  - **Mono** (default: no direction);
  - **Stereo** (two mics: left/centre/right, cannot tell front from behind);
  - **4-sided** (four mics on a square, like the planned pod: all four zones);
  - **Recorded** (simulated test files).
- Direction never overrides a seat set by a pad or by hand. It moves a seat only after two
  turns agree.

**The owner's laptop microphones (measured, 28 Nov).** The laptop has **two** built-in
microphones (`CHANNELS: 2`), not four. 15-second recordings, one talker about 1 m away:

| Talker | Arrival-time difference | Spread |
|---|---|---|
| Left | −4.0 samples (−83 µs) | 0.0 |
| Centre | 0.0 | 0.5 |
| Right | +4.0 samples (+83 µs) | 0.5 |

So the laptop separates left, centre and right cleanly.

**Live test in the app (reported, 28–29 Nov):**
- the Audio test showed the correct side;
- "Tap the zone I hear" tapped the real stole on that side every 5 seconds.

**Simulated accuracy (synthetic rooms, 24 directions, clean / noisy / echo):**

| Setup | Clean | Noisy | Echo |
|---|---|---|---|
| Two mics (left/centre/right) | 92% | 88% | 83% |
| Four mics (all four zones) | 92% | 88% | 88% |

- Four mics found bearings within 0.1–1.0° on average.
- **Every miss was exactly on a 45° zone boundary,** where either neighbouring zone is fair.
- This is an upper bound, not a classroom result.

**A real fix found while measuring:** speech delays had been read about 30% short. A
standard smoothing window fixed it.

**Also simulated, in a real browser:** a synthetic room with voices left, right and front
moved the dial Left → Right → Front. The (mock) stole received the exact tap commands for
each side.

---

## 9. Decisions recorded (all approved)

**0013–0025** (22 Nov):
- the bench hardware (S3-Zero, 2N2222A) and the pin budget;
- the seat map stores bearings, and pads override;
- tap language v2 (new crosstalk 13, off-the-record 14, back-on 15, bookmark-saved 16;
  retired ids never reused);
- the direction characteristic carries angle, confidence, level, **heading** and timestamp;
- one 5-minute caption memory, and no transcript save or export;
- "off the record" detected in the caption text;
- AES-encrypted notes with the OS keystore;
- one shared redaction spec (names, Indian ID numbers with checksums, clinical details only
  when tied to a person);
- the Android host plan, phone captions on-device, one host at a time, and a redacted recap
  wiped with the memory.

**Owner's answers (22 Nov):**
- a new voice with no clear direction gets **no tap**; its caption shows "?";
- a saved bookmark gets one very light tick on the back of the neck;
- Review shows **bookmarks only**;
- **named emotions are removed entirely**;
- clinical details are redacted only when tied to a person;
- Bluetooth microphones on the phone come later, off by default.

**0026–0031** (28 Nov, demo build):
- the phone is a website served by the laptop for now;
- direction runs in the desktop app;
- distributed devices send **loudness only, never audio**;
- **phone → laptop audio stays off** (it would contradict "audio never leaves the laptop");
- local HTTPS with QR pairing;
- Linux packaging as an AppImage.

---

## 10. Portfolio sentences to change before submission

The page numbers refer to the Final Project Summary.

**Must change:**

| # | Page | Current | Change to |
|---|---|---|---|
| A1 | 4 | "Audio never leaves the laptop. Bluetooth carries only 5-byte tap commands, pad presses, battery level and direction angles, never audio and never words." | "Audio never leaves the laptop. The stole's Bluetooth link carries only 5-byte tap commands, pad presses, battery level and direction readings (angle, confidence, level, heading, timestamp), never audio and never words." |
| A2 | 8 | "…Bluetooth carries no audio or words." | "…The stole's Bluetooth link carries no audio or words." |
| A3 | 8 | "Named emotion estimates appear only in Review, off by default, and only at 80% confidence or more…" | Delete. Optionally: "Kandha never names an emotion." |
| A4 | 2 | "…named emotions only on request" | "…Kandha never names an emotion" |
| A5 | 14 | Row "Named emotion estimates: Right 98% when named; named on 4%" | Delete the row (no raw data was found for it either) |
| A6 | 15 | "206 Python and 38 JavaScript tests pass" | Keep as the October figures, or write "256 Python and 48 JavaScript tests pass (Linux, 29 Nov 2026)". Don't attach "Windows installer built in CI" to the new numbers |

**Now true, so keep it:**
- "No full transcript is ever saved."
- "There is no mode that keeps a full transcript."

The evidence is in §6.

**Keep described as "designed", not built:**
- the 5-minute wipe;
- bookmarks;
- redaction;
- encrypted notes;
- "off the record";
- the automatic seat map from the mic pod;
- the mic pod itself.

Keep the line saying "the app and firmware still follow the old behaviour" in part. Lecture
mode and the queue are only hidden in the UI.

**Optional new sentences, all true:**
- "A bench prototype of the haptics has been built (Waveshare ESP32-S3-Zero, six coin motors
  switched by 2N2222A transistors) and paired with the app over Bluetooth; it has not yet
  been measured."
- "On the team's laptop, its two built-in microphones already tell left from right
  (measured: ±83 µs arrival difference for a talker at each side), and the app can seat a
  voice on that side automatically."
- "Captions now use Whisper large-v3-turbo: 4.2% word error on clean English (LibriSpeech)
  and 29.6% on Hindi (FLEURS), measured on a 4-core CPU; Indian-accented English is not yet
  tested."

**Still open in the Final Summary:**
- choose the F pad texture;
- add team member names to the cover;
- run, or describe as planned, the sessions with deaf participants;
- the **98% right-speaker** and **named-emotion** results have no raw data. Don't present
  them as measured.

---

## 11. Must not be claimed

- Any number not in this document or in `VALIDATION.md`.
- That the privacy layer, Part A, the mic pod or the automatic seat map from the pod are
  built.
- That 4-sided direction works on real hardware (it's simulated only).
- That the phone website, desktop installers or demo mode exist.
- That Kandha "complies with" the DPDP Act.
- Anything measured on Indian-accented English, in a real classroom, or with deaf users.
- Battery life, weight, latency over Bluetooth, or wash durability. These are still
  estimates or gates.

---

## 12. Where things are

**Branches:**

| Branch | Contents |
|---|---|
| `main` | The version before this work (`2a32abc`) |
| `Kandha-Physical-Final-Software` | Slice 0 hardware sync, transcript removal, the turbo caption default, firmware tools (`4ae2b81`) |
| `kandha-demo` | Everything above plus the UI rework, audio modes and direction. **The latest; use this one** |

**Key files:**
- `docs/kandha/FINAL_SUMMARY.pdf` (the design);
- `docs/kandha/V2_DESIGN.md` (v2 plan and the approved answers);
- `docs/kandha/DEMO_BUILD.md` (demo build plan);
- `docs/kandha/VALIDATION.md` (all measurements);
- `docs/kandha/decisions/` (0001–0031);
- `docs/kandha/validation/ui-before/` and `ui-after/` (screenshots);
- `firmware/kandha/README.md` (flashing and bench tools).

**Tests** (29 Nov, Linux): Python 256 passed, 1 skipped; JavaScript 48 passed.
