# JSZIP - A Compressed, Indexed, Searachable JSON Container Format
Project Requirement Document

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

## Documents

* [Project Requirement Document]()
* [Technical Specification]()

> “**Searchable compression for JSON** — compact, indexable, and portable.”