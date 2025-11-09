# JSZIP Technical Specification

_Draft: v0.1_

## File Overivew

A `.jszip` fiel is a binary container composed of four logical parts:

```
+----------------------------------------------------------+
| 1. Header (fixed size)                                   |
+----------------------------------------------------------+
| 2. Data Section (variable size)                          |
|    - Sequential compressed JSON chunks                   |
+----------------------------------------------------------+
| 3. Index Section (variable size, JSON/CBOR/MsgPack)      |
+----------------------------------------------------------+
| 4. Footer (fixed size, contains index offset + checksum) |
+----------------------------------------------------------+
```

JSZIP allows:

* Random access to individual JSON chunks
* Partial decompression for specific keys or values
* Query operations over the index structure

## Binary Layout Specification

### Header (Fixed Structure)

| Field | Size (bytes) | Type | Description |
| -- | -- | -- | -- |
| Magic Signature | 6 | ASCII | "JSZIP\0" (to identify format) |
| Version | 2 | uint16 | Format version (0x0001 for v1) |
| Flags | 4 | bitmask | Compression mode, endian, encryption flags |
| Reserved | 8 | — | Reserved for future use |
| Index Offset | 8 | uint64 (LE) | Absolute offset of Index Section start |
| Footer Offset | 8 | uint64 (LE) | Absolute offset of Footer Section start |
| Header Checksum | 4 | CRC32 | Checksum for header integrity |

**Total header size:** 32 bytes (fixed)

### Data Section (Variable Length)

| Field | Size (bytes) | Description |
| -- | -- | -- |
| Chunk ID | 4 | Sequential integer |
| Compression Type | 1 | Codec enum (0=gzip, 1=zstd, 2=lz4, etc.) |
| Original Length | 4 | Size of uncompressed JSON (in bytes) |
| Compressed Length | 4 | Size of compressed data (in bytes) |
| CRC32 | 4 | Optional checksum of compressed payload |
| Data Payload | Variable | The compressed JSON bytes |

Chunks are concatenated sequentially.

Each chunk can be decompressed independently.

**Example Layout**

```
[Chunk0Header][CompressedData0]
[Chunk1Header][CompressedData1]
[Chunk2Header][CompressedData2]
...
```

### Index Section (Variable Length)

The index maps **keys (and optionally nested JSON paths)** to their corresponding chunks.

It is encoded in **JSON, CBOR,** or **MessagePack** (specified in Flags).
This section can be compressed independently using zstd or left plain-text for debugging.

**Index schema example (conceptual JSON form):**

```json
{
  "version": 1,
  "encoding": "json",
  "keys": {
    "user": [0, 1, 2],
    "city": [0, 1],
    "metadata.timestamp": [3, 4]
  },
  "chunks": [
    { "id": 0, "offset": 64, "length": 892, "codec": "zstd" },
    { "id": 1, "offset": 956, "length": 910, "codec": "zstd" },
    ...
  ],
  "stats": {
    "total_chunks": 100,
    "avg_compression_ratio": 3.2,
    "created": "2025-11-09T12:00:00Z"
  }
}
```

**Notes:**

* `"keys"` : A mapping of key paths to lists of chunk IDs.
* `"chunks"` : Metadata for locating and decompressing chunks.
* `"stats"` : Optional analytics or provenance data.

### Footer (Fixed Structure)

| Field | Size (bytes) | Description |
| -- | -- | -- |
| Magic End | 6 | ASCII: "ENDZIP" |
| Index Offset | 8 | uint64 (LE) — repeated for redundancy |
| File Checksum | 8 | SHA-256 truncated to 64 bits |
| Reserved | 10 | Future use (e.g., encryption info) |

**Total footer size:** 32 bytes

## Compression Algoriths Supported

| Code | Algorithm | Library Reference | Notes |
| -- | -- | -- | -- |
| 0 | None (uncompressed) | — | Useful for debugging |
| 1 | GZIP | zlib | Widely supported |
| 2 | Zstandard | zstd | High-ratio, fast decompression |
| 3 | LZ4 | lz4 | Very fast decompression, lower ratio |
| 4 | Snappy | snappy | For log-like data |
| 5 | Brotli | brotli | For high-ratio text data |

