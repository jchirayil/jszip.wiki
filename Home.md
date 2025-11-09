# JSZIP - A Compressed, Indexed, Searachable JSON Container Format
Project Requirement Document

The **JSZIP** project aims to design and implement a new file format and supporting library that allows **compression of large JSON data** while retaining the ability to **search keys and values (even nested)** without fully decompressing the file.

JSZIP will combine:

* **Compact binary storage** (for efficient space usage),
* **Partial decompression capability** (to access specific data quickly)
* **Embedded indexing** (to enable strucgtural and value-based search)
* **Self-contained single-file packaging** (for portablity and simplicity)

The goal is to provide the flexibility of JSON, the space efficiency of compression, and the queryability of structured storage — in one coherent, open format.

## Documents

* [Project Requirement Document](https://github.com/jchirayil/jszip/wiki/Requirement-Document)
* [Technical Specification](https://github.com/jchirayil/jszip/wiki/Technical-Specification)

> “**Searchable compression for JSON** — compact, indexable, and portable.”