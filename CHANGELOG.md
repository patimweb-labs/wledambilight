# Changelog

## [0.7.3](https://github.com/patimweb-labs/wledambilight/compare/v0.7.2...v0.7.3) (2026-12-07)


### Bug fixes

* Code-Flächen folgen den Tokens ([#50](https://github.com/patimweb-labs/wledambilight/issues/50)) ([3e93448](https://github.com/patimweb-labs/wledambilight/commit/3e93448384f5105a0b304db5a3f73b5e129493a3))

## [0.7.2](https://github.com/patimweb-labs/wledambilight/compare/v0.7.1...v0.7.2) (2026-12-07)


### Build and packaging

* bump ashpd from 0.13.13 to 0.14.3 ([#42](https://github.com/patimweb-labs/wledambilight/issues/42)) ([4da6dac](https://github.com/patimweb-labs/wledambilight/commit/4da6dac0f4feacae0185b310923801fa72a17ff7))
* bump eframe from 0.37.0 to 0.38.0 ([#47](https://github.com/patimweb-labs/wledambilight/issues/47)) ([5f3ee35](https://github.com/patimweb-labs/wledambilight/commit/5f3ee35664df8abc0566cf3fd346313b89eac8a9))
* bump mdns-sd from 0.21.6 to 0.22.0 ([#39](https://github.com/patimweb-labs/wledambilight/issues/39)) ([851504c](https://github.com/patimweb-labs/wledambilight/commit/851504c8eee55cc0285c5384b055af8d46d6c0d4))
* bump mdns-sd from 0.22.0 to 0.22.1 in the cargo-patch group ([#45](https://github.com/patimweb-labs/wledambilight/issues/45)) ([753eadf](https://github.com/patimweb-labs/wledambilight/commit/753eadf73092d7f017569990817a453825448bda))
* bump screencapturekit from 11.1.1 to 12.0.1 ([#40](https://github.com/patimweb-labs/wledambilight/issues/40)) ([9c82c81](https://github.com/patimweb-labs/wledambilight/commit/9c82c81b9006ddde12bc67cd6c249b24220d666a))
* bump the cargo-patch group with 3 updates ([#38](https://github.com/patimweb-labs/wledambilight/issues/38)) ([9795821](https://github.com/patimweb-labs/wledambilight/commit/97958216c09c2763928d406a2a54a1dd4b2e1fce))
* bump tray-icon from 0.25.1 to 0.27.0 ([#41](https://github.com/patimweb-labs/wledambilight/issues/41)) ([ab0db36](https://github.com/patimweb-labs/wledambilight/commit/ab0db36aef2910b7c29d134672efc71df6f01da8))
* bump tray-icon from 0.27.0 to 0.28.0 ([#48](https://github.com/patimweb-labs/wledambilight/issues/48)) ([dcb8280](https://github.com/patimweb-labs/wledambilight/commit/dcb8280fd7fcffec874c38509177e491e0c295de))
* bump windows-sys from 0.61.2 to 0.101.0 ([#46](https://github.com/patimweb-labs/wledambilight/issues/46)) ([85a40a0](https://github.com/patimweb-labs/wledambilight/commit/85a40a0e6862dd678695747ea98831ee50f391a8))

## [0.7.1](https://github.com/patimweb-labs/wledambilight/compare/v0.7.0...v0.7.1) (2026-11-22)


### Bug fixes

* Laufrichtung pro Zone umkehrbar ([#32](https://github.com/patimweb-labs/wledambilight/issues/32)) ([#35](https://github.com/patimweb-labs/wledambilight/issues/35)) ([c1e9a19](https://github.com/patimweb-labs/wledambilight/commit/c1e9a197fec14f9ebffca74968ea8683addb30f7))

## [0.7.0](https://github.com/patimweb-labs/wledambilight/compare/v0.6.0...v0.7.0) (2026-11-22)


### ⚠ BREAKING CHANGES

* Oberfläche in egui statt Tauri und Vue – reines Rust ([#33](https://github.com/patimweb-labs/wledambilight/issues/33))

### Features

* Oberfläche in egui statt Tauri und Vue – reines Rust ([#33](https://github.com/patimweb-labs/wledambilight/issues/33)) ([e570f4c](https://github.com/patimweb-labs/wledambilight/commit/e570f4c6564e59249949452247eefab7ce5b7761))

## [0.6.0](https://github.com/patimweb-labs/wledambilight/compare/v0.5.6...v0.6.0) (2026-11-17)


### Features

* **ui:** Scrollleisten erscheinen nur beim Scrollen ([#30](https://github.com/patimweb-labs/wledambilight/issues/30)) ([284f315](https://github.com/patimweb-labs/wledambilight/commit/284f3156b505c016c5c88da43cb4d09b4253ff55))

## [0.5.6](https://github.com/patimweb-labs/wledambilight/compare/v0.5.5...v0.5.6) (2026-11-16)


### Bug fixes

* Pipeline robuster gegen Netz, Auflösung und Beenden ([#28](https://github.com/patimweb-labs/wledambilight/issues/28)) ([4579600](https://github.com/patimweb-labs/wledambilight/commit/4579600a85e08d5d9d0e4c55f92f7179597a4575))

## [0.5.5](https://github.com/patimweb-labs/wledambilight/compare/v0.5.4...v0.5.5) (2026-11-03)


### Bug fixes

* **release:** nur Pakete an das Release hängen ([#25](https://github.com/patimweb-labs/wledambilight/issues/25)) ([4ee336b](https://github.com/patimweb-labs/wledambilight/commit/4ee336b2587ed49eb984f52f5917598524cdfa9b))

## [0.5.4](https://github.com/patimweb-labs/wledambilight/compare/v0.5.3...v0.5.4) (2026-11-03)


### Bug fixes

* **release:** Windows, RPM und Flatpak bauen wieder, Oberfläche wird eingebettet ([#23](https://github.com/patimweb-labs/wledambilight/issues/23)) ([d8f0b55](https://github.com/patimweb-labs/wledambilight/commit/d8f0b5515f0f3642fd9b50bcb7b34fd60d0cd012))

## [0.5.3](https://github.com/patimweb-labs/wledambilight/compare/v0.5.2...v0.5.3) (2026-11-03)


### Bug fixes

* **flatpak:** custom-protocol beim Bau setzen ([#19](https://github.com/patimweb-labs/wledambilight/issues/19)) ([f38cba0](https://github.com/patimweb-labs/wledambilight/commit/f38cba07bcc99c78536e1caa1d4ba450947896de))
* **icons:** Zeichen aus dem Raster ueber markenwerk erzeugen ([#20](https://github.com/patimweb-labs/wledambilight/issues/20)) ([b94209a](https://github.com/patimweb-labs/wledambilight/commit/b94209abd70f9534205d6d62f204c71aadab1682))
* **release:** Tag-Push baut wieder Pakete, Versionen werden geprüft ([#22](https://github.com/patimweb-labs/wledambilight/issues/22)) ([2952181](https://github.com/patimweb-labs/wledambilight/commit/29521817ccfb2233d21a848b0206f243013b4839))

## [0.5.2](https://github.com/patimweb-labs/wledambilight/compare/v0.5.1...v0.5.2) (2026-11-02)


### Bug fixes

* **flatpak:** custom-protocol beim Bau setzen ([#19](https://github.com/patimweb-labs/wledambilight/issues/19)) ([f38cba0](https://github.com/patimweb-labs/wledambilight/commit/f38cba07bcc99c78536e1caa1d4ba450947896de))
* **icons:** Zeichen aus dem Raster ueber markenwerk erzeugen ([#20](https://github.com/patimweb-labs/wledambilight/issues/20)) ([b94209a](https://github.com/patimweb-labs/wledambilight/commit/b94209abd70f9534205d6d62f204c71aadab1682))
* **release:** Linux-, Windows- und Flatpak-Pakete wieder baubar ([#16](https://github.com/patimweb-labs/wledambilight/issues/16)) ([0786ff5](https://github.com/patimweb-labs/wledambilight/commit/0786ff51c36a899b4ed8fdcdd5d370a1eb7c866d))

## [0.5.2](https://github.com/patimweb-labs/wledambilight/compare/v0.5.1...v0.5.2) (2026-11-02)

### Bug Fixes

* Release-Pipeline repariert: Linux-Pakete, Windows-Paket und Flatpak entstehen wieder
  (0.5.0 und 0.5.1 enthielten nur die macOS-DMG)

## [0.5.1](https://github.com/patimweb-labs/wledambilight/compare/v0.5.0...v0.5.1) (2026-11-02)


### Documentation

* Ablauf ueber Branch und Pull Request festschreiben ([#14](https://github.com/patimweb-labs/wledambilight/issues/14)) ([f228893](https://github.com/patimweb-labs/wledambilight/commit/f2288935e15c241c1c7afa46ad8cafcd1c5a61fd))

### Bug Fixes

* **release:** Linux-Job installiert die Tauri-Systempakete — der Bau brach in `pango-sys` ab
* **release:** `icons/icon.ico` ergänzt, ohne das die Windows-Ressourcendatei nicht entsteht
* **release:** Windows- und Linux-Pakete fehlten im 0.5.0-Release, nur macOS wurde gebaut
* **flatpak:** `shared-modules` als Untermodul eingebunden (im CI-Checkout fehlte es) und die
  Oberfläche wird vor dem Sandkasten gebaut, weil `npm ci` dort abbricht
* **tauri:** `tauri.conf.json` stand auf 0.3.0; sie folgt jetzt der Version aus `Cargo.toml`

## [0.5.0](https://github.com/patimweb-labs/wledambilight/compare/v0.4.0...v0.5.0) (2026-11-02)


### ⚠ BREAKING CHANGES

* anderes Toolkit, andere Abhängigkeiten.

### Features

* Oberfläche als Web-Anwendung (Vue + Tauri) ([f336273](https://github.com/patimweb-labs/wledambilight/commit/f33627356e04929c698f5a623ecb56c98ba7d4a4))

## [0.4.0](https://github.com/patimweb-labs/wledambilight/compare/v0.3.0...v0.4.0) (2026-11-02)


### Features

* test picture instead of the screen ([664e11c](https://github.com/patimweb-labs/wledambilight/commit/664e11cefefe641c5d0ab408d015f05406658b46))
* the LED tape shows the strip as it lies, with an LED 0 tag ([4dc4c84](https://github.com/patimweb-labs/wledambilight/commit/4dc4c8475e42a82ba7c10feabbbb711d821af3d6))
* themes at runtime, Crosspoint look as the default ([cd09647](https://github.com/patimweb-labs/wledambilight/commit/cd0964713c18b9e75275e08e4974fe711c3277c4))


### Bug fixes

* change the resolution without a new portal session ([5aad2ea](https://github.com/patimweb-labs/wledambilight/commit/5aad2eae13381fcb864ba4d903fed8a6ddd96e95))
* move a zone's LED block and split only that zone ([c6c62ed](https://github.com/patimweb-labs/wledambilight/commit/c6c62ed047148b5ca69fc951c81908a0351ee54f))
* switch test picture and screen back and forth instantly ([33f2110](https://github.com/patimweb-labs/wledambilight/commit/33f2110cb761ae3de9f8a63de42588b018503ef3))
* the up/down arrows of the zone list were dead ([11a9a24](https://github.com/patimweb-labs/wledambilight/commit/11a9a24e0e30cd27c0941ff1c8fadaba68ea2e19))


### Build and packaging

* bump screencapturekit from 11.0.0 to 11.1.1 ([fdef499](https://github.com/patimweb-labs/wledambilight/commit/fdef4997fae8f0819f7aa9799b8002f8afd57ed2))
* bump screencapturekit from 11.0.0 to 11.1.1 ([379efbf](https://github.com/patimweb-labs/wledambilight/commit/379efbf1b1b95725f81041f25280a8e16c59b3bb))
* bump the cargo-patch group with 2 updates ([7f351c9](https://github.com/patimweb-labs/wledambilight/commit/7f351c925085d7beb77211fcd053ed3cbf6a902b))
* bump the cargo-patch group with 2 updates ([5290a84](https://github.com/patimweb-labs/wledambilight/commit/5290a8481792a07260a004e2e61a5216cde70114))
* bump ureq from 3.4.2 to 3.5.0 ([45e58fd](https://github.com/patimweb-labs/wledambilight/commit/45e58fd659c21816660da9e1e09fcbb5c35b18b0))
* bump ureq from 3.4.2 to 3.5.0 ([37219c4](https://github.com/patimweb-labs/wledambilight/commit/37219c4c4969372d8e2a7abb13b0d09580bdb5af))

## [0.3.0](https://github.com/Smotherer007/wledambilight/compare/v0.2.0...v0.3.0) (2026-10-20)


### Features

* OpenRGB, Razer Chroma, Govee and Nanoleaf as further device types ([0f89d59](https://github.com/Smotherer007/wledambilight/commit/0f89d595458e286490e2011214824d30eb369b26))

## [0.2.0](https://github.com/Smotherer007/wledambilight/compare/v0.1.0...v0.2.0) (2026-10-20)


### Features

* cross-platform support, new interface and release pipeline ([0cb446d](https://github.com/Smotherer007/wledambilight/commit/0cb446dc9fb86a4364305a3ad990ac8de6c9fb00))


### Bug fixes

* DDP test on macOS (connected UDP socket cannot be re-connected) ([be3a98d](https://github.com/Smotherer007/wledambilight/commit/be3a98d1196f2448a61ffbe2545f9227a50c0891))


### Refactoring

* adapt to the egui 0.37 API ([9f06516](https://github.com/Smotherer007/wledambilight/commit/9f06516c498798cf3463a4e62ddceec47bd8b34b))


### Build and packaging

* bump the cargo group with 3 updates ([4bfa354](https://github.com/Smotherer007/wledambilight/commit/4bfa3547e04e367563bcf1df1795d59d377603d0))
* bump the cargo group with 3 updates ([4f88bfa](https://github.com/Smotherer007/wledambilight/commit/4f88bfa5c223edac071f3f9641676a44da33baeb))
* link the Swift runtime rpath on macOS ([8ddfcb6](https://github.com/Smotherer007/wledambilight/commit/8ddfcb60730a2cef9d3eb033ca90e703c886353a))

## Changelog

All notable changes are listed here. New entries are added above by
[release-please](https://github.com/googleapis/release-please) from the
commit messages (see [CONTRIBUTING.md](CONTRIBUTING.md)).

## Before the first release (on top of 0.1.0)

### Features

- Five device types in one setup: WLED, OpenRGB, Razer Chroma, Govee and Nanoleaf, each with its own output driver and reconnect handling
- One search finds every device kind (mDNS, subnet sweep, Govee LAN scan, local OpenRGB and Synapse); Nanoleaf pairing included
- Windows (Windows Graphics Capture) and macOS (ScreenCaptureKit) support next to Linux; on both the app's own window is left out of the capture
- Native tray icon on Windows and macOS, monitor selection on both
- Redesigned interface: light spill around the preview, inspector with tabs, switches and segmented controls, empty states, embedded Inter font, new app icon
- German and English interface, following the system language
- Device discovery via mDNS on every OS (no `avahi-browse` needed); add devices by IP or host name
- `--minimized`, `--version`, `--help`; `--config` is honoured now
- `AMBILIGHT_DEMO=1` test picture
- Release pipeline with packages for all platforms, Flatpak manifest, GPL-3.0 license

### Bug fixes

- Zone edits now apply immediately (the sampling plan was only rebuilt when the capture size changed)
- A disabled device no longer shifts the colours of the devices after it
- Saturation scales the existing saturation instead of replacing it (grey areas no longer turn red)
- DDP: only the last packet of a frame sets the PUSH flag, so strips with more than 480 LEDs no longer tear; sequence numbers stay in 1–15
- LED rulers in the preview show the correct colours for reversed and BGR devices
- The incoming frame rate is measured (was always 0)
- The portal restore token is no longer overwritten by the UI, so the share dialog does not come back
- Arrow keys no longer move the zone while typing in a text field
- Pause respects the per-device frame rate limit
- The configuration is written atomically
- Tests compile again

### Performance

- Frames are shared instead of copied between capture, pipeline and preview
- New frames are sampled once; ticks in between only advance the smoothing
