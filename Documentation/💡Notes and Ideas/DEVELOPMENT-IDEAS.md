# Development ideas — CAPTURE.Extractor-Engine

← [Wiki home](../README.md)

These are directions that the code and history show, with their reasons. Roadmap items live only in the APK.audio root `roadmap.htm`.

## Shared by browser and desktop
The same functions run as WASM and as native code. A region that you see in the browser is the region that the desktop cuts.

## Source hash as version
The analyzer hashes this source folder. A change in cutting then causes a new analysis of old records.

## One defaults set for people, one for stored data
`default()` can improve. `legacy()` holds stored records steady.
