# Changelog — sfizioso

sfizioso is a fork of [sfizz](https://github.com/sfztools/sfizz). This file
records only the changes made **in the fork**. For the history of the upstream
sfizz releases this fork is built on, see the sfizz project's own changelog.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

## [1.3.0] - 2026-12-09

Selected fixes and dependency updates from upstream sfizz `develop`, applied by
cherry-pick. No public API changes.

### Fixed

- Preloaded samples keep their fully loaded state when the file pool's table
  grows. The flag was lost when entries moved, so those files were queued for
  loading from disk again on every note.
- Out-of-range sample indexing when `end_ccN` drives the sample end to zero,
  and when `loop_crossfade` is longer than a short loop that uses `loop_count`.
  Unlike upstream, a voice that reaches the end of a sample ending on a
  non-zero value still holds the last frame while it fades out; upstream's
  version of this fix makes such a sample drop straight to zero.
- A voice that fails to start is reset immediately instead of staying
  allocated until the end of the next block.
- NaN/Inf checks are no longer optimised away under `-ffast-math`.
- Scala and KBM tuning files: CR and CRLF line endings, end-of-line `!`
  comments, 64-bit ratios, and bounds handling in keyboard mappings.
- Bessel `i0()` overflow and C99/C23 prototypes in cephes, and a missing
  `inline` in `st_audiofile.hpp`.
- The test suite passes on macOS; two `[Curve]` cases and the NaN/Inf checker
  failed there before.

### Changed

- MP3 samples start earlier. The updated decoder skips the encoder header
  frame and delay, so an MP3 now lines up with the audio it was encoded from
  (a LAME-encoded test file used to play about 51 ms late). Instruments that
  compensated with `offset` will shift.
- The `comp`, `gate`, `limiter` and `rectify` effects output 2 samples earlier
  and `lofi` 1 sample earlier, following the HIIR update.
- Updated abseil-cpp to LTS 20250127.2, atomic_queue to 1.9.4, cxxopts to
  3.3.1, ghc::filesystem to 1.5.16, SIMDe to 0.8.2, dr_libs to `dfbebc36`,
  stb_vorbis to 1.25, WavPack to 5.9.0, cpuid to 10.0.0, HIIR to 1.50,
  kiss_fft to `de93ec3`, pugixml to 1.16 and Catch2 to 2.13.10.
- The minimum CMake version is now 3.16.
- Current Clang builds the engine without
  `-Wno-error=missing-template-arg-list-after-template-kw` and
  `-Wno-deprecated-builtins`.
- Android: sample-loading threads use foreground priority.
- CI: the macOS job runs on `macos-15`.

### Added

- RISC-V detection macros in the bundled cpuid platform header.
- Regression tests for the fully loaded flag, the sample-end and loop cases
  above, and the fade-out at the end of a sample.

## [1.2.2] - 2026-09-08

### Fixed

- Retain Member Channel Pressure and CC74 through Note Off and pedal sustain,
  preventing unintended loudness and tone changes in release tails (issue #4
  follow-up). Preserve within-block expression history across Member reuse.
- Route SFZ pressure controller 129 through the same per-note pressure stream
  as dedicated aftertouch modulation, including pressure-controlled gain.
- Apply retained expression consistently to modulation sources and crossfades.

### Changed

- MPE pressure and CC74 now use `max(Member, Manager)` before SFZ mapping,
  during both held notes and release. A neutral Manager cannot erase Member
  expression; raising the Manager can raise all sounding notes. Lowering it
  returns to each note's live or retained Member value. This replaces the
  previous Member override while held / Manager-only fallback after Note Off.
- Pitch remains additive. Ordinary MIDI expression remains global.

### Added

- Audio regressions for pressure gain/filter modulation, CC74 volume and
  crossfades, both pedals, Manager changes, note/voice reuse and event timing.

## [1.2.1] - 2026-09-07

### Fixed

- Retain Member pitch bend at Note Off instead of returning released MPE notes
  to their unbent pitch (issue #4). Sustain and sostenuto-held notes retain the
  same tuning; live Manager bend continues to add to the frozen Member bend.
- Preserve the Note Off block's pitch timeline when the Member channel and
  logical-note slot are reused. Storage is reserved before audio processing.

### Added

- Rendered-audio regressions for release tuning, both pedals, Member reuse,
  Manager bend, within-block bend timing, and voice reuse.

## [1.2.0] - 2026-08-30

### Added

- SFZ `lochan` / `hichan` region routing across MIDI channels 1–16.
- Source-channel isolation for channel-restricted CC conditions, keyswitches,
  sequences, note ownership, release triggers, pedals, bend and aftertouch.
- Protocol-neutral logical-note identities, expression contexts and MIDI/MPE
  profile adapters, including a future addressed-note expression seam.
- Source-aware Program Change APIs in C and C++, with bounded global, zone and
  group/channel routing state for channel-restricted `loprog` / `hiprog`.
- A reproducible allocation and block-density benchmark comparing the
  channel-expanded and protocol-neutral expression architectures.

### Changed

- MPE-off input now retains the original source channel for SFZ eligibility
  while continuing to collapse expression routing to channel 0. MPE Full still
  honors channel ranges without bypassing Manager-only message filters.
- Existing channel-less Program Change and omni `loprog` / `hiprog` remain
  global. Source-aware input additionally lets effectively channel-restricted
  regions retain independent program selections; Lower-Zone MPE Manager input
  updates the zone and Mode-3 Member input is rejected before mutation.
- Replaced the fixed 16 x 642 expression-vector topology with load-time dense,
  control-thread-preallocated contexts shared by generation-safe logical notes.

## [1.1.0] - 2026-08-26

Forked from sfizz (1.2.3 development series).

### Added

- Host-provided sample reader callbacks in the C and C++ APIs, allowing samples
  to be loaded from memory with transparent fallback to normal disk reads.
- Linux CI coverage for the static engine library.

### Changed

- Raise the default C++ standard from C++14 to C++17 so GCC accepts the engine's
  hexadecimal floating-point literals and Linux builds work out of the box.

## [1.0.0] - 2026-06-06

Forked from sfizz (1.2.3 development series).

### Added

- **MPE support**: per-channel pitch / CC / aftertouch routing; configurable
  master and per-note pitch-bend ranges (summed per MPE 1.0); MPE
  auto-configuration from RPN 6 (MPE Configuration Message) and RPN 0 (Pitch
  Bend Sensitivity); parallel C and C++ API surfaces (`noteOnMPE` etc.).
- **MPE 1.0 conformance filters**:
  - drop Polyphonic Key Pressure on Member Channels (§2.2.7);
  - drop Manager-only CCs (pedals, mode/reset, Bank Select) received on Member
    Channels (§2.3.1 / §2.3.3);
  - route a released voice's PB / CP / CC#74 / Poly Key Pressure reads through
    the Manager Channel, so a release tail stops responding to traffic on a
    now-reused Member Channel (§2.2.6 / §2.2.7 / §2.2.8).
- **Brand surface**: `<sfizioso.hpp>` (namespace `sfizioso`, with a `Sfizioso`
  type alias) and a `sfizioso::sfizioso` CMake alias over the engine's own
  `sfizz::sfizz` target. Engine internals remain in `namespace sfz`.
- `NOTICE` documenting the independent-fork relationship; BSD-2-Clause retained
  from upstream sfizz.
