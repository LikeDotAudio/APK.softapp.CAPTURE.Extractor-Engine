# Character — CAPTURE.Extractor-Engine

← [Wiki home](../README.md)

A small, strict DSP library that writes down why each rule exists.

## One truth for cutting
> the single source of truth for the Extractor's cutting DSP.
> — `src/lib.rs:1`

> no more hand-maintained TypeScript/Rust mirror drifting apart.
> — `src/lib.rs`, header

## The breathing recording
The strongest scar is in the field comment of `noise_floor_margin_db`:

> a 72-second breathing-apparatus recording has mask noise and room tone sitting above `peak − 40 dB`, so the gate opened on the first breath and never closed — 43 measured transients collapsed into ONE region spanning the whole file
> — `src/lib.rs`, `DetectParams`

The comment also warns that the obvious fix, a lower threshold, made it worse.

## It will not override good behaviour
> Turning one region into two is hysteresis doing its job on a wobbling tail, and must not be overridden
> — `src/lib.rs`, `detect_regions_with_params`

## Old answers stay
`DetectParams::legacy()` keeps the stored regions of the analyzer unchanged.
