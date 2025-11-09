# JSZIP - A Compressed, Indexed, Searachable JSON Container Format
_Project Requirement Document_

## Project Overview

The **JSZIP** project aims to design and implement a new file format and supporting library that allows **compression of large JSON data** while retaining the ability to **search keys and values (even nested)** without fully decompressing the file.

JSZIP will combine:

* **Compact binary storage** (for efficient space usage),
* **Partial decompression capability** (to access specific data quickly)
* **Embedded indexing** (to enable strucgtural and value-based search)
* **Self-contained single-file packaging** (for portablity and simplicity)

The goal is to provide the flexibility of JSON, the space efficiency of compression, and the queryability of structured storage — in one coherent, open format.

## Motivation

JSON has become a ubiquitous data format for structured and semi-structured data. However, it suffers from:

* **Redundancy** (repeated keys)
* **Large storage** footprint, and
* **Inefficiency** for querying large files.

Existing solutions either:

* Compress entire files (e.g., gzip), losing queryability, or
* Convert data into other structured formats (e.g., Parquet, ORC) which are less human-readable and JSON-friendly.

**JSZIP** proposes a middle path — keep JSON’s hierarchical structure and accessibility, but add compression and a built-in index layer.

## Core Features & Requirements

### Structural Overiew

A `.jszip` file will be a single binary file with three logical sections:

1. **Header**
* File signature (magic bytes, version)
* Compression algorithm(s) used
* Pointer to index offset

2. **Data Section**
* Contains individually compressed JSON chunks
* Each chunk corresponds to a logical subset (record, array element, or document)
* Each chunk can use its own compression codec (zstd, lz4, etc.)

3. **Index Section**
* Maps keys (and optionally nested JSON paths) to chunk offsets
* Contains optional metadata:
  * Key frequency
  * Value min/max ranges
  * Field data types
  * Chunk statistics (size, compression ratio)
* May be serialized as compact JSON, CBOR, or MessagePack

4. **Footer**
* Stores the offset and checksum of the index

### Functional Requirements

| Feature | Description |
|---------|-------------|
|**Compression**| Each JSON chunk is compressed individually using configurable codecs (zstd, lz4, etc.). |
|**Partial Decompression**| Library can decompress only required chunks for a specific query.|
|**Index Querying**| Support querying for existence of keys, or locating chunks containing specific keys or values. |
|**Nested Path Support**| Index maps not only top-level keys but also nested paths (user.address.city). |
|**Single-file Structure**| All metadata and data reside in a single .jszip file for easy sharing and versioning. |
|**Backward Compatibility**| Future versions can expand index metadata without breaking earlier readers. |
|**Streaming Read Support** | The format can be read sequentially, allowing efficient I/O in data pipelines.|

### Non-Functional Requirements

| Aspect | Goal |
|--------|------|
|**Performance**| Search should be signficantly faster than full decompression for large JSON datasets. |
|**Extensibility** | Index schema and compression algorithms can be extended without format breakage. |
|**Portability** | Format is platform-independent, endian-neutral, and uses open standards (JSON/CBOR). |
|**Integrity** | Each section optionally includes checksums (CRC32 or SHA256). |
|**Transparency** | Easy conversion back to pure JSON for interoperability. |

## Comparative Analysis

| System/Library | Description | How JSZIP Differs |
|----------------|-------------|-------------------|
|**gzip / zstd (file compression)**| Compresses entire JSON file as opaque data stream. No indexing or queryability. | JSZIP stores compressed chunks + an index, enabling selective decompression. |
|**compress-json (npm)**| Compresses repeated keys/values by mapping indices, reduces file size. No search-on-compressed feature. | JSZIP emphasizes random-access and embedded indexing for search operations. |
|**Parquet / ORC**| Columnar, binary formats optimized for analytics. Schema-bound, not true JSON. | JSZIP retains full JSON semantics and structure, suitable for semi-structured / irregular data.|
|**CLP (Compressed Log Processor, YScope)**| Enables search on compressed log data (often JSON logs). | JSZIP generalizes this idea for any JSON data, not just logs, and supports nested keys. |
|**MongoDB / Elasticsearch**| Databases that store and query JSON-like documents, often with internal compression. | JSZIP operates as a file format, not a database — lightweight, portable, and offline. |
|**Zarr / TileDB**| Chunked storage for n-dimensional data arrays. | JSZIP is designed for hierarchical JSON objects, not arrays or matrices. |

## Intended Use Cases

| Domain | Use Case Description |
|--------|----------------------|
|**Data Archiving**| Store large collections of JSON records (e.g., telemetry, IoT logs, event streams) in compressed, queryable form. |
|**Offline Analytics**| Allow tools to query subsets of large compressed JSON data (e.g., extract users from specific region) without full decompression. |
|**Log Management**| Replace gzip-compressed JSON logs with JSZIP files that are both smaller and partially searchable. |
|**ETL Pipelines**| Store intermediate data stages efficiently in JSON-compatible format for machine learning or analytics. |
|**APIs / SDKs**| Deliver compressed configuration data or model metadata that can be selectively read by client libraries. |

## Design Inspirations & Credits

JSZIP draws conceptual inspiration and gives credit to existing tools and systems that pioneered similar principles:

* **Apache Parquet** – for its concept of storing compressed data blocks with metadata footers.
* **Zarr / TileDB** – for chunked and indexed storage paradigms.
* **CLP (YScope)** – for demonstrating query-on-compressed JSON logs.
* **compress-json and KvJson** – for lightweight key-based JSON compression schemes.
* **MessagePack / CBOR** – for binary representations of JSON-compatible data.
* **Zstandard** – for its efficient, random-access-friendly compression algorithm.

Each of these projects solved part of the problem space — JSZIP’s innovation lies in **merging compression, indexing, and JSON semantics** into a single file format.

## Technical Components

| Component | Functionality |
|-----------|---------------|
|**jszip-core**| Binary writer/reader for JSZIP files. |
|**jszip-index**| Index builder and query engine. |
|**jszip-cli**| Command-line tool for creating and querying JSZIP files. |
|**jszip-python / jszip-node**| SDKs for Python and Node.js for integration in applications. |
|**jszip-spec**| Open specification document defining the binary layout and index structure. |

## Planned Features

* Phase 1 - MVP
  * JSON chunking and per-chunk compression
  * Simple key index (top-level only)
  * Read/write utilities in Python
  * CLI: `jszip pack`, `jszip search`, `jszip extract`
* Phase 2 – Enhanced
  * Nested path indexing
  * Multi-codec support (zstd, lz4, snappy)
  * Value-range metadata for numeric search
  * Index compression (CBOR or MessagePack)
  * Multi-threaded read/decompression
* Phase 3 – Advanced
  * Query DSL (simple JSONPath / JMESPath queries)
  * Integration with Pandas / DuckDB for analytics
  * Optional encryption layer
  * Streaming write/read API

## Advantages Summary 

* **Self-contained** – single-file JSON archive
* **Compression + Queryability** – hybrid of gzip and Parquet benefits
* **Open format** – human-readable header/index
* **Lightweight implementation** – usable without a database
* **Optimized for nested JSON** – a common gap in structured formats

## Conclusion

**JSZIP** is envisioned as a **bridge between JSON’s flexibility and structured compression efficiency**, filling a gap between pure compression tools and database-level solutions.
It provides:

* File-based portability,
* Partial decompression access, and
* Direct searchability.

By combining ideas from **Parquet, CLP, Zarr**, and **compress-json**, this project pays homage to existing innovations while carving a new niche:

> “**Searchable compression for JSON** — compact, indexable, and portable.”