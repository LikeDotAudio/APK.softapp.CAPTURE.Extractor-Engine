# Contracts — CAPTURE.Extractor-Engine

← [Wiki home](../README.md)

## Crate
| Item | Value | Kept by |
|---|---|---|
| Name / version | `extractor_engine` / `2.0.0` | `Cargo.toml` |
| Type | `rlib`; run dependency `serde` only | `Cargo.toml` |
| `links` | `extractor_engine`; `build.rs` gives dependents `DEP_EXTRACTOR_ENGINE_SRC_DIR` | `build.rs` |

## Public types (`src/lib.rs`)
| Type | Contract | Line |
|---|---|---|
| `PeakRegion` | the one `.PEAK` region schema: `index`, `start_seconds`, `end_seconds`, `duration_seconds`, `peak_amplitude`, `name`; all `serde(default)` | 27 |
| `Region` | a flattened `PeakRegion` plus `fade_in_seconds`, `fade_out_seconds` | 43 |
| `FadeCurve` | `Linear`, `EqualPower` | 74 |
| `DetectParams` | gate settings; `Default` and `legacy()` | 90 |

## Public functions
| Function | Line |
|---|---|
| `amplitude_envelope(samples, sample_rate)` returns an RMS envelope and its rate, about 200 frames each second | 183 |
| `detect_regions_with_params(envelope, rate_hz, length_seconds, params)` | 265 |
| `detect_regions_from_samples(samples, sample_rate, params)` | 376 |
| `snap_to_zero_crossing`, `refine_onset` | 452, 482 |
| `apply_fades`, `slice_samples`, `slice_region` | 526, 546, 567 |
| `encode_wav_pcm16(mono, sample_rate)` gives a WAV with a 44-byte header | 577 |

## Consumers (pin one commit, `5c55ca5518462d68d9fcbd828465fffbf0c5d79e`)
| Consumer | Kept by |
|---|---|
| WASM wrapper of the Scanalyzer | `SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/wasm_extractor/Cargo.toml:23` |
| Tauri desktop build | `SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src-tauri/Cargo.toml:39` |
| Sample analyzer | `PROCESSOR/PROCESSOR.SampleAnalyzer/SRC/core/Cargo.toml:34` |

## Manifest (`display.json`)
`id` `Extractor_Engine`, `kind` `rust`, `entry` `Cargo.toml`. No topic, port or web page.

## File formats
| Format | Contract |
|---|---|
| `.PEAK` region | the `PeakRegion` fields above |
| WAV | RIFF, PCM, 16-bit, mono |

## Detection constants and parameters (`src/lib.rs`)

| Item | Value | Line |
|---|---|---|
| `MAX_REGIONS` | 512 | 16 |
| `NOISE_FLOOR_QUANTILE` | 0.10 | 130 |
| `MAX_LIFTED_GATE_DB` | -12 | 135 |
| `MINIMUM_LIFTED_REGIONS` | 4 | 297 |
| `DIGITAL_SILENCE_DB` | -80 | 336 |
| `DetectParams` fields | `open_threshold_db`, `close_threshold_db`, `minimum_silence_seconds`, `minimum_region_seconds`, `attack_pad_seconds`, `release_pad_seconds`, `transient_aware`, `snap_zero_crossing`, `noise_floor_margin_db` | 89-124 |
| Only field with a serde default | `noise_floor_margin_db` = 9.0 | 118, 124 |
| `Default` | -40, -46, 0.15, 0.05, 0.010, 0.030, `true`, `true`, 9 (field order above) | 137-153 |
| `legacy()` | -40, -40, 0.15, 0.05, 0, 0, `false`, `false`, 9 | 165-177 |

## Behaviour that callers depend on

| Rule | Line |
|---|---|
| `detect_regions_with_params` lifts the gate to the noise floor when the first pass finds one region or none and the margin is above 0. It keeps the lifted result only with 4 or more regions. This applies to `legacy()` too. `detect_regions_from_samples` does not lift. | 265-293 |
| `Region` flattens `PeakRegion` and dereferences to it | 42-69 |
| `FadeCurve` default is `Linear` | 79-83 |
| `detect_regions_from_samples` clamps regions that overlap | 438-446 |
| `encode_wav_pcm16` clamps and scales each sample | 594-598 |

## Build

| Item | Value | Kept by |
|---|---|---|
| Release profile | `opt-level = 3`, `lto` | `Cargo.toml:20-22` |
| Metadata line | `cargo:src_dir=<crate>/src` | `build.rs:12` |
| Check | `cargo test`, and a `wasm32` build when that target is installed | `check.sh:13-19` |

## Audit coverage

Read in full: `src/lib.rs` (with its tests), `Cargo.toml`, `build.rs`, `check.sh`, `display.json`, `README.md`, `.gitignore`. The consumer lines were checked in the three consumer manifests. Not read: `Cargo.lock`, the licence. No build and no test was run.
