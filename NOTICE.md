# NOTICE

`tiled_tmx` (`Blood-Libs/tiled-tmx`) is an independent, clean-room pure Blood implementation of the
Tiled Map Editor `.tmx` (Tile Map XML) and `.tsx` (Tileset XML) formats, including a purpose-built
zero-allocation streaming XML scanner, zero-allocation CSV GID iterator, RFC 4648 Base64 codec,
pure Blood RFC 1951 DEFLATE / RFC 1950 Zlib / RFC 1952 Gzip compression/decompression, and a
canonical TMX/TSX writer.

## Upstream References Studied

- **Project:** `mapeditor/rs-tiled` (crate `tiled` `0.16.1`)
  - **Repository:** <https://github.com/mapeditor/rs-tiled>
  - **Commit SHA studied:** `a6cde6faacdf4a94661834937940c8027cb42acf` (crate `0.16.1`; trunk `a676a88950ea9a54f1d58f6de98be3fce607a1d0`)
  - **Original Authors:** Matthew Hall and `rs-tiled` contributors
  - **Original License:** `MIT`

## Specifications Implemented

- **Tiled TMX & TSX XML Map Format** (<https://doc.mapeditor.org/en/stable/reference/tmx-map-format/>) —
  `<map>` (`orthogonal`, `isometric`, `staggered`, `hexagonal`, `oblique`), finite & infinite (`<chunk>`)
  `<layer>` data, `<tileset>` (inline, external `.tsx` reference, standalone `.tsx`, `<tileoffset>`,
  `<transformations>`, `<tile>` animations and collision `<objectgroup>`), `<objectgroup>` (`Rect`,
  `Ellipse`, `Capsule`, `Point`, `Polygon`, `Polyline`, `Text`, Tile GID), `<imagelayer>`, recursive
  `<group>`, and typed `<properties>` (`string`, `int`, `float`, `bool`, `color`, `file`, `object`,
  `list`, `class`).
- **Tiled Global Tile IDs (GIDs)** — 28-bit global tile ID with `0x80000000` (horizontal flip),
  `0x40000000` (vertical flip), `0x20000000` (anti-diagonal flip), and `0x10000000` (hexagonal 120°
  clockwise rotation) flag bits.
- **RFC 4648** — Base64 encoding and strict decoding with ASCII whitespace skipping.
- **RFC 1951 (DEFLATE), RFC 1950 (Zlib + Adler-32), and RFC 1952 (Gzip + IEEE CRC-32)** —
  pure Blood inflater (stored, fixed Huffman, dynamic Huffman) with bounded anti-zip-bomb limits
  and RFC 1950/1952 compressor.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
