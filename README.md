# `tiled_tmx` — Pure Blood Tiled Map Editor `.tmx` & `.tsx` Codec

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/tiled-tmx@v0.1.0 --name tiled_tmx` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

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

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
