# `tiled_tmx` — Pure Blood Tiled Map Editor `.tmx` & `.tsx` Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/tiled-tmx/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/tiled-tmx/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/tiled-tmx@v0.1.0 --name tiled_tmx`
> **Docs & Benchmarks:** [blood-libs.github.io/tiled-tmx/](https://blood-libs.github.io/tiled-tmx/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.556 ms | 0.766 ms | **Blood 1.38× faster** |
| WASM32 `Oz` gz | 63.6 KiB | 129.2 KiB | -51% |
| Native ELF / RSS | 336.9 KiB / 2460 KiB | 632.5 KiB / 2972 KiB | -47% ELF |
| LLVM Tests | 23/23 passed (1.01s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-dependency `.tmx` (Tiled Map XML) and `.tsx` (Tiled Tileset XML) codec over `[u8]`
in pure **Blood `v0.0.26`**, inspired by `mapeditor/rs-tiled` (`tiled 0.16.1`).

## Features

- **Purpose-Built Streaming XML Scanner (`xml_scan.blood`):**
  - Zero-allocation `XmlTokenIter` and `AttrIter` over raw UTF-8 `[u8]` slices with upfront SIMD
    UTF-8 validation, optional UTF-8 BOM skipping, XML declarations / PIs (`<?xml ...?>`),
    comments (`<!-- ... -->`), `<!DOCTYPE ...>`, CDATA (`<![CDATA[...]]>`), self-closing tags,
    and full XML 1.0 entity decoding (`&amp;`, `&lt;`, `&gt;`, `&quot;`, `&apos;`, `&#dec;`,
    `&#xhex;`, rejecting NUL and UTF-16 surrogates).
  - Zero-allocation numeric and color span parsers (`parse_u32_span`, `parse_i32_span`,
    `parse_f32_span`, `parse_color_span` for `#RRGGBB` and `#AARRGGBB`).
- **Complete Tile Data Codecs (`tile_data.blood`):**
  - 32-bit GID bit flags (`FLIPPED_HORIZONTALLY_FLAG = 0x80000000`,
    `FLIPPED_VERTICALLY_FLAG = 0x40000000`, `FLIPPED_DIAGONALLY_FLAG = 0x20000000`,
    `ROTATED_HEXAGONAL_120_FLAG = 0x10000000`), `RawGid`, `FlipFlags`, and `resolve_gid` mapping
    GIDs to `(tileset_index, local_tile_id)`.
  - Zero-allocation `CsvGidIter` decimal GID iterator.
  - Strict RFC 4648 Base64 decoder (with ASCII whitespace skipping) and canonical single-line encoder.
  - Pure Blood RFC 1951 DEFLATE inflater (stored `BTYPE=0`, fixed Huffman `BTYPE=1`, dynamic
    Huffman `BTYPE=2` using 2-level O(1) lookup tables), RFC 1950 Zlib (Adler-32 verified),
    RFC 1952 Gzip (IEEE CRC-32 + ISIZE + optional `FEXTRA`/`FNAME`/`FCOMMENT`/`FHCRC` verified),
    with configurable anti-zip-bomb `max_decompressed_bytes` limits.
  - Pure Blood RFC 1950 Zlib / RFC 1952 Gzip compressor (`encode_zlib`, `encode_gzip`) with LZ77
    hash matcher + fixed Huffman and automatic stored-block fallback.
- **Full Tiled Map & Tileset Model (`model.blood` + `parser.blood`):**
  - `Map`: `version`, `tiledversion`, `orientation` (`Orthogonal`, `Isometric`, `Staggered`,
    `Hexagonal`, `Oblique`), `renderorder`, `width`, `height`, `tilewidth`, `tileheight`,
    `hexsidelength`, `staggeraxis`, `staggerindex`, `skew_x`/`skew_y`, parallax origin, `infinite`,
    `backgroundcolor`, `tilesets`, `layers`, and `properties`.
  - `Tileset` (inline, external `.tsx` reference, and standalone `.tsx` via `parse_tsx`): `firstgid`,
    `name`, `tilewidth`, `tileheight`, `spacing`, `margin`, inferred `tilecount`/`columns`,
    `<tileoffset>`, `<transformations>`, `<image>`, and `<tile>` definitions with `<animation><frame>`,
    collision `<objectgroup>`, `class`/`type`, image collections, and custom `properties`.
  - All 4 layer types: `TileLayer` (`Finite` + `Infinite` `<chunk>` layers with negative coordinates),
    `ObjectGroup` (`Rect`, `Ellipse`, `Capsule`, `Point`, `Polygon`, `Polyline`, `Text`, and Tile
    `gid` objects), `ImageLayer`, and recursive `GroupLayer`.
  - All 9 typed `PropertyValue` variants: `String` (including multiline), `Int`, `Float`, `Bool`,
    `Color`, `File`, `Object`, `List`, and nested `Class`.
- **Zero-Allocation Streaming Summary (`scan_tmx_summary`) & Canonical Writer (`writer.blood`):**
  - `scan_tmx_summary(src: [u8]) -> TmxSummary` streams map metadata, layer/object/chunk/property
    counts, and non-empty CSV tile counts with **0 heap allocations** (proven by
    `@budget(max_heap_allocs: 0)`).
  - `TmxWriter` (`csv()`, `base64()`, `base64_zlib()`, `base64_gzip()`) and `write_tsx` emit
    canonical XML 1.0 `.tmx` and `.tsx` files 100% readable by Tiled and Rust `tiled 0.16.1`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies,
  zero filesystem/network I/O — works identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation fast paths:** `CsvGidIter`, `XmlTokenIter` + `AttrIter`, and
  `scan_tmx_summary` are verified under `@budget(max_heap_allocs: 0)` in the Blood BIR VM.
- **Hardened against untrusted inputs:** Configurable `ParseLimits` (`max_decompressed_bytes`,
  `max_xml_depth`, `max_tiles_per_layer`) reject zip bombs, deeply nested XML/groups, integer/chunk
  coordinate overflows, and corrupted streams with typed `TmxError` values and zero traps.

## Installation

Add `tiled_tmx` to your `package.blood`:

```blood
Package {
    name: "my_game_map_loader"
    src: "."
    deps: [
        Dep { name: "tiled_tmx", git: "https://github.com/Blood-Libs/tiled-tmx", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parse a `.tmx` Map (CSV, Base64, Base64+Zlib, Base64+Gzip, Finite or Infinite)

```blood
let map: tiled_tmx.Map = tiled_tmx.parse_tmx(tmx_bytes)?
let _ = (map.width, map.height, map.orientation, map.tilesets.len(), map.layers.len())

match map.layers[0u64].kind {
    .Tile(tl) => {
        if tl.get_tile(3i32, 4i32) is .Some(tile) {
            let _ = (tile.tileset_index, tile.id, tile.flip_h, tile.flip_v, tile.flip_d)
        }
    },
    .ObjectGroup(og) => {
        let _ = og.objects.len()
    },
    .Image(im) => {
        let _ = (im.repeat_x, im.repeat_y)
    },
    .Group(g) => {
        let _ = tiled_tmx.count_layers_recursive(g.layers.view_of())
    },
}
```

### Zero-Allocation Streaming Summary (`@budget(max_heap_allocs: 0)`)

```blood
let summary: tiled_tmx.TmxSummary = tiled_tmx.scan_tmx_summary(tmx_bytes)?
let _ = (summary.width, summary.height, summary.tile_layer_count, summary.csv_nonempty_tile_count)
```

### Write a Canonical `.tmx` File (Base64 + Zlib)

```blood
let out_bytes: Vec<u8> = tiled_tmx.TmxWriter.base64_zlib().write_map(map)?
```

## Verification

```bash
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `tiled` 0.16.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`10834781982223852933`), ABBA interleaving, and `5×` liveness gates. Full harness and all 172 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 168-tiled-tmx Benchmark Workload (Tiled Map Editor `.tmx` XML & Tile Data Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.556 ms/call | 0.766 ms/call | **Blood 1.38× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2460 KiB | 2972 KiB | -17% |
| **Native ELF binary** (stripped release) | 336.9 KiB | 632.5 KiB | -47% |
| **Release build time** (cold) | 2.8s | 7.4s | 2.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.791 ms/call | 0.890 ms/call | **Blood 1.13× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 245.2 KiB / **87.2 KiB** | 346.8 KiB / 147.1 KiB | -41% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 146.7 KiB / **63.6 KiB** | 266.3 KiB / 129.2 KiB | -51% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=23 executed=23 passed=23 failed=0 skipped=0 refused=0` (1.01s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.38× faster natively** (`0.556 ms` vs `0.766 ms`) and **Blood is 1.13× faster in WASM32** (-51% `Oz` gz), with `0 unsafe`, `caps: []`, -47% native ELF, and -17% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
