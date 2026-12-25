# Manual — CAPTURE.Extractor-Engine

← [Wiki home](../README.md)

## Purpose
`extractor_engine` is a Rust library. It finds regions in mono sound, cuts them, adds fades and makes 16-bit WAV bytes. The Scanalyzer Extractor uses it in the browser and on the desktop.

## Before you start
1. Install Rust with `cargo`.
2. For the browser build check, add the target `wasm32-unknown-unknown`.

## Add the library to a program
1. Add the dependency with a full commit hash.

```toml
extractor_engine = { git = "https://github.com/LikeDotAudio/APK.softapp.CAPTURE.Extractor-Engine", rev = "<full sha>" }
```

2. Decode your sound to mono `f32` samples and a sample rate.
3. Find the regions, cut one and encode it.

```rust
let regions = extractor_engine::detect_regions_from_samples(&pcm, sr, &DetectParams::default());
let cut = extractor_engine::slice_region(&pcm, sr, &regions[0], FadeCurve::EqualPower);
let wav = extractor_engine::encode_wav_pcm16(&cut, sr);
```

CAUTION: Check that `regions` is not empty before you read `regions[0]`.

## Test the library
1. Run `./check.sh`.
2. Read the result.

## The interface
The library has no screen. This picture lists its public items and its tests.

![Public items and test names in src/lib.rs](../%F0%9F%93%B8Shots/engine.png)

*Output of `grep` on `src/lib.rs`.*

![Extractor screen of the Scanalyzer that uses this library](../%F0%9F%93%B8Shots/extractor.png)

*The Extractor screen of the Scanalyzer, which uses this library.*

## Settings (`DetectParams::default`)
| Field | Default | Meaning |
|---|---|---|
| `open_threshold_db` | -40 | The gate opens above this level below the peak. |
| `close_threshold_db` | -46 | The gate closes below this level. |
| `minimum_silence_seconds` | 0.15 | A shorter gap does not split a region. |
| `minimum_region_seconds` | 0.05 | A shorter region is a click and is dropped. |
| `attack_pad_seconds` | 0.010 | Start earlier by this time. |
| `release_pad_seconds` | 0.030 | End later by this time. |
| `noise_floor_margin_db` | 9 | Raise the gate above the noise floor. See Limits. |

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| One region covers a long file | The noise floor is above the gate, on the sample path. | Raise `open_threshold_db` and `close_threshold_db`. |
| A build for the browser fails | A dependency needs the standard library of a computer. | Keep the crate free of files and threads. |
| Two `Region` types conflict | Two programs pin different commits. | Use one commit hash in all programs. |

## Limits
- The library does not decode audio files.
- It returns at most 512 regions.
- The noise-floor lift runs in `detect_regions_with_params` only. `detect_regions_from_samples` does not apply it.
