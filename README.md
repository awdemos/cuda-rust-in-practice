# CUDA Rust in Practice

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/awdemos)

by [Andrew White](https://leanpub.com/u/andrewwhitezFOqriaaaLwkjR9KYVqPsA)

![Cover of CUDA Rust in Practice](assets/cover.jpg)

A practical guide to writing GPU kernels in Rust with cuda-oxide and cuTile-rs: ownership, warps, tensor cores, tiling, and CUDA Graphs.

## Get the book

- [Buy on Leanpub](https://leanpub.com/cuda-rust-in-practice) (DRM-free PDF and EPUB)
- [Read the free sample](https://leanpub.com/cuda-rust-in-practice/sample.pdf) (short excerpt)
- [More books by Andrew White](https://andrewwhite.dev/books/)

## About this repository

This is the official public companion repository for *CUDA Rust in Practice*.

New content will be added here over time: runnable code examples, lab scripts, reference configurations, supplemental notes, and reader-submitted errata. If you buy the book, bookmark this repo for companion material as it lands.

Manuscript sources and full PDF/EPUB builds are maintained privately and are not hosted in this repository. Please do not commit full book PDFs or EPUBs, full manuscript chapters, or the full table of contents here; open an issue or PR for companion code, labs, and errata instead.

## Layout

- `examples/`: code samples, scripts, and demo projects referenced by or extending the book
- `resources/`: supplementary notes, configs, checklists, and reference material
- `ERRATA.md`: published corrections, with credit to readers who report them

## Contributing

Found a typo or a technical error, or have an improvement to an example? Open a GitHub issue on this repository. Include the edition or approximate section so the correction can be tracked cleanly. Code contributions should be self-contained, runnable, and clearly licensed under the MIT license.

## Related projects

- [cuda-oxide-demos](https://github.com/awdemos/cuda-oxide-demos): cuda-oxide demo kernels and experiments
- [rust-cuda-flash-attention](https://github.com/awdemos/rust-cuda-flash-attention): FlashAttention experiments in Rust and CUDA

## License and copyright

Code and scripts in this repository are released under the MIT license (see `LICENSE`).

Book text, manuscript sources, and artwork: Copyright 2026 Andrew White. All rights reserved. The full book is available through the purchase links above.
