# Third-Party Software Notices — HydroCaption Desktop (macOS Apple Silicon)

**Product:** HydroCaption Desktop (`v1.0.4`, macOS `aarch64-apple-darwin`)  
**Distribution:** Signed, Apple-notarized, and stapled macOS disk image (`HydroCaption_1.0.4_aarch64.dmg`) containing `HydroCaption.app`  
**Copyright:** Copyright (c) 2026 Drift Johnson (MushroomFleet). All rights reserved.

HydroCaption Desktop for macOS includes or relies on the third-party software components listed below. Each third-party component remains governed by its own license terms. Nothing in HydroCaption's `LICENSE` restricts any rights granted to you under these third-party licenses.

*(For Windows x64 distributions, see `3RD_PARTY_NOTICES_WINDOWS.md`.)*

---

## 1. Bundled External Media Sidecars (`ffmpeg` & `ffprobe`) — GNU GPL v3.0+

HydroCaption Desktop for macOS bundles unmodified static Apple Silicon (`arm64`) builds of **FFmpeg** (`ffmpeg` and `ffprobe`) as separate external sidecar executables inside `HydroCaption.app/Contents/MacOS/`.

- **Exact Build:** `ffmpeg version 9.1-https://www.martin-riedl.de` (and `ffprobe version 9.1-https://www.martin-riedl.de`)  
  `Copyright (c) 2000-2026 the FFmpeg developers` (`ffprobe`: `2007-2026`)  
  Built with `Apple clang version 14.0.0 (clang-1400.0.29.102)`
- **License:** GNU General Public License, version 3 or later (**GPL-3.0-or-later**)
- **Architectural Separation:** `HydroCaption.app/Contents/MacOS/hydrocaption-desktop` does **not** statically or dynamically link against FFmpeg libraries (`libavcodec`, `libavformat`, `libavutil`, `libavfilter`, `libswresample`, `libswscale`). HydroCaption invokes `ffmpeg` and `ffprobe` strictly as independent external command-line subprocesses over standard OS process pipes.
- **Corresponding Source Code & Build Information:**
  - Upstream FFmpeg source code: https://ffmpeg.org/download.html (release `9.1`)
  - Upstream macOS static build archive (Martin Riedl): https://ffmpeg.martin-riedl.de/
  - Upstream macOS build scripts: https://gitlab.com/martinr92/ffmpeg
  - Full GNU GPL v3.0 license text: https://www.gnu.org/licenses/gpl-3.0.html

### FFmpeg Build Configuration & Embedded Libraries
The bundled `ffmpeg 9.1` (`aarch64-apple-darwin`) static executables were compiled with:

```text
--prefix=/Volumes/ffmpeg_arm64/out --pkg-config-flags=--static
--extra-version='https://www.martin-riedl.de' --enable-gray --enable-libxml2
--enable-version3 --enable-gpl --enable-openssl --enable-libfreetype
--enable-fontconfig --enable-libharfbuzz --enable-libbluray --enable-libsnappy
--enable-libsrt --enable-libvmaf --enable-libass --enable-libklvanc --enable-libzimg
--enable-libzvbi --enable-libaom --enable-libdav1d --enable-libopenh264
--enable-libopenjpeg --enable-librav1e --enable-libsvtav1 --enable-libvpx
--enable-libvvenc --enable-libwebp --enable-libx264 --enable-libx265
--enable-libmp3lame --enable-libopus --enable-libvorbis --enable-libtheora
```

### GPL v3.0 Notice for FFmpeg

> FFmpeg is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 3 of the License, or (at your option) any later version.
>
> FFmpeg is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.
>
> You should have received a copy of the GNU General Public License along with FFmpeg. If not, see https://www.gnu.org/licenses/.

---

## 2. Notable & Weak-Copyleft Components Linked into `hydrocaption-desktop`

All Rust libraries compiled into `HydroCaption.app/Contents/MacOS/hydrocaption-desktop` for `aarch64-apple-darwin` are unmodified upstream crates. The following components carry file-level copyleft, data, or special notice requirements:

### Mozilla Public License 2.0 (`MPL-2.0`) — Unmodified Upstream Crates
Per MPL-2.0 §3.2, complete source code for these unmodified crates is available at their upstream repositories:

| Crate | Version | License | Upstream Source |
|---|---|---|---|
| `cssparser` | `0.38.0` | `MPL-2.0` | https://github.com/servo/rust-cssparser |
| `cssparser-macros` | `0.7.1` | `MPL-2.0` | https://github.com/servo/rust-cssparser |
| `dtoa-short` | `0.3.5` | `MPL-2.0` | https://github.com/upsuper/dtoa-short |
| `option-ext` | `0.2.0` | `MPL-2.0` | https://github.com/soc/option-ext.git |
| `selectors` | `0.41.0` | `MPL-2.0` | https://github.com/servo/stylo |

Full license text: https://www.mozilla.org/en-US/MPL/2.0/