Implementations _must_ support at least ** Zstandard** for interoperability.

## Index Structure Details

### Indexing Granularity

The index can operate at three levels:

| Mode | Example | Use Case |
| -- | -- | -- |
| Top-level | user, age, city | Simple JSON objects |
| Nested | user.address.city | Hierarchical data |
| Value-range | age: [18–25] | Numeric filtering for partial search |

### Query Semantics

The reader library supports a subset of JSONPath-like expressions:

```ruby
$.user
$.metadata.timestamp
$..city
$.user[?(@.age > 30)]
```

The library interprets the path, uses the index to find candidate chunks, decompresses only those, and then performs final in-memory filtering.

## Example Layout Visualization

```
[HEADER: 32B]
  "JSZIP\0"
  version = 1
  index_offset = 0x00000FF0
  footer_offset = 0x00001234
  flags = 0x01 (zstd)

[DATA SECTION]
  [Chunk 0 Header]
  [Compressed Chunk 0]
  [Chunk 1 Header]
  [Compressed Chunk 1]
  ...
  [Chunk N Header]
  [Compressed Chunk N]

[INDEX SECTION]  (starts at 0x00000FF0)
  {"keys": {...}, "chunks": [...], "stats": {...}}

[FOOTER]
  "ENDZIP"
  index_offset=0x00000FF0
  checksum=...
```

## Read/Write Workflow

1. Writing (Producer Side)
> 1. Parse input JSON file.
> 2. Split into logical chunks (user-defined or auto-chunked).
> 3. Compress each chunk independently.
> 4. Record offset/length/codec metadata.
> 5. Build key/path index.
> 6. Write header placeholder.
> 7. Write compressed chunks sequentially.
> 8. Write index section.
> 9. Write footer with index offset + checksum.
> 10. Backfill header index offset.

2. Reading (Consumer Side)
> 1. Read header to verify magic bytes and version.
> 2. Seek to footer → read index offset.
> 3. Load and parse index section.
> 4. For a given query, identify relevant chunks.
> 5. Decompress only those chunks.
> 6. Parse JSON and filter values.
> 7. Optionally reassemble full JSON.

## Data Integrity & Validation

* Each chunk may include a CRC32 checksum.
* Header, index, and footer may be individually validated.
* Optional SHA256 or CRC64 across entire file for tamper detection.
* Reader must validate:
* Header magic & version
  * Index offset alignment
  * Chunk boundary consistency
  * Checksum match

## Extensibility

JSZIP is designed for forward compatibility:
* Reserved bytes in header/footer for future fields
* Versioned index schema (`"version": 1`)
* Backward-compatible index evolution (e.g., adding Bloom filters, compression hints)
* Support for plugin codecs via metadata tags

Example:

```json
"extensions": {
  "bloom": true,
  "bloom_bits": 8192,
  "encryption": "aes256-gcm"
}
```

## Implementation Recommendations

### Language SDKs

* **Python** – Ideal for prototyping, scientific data workflows. Uses `zstandard`, `orjson`, `mmap`.
* **C++ / Rust** – For high-performance core implementation. Can integrate with Arrow or DuckDB.
* **Node.js / TypeScript** – For lightweight client-side access.

### Example Library Structure

```
jszip/
 ├── core.py (read/write)
 ├── indexer.py
 ├── cli.py
 ├── codecs/
 │    ├── zstd_codec.py
 │    ├── lz4_codec.py
 └── spec/
      └── v1.yaml
```

## Potential Extensions

| Feature | Description |
| -- | -- |
|**Bloom filters**| Store probabilistic key presence data for fast lookup |
|**Columnar sub-index**| Store repeated fields column-wise within chunks |
|**Encryption**| Per-chunk or file-level AES-GCM encryption |
|**Streaming writer API**| Real-time creation from data pipelines |
|**JSZIP → Parquet bridge**| Conversion utilities for analytics tools |
|**Versioned archives**| Append-only mode with per-chunk timestamps |

## Summary

JSZIP defines a **unified file format** for storing compressed, queryable JSON data.
By combining independently compressed chunks with a self-contained index, it achieves:

* Efficient storage
* Partial decompression
* Searchability
* Single-file portability

**In essence:**

> _“JSZIP = JSON + Index + Compression — all in one portable archive.”_
