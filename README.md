# PitWall X: a case study

**A telemetry recorder, lap analyser and live audio coach for sim racing, built in Python 3.12 with
only the standard library.**

PitWall X reads the live data that two racing simulators publish, records it without altering it,
and shows where on a lap the time went. While you drive, it can also speak braking cues timed to the
car's actual speed.

![PitWall X report from simulated data](images/report-basic.png)

> **What this repository is.** A write-up with synthetic demonstrations. The source code is not
> published here, because the rights to the game interface definitions it relies on are not settled
> ([details](#what-is-not-here)). Every lap, car and track shown is simulated.
>
> **What is not proven.** The live coach has not been shown to be effective, and there is no evidence
> that PitWall X improves lap times. Neither has been tested.

## At a glance

| | |
|---|---|
| Problem | Lap times say *that* you were slower, not *where*, or whether the difference means anything |
| Built | Recorder, lap and corner analysis, interactive report, live audio coach, reference-lap library |
| Simulators | Assetto Corsa Competizione (ACC) and Le Mans Ultimate (LMU), on Windows |
| Stack | Python 3.12 standard library; plain JavaScript and SVG in the report |
| Tests | 301 automated tests ([results](#test-results)) |
| Status | Alpha; used with the real games on one PC, at one track, with one car |
| Development | AI-assisted ([disclosure](#ai-assisted-development)) |

## Architecture

```mermaid
flowchart LR
  G[Game shared memory] -->|read-only| R[Recorder]
  Y[Simulated sources] --> R
  R --> L[(Raw log)]
  L --> D[Decode, find gaps and laps, self-check]
  D --> T[Corners, time-loss ledger, findings]
  T --> H[Interactive report]
  D --> P[Cue plan]
  G -->|read-only| A[Simulator adapters]
  P --> C[Coach engine]
  A --> C
  C --> O[Audio cues and decision log]
```

Three decisions shaped the design:

1. **Raw data is the source of truth.** The recorder stores the bytes it received, with timestamps
   and checksums. When a decoder turns out to be wrong, old recordings can be analysed again.
2. **The coach knows nothing about any game.** Adapters turn each simulator's data into one common
   frame. The second simulator needed a new adapter and timing changes, not a second coach.
3. **Real-time decisions are deterministic.** The coach uses no network and no language model. The
   same recording always gives the same decisions, so they can be tested offline.

## The coach

The coach counts down to a braking point: three, two, one, BRAKE, TURN, then a beep for the throttle.

```mermaid
flowchart TD
  F[New telemetry frame] --> S{Data fresh, on track, on line?}
  S -->|no| X[Cancel this corner's remaining cues]
  S -->|yes| E[Predict arrival from speed and acceleration]
  E --> B{Driver already braking?}
  B -->|yes| X2[Cancel countdown and BRAKE]
  B -->|no| Q{Due, allowing for lead time and audio delay?}
  Q -->|not yet| F
  Q -->|yes| Z[Play cue, log decision]
```

Staying quiet matters as much as speaking. These are two approaches to corner C6 from the
[decision log](demo/coach-decisions.jsonl) of the synthetic demo:

| Cue | Approach 1 | Approach 3: the simulated driver brakes early |
|---|---|---|
| three | sent at 1,923.9 m | sent at 1,923.9 m |
| two | sent at 1,967.5 m | sent at 1,967.6 m |
| one | sent at 2,011.7 m | sent at 2,011.7 m |
| BRAKE | sent at 2,056.9 m | **cancelled: driver already braking** |
| throttle beep | cancelled: driver already on the throttle | cancelled: driver already on the throttle |

You can [listen to all eight approaches](demo/coach-cues-tones-only.wav). This version uses generated
tones only.

## Demonstrations

All of this comes from PitWall X's own simulator, which drives an invented car around an invented
track.

### Interactive report

Download [demo/report.html](demo/report.html) and open it in a browser. It is one file and needs no
connection. Choose laps, click a corner, or switch to Advanced.

The simulated session contains deliberate faults, and the analysis has to catch them:

| Planted fault | What the report does |
|---|---|
| A 0.3 s hole in the data on lap 4 | marks the lap incomplete and leaves it out of comparisons |
| Lap 5 invalidated | does not count it as clean |
| A pause during lap 7 | flags it and leaves it out |
| Clean laps only hundredths of a second apart | says "within normal variation" instead of inventing a cause |

![A finding with its evidence open](images/report-evidence.png)

The time-loss ledger divides the lap into zones that add up to the official difference:

![Whole-lap view and time-loss ledger](images/report-advanced.png)

### Reference-lap comparison

Two synthetic laps compared corner by corner, each with its uncertainty. The "elite" lap is the same
simulated car set to corner faster and brake later. It is not a real driver.

![Comparison of two synthetic laps](images/reference-comparison.png)

Zone Z3 shows a known weakness. It contains two braking events, so the large brake-release and
throttle differences compare different moments.

## Technical challenges

### Reading memory that another program is writing

A reader can catch the game halfway through an update. PitWall X copies each block twice and accepts
it only if both copies match. To find the limit of that method, I built a synthetic writer with
checksums that deliberately paused mid-update. In that test, double copying caught none of the 1,798
half-written snapshots that the checksums exposed. The method is therefore documented as a check, not
a guarantee, and every analysis also tests its data for physical plausibility.

### An assumption that real data disproved

The first version passed its simulated tests, then failed its own sector-time check on the first real
recording. The simulator only covered the sector-time patterns I had assumed, and the game used another one. The fix changed the interpretation only: because the raw data was kept, the same
recording could be analysed again. That recording also became a regression test.

### A lap that starts at minus two metres

In the second simulator, the first live check failed because lap distance restarted at about −2 m
after the line. The value was real: the lap-counting line sits slightly before the zero point. The
same recording exposed a bug in the checking tool, which had been missing 5% of the distance, and
position samples paired with an outdated clock. All three now have regression tests.

### Precise cues from slow data

One simulator updates lap position only about five times a second. The coach estimates the position
between updates from speed, and re-evaluates every millisecond instead of waiting for the next frame.
On synthetic data at 100 updates a second, that cut the worst BRAKE timing error from 9.9 ms to
1.0 ms. This has not been measured in a running game.

### Not claiming too much

With one clean lap, no tool can separate a real difference from normal variation. The report changes
what it is willing to say as clean laps accumulate. Measurements, statistical associations and
hypotheses are labelled differently, and every possible cause is marked as untested.

### Closing a hole in a local web page

The reference library runs a small web page on the user's own PC. A pre-publication check found that
it accepted requests addressed to any host name. A malicious website could have used DNS rebinding to
reach it. The server now refuses any request that does not name it exactly. The new tests fail on the
old code and pass on the new.

## Test results

| Where | What | Result |
|---|---|---|
| Linux, 30 Oct 2026 | development suite of 298 tests, with private recordings | passed, 12 skipped |
| Windows 10, 24 Dec 2026 | same suite, with private recordings | passed, 17 skipped |
| Windows 10, 24 Dec 2026 | current version of 301 tests, without private recordings | 249 passed, 52 skipped, after one rerun |

**About the rerun.** One timing test failed at first. It needs the recorder to capture at least 97% of
updates, and it got 95.7% while other tests and programs were using the PC. The same test
passed three times out of three without that load, and its whole module then passed when run alone.
Capture does suffer on a busy machine.

**About the skips.** In the current version, 35 skipped tests need private recordings and 15 need
optional packages. Two do not apply to Windows. The in-browser report tests have passed on Linux only.

**With the real games** (one Windows PC, Monza, Ford Mustang GT3, October 2026):

- An 8.9-minute ACC recording captured 99.97% of physics updates, using under 1% of one processor core.
- The LMU live check passed after the fixes above, and two sessions were recorded.
- The coach ran live once in LMU, for three approaches to one corner. It sent or cancelled cues by its
  rules. Their accuracy was not measured.

These recordings are private, so the results cannot be reproduced from this repository.

## What is not proven

- **That the live coach is effective.** One short session shows that it runs, not that it helps.
- **That it improves lap times.** No before-and-after comparison has been made.
- Cue timing accuracy inside a running game.
- Live coaching in ACC. The coach has only processed ACC recordings.
- Other tracks, cars, PCs or game versions.
- MoTeC import from files that PitWall X did not write itself.

A fair test of the coach would need several drivers, many clean laps, and sessions with and without
cues in mixed order.

## AI-assisted development

PitWall X was developed with AI assistance, and this case study was prepared with it too. AI output
was not treated as evidence. The claims here rest on automated tests, recorded data and logs, and
anything without that support is listed as unproven.

## What is not here

| Left out | Why |
|---|---|
| Source code | parts of it reproduce data structures defined by the game developers; permission is not settled |
| Game header files | the developers' property; never included in PitWall X |
| Spoken cue recordings | their origin is not independently verified, so the demo uses generated tones |
| Real telemetry | private |

The demo report is PitWall X's normal output with one edit: a technical table of game data fields was
removed, and field names were replaced with plain words. One field name in the comparison screenshot
was replaced in the same way. No measured value was changed.

## Rights

Copyright belongs to the author. All rights are reserved. You are welcome to read this case study and
try the demo files; ask before reusing them.

PitWall X is an independent project. It is not affiliated with or endorsed by Kunos Simulazioni,
505 Games, Studio 397, Motorsport Games, MoTeC, Ford or any racing team. Their names and trademarks
belong to them and are used only to identify the products discussed.
