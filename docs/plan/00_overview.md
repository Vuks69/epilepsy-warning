# Project Overview: Epilepsy Warning Library

## Problem statement

Applications that display user-supplied GIFs and short videos have no cheap, reliable way to
screen them for photosensitive epilepsy triggers. Reimplementing WCAG flash analysis in every
project is error-prone, slow to validate, and easy to get dangerously wrong.

## Consumers

- Chat/moderator bots (Discord, Matrix, Slack, ...)
- Social/media upload pipelines that warn or block before publishing
- CMS and forum software
- CI checks for media assets
- Desktop/mobile backends written in Python

The reusable value is the **detection engine**, not any single consumer. The engine answers one
question:

> Does this media file contain flashing content that is likely to trigger photosensitive epilepsy?

## Scope

In scope:
- Local files (GIF, MP4, WebM, and other formats supported by the decoder)
- Raw bytes / in-memory buffers
- Caller-supplied decoded frames with explicit timestamps
- Standards profiles (WCAG, ISO, ITU-R, Ofcom, NHK/JBA Japan)
- Display/viewing assumptions for area normalization
- Configurable thresholds, color space, HDR/reference luminance, and resource limits
- Structured result with reasons, measurements, working values, and assumptions
- Thin CLI for manual checks and scripting

Out of scope:
- Discord (or any chat platform) event handling
- Downloading URLs or handling redirects
- Moderation actions (warn/delete/react)
- Persistent storage, caching services, hosted APIs
- LLM/ML classification
- Editing or transcoding media
- Static bold-pattern analysis in v1 (separate detector later)
- Display-induced flicker (CRT refresh, PWM backlights)
- Real-time stream analysis or frame modification

## Requirements

- **Fast**: seconds or faster for small/short media; no network calls in the analysis path
- **Deterministic**: same input + options + library version => same result
- **Offline**: no telemetry, no remote model, no API keys
- **Safe on untrusted input**: byte/duration/pixel caps, timeouts, no shell interpolation
- **Stable API**: versioned result schema and semantic versioning
- **Actionable**: report *why* content was flagged (transition rate, area, red flashes), plus the
  standards profile and assumptions used, not just a boolean
- **Standards-explicit**: default to WCAG 2.2 SC 2.3.1; make profile/version/display assumptions
  visible and never imply universal compliance

## Example use

```python
from epilepsy_warning import analyze_file

result = analyze_file("clip.mp4")
if result.is_triggering:
    print(result.reasons)
```

## Examples

- `./examples/triggering/30.mp4` - frames are uniform colors changing at random intervals (obviously flashing)
- `./examples/triggering.lst` - direct GIF links considered seizure-inducing
- `./examples/triggering/*.gif` - local copies used as triggering regression fixtures
- `./examples/not-triggering.lst` / `./examples/not-triggering/*.gif` - benign controls that must stay safe

## Current status

The Python library and CLI are implemented (`epilepsy_warning` `0.2.0`, result schema v2). The
original Discord bot and the frame-difference prototype are gone. The original scope was planned
as a Discord bot; the reusable value is the detection engine, so the project is now a code
library that other Python projects embed.

Implemented modules in `src/epilepsy_warning/`:
- `api.py` (entry points), `engine.py` (transition state machine, pairing, synchronization,
  windowing, fast-flash merge), `decode.py` (GIF/video/caller-frame decoding), `area.py`
  (tiling + area model), `color.py` (sRGB/linear/CIE UCS, fused features), `standards.py`
  (profile registry), `options.py`, `result.py` (schema v2), `cli.py`, typed `errors.py`.

The default profile is `wcag22`; `iso9241-391`, `itu-r-bt1702`, `ofcom` are partial,
`nhk-jba` is not yet fully implemented, and `custom` is available. See `06_implementation_plan.md`
for the phase history and `04_architecture.md` for the intended API and schema v2.

### Gaps closed in the library

- Transition-based counting (6 transitions = 3 flashes) instead of frame differences.
- Real per-frame timestamps from GIF delays / the container frame rate, not an assumed 30 fps.
- 66 ms qualifying-transition rule with per-tile state tracking.
- 20 ms same-direction area synchronization.
- Spatial 10-degree-field area model (0.006 sr), not a whole-frame average.
- WCAG 2.2 red test with CIE 1976 UCS.
- Standards profiles, display assumptions, and a relative-luminance `cd_m2` model (SDR +
  Michelson 1/17 HDR branches).
- GIF loop wrap-around (repeat for <1 s clips, loop-seam frame).
- Typed errors, resource limits, timeouts, and explicit truncation for untrusted input.

### Gaps not yet closed

- PQ/HLG transfer functions and wide-gamut handling are implemented and opt-in; color metadata
  is not read from the file (assumed sRGB unless `transfer`/`color_space` is set explicitly).
- Scene-change/inversion classification for broadcast profiles.
- Motion compensation (experimental, opt-in, no public thresholds).
- Static bold-pattern analysis (separate detector, later).

## References

- https://www.epilepsy.com/what-is-epilepsy/seizure-triggers/photosensitivity
- https://en.wikipedia.org/wiki/Photosensitive_epilepsy
- https://www.w3.org/TR/WCAG22/#seizures-and-physical-reactions
- ISO 9241-391, ITU-R BT.1702 (2023), Ofcom PSE guidance (2017), NHK/JBA guidance (2020)
- `guidelines_photo_epilepsy.txt` - *International Guidelines for Photosensitive
  Epilepsy: Gap Analysis and Recommendations* (DOI `10.1145/3694790`)
- `03_source_review.md` - how that paper changes this plan
