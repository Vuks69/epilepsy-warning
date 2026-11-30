# Packaging and Python Stack

The project is a library, so the stack decisions are about **packaging, distribution, and API
stability**, not bot hosting or cross-language parity.

Requirements:
- Callable from Python projects
- No LLM; fast enough for interactive use
- Minimal, well-maintained dependencies
- Stable, versioned result schema

## Implementation strategy

### Option A: A single reference implementation (recommended)
- Python package as the one and only implementation.
- A shared, versioned **conformance suite** (fixtures + expected results) keeps the documented
  behavior and the code aligned.

Pros:
- Idiomatic Python API.
- One algorithm implementation to maintain; no drift risk between languages.
- Python ships fastest; the algorithm is small and deterministic.

Cons:
- No native port for consumers who want a compiled language.

Mitigation: the standards rules are small and deterministic. Keep the Python implementation as the
specification, keep the result schema identical across versions, and run the same fixtures in CI.
The transition/area state machine is the main correctness risk; test it with synthetic timing
fixtures, not just real media.

### Option B: One core plus bindings
Implement the core once (Rust or C) and expose Python bindings.

Pros:
- One algorithm implementation.
- Consistent behavior by construction.

Cons:
- cgo/FFI or a compiled extension complicates wheels and cross-platform distribution.
- Debugging and contributions are harder.
- Overkill for a CPU-light, rule-based analyzer.

### Option C: CLI/subprocess bridge
Ship one binary/CLI and have callers invoke it.

Pros:
- Trivial cross-language reuse.

Cons:
- Process and temp-file overhead per scan.
- Awkward error handling and cancellation.
- Poor fit for high-throughput servers or in-memory bytes.

**Recommendation: Option A.** Ship the Python library as the reference implementation, stabilize
the algorithm and result schema, and validate against shared conformance fixtures. Revisit Option
B only if parity maintenance becomes painful.

## Python stack

- **Runtime**: Python >= 3.9 (keep in sync with `pyproject.toml`; consider 3.10+ once 3.9 is
  dropped upstream)
- **Build**: `hatchling`, `src/` layout, `py.typed` marker
- **Core deps**:
  - `numpy` - vectorized luminance/area math, CIE XYZ/UCS conversion, HDR transfer functions
  - `Pillow` - GIF/frame decoding and downsampling
  - `imageio` + `imageio-ffmpeg` - video frame iteration without a system ffmpeg requirement
- **Color science**: implement sRGB -> linear -> XYZ -> CIE 1976 UCS and PQ/HLG transfer
  functions directly; no extra dependency is required. Keep formulas in one shared reference
  module with table-driven tests.
- **Metadata**: prefer ffprobe/ffmpeg metadata for color space, transfer, and HDR mastering info.
  If metadata is unavailable, assume sRGB/200 cd/m² and mark the result as assumed.
- **Removed deps**: `discord.py`, `PyNaCl`, `aiohttp`, `python-dotenv` (no bot/network in core)
- **Optional extras**:
  - `[video]` for video decoding if we decide to keep it out of the base install
  - `[dev]` for pytest, ruff, mypy
- **Packaging**: publish to PyPI as `epilepsy-warning`; import package `epilepsy_warning`
- **Typing**: full annotations, PEP 561 marker, public API re-exported from `__init__.py`
- **CLI**: `epilepsy-scan` entry point, a thin wrapper over the library (useful for CI and manual
  checks; not the primary interface)

`imageio-ffmpeg` bundles an ffmpeg binary, which simplifies installation but should be treated
as an optional, replaceable decoder. The API must also accept caller-supplied frames so users
can avoid a bundled decoder entirely.

## Stability contract

- **Result schema**: a versioned, JSON-serializable document. Field names and semantics are
  stable; consumers ignore unknown fields.
- **Conformance fixtures**: small checked-in media files plus synthetic frame sequences with exact
  timestamps, expected classifications, and tolerances for floating-point measurements.
- **Thresholds**: defined once in `01_standards.md`, duplicated as constants, and asserted by
  tests. Keep normative thresholds separate from the paper's working values (66 ms, 20 ms,
  65 Hz).
- **Semantic versioning**: schema or threshold changes that alter classifications are breaking
  changes (major version).

## Alternatives considered

- **OpenCV in the core**: powerful, but a large dependency for consumers and unnecessary for
  luminance math. Keep it as a dev/benchmark tool only.
- **moviepy/pyav**: heavier than needed and can pull in system codecs; `imageio` + ffmpeg covers
  the use case.
- **ML classifier**: rejected; training data is limited, inference is slower and opaque, and the
  WCAG rules already encode the relevant physics.

## Recommendation summary

A single Python reference library, keeping the core dependency-light, decoder-agnostic at the
API boundary, and free of any Discord/network code, stabilized behind a shared conformance suite
and a versioned result schema.

Performance note: per-tile temporal state and a 20 ms synchronization window cost more memory
than whole-frame differencing. Budget for a tile grid (e.g. 64x64 or 128x128), a bounded frame
window, and streaming decoders; benchmark at 24/30/60/120 fps before choosing defaults.
