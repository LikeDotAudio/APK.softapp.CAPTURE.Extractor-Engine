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
