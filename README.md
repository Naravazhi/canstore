# canstore

A small time-series storage engine for CAN bus frames, written in Go.

I wrote embedded firmware for Georgia Tech Solar Racing that decodes CAN messages from a battery controller. CAN logs are an unusual workload: tiny fixed-size records, timestamps that arrive at regular intervals, a handful of message IDs repeating constantly, and payload bytes that change slowly. General-purpose databases don't exploit any of that. I wanted to see how much a purpose-built engine could win, and to learn how storage engines actually work by building one.

## Status

Work in progress. Currently: [update this line, e.g. "frame types, log parser, and the in-memory reference store"]. No benchmark results yet. I'll only publish numbers that come from the benchmark scripts in this repo.

## Design

- **Write path:** append-only write-ahead log with a checksum on every record, then an in-memory buffer that flushes to immutable segment files.
- **Segments:** blocks of frames stored column by column, with a footer index of time range and which CAN IDs each block contains, so queries can skip blocks.
- **Compression:** delta-of-delta for timestamps, dictionary encoding for IDs, and XOR plus run-length encoding for payload bytes against the previous frame with the same ID. I'll measure how much each stage contributes.
- **Queries:** time range, filter by CAN ID, and downsampled aggregates over decoded signals.
- **Concurrency:** one writer, many readers working from immutable segments.
- **Recovery:** on startup, validate segment footers, replay the log, and truncate any torn tail record.

## How I'm testing it

- A deliberately simple in-memory store acts as the correctness oracle. Differential tests compare results against it, and against SQLite and DuckDB.
- Property tests for encode/decode round trips, and Go native fuzzing on the decoder.
- A crash test that kills the process at random points and checks that every acknowledged frame survives and nothing corrupt appears.
- Everything runs under the race detector.

## Benchmarks

Planned: ingest rate, bytes per frame, and p50/p95/p99 query latency on synthetic datasets up to 100M frames, compared against SQLite and DuckDB with hardware details recorded. I'll report where this loses, not just where it wins.

## Reading that informed the design

I'll keep this list honest: only papers and books I actually read, with a note on what I took from each.

- Gorilla: A Fast, Scalable, In-Memory Time Series Database (Pelkonen et al.)
- The Log-Structured Merge-Tree (O'Neil et al.)
- All File Systems Are Not Created Equal (Pillai et al.)
- Designing Data-Intensive Applications (Kleppmann), ch. 3

## Planned

- [ ] Frame types, log parser, synthetic generator, in-memory oracle
- [ ] WAL, memtable, segment writer and reader
- [ ] Block index and time/ID pruning
- [ ] Compression encodings with measured ablation
- [ ] Crash recovery and crash test
- [ ] Signal decoding and aggregation
- [ ] Benchmarks vs SQLite and DuckDB

## License

MIT
