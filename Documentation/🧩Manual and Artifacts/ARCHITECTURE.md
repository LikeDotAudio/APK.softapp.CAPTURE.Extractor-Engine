# Architecture — CAPTURE.Extractor-Engine

← [Wiki home](../README.md)

```
mono f32 + rate --> amplitude_envelope --> gate and merge --> regions
   detect_regions_with_params : envelope in, noise-floor lift when the result is one region
   detect_regions_from_samples: samples in, onset refinement, padding, zero-cross snap
regions --> slice_region (fades) --> encode_wav_pcm16
```

| File | What it is |
|---|---|
| `src/lib.rs` | All the code and tests. |
| `build.rs` | Gives the source folder to dependents, so the analyzer can hash it into `ANALYZER_VERSION`. |
| `check.sh` | `cargo test`, then a `wasm32` build when the target is installed. |
| `display.json` | Manifest for the OS walker. |

Inside the monorepo a local, excluded `.cargo/config.toml` patches the git address to this folder. All consumers must pin the same commit, or cargo builds two `Region` types.
