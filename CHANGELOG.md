# Changelog

All notable changes to `tiled_tmx` (`Blood-Libs/tiled-tmx`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Zero-Allocation Error Taxonomy (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `TmxError` covering UTF-8, XML syntax/nesting/entities, attribute and
    color parsing, Base64/DEFLATE/Zlib/Gzip corruption, Adler-32/CRC-32 checksum mismatches,
    anti-zip-bomb limits, chunk coordinate overflow, and writer constraints.
- **Purpose-Built Streaming XML Scanner (`xml_scan.blood`):**
  - Zero-allocation `@derive(Copy)` `XmlTokenIter` and `AttrIter` supporting tags, self-closing tags,
    attributes, XML declarations/PIs (`<?xml ...?>`), comments (`<!-- ... -->`), CDATA
    (`<![CDATA[...]]>`), DOCTYPE skipping, and XML 1.0 entity/character-reference unescaping.
  - Zero-allocation span parsers for `u32`, `i32`, `f32`, and `#RRGGBB`/`#AARRGGBB` `Color`, plus
    canonical XML escaping and number/color formatters.
- **Tile Data Codecs & Pure Blood DEFLATE/Zlib/Gzip (`tile_data.blood`):**
  - 32-bit GID flags (`FLIPPED_HORIZONTALLY_FLAG`, `FLIPPED_VERTICALLY_FLAG`,
    `FLIPPED_DIAGONALLY_FLAG`, `ROTATED_HEXAGONAL_120_FLAG`), `FlipFlags`, `RawGid`, `resolve_gid`,
    and `encode_tile_gid`.
  - Zero-allocation `CsvGidIter` decimal GID iterator.
  - Strict RFC 4648 Base64 decoder (with whitespace skip) and canonical single-line encoder.
  - Adler-32 (RFC 1950), IEEE CRC-32 (RFC 1952), pure Blood RFC 1951 DEFLATE inflater (stored, fixed
    Huffman, dynamic Huffman with 2-level O(1) lookup tables), RFC 1950 Zlib and RFC 1952 Gzip
    decoders with anti-zip-bomb output limits, and pure Blood `encode_zlib` / `encode_gzip`.
- **Complete TMX/TSX Model & Pull Parser (`model.blood`, `parser.blood`):**
  - Full `Map`, `Tileset` (inline, external `.tsx`, standalone `.tsx`, inferred columns/tilecount,
    animations, collisions, image collections), `Layer` (`TileLayer` finite & infinite `<chunk>`,
    `ObjectGroup` with all 7+ shapes + Tile GID, `ImageLayer`, recursive `GroupLayer`), and typed
    `PropertyValue` (`String`, `Int`, `Float`, `Bool`, `Color`, `File`, `Object`, `List`, `Class`).
  - Zero-allocation `scan_tmx_summary(src: [u8]) -> TmxSummary`.
- **Canonical Writer (`writer.blood`):**
  - `TmxWriter` (`csv`, `base64`, `base64_zlib`, `base64_gzip`), `write_tmx`, `write_tmx_into`,
    `write_tsx`, and `write_tsx_into`, generating XML 1.0 `.tmx` and `.tsx` files 100% readable by
    Tiled and Rust `tiled 0.16.1`.
- **Verification Suite (`xml_tile_tests.blood`, `tmx_parser_writer_tests.blood`, `property_tests.blood`):**
  - 23 test functions (including 4 `std.Tape` property/fuzz suites and 3 `@budget(max_heap_allocs: 0)`
    proofs for `CsvGidIter`, `XmlTokenIter`, and `scan_tmx_summary`), passing 100% on the Blood BIR VM
    with `0` lint findings.
