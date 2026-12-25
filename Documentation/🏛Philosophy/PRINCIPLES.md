# Principles — CAPTURE.Extractor-Engine

Ecosystem rules live in the APK.audio root's `Documentation/🏛Philosophy/`.

← [Wiki home](../README.md)

| Principle | Kept by |
|---|---|
| **One source of truth for cutting.** | `src/lib.rs:1-11`; consumers pin one commit |
| **A leaf crate.** PCM in, numbers and bytes out. | `Cargo.toml`, `src/lib.rs` |
| **Old answers do not move silently.** | `legacy()` `src/lib.rs:165`; test `the_lift_leaves_a_clean_one_shot_alone` |
| **Measure the material, not just its peak.** The lift uses the 10 percent noise floor, 9 dB above it, at most 12 dB below the peak. | `src/lib.rs:97`, `:102`, `detect_regions_with_params` `:265` |
| **What you hear is what you export.** | `apply_fades` `:526`, `snap_to_zero_crossing` `:452` |
| **Bounded on bad input.** | `MAX_REGIONS` `:16` |
| **One `.PEAK` schema.** | `PeakRegion` `:27` |
| **Each rule has a test with its name.** | `mod tests`, 12 tests |

## Where it falls short
- The noise-floor lift is in the envelope path only. `detect_regions_from_samples` (`:376`), the path of the Extractor screen, does not call it.
- There is no release tag. Consumers pin a commit.
