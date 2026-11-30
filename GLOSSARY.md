# Epilepsy Warning Glossary

Vocabulary for the Epilepsy Warning library: an offline, rule-based tool that classifies GIFs and
short videos for photosensitive epilepsy triggers against published flash standards, primarily
WCAG 2.2 Success Criterion 2.3.1. Terms here are the canonical terms the library uses;
`_Avoid_` lists common synonyms and related concepts that are deliberately not used, or are
meaningfully different.

## Detection and standards

**Photosensitive epilepsy (PSE):** A form of epilepsy in which seizures are triggered by certain
visual patterns, most reliably by flashing or flashing-like light at particular rates.
_Avoid_: "photosensitivity" (a broad, non-medical catch-all), "epilepsy trigger" without context.

**Flashing or flashing-like:** The WCAG 2.3.1 term for content whose alternating light/dark or
color changes can trigger PSE. It is deliberately broader than a plain "flash" and is the legal
shape of the rule.
_Avoid_: "flash" as a loose synonym for any brightness change.

**Flash (rule term):** A single reversal of visual state — one pair of opposing transitions. A
content sequence is judged by how many flashes occur per second, not by how many times the picture
changed.
_Avoid_: "frame change", "frame difference" (an older, incorrect proxy for flashes).

**Flash rate:** The number of flashes in a one-second window. WCAG limits this to 3 per second,
which is the same as no more than 6 qualifying transitions in any 1-second window.
_Avoid_: "fps", "frame rate" (a property of the media, not the flash limit).

**Transition:** A single change of state at one location in the image, in one direction (up or
down) and of one kind (luminance or red). It is the primitive the detector counts; a flash is a
pair of them.
_Avoid_: "event", "change", "difference" (too vague or too coarse).

**Direction:** Whether a transition moves the state up (brighter/more red) or down (darker/less
red). Flash detection depends on alternation of direction.

**Opposing transition:** A transition in one direction followed by one in the reverse direction;
the two together form a flash.

**Critical difference:** The minimum change required for a transition to count — a set luminance
delta or a saturated-red change with a perceptual color delta. Below this, a change is ignored.

**Qualifying duration:** The maximum time a transition may take to reach the critical difference
before it stops counting as a flash. The paper's working value is 66 ms.
_Avoid_: "frame time", "exposure time".

**Synchronized areas:** Two or more same-direction transitions that happen close enough in time
(working value 20 ms) to be summed for the area test, so a large area flashing over multiple
frames still counts.

**Fast flash:** A very rapid alternation (working value 65 Hz) that the standards treat as lower
risk, so same-direction runs are merged and counted as two transitions rather than one per edge.
Avoid conflating this with the ordinary rate limit.

**Rate limit:** The governing cap — 3 flashes (6 transitions) per second in WCAG. It is a count of
qualifying transitions, never of raw frame differences.

## Standards and profiles

**Standards profile:** The chosen standard and its exact thresholds for one analysis — for example
`wcag22`, `iso9241-391`, `itu-r-bt1702`, `ofcom`, `nhk-jba`, or a caller-supplied `custom`. The
engine is shared; a profile only changes thresholds, counting, and area assumptions.
_Avoid_: "setting", "mode", "preset".

**Coverage:** How much of a profile is implemented, reported on every result — `full`, `partial`
(some rules checked), `not_implemented`, or `custom`. Never claim compliance with more than one
profile from a single default result.

**Working value:** A non-normative number borrowed from the international guidelines paper to fill
gaps the standards leave open (66 ms transition, 20 ms synchronization, 65 Hz fast flash). It is
configurable, recorded with its provenance, and must not be presented as normative WCAG text.

**Normative threshold:** A value taken directly from a standard's text (for example, 3 flashes per
second, or the 0.1 relative-luminance change in WCAG). Keep these distinct from working values.

**Reference luminance:** The assumed white brightness of the display (default 200 cd/m²), which
converts relative luminance into physical cd/m² and therefore determines the SDR/HDR critical
difference. The library cannot read it from the file; it returns the assumption.

## Color and luminance

**Relative luminance:** Grayscale brightness on a 0-to-1 scale, computed from linearized sRGB
(`0.2126·R + 0.7152·G + 0.0722·B`). The default flash threshold is a 0.1 change below 0.8.

**Saturated red:** Red strong enough to matter for PSE, defined as linear `R / (R + G + B) >= 0.8`.
This is only the saturation half of the red-flash test.
_Avoid_: any plain "is this a red pixel?" hue check.

**CIE 1976 UCS color difference:** The perceptual distance between two colors on the CIE 1976
chromaticity diagram. A red flash additionally requires a difference of at least 0.2 between a
saturated-red state and its opposite, regardless of luminance.

## Area and display

**Area threshold:** The minimum flashing size that can trigger a flash — 0.006 steradians within
any 10-degree field of view at typical viewing distance. It is a solid-angle rule, not a fraction
of the whole frame.
_Avoid_: "25% of the screen" (a less conservative broadcast rule, never the default).

**10-degree field:** The patch of the viewer's view the area rule is measured over; a 416 x 416
CSS-pixel subarea is the paper's normalization when the display is unknown.

**CSS pixel:** A device-independent pixel; one CSS pixel subtends 0.0213 degrees of view. Source
pixels are treated as CSS pixels when display geometry is unknown — an explicit approximation.

**Display geometry:** The screen size, viewing distance, and field of view that turn raw pixels
into a real area. Unknown geometry falls back to the 416 x 416 CSS-pixel assumption and is flagged
with `display_assumed`.

**Tiling approximation:** The analysis grid is capped to bound runtime (default `tile_grid_max =
192`); very fine, high-frequency patterns can be averaged away. This approximation is always
reported.

## Verdicts and results

**Verdict:** The classification of one analysis — `triggering`, `safe`, or `inconclusive`. It is
evidence that configured working values were exceeded, never a compliance or medical
determination.

**Triggering:** The result exceeded the configured thresholds. It means "checked under the chosen
profile", not "guaranteed to trigger" or "non-compliant".

**Safe:** No configured threshold was exceeded for the media as scanned. Note this is scoped to
what was analyzed (see `quick`).

**Inconclusive:** The analysis could not reach a verdict, typically because the input was
truncated, oversized, or malformed. It must never be silently treated as `safe`.

**Risk:** The coarse severity label on a result (`triggering`, `none`, `inconclusive`).

**Reason:** A stable identifier (for example `transition_rate_exceeded`, `large_flashing_area`)
stating which rule fired. Human-readable text is derived by the consumer, not stored here.

**Assumption:** A value the analysis could not read from the media and therefore took for granted
(color space, reference luminance, display geometry), each recorded so the consumer can see what
was assumed.

**Warning:** A non-fatal note about the analysis, such as `color_space_assumed_srgb` or
`transparency_composited_white`, reported alongside the verdict.

**Quick (early-stop):** A partial verdict returned as soon as a triggering prefix is confirmed, to
favor speed over completeness. It may over-report but never under-report relative to a full scan,
and it is flagged with `quick` and `analysis_early_stopped`.

**Truncation:** When a scan stops early for a resource limit (bytes, duration, frames, timeout)
rather than a content decision; the result is `inconclusive` and warned.

**Determinism:** The guarantee that the same input, options, and library version always produce a
byte-identical result — required so conformance tests are stable.