### Unicode License v3 (`Unicode-3.0`) — ICU4X Components
Copyright © 1991-2026 Unicode, Inc. All rights reserved. Distributed under the Unicode License v3 (https://www.unicode.org/license.txt):

`icu_collections` (`2.4.0`), `icu_locale_core` (`2.4.0`), `icu_normalizer` (`2.4.0`), `icu_normalizer_data` (`2.4.0`), `icu_properties` (`2.4.0`), `icu_properties_data` (`2.4.0`), `icu_provider` (`2.4.0`), `litemap` (`0.8.3`), `potential_utf` (`0.1.6`), `tinystr` (`0.8.5`), `writeable` (`0.6.4`), `yoke` (`0.8.4`), `yoke-derive` (`0.8.4`), `zerofrom` (`0.1.8`), `zerofrom-derive` (`0.1.8`), `zerotrie` (`0.2.5`), `zerovec` (`0.11.9`), `zerovec-derive` (`0.11.7`).  
Upstream source: https://github.com/unicode-org/icu4x

### Community Data License Agreement — Permissive 2.0 (`CDLA-Permissive-2.0`)
- **`webpki-roots` (`1.0.12`)** — Mozilla CA root certificate store for `rustls`.  
  Upstream source: https://github.com/rustls/webpki-roots  
  License text: https://cdla.dev/permissive-2-0/

### Cryptography (`ring`) & Embedded SQLite
- **`ring` (`0.17.14`)** — `Apache-2.0 AND ISC` (contains portions derived from BoringSSL / OpenSSL; https://github.com/briansmith/ring).
- **SQLite** (amalgamation bundled via `rusqlite 0.32.1` / `libsqlite3-sys 0.30.1`, `MIT`) — SQLite itself is in the **Public Domain** (https://www.sqlite.org/copyright.html).

---

## 3. Direct Rust & Tauri Dependencies (`hydrocaption-desktop`)

| Crate | Version | License | Upstream Repository |
|---|---|---|---|
| `base64` | `0.21.7` | `MIT OR Apache-2.0` | https://github.com/marshallpierce/rust-base64 |
| `base64` | `0.22.1` | `MIT OR Apache-2.0` | https://github.com/marshallpierce/rust-base64 |
| `base64` | `0.23.1` | `MIT OR Apache-2.0` | https://github.com/marshallpierce/rust-base64 |
| `chrono` | `0.4.46` | `MIT OR Apache-2.0` | https://github.com/chronotope/chrono |
| `csv` | `1.4.0` | `Unlicense/MIT` | https://github.com/BurntSushi/rust-csv |
| `dirs` | `6.0.0` | `MIT OR Apache-2.0` | https://github.com/soc/dirs-rs |
| `dirs` | `7.0.0` | `MIT OR Apache-2.0` | https://codeberg.org/dirs/dirs-rs |
| `ebur128` | `0.1.11` | `MIT` | https://github.com/sdroege/ebur128 |
| `globset` | `0.4.22` | `Unlicense OR MIT` | https://github.com/BurntSushi/ripgrep/tree/master/crates/globset |
| `hex` | `0.4.3` | `MIT OR Apache-2.0` | https://github.com/KokaKiwi/rust-hex |
| `keyring` | `3.6.3` | `MIT OR Apache-2.0` | https://github.com/hwchen/keyring-rs.git |
| `minijinja` | `2.24.0` | `Apache-2.0` | https://github.com/mitsuhiko/minijinja |
| `rand` | `0.10.5` | `MIT OR Apache-2.0` | https://github.com/rust-random/rand |
| `rand` | `0.8.8` | `MIT OR Apache-2.0` | https://github.com/rust-random/rand |
| `regex` | `1.13.2` | `MIT OR Apache-2.0` | https://github.com/rust-lang/regex |
| `reqwest` | `0.12.28` | `MIT OR Apache-2.0` | https://github.com/seanmonstar/reqwest |
| `rusqlite` | `0.32.1` | `MIT` | https://github.com/rusqlite/rusqlite |
| `rustfft` | `6.4.1` | `MIT OR Apache-2.0` | https://github.com/ejmahler/RustFFT |
| `serde` | `1.0.230` | `MIT OR Apache-2.0` | https://github.com/serde-rs/serde |
| `serde_json` | `1.0.157` | `MIT OR Apache-2.0` | https://github.com/serde-rs/json |
| `sha2` | `0.10.9` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/hashes |
| `sha2` | `0.11.3` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/hashes |
| `tauri` | `2.13.1` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-build` | `2.8.1` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-plugin-dialog` | `2.9.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/plugins-workspace |
| `thiserror` | `2.0.21` | `MIT OR Apache-2.0` | https://github.com/dtolnay/thiserror |
| `tokio` | `1.54.2` | `MIT` | https://github.com/tokio-rs/tokio |
| `toml` | `0.8.23` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml` | `1.2.3+spec-1.1.0` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `uuid` | `1.29.3` | `Apache-2.0 OR MIT` | https://github.com/uuid-rs/uuid |
| `walkdir` | `2.5.1` | `Unlicense/MIT` | https://github.com/BurntSushi/walkdir |
| `which` | `7.0.3` | `MIT` | https://github.com/harryfei/which-rs.git |

---

## 4. Bundled Frontend Runtime Dependencies (WKWebView UI)

The compiled frontend bundle (`dist/`) embedded inside `HydroCaption.app/Contents/MacOS/hydrocaption-desktop` includes these runtime JavaScript packages:

| Package | Version | License | Upstream Repository |
|---|---|---|---|
| `@tauri-apps/api` | `2.13.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `@tauri-apps/plugin-dialog` | `2.9.0` | `MIT OR Apache-2.0` | https://github.com/tauri-apps/plugins-workspace |
| `react` | `19.3.1` | `MIT` | https://github.com/facebook/react |
| `react-dom` | `19.3.1` | `MIT` | https://github.com/facebook/react |
| `scheduler` | `0.28.0` | `MIT` | https://github.com/facebook/react |

---

## 5. macOS Runtime & Installer Packaging Components

| Component | Role | License / Terms | Reference |
|---|---|---|---|
| **Apple WebKit (`WKWebView`) & macOS System Frameworks** | Native desktop webview host (`WebKit.framework`) and dynamically linked OS frameworks (`AppKit`, `Foundation`, `Security`, `CoreFoundation`, `CoreGraphics`, `CoreAudio`, `AudioToolbox`, `AVFoundation`, `VideoToolbox`) provided by macOS 12.0+ | Apple macOS Software License Agreement | https://www.apple.com/legal/sla/ |
| **Tauri CLI & macOS DMG Bundler (`@tauri-apps/cli` / `tauri-bundler`)** | Packaging engine producing `HydroCaption.app` and `HydroCaption_*_aarch64.dmg` (via `hdiutil` and Tauri's `bundle_dmg.sh`) | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| **Apple Developer ID Code Signing & Notarization (`codesign` / `notarytool` / `stapler`)** | Hardened Runtime signing, Apple notarization, and offline Gatekeeper ticket stapling for macOS distribution | Apple Developer Program License Agreement | https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution |

---

## 6. Complete macOS `aarch64-apple-darwin` Rust Dependency Manifest (339 Crates)

Generated directly from `cargo metadata --filter-platform aarch64-apple-darwin` for `hydrocaption-desktop v1.0.4` (normal and build dependencies):

<details>
<summary>Expand full list of 339 Rust crates</summary>

| Crate | Version | License | Upstream Repository |
|---|---|---|---|
| `adler2` | `2.0.1` | `0BSD OR MIT OR Apache-2.0` | https://github.com/oyvindln/adler2 |
| `ahash` | `0.8.17` | `MIT OR Apache-2.0` | https://github.com/tkaitchuck/ahash |
| `aho-corasick` | `1.1.5` | `Unlicense OR MIT` | https://github.com/BurntSushi/aho-corasick |
| `alloc-no-stdlib` | `3.0.0` | `BSD-3-Clause` | https://github.com/dropbox/rust-alloc-no-stdlib |
| `alloc-stdlib` | `0.3.0` | `BSD-3-Clause` | https://github.com/dropbox/rust-alloc-no-stdlib |
| `anyhow` | `1.0.105` | `MIT OR Apache-2.0` | https://github.com/dtolnay/anyhow |
| `atomic-waker` | `1.1.2` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/atomic-waker |
| `autocfg` | `1.5.2` | `Apache-2.0 OR MIT` | https://github.com/cuviper/autocfg |
| `base64` | `0.21.7` | `MIT OR Apache-2.0` | https://github.com/marshallpierce/rust-base64 |
| `base64` | `0.22.1` | `MIT OR Apache-2.0` | https://github.com/marshallpierce/rust-base64 |
| `base64` | `0.23.1` | `MIT OR Apache-2.0` | https://github.com/marshallpierce/rust-base64 |
| `bit-set` | `0.11.1` | `Apache-2.0 OR MIT` | https://github.com/contain-rs/bit-vec |
| `bit-vec` | `0.10.2` | `Apache-2.0 OR MIT` | https://github.com/contain-rs/bit-vec |
| `bitflags` | `1.3.2` | `MIT/Apache-2.0` | https://github.com/bitflags/bitflags |
| `bitflags` | `2.13.2` | `MIT OR Apache-2.0` | https://github.com/bitflags/bitflags |
| `block-buffer` | `0.10.4` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/utils |
| `block-buffer` | `0.12.2` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/utils |
| `block2` | `0.6.2` | `MIT` | https://github.com/madsmtm/objc2 |
| `brotli` | `9.1.5` | `BSD-3-Clause AND MIT` | https://github.com/dropbox/rust-brotli |
| `brotli-decompressor` | `6.4.2` | `BSD-3-Clause/MIT` | https://github.com/dropbox/rust-brotli-decompressor |
| `bstr` | `1.14.0` | `MIT OR Apache-2.0` | https://github.com/BurntSushi/bstr |
| `byteorder` | `1.5.1` | `Unlicense OR MIT` | https://github.com/BurntSushi/byteorder |
| `bytes` | `1.12.2` | `MIT` | https://github.com/tokio-rs/bytes |
| `camino` | `1.2.6` | `MIT OR Apache-2.0` | https://github.com/camino-rs/camino |
| `cargo-platform` | `0.3.3` | `MIT OR Apache-2.0` | https://github.com/rust-lang/cargo |
| `cargo_metadata` | `0.23.1` | `MIT` | https://github.com/oli-obk/cargo_metadata |
| `cargo_toml` | `1.0.1` | `Apache-2.0 OR MIT` | https://gitlab.com/lib.rs/cargo_toml |
| `cc` | `1.14.0` | `MIT OR Apache-2.0` | https://github.com/rust-lang/cc-rs |
| `cfb` | `0.14.0` | `MIT` | https://github.com/mdsteele/rust-cfb |
| `cfg-if` | `1.0.5` | `MIT OR Apache-2.0` | https://github.com/rust-lang/cfg-if |
| `cfg_aliases` | `0.2.2` | `MIT` | https://github.com/katharostech/cfg_aliases |
| `chacha20` | `0.10.2` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/stream-ciphers |
| `chrono` | `0.4.46` | `MIT OR Apache-2.0` | https://github.com/chronotope/chrono |
| `const-oid` | `0.10.3` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/formats |
| `cookie` | `0.18.4` | `MIT OR Apache-2.0` | https://github.com/SergioBenitez/cookie-rs |
| `core-foundation` | `0.10.1` | `MIT OR Apache-2.0` | https://github.com/servo/core-foundation-rs |
| `core-foundation-sys` | `0.8.7` | `MIT OR Apache-2.0` | https://github.com/servo/core-foundation-rs |
| `core-graphics` | `0.25.0` | `MIT OR Apache-2.0` | https://github.com/servo/core-foundation-rs |
| `core-graphics-types` | `0.2.0` | `MIT OR Apache-2.0` | https://github.com/servo/core-foundation-rs |
| `cpufeatures` | `0.2.17` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/utils |
| `cpufeatures` | `0.3.2` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/utils |
| `crc32fast` | `1.5.6` | `MIT OR Apache-2.0` | https://github.com/srijs/rust-crc32fast |
| `crossbeam-channel` | `0.5.17` | `MIT OR Apache-2.0` | https://github.com/crossbeam-rs/crossbeam |
| `crossbeam-utils` | `0.8.23` | `MIT OR Apache-2.0` | https://github.com/crossbeam-rs/crossbeam |
| `crypto-common` | `0.1.7` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/traits |
| `crypto-common` | `0.2.2` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/traits |
| `cssparser` | `0.38.0` | `MPL-2.0` | https://github.com/servo/rust-cssparser |
| `cssparser-macros` | `0.7.1` | `MPL-2.0` | https://github.com/servo/rust-cssparser |
| `csv` | `1.4.0` | `Unlicense/MIT` | https://github.com/BurntSushi/rust-csv |
| `csv-core` | `0.1.13` | `Unlicense/MIT` | https://github.com/BurntSushi/rust-csv |
| `ctor` | `1.0.14` | `Apache-2.0 OR MIT` | https://github.com/mmastrac/linktime |
| `darling` | `0.24.1` | `MIT` | https://github.com/TedDriggs/darling |
| `darling_core` | `0.24.1` | `MIT` | https://github.com/TedDriggs/darling |
| `darling_macro` | `0.24.1` | `MIT` | https://github.com/TedDriggs/darling |
| `dasp_frame` | `0.11.0` | `MIT OR Apache-2.0` | https://github.com/rustaudio/dasp.git |
| `dasp_sample` | `0.11.0` | `MIT OR Apache-2.0` | https://github.com/rustaudio/sample.git |
| `deranged` | `0.5.9` | `MIT OR Apache-2.0` | https://github.com/jhpratt/deranged |
| `derive_more` | `2.1.1` | `MIT` | https://github.com/JelteF/derive_more |
| `derive_more-impl` | `2.1.1` | `MIT` | https://github.com/JelteF/derive_more |
| `digest` | `0.10.7` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/traits |
| `digest` | `0.11.3` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/traits |
| `dirs` | `6.0.0` | `MIT OR Apache-2.0` | https://github.com/soc/dirs-rs |
| `dirs` | `7.0.0` | `MIT OR Apache-2.0` | https://codeberg.org/dirs/dirs-rs |
| `dirs-sys` | `0.5.0` | `MIT OR Apache-2.0` | https://github.com/dirs-dev/dirs-sys-rs |
| `dispatch2` | `0.3.1` | `Zlib OR Apache-2.0 OR MIT` | https://github.com/madsmtm/objc2 |
| `displaydoc` | `0.2.7` | `MIT OR Apache-2.0` | https://github.com/yaahc/displaydoc |
| `dom_query` | `0.30.0` | `MIT` | https://github.com/niklak/dom_query |
| `dpi` | `0.1.2` | `Apache-2.0 AND MIT` | https://github.com/rust-windowing/winit |
| `dtoa` | `1.0.11` | `MIT OR Apache-2.0` | https://github.com/dtolnay/dtoa |
| `dtoa-short` | `0.3.5` | `MPL-2.0` | https://github.com/upsuper/dtoa-short |
| `dunce` | `1.0.5` | `CC0-1.0 OR MIT-0 OR Apache-2.0` | https://gitlab.com/kornelski/dunce |
| `dyn-clone` | `1.0.20` | `MIT OR Apache-2.0` | https://github.com/dtolnay/dyn-clone |
| `ebur128` | `0.1.11` | `MIT` | https://github.com/sdroege/ebur128 |
| `either` | `1.19.0` | `MIT OR Apache-2.0` | https://github.com/rayon-rs/either |
| `embed-resource` | `3.0.12` | `MIT` | https://github.com/nabijaczleweli/rust-embed-resource |
| `embed_plist` | `1.2.2` | `MIT OR Apache-2.0` | https://github.com/nvzqz/embed-plist-rs |
| `env_home` | `0.1.0` | `MIT OR Apache-2.0` | https://github.com/notpeter/env-home |
| `equivalent` | `1.0.3` | `Apache-2.0 OR MIT` | https://github.com/indexmap-rs/equivalent |
| `erased-serde` | `0.4.11` | `MIT OR Apache-2.0` | https://github.com/dtolnay/erased-serde |
| `errno` | `0.3.15` | `MIT OR Apache-2.0` | https://github.com/lambda-fairy/rust-errno |
| `fallible-iterator` | `0.3.0` | `MIT/Apache-2.0` | https://github.com/sfackler/rust-fallible-iterator |
| `fallible-streaming-iterator` | `0.1.9` | `MIT/Apache-2.0` | https://github.com/sfackler/fallible-streaming-iterator |
| `fastrand` | `2.5.0` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/fastrand |
| `fdeflate` | `0.3.7` | `MIT OR Apache-2.0` | https://github.com/image-rs/fdeflate |
| `find-msvc-tools` | `0.1.18` | `MIT OR Apache-2.0` | https://github.com/rust-lang/cc-rs |
| `flate2` | `1.1.11` | `MIT OR Apache-2.0` | https://github.com/rust-lang/flate2-rs |
| `fnv` | `1.0.7` | `Apache-2.0 / MIT` | https://github.com/servo/rust-fnv |
| `foldhash` | `0.2.0` | `Zlib` | https://github.com/orlp/foldhash |
| `foreign-types` | `0.5.0` | `MIT/Apache-2.0` | https://github.com/sfackler/foreign-types |
| `foreign-types-macros` | `0.2.4` | `MIT/Apache-2.0` | https://github.com/sfackler/foreign-types |
| `foreign-types-shared` | `0.3.1` | `MIT/Apache-2.0` | https://github.com/sfackler/foreign-types |
| `form_urlencoded` | `1.2.3` | `MIT OR Apache-2.0` | https://github.com/servo/rust-url |
| `futures-channel` | `0.3.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-core` | `0.3.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-io` | `0.3.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-macro` | `0.3.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-sink` | `0.3.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-task` | `0.3.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-util` | `0.3.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `generic-array` | `0.14.7` | `MIT` | https://github.com/fizyk20/generic-array.git |
| `getrandom` | `0.2.17` | `MIT OR Apache-2.0` | https://github.com/rust-random/getrandom |
| `getrandom` | `0.3.4` | `MIT OR Apache-2.0` | https://github.com/rust-random/getrandom |
| `getrandom` | `0.4.4` | `MIT OR Apache-2.0` | https://github.com/rust-random/getrandom |
| `glob` | `0.3.4` | `MIT OR Apache-2.0` | https://github.com/rust-lang/glob |
| `globset` | `0.4.22` | `Unlicense OR MIT` | https://github.com/BurntSushi/ripgrep/tree/master/crates/globset |
| `hashbrown` | `0.12.3` | `MIT OR Apache-2.0` | https://github.com/rust-lang/hashbrown |
| `hashbrown` | `0.14.5` | `MIT OR Apache-2.0` | https://github.com/rust-lang/hashbrown |
| `hashbrown` | `0.17.2` | `MIT OR Apache-2.0` | https://github.com/rust-lang/hashbrown |
| `hashlink` | `0.9.1` | `MIT OR Apache-2.0` | https://github.com/kyren/hashlink |
| `heck` | `0.5.0` | `MIT OR Apache-2.0` | https://github.com/withoutboats/heck |
| `hex` | `0.4.3` | `MIT OR Apache-2.0` | https://github.com/KokaKiwi/rust-hex |
| `html5ever` | `0.40.1` | `MIT OR Apache-2.0` | https://github.com/servo/html5ever |
| `http` | `1.6.0` | `MIT OR Apache-2.0` | https://github.com/hyperium/http |
| `http-body` | `1.1.0` | `MIT` | https://github.com/hyperium/http-body |
| `http-body-util` | `0.1.5` | `MIT` | https://github.com/hyperium/http-body |
| `http-range` | `0.1.6` | `MIT` | https://github.com/bancek/rust-http-range.git |
| `httparse` | `1.10.1` | `MIT OR Apache-2.0` | https://github.com/seanmonstar/httparse |
| `hybrid-array` | `0.4.16` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/hybrid-array |
| `hyper` | `1.13.1` | `MIT` | https://github.com/hyperium/hyper |
| `hyper-rustls` | `0.27.10` | `Apache-2.0 OR ISC OR MIT` | https://github.com/rustls/hyper-rustls |
| `hyper-util` | `0.1.22` | `MIT` | https://github.com/hyperium/hyper-util |
| `iana-time-zone` | `0.1.65` | `MIT OR Apache-2.0` | https://github.com/strawlab/iana-time-zone |
| `ico` | `0.6.0` | `MIT` | https://github.com/mdsteele/rust-ico |
| `icu_collections` | `2.4.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_locale_core` | `2.4.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_normalizer` | `2.4.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_normalizer_data` | `2.4.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_properties` | `2.4.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_properties_data` | `2.4.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_provider` | `2.4.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `ident_case` | `1.0.1` | `MIT/Apache-2.0` | https://github.com/TedDriggs/ident_case |
| `idna` | `1.1.0` | `MIT OR Apache-2.0` | https://github.com/servo/rust-url/ |
| `idna_adapter` | `1.2.2` | `Apache-2.0 OR MIT` | https://github.com/hsivonen/idna_adapter |
| `indexmap` | `1.9.3` | `Apache-2.0 OR MIT` | https://github.com/bluss/indexmap |
| `indexmap` | `2.15.0` | `Apache-2.0 OR MIT` | https://github.com/indexmap-rs/indexmap |
| `infer` | `0.22.0` | `MIT` | https://github.com/bojand/infer |
| `ipnet` | `2.12.3` | `MIT OR Apache-2.0` | https://github.com/krisprice/ipnet |
| `itoa` | `1.0.19` | `MIT OR Apache-2.0` | https://github.com/dtolnay/itoa |
| `json-patch` | `5.0.0` | `MIT/Apache-2.0` | https://github.com/idubrov/json-patch |
| `jsonptr` | `0.8.2` | `MIT OR Apache-2.0` | https://github.com/chanced/jsonptr |
| `keyboard-types` | `0.8.3` | `MIT OR Apache-2.0` | https://github.com/rust-windowing/keyboard-types |
| `keyring` | `3.6.3` | `MIT OR Apache-2.0` | https://github.com/hwchen/keyring-rs.git |
| `libc` | `0.2.191` | `MIT OR Apache-2.0` | https://github.com/rust-lang/libc |
| `libsqlite3-sys` | `0.30.1` | `MIT` | https://github.com/rusqlite/rusqlite |
| `litemap` | `0.8.3` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `lock_api` | `0.4.14` | `MIT OR Apache-2.0` | https://github.com/Amanieu/parking_lot |
| `log` | `0.4.35` | `MIT OR Apache-2.0` | https://github.com/rust-lang/log |
| `lru-slab` | `0.1.3` | `MIT OR Apache-2.0 OR Zlib` | https://github.com/Ralith/lru-slab |
| `markup5ever` | `0.40.0` | `MIT OR Apache-2.0` | https://github.com/servo/html5ever |
| `memchr` | `2.8.4` | `Unlicense OR MIT` | https://github.com/BurntSushi/memchr |
| `memo-map` | `0.3.4` | `Apache-2.0` | https://github.com/mitsuhiko/memo-map |
| `mime` | `0.3.18` | `MIT OR Apache-2.0` | https://github.com/hyperium/mime |
| `mime_guess` | `2.0.5` | `MIT` | https://github.com/abonander/mime_guess |
| `minijinja` | `2.24.0` | `Apache-2.0` | https://github.com/mitsuhiko/minijinja |
| `miniz_oxide` | `0.8.9` | `MIT OR Zlib OR Apache-2.0` | https://github.com/Frommi/miniz_oxide/tree/master/miniz_oxide |
| `miniz_oxide` | `0.9.1` | `MIT OR Zlib OR Apache-2.0` | https://github.com/Frommi/miniz_oxide/tree/master/miniz_oxide |
| `mio` | `1.2.6` | `MIT` | https://github.com/tokio-rs/mio |
| `muda` | `0.22.2` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/muda |
| `new_debug_unreachable` | `1.0.6` | `MIT` | https://github.com/mbrubeck/rust-debug-unreachable |
| `num-complex` | `0.4.6` | `MIT OR Apache-2.0` | https://github.com/rust-num/num-complex |
| `num-conv` | `0.2.2` | `MIT OR Apache-2.0` | https://github.com/jhpratt/num-conv |
| `num-integer` | `0.1.47` | `MIT OR Apache-2.0` | https://github.com/rust-num/num-integer |
| `num-traits` | `0.2.19` | `MIT OR Apache-2.0` | https://github.com/rust-num/num-traits |
| `objc2` | `0.6.5` | `MIT` | https://github.com/madsmtm/objc2 |
| `objc2-app-kit` | `0.3.2` | `Zlib OR Apache-2.0 OR MIT` | https://github.com/madsmtm/objc2 |
| `objc2-core-foundation` | `0.3.2` | `Zlib OR Apache-2.0 OR MIT` | https://github.com/madsmtm/objc2 |
| `objc2-core-graphics` | `0.3.2` | `Zlib OR Apache-2.0 OR MIT` | https://github.com/madsmtm/objc2 |
| `objc2-encode` | `4.1.0` | `MIT` | https://github.com/madsmtm/objc2 |
| `objc2-exception-helper` | `0.1.1` | `Zlib OR Apache-2.0 OR MIT` | https://github.com/madsmtm/objc2 |
| `objc2-foundation` | `0.3.2` | `MIT` | https://github.com/madsmtm/objc2 |
| `objc2-io-surface` | `0.3.2` | `Zlib OR Apache-2.0 OR MIT` | https://github.com/madsmtm/objc2 |
| `objc2-quartz-core` | `0.3.2` | `Zlib OR Apache-2.0 OR MIT` | https://github.com/madsmtm/objc2 |
| `objc2-uniform-type-identifiers` | `0.3.2` | `Zlib OR Apache-2.0 OR MIT` | https://github.com/madsmtm/objc2 |
| `objc2-web-kit` | `0.3.2` | `Zlib OR Apache-2.0 OR MIT` | https://github.com/madsmtm/objc2 |
| `once_cell` | `1.21.4` | `MIT OR Apache-2.0` | https://github.com/matklad/once_cell |
| `option-ext` | `0.2.0` | `MPL-2.0` | https://github.com/soc/option-ext.git |
| `parking_lot` | `0.12.5` | `MIT OR Apache-2.0` | https://github.com/Amanieu/parking_lot |
| `parking_lot_core` | `0.9.12` | `MIT OR Apache-2.0` | https://github.com/Amanieu/parking_lot |
| `percent-encoding` | `2.3.2` | `MIT OR Apache-2.0` | https://github.com/servo/rust-url/ |
| `phf` | `0.14.0` | `MIT` | https://github.com/rust-phf/rust-phf |
| `phf_codegen` | `0.14.0` | `MIT` | https://github.com/rust-phf/rust-phf |
| `phf_generator` | `0.14.0` | `MIT` | https://github.com/rust-phf/rust-phf |
| `phf_macros` | `0.14.0` | `MIT` | https://github.com/rust-phf/rust-phf |
| `phf_shared` | `0.14.0` | `MIT` | https://github.com/rust-phf/rust-phf |
| `pin-project-lite` | `0.2.19` | `Apache-2.0 OR MIT` | https://github.com/taiki-e/pin-project-lite |
| `pkg-config` | `0.3.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/pkg-config-rs |
| `plist` | `1.10.5` | `MIT` | https://github.com/ebarnard/rust-plist/ |
| `png` | `0.18.1` | `MIT OR Apache-2.0` | https://github.com/image-rs/image-png |
| `potential_utf` | `0.1.6` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `powerfmt` | `0.2.1` | `MIT OR Apache-2.0` | https://github.com/jhpratt/powerfmt |
| `ppv-lite86` | `0.2.21` | `MIT OR Apache-2.0` | https://github.com/cryptocorrosion/cryptocorrosion |
| `precomputed-hash` | `0.1.1` | `MIT` | https://github.com/emilio/precomputed-hash |
| `primal-check` | `0.3.4` | `MIT OR Apache-2.0` | https://github.com/huonw/primal |
| `proc-macro2` | `1.0.107` | `MIT OR Apache-2.0` | https://github.com/dtolnay/proc-macro2 |
| `quick-xml` | `0.42.0` | `MIT` | https://github.com/tafia/quick-xml |
| `quinn` | `0.11.12` | `MIT OR Apache-2.0` | https://github.com/quinn-rs/quinn |
| `quinn-proto` | `0.11.19` | `MIT OR Apache-2.0` | https://github.com/quinn-rs/quinn |
| `quinn-udp` | `0.5.16` | `MIT OR Apache-2.0` | https://github.com/quinn-rs/quinn |
| `quote` | `1.0.47` | `MIT OR Apache-2.0` | https://github.com/dtolnay/quote |
| `rand` | `0.10.5` | `MIT OR Apache-2.0` | https://github.com/rust-random/rand |
| `rand` | `0.8.8` | `MIT OR Apache-2.0` | https://github.com/rust-random/rand |
| `rand_chacha` | `0.3.1` | `MIT OR Apache-2.0` | https://github.com/rust-random/rand |
| `rand_core` | `0.10.1` | `MIT OR Apache-2.0` | https://github.com/rust-random/rand_core |
| `rand_core` | `0.6.4` | `MIT OR Apache-2.0` | https://github.com/rust-random/rand |
| `rand_pcg` | `0.10.3` | `MIT OR Apache-2.0` | https://github.com/rust-random/rngs |
| `raw-window-handle` | `0.6.2` | `MIT OR Apache-2.0 OR Zlib` | https://github.com/rust-windowing/raw-window-handle |
| `regex` | `1.13.2` | `MIT OR Apache-2.0` | https://github.com/rust-lang/regex |
| `regex-automata` | `0.4.19` | `MIT OR Apache-2.0` | https://github.com/rust-lang/regex |
| `regex-syntax` | `0.8.12` | `MIT OR Apache-2.0` | https://github.com/rust-lang/regex |
| `reqwest` | `0.12.28` | `MIT OR Apache-2.0` | https://github.com/seanmonstar/reqwest |
| `rfd` | `0.18.0` | `MIT` | https://github.com/PolyMeilex/rfd |
| `ring` | `0.17.14` | `Apache-2.0 AND ISC` | https://github.com/briansmith/ring |
| `rusqlite` | `0.32.1` | `MIT` | https://github.com/rusqlite/rusqlite |
| `rustc-hash` | `2.1.4` | `Apache-2.0 OR MIT` | https://github.com/rust-lang/rustc-hash |
| `rustc_version` | `0.4.1` | `MIT OR Apache-2.0` | https://github.com/djc/rustc-version-rs |
| `rustfft` | `6.4.1` | `MIT OR Apache-2.0` | https://github.com/ejmahler/RustFFT |
| `rustix` | `1.1.6` | `Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT` | https://github.com/bytecodealliance/rustix |
| `rustls` | `0.23.49` | `Apache-2.0 OR ISC OR MIT` | https://github.com/rustls/rustls |
| `rustls-pki-types` | `1.16.0` | `MIT OR Apache-2.0` | https://github.com/rustls/pki-types |
| `rustls-webpki` | `0.103.17` | `ISC` | https://github.com/rustls/webpki |
| `ryu` | `1.0.23` | `Apache-2.0 OR BSL-1.0` | https://github.com/dtolnay/ryu |
| `same-file` | `1.0.6` | `Unlicense/MIT` | https://github.com/BurntSushi/same-file |
| `schemars` | `0.8.22` | `MIT` | https://github.com/GREsau/schemars |
| `schemars_derive` | `0.8.22` | `MIT` | https://github.com/GREsau/schemars |
| `scopeguard` | `1.2.0` | `MIT OR Apache-2.0` | https://github.com/bluss/scopeguard |
| `security-framework` | `3.7.0` | `MIT OR Apache-2.0` | https://github.com/kornelski/rust-security-framework |
| `security-framework-sys` | `2.17.0` | `MIT OR Apache-2.0` | https://github.com/kornelski/rust-security-framework |
| `selectors` | `0.41.0` | `MPL-2.0` | https://github.com/servo/stylo |
| `semver` | `1.0.28` | `MIT OR Apache-2.0` | https://github.com/dtolnay/semver |
| `serde` | `1.0.230` | `MIT OR Apache-2.0` | https://github.com/serde-rs/serde |
| `serde-untagged` | `0.1.9` | `MIT OR Apache-2.0` | https://github.com/dtolnay/serde-untagged |
| `serde_core` | `1.0.230` | `MIT OR Apache-2.0` | https://github.com/serde-rs/serde |
| `serde_derive` | `1.0.230` | `MIT OR Apache-2.0` | https://github.com/serde-rs/serde |
| `serde_derive_internals` | `0.29.1` | `MIT OR Apache-2.0` | https://github.com/serde-rs/serde |
| `serde_json` | `1.0.157` | `MIT OR Apache-2.0` | https://github.com/serde-rs/json |
| `serde_repr` | `0.1.21` | `MIT OR Apache-2.0` | https://github.com/dtolnay/serde-repr |
| `serde_spanned` | `0.6.9` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `serde_spanned` | `1.1.3` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `serde_urlencoded` | `0.7.1` | `MIT/Apache-2.0` | https://github.com/nox/serde_urlencoded |
| `serde_with` | `3.25.0` | `MIT OR Apache-2.0` | https://github.com/jonasbb/serde_with/ |
| `serde_with_macros` | `3.25.0` | `MIT OR Apache-2.0` | https://github.com/jonasbb/serde_with/ |
| `serialize-to-javascript` | `0.1.2` | `MIT OR Apache-2.0` | https://github.com/chippers/serialize-to-javascript |
| `serialize-to-javascript-impl` | `0.1.2` | `MIT OR Apache-2.0` | https://github.com/chippers/serialize-to-javascript |
| `servo_arc` | `0.5.0` | `MIT OR Apache-2.0` | https://github.com/servo/stylo |
| `sha2` | `0.10.9` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/hashes |
| `sha2` | `0.11.3` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/hashes |
| `shlex` | `2.0.1` | `MIT OR Apache-2.0` | https://github.com/comex/rust-shlex |
| `signal-hook-registry` | `1.4.9` | `MIT OR Apache-2.0` | https://github.com/vorner/signal-hook |
| `simd-adler32` | `0.3.10` | `MIT` | https://github.com/mcountryman/simd-adler32 |
| `siphasher` | `1.0.5` | `MIT OR Apache-2.0` | https://github.com/jedisct1/rust-siphash |
| `slab` | `0.4.12` | `MIT` | https://github.com/tokio-rs/slab |
| `smallvec` | `1.16.6` | `MIT OR Apache-2.0` | https://github.com/smallvec/smallvec |
| `socket2` | `0.6.7` | `MIT OR Apache-2.0` | https://github.com/rust-lang/socket2 |
| `stable_deref_trait` | `1.2.1` | `MIT OR Apache-2.0` | https://github.com/storyyeller/stable_deref_trait |
| `static_vcruntime` | `3.0.0` | `MIT OR Apache-2.0 OR Zlib` | https://github.com/ChrisDenton/static_vcruntime |
| `strength_reduce` | `0.2.4` | `MIT OR Apache-2.0` | http://github.com/ejmahler/strength_reduce |
| `string_cache` | `0.11.0` | `MIT OR Apache-2.0` | https://github.com/servo/string-cache |
| `string_cache_codegen` | `0.11.2` | `MIT OR Apache-2.0` | https://github.com/servo/string-cache |
| `strsim` | `0.11.1` | `MIT` | https://github.com/rapidfuzz/strsim-rs |
| `subtle` | `2.6.1` | `BSD-3-Clause` | https://github.com/dalek-cryptography/subtle |
| `swift-rs` | `1.0.9` | `MIT OR Apache-2.0` | https://github.com/Brendonovich/swift-rs |
| `syn` | `2.0.119` | `MIT OR Apache-2.0` | https://github.com/dtolnay/syn |
| `syn` | `3.0.10` | `MIT OR Apache-2.0` | https://github.com/dtolnay/syn |
| `sync_wrapper` | `1.0.3` | `Apache-2.0` | https://github.com/Actyx/sync_wrapper |
| `synstructure` | `0.14.0` | `MIT` | https://github.com/mystor/synstructure |
| `tao` | `0.38.0` | `Apache-2.0` | https://github.com/tauri-apps/tao |
| `tauri` | `2.13.1` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-build` | `2.8.1` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-codegen` | `2.8.1` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-macros` | `2.8.1` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-plugin` | `2.8.1` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-plugin-dialog` | `2.9.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/plugins-workspace |
| `tauri-plugin-fs` | `2.8.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/plugins-workspace |
| `tauri-runtime` | `2.13.1` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-runtime-wry` | `2.14.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-utils` | `2.11.1` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-winres` | `0.3.7` | `MIT` | https://github.com/tauri-apps/winres |
| `tendril` | `0.5.1` | `MIT OR Apache-2.0` | https://github.com/servo/html5ever |
| `thiserror` | `2.0.21` | `MIT OR Apache-2.0` | https://github.com/dtolnay/thiserror |
| `thiserror-impl` | `2.0.21` | `MIT OR Apache-2.0` | https://github.com/dtolnay/thiserror |
| `time` | `0.3.55` | `MIT OR Apache-2.0` | https://github.com/time-rs/time |
| `time-core` | `0.1.9` | `MIT OR Apache-2.0` | https://github.com/time-rs/time |
| `time-macros` | `0.2.32` | `MIT OR Apache-2.0` | https://github.com/time-rs/time |
| `tinystr` | `0.8.5` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `tinyvec` | `1.13.3` | `Zlib OR Apache-2.0 OR MIT` | https://github.com/Lokathor/tinyvec |
| `tokio` | `1.54.2` | `MIT` | https://github.com/tokio-rs/tokio |
| `tokio-macros` | `2.7.2` | `MIT` | https://github.com/tokio-rs/tokio |
| `tokio-rustls` | `0.26.6` | `MIT OR Apache-2.0` | https://github.com/rustls/tokio-rustls |
| `toml` | `0.8.23` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml` | `1.2.3+spec-1.1.0` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml_datetime` | `0.6.11` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml_datetime` | `1.1.3+spec-1.1.0` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml_edit` | `0.22.27` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml_parser` | `1.1.7+spec-1.1.0` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml_write` | `0.1.2` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml_writer` | `1.2.0+spec-1.1.0` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `tower` | `0.5.3` | `MIT` | https://github.com/tower-rs/tower |
| `tower-http` | `0.6.11` | `MIT` | https://github.com/tower-rs/tower-http |
| `tower-layer` | `0.3.3` | `MIT` | https://github.com/tower-rs/tower |
| `tower-service` | `0.3.3` | `MIT` | https://github.com/tower-rs/tower |
| `tracing` | `0.1.44` | `MIT` | https://github.com/tokio-rs/tracing |
| `tracing-core` | `0.1.37` | `MIT` | https://github.com/tokio-rs/tracing |
| `transpose` | `0.2.3` | `MIT OR Apache-2.0` | https://github.com/ejmahler/transpose |
| `tray-icon` | `0.27.0` | `MIT OR Apache-2.0` | https://github.com/tauri-apps/tray-icon |
| `try-lock` | `0.2.5` | `MIT` | https://github.com/seanmonstar/try-lock |
| `typeid` | `1.0.3` | `MIT OR Apache-2.0` | https://github.com/dtolnay/typeid |
| `typenum` | `1.20.1` | `MIT OR Apache-2.0` | https://github.com/paholg/typenum |
| `unicase` | `2.10.0` | `MIT OR Apache-2.0` | https://github.com/seanmonstar/unicase |
| `unicode-ident` | `1.0.27` | `(MIT OR Apache-2.0) AND Unicode-3.0` | https://github.com/dtolnay/unicode-ident |
| `untrusted` | `0.9.0` | `ISC` | https://github.com/briansmith/untrusted |
| `url` | `2.5.9` | `MIT OR Apache-2.0` | https://github.com/servo/rust-url |
| `urlpattern` | `0.6.0` | `MIT` | https://github.com/denoland/rust-urlpattern |
| `utf8_iter` | `1.1.0` | `Apache-2.0 OR MIT` | https://github.com/hsivonen/utf8_iter |
| `utf_types` | `1.0.0` | `Apache-2.0 OR MIT` | https://github.com/hsivonen/utf_types |
| `uuid` | `1.29.3` | `Apache-2.0 OR MIT` | https://github.com/uuid-rs/uuid |
| `vcpkg` | `0.2.15` | `MIT/Apache-2.0` | https://github.com/mcgoo/vcpkg-rs |
| `version_check` | `0.9.5` | `MIT/Apache-2.0` | https://github.com/SergioBenitez/version_check |
| `walkdir` | `2.5.1` | `Unlicense/MIT` | https://github.com/BurntSushi/walkdir |
| `want` | `0.3.2` | `MIT` | https://github.com/seanmonstar/want |
| `web-time` | `1.1.0` | `MIT OR Apache-2.0` | https://github.com/daxpedda/web-time |
| `web_atoms` | `0.3.0` | `MIT OR Apache-2.0` | https://github.com/servo/html5ever |
| `webpki-roots` | `1.0.12` | `CDLA-Permissive-2.0` | https://github.com/rustls/webpki-roots |
| `which` | `7.0.3` | `MIT` | https://github.com/harryfei/which-rs.git |
| `window-vibrancy` | `0.8.1` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri-plugin-vibrancy |
| `winnow` | `0.7.15` | `MIT` | https://github.com/winnow-rs/winnow |
| `winnow` | `1.0.5` | `MIT` | https://github.com/winnow-rs/winnow |
| `writeable` | `0.6.4` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `wry` | `0.58.2` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/wry |
| `yoke` | `0.8.4` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `yoke-derive` | `0.8.4` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zerocopy` | `0.8.66` | `BSD-2-Clause OR Apache-2.0 OR MIT` | https://github.com/google/zerocopy |
| `zerofrom` | `0.1.8` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zerofrom-derive` | `0.1.8` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zeroize` | `1.9.2` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/utils |
| `zerotrie` | `0.2.5` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zerovec` | `0.11.9` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zerovec-derive` | `0.11.7` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zlib-rs` | `0.6.9` | `Zlib` | https://github.com/trifectatechfoundation/zlib-rs |
| `zmij` | `1.0.23` | `MIT` | https://github.com/dtolnay/zmij |

</details>

---

## 7. Standard License Text References

The permissive and copyleft licenses referenced above are standard SPDX licenses available at:

- **MIT License:** https://opensource.org/licenses/MIT
- **Apache License 2.0 (and LLVM Exception):** https://www.apache.org/licenses/LICENSE-2.0 · https://spdx.org/licenses/LLVM-exception.html
- **BSD 2-Clause / 3-Clause:** https://opensource.org/licenses/BSD-3-Clause
- **ISC License:** https://opensource.org/licenses/ISC
- **Zlib License:** https://opensource.org/licenses/Zlib
- **Unlicense / CC0 / 0BSD:** https://unlicense.org/ · https://creativecommons.org/publicdomain/zero/1.0/
- **Boost Software License 1.0:** https://www.boost.org/LICENSE_1_0.txt
- **Unicode License v3:** https://www.unicode.org/license.txt
- **CDLA-Permissive-2.0:** https://cdla.dev/permissive-2-0/
- **Mozilla Public License 2.0:** https://www.mozilla.org/en-US/MPL/2.0/
- **GNU General Public License v3.0:** https://www.gnu.org/licenses/gpl-3.0.html
