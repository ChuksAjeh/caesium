# Caesium

A project for relearning modern C++ (C++20) through the lens of
trading systems. The plan is to build a small trading stack from
scratch, feed it real exchange data, and check every result
against something independent of the code that produced it.

It answers three questions:

- **Can I trust the data?** Read real market data, detect what is
  wrong with it, and rebuild an order book that agrees with the
  source.
- **Can I run a market?** Accept orders over the network, match
  them by price-time priority, confirm the fills and publish the
  result.
- **How fast is it, and how do I know?** Generate honest load,
  time every hop, and compare implementations with numbers.

Caesium is not a trading strategy and holds no view on what to buy
or sell. It is not a backtester, and it does not connect to any
real venue to trade.

## Status

This is early work. The repository is mostly scaffold, and the
sections below describe the design, not finished code.

| Area                       | State                                                                         |
|----------------------------|-------------------------------------------------------------------------------|
| Build system               | All modules wired into CMake                                                  |
| `model`                    | The `Trade` record                                                            |
| `ingest`                   | Binance trade reader in progress                                              |
| Every other module         | Stub                                                                          |
| Tests and benchmarks       | None active yet                                                               |
| Data                       | Download scripts for Binance, LOBSTER and Nasdaq ITCH; one Binance day locally |

Nothing has been measured yet, so no performance figures appear
here.

## The design: two paths

Caesium is two paths, joined by a bridge so that each tests the
other.

```mermaid
flowchart LR
  subgraph A["Path A: market data (runs, prints results, exits)"]
    direction LR
    src[sources] --> ingest --> validation --> aggregation --> out[bars and report]
    validation --> replay --> book --> reconcile
  end
  subgraph B["Path B: the exchange (long-running processes)"]
    direction LR
    loadgen -->|orders| gateway -->|ring| match[match + book]
    match --> journal
    match --> publisher -->|UDP multicast| listener[md_listener]
    gateway -->|execution reports| loadgen
  end
  replay -.->|recorded order flow| loadgen
  journal -.->|rebuild and compare| book
```

**Path A, market data.** Read a source, parse it into shared
records, check the records, then either summarise trades into
bars or replay order events into a book.

- A file of trades cannot rebuild an order book, because it
  records only the orders that executed. Trade-only sources such
  as the Binance archive therefore stop at aggregation.
- Rebuilding a book needs order-level data: every add, cancel and
  execution. LOBSTER and Nasdaq ITCH provide that.
- The rebuilt book is compared, event by event, with the book the
  data source publishes for the same moment. That gives an answer
  key I did not write.

**Path B, the exchange.** A matching engine behind a network
gateway. It is driven by a load generator, not by live market
data: the engine creates trades from orders, where Path A reads
trades that have already happened.

- One matching thread takes orders in a fixed sequence, so the
  same input always gives the same output.
- A journal records the engine's order events so its state can be
  rebuilt.
- A publisher sends trades and book changes as numbered packets,
  and a listener checks the numbering for gaps and keeps its own
  book.
- The load generator runs as a separate process and sends on a
  schedule, so an engine stall cannot hide from the measurement.

**The bridge.** A recorded day of real order flow is replayed
through the load generator into the engine. The engine's journal
is then replayed into a fresh book, which must equal the engine's
final book.

**Later: the execution engine.** Once the matching engine is
finished, `execution` adds the trader's side: one large parent
order worked as smaller child orders across several engine
instances acting as venues, without ever overfilling. It decides
how and where to work an order that has already been decided. It
does not decide what to trade.

## Project layout

Each top-level folder is its own CMake module. Only `model` and
`ingest` contain code so far.

| Module        | Purpose                                                                         |
|---------------|---------------------------------------------------------------------------------|
| `model`       | Shared record types (`Trade` so far). Plain types, no logic                     |
| `ingest`      | Parses each source format into `model` records                                  |
| `validation`  | Checks records: sequence gaps, time running backwards, bad prices and sizes. Reports only |
| `aggregation` | Trades into bars, VWAP, buy and sell volume                                     |
| `replay`      | Delivers recorded events in time order, as fast as possible or paced            |
| `book`        | The order book: price levels and the orders resting at each                     |
| `match`       | The matching engine: price-time priority on a single thread                     |
| `protocol`    | Message encoding and decoding. No input or output of its own                    |
| `gateway`     | The engine's network edge                                                       |
| `ipc`         | Shared-memory and multicast transport                                           |
| `concurrent`  | Lock-free single-producer, single-consumer ring                                 |
| `alloc`       | Pre-allocated pools, so the hot path requests no memory                         |
| `instrument`  | Timestamp probes and latency histograms                                         |
| `loadgen`     | Load generator: sends orders on a schedule and times the replies                |
| `execution`   | Later: parent and child orders, TWAP/VWAP slicing, routing across venues        |
| `bench/`      | Google Benchmark micro-benchmarks                                               |
| `apps/`       | The `caesium` executable (Path A) and single-purpose examples                   |
| `data/`       | Download scripts and local data (raw data is not committed)                     |

## Build order

Each milestone ends in something that can be demonstrated.

1. **Trust the trades.** Binance through ingest, validation and
   aggregation. *In progress.*
2. **Rebuild a book.** LOBSTER reader, replay, a simple book, and
   reconciliation against LOBSTER's own book file.
3. **Match in one thread.** Matching called directly from tests,
   no networking.
4. **Measure and improve.** Timestamps, benchmarks, a faster
   book, pooled memory.
5. **Put it on the network.** Protocol, gateway, ring and load
   generator. First full run of Path B.
6. **Close the loop.** Recorded flow into the engine, published
   market data, the listener, and a rebuild from the journal.
7. **Live inputs.** Binance and Alpaca live sources into Path A.
8. **Trade on it.** The execution engine.

## Under consideration

Ideas from a design review that I have not yet decided on:

- A fault injector that damages clean data in known, recorded
  ways. The real files are clean, so validation needs constructed
  faults to prove it finds them.
- A normalised event log written once by ingest, which replay,
  the load generator and the analysis tools all read.
- A Python analysis layer over the outputs (bars, latency
  histograms, execution costs), using an embedded database such
  as DuckDB.
- A full FIX session (logon, heartbeats, sequence numbers,
  resend) at the gateway. The design so far uses FIX only as a
  message format for orders, with compact binary messages inside
  the engine and for published market data.
- Recovery from a snapshot when the listener detects a gap.
- An order-record export from the journal.
- Databento as an additional order-level data source.

## Tech stack

- **C++20**, built with **CMake** (≥ 3.25) and **Ninja**
- **CPM** for dependencies: GoogleTest (unit tests) and
  Google Benchmark (benchmarks)
- **clang-format** / **clang-tidy** for formatting and
  linting

## Devlogs

My learnings are tracked as dated devlogs in
[`docs/devlogs/`](docs/devlogs/):

- [09/09/2026: Initial project and toolchain setup](docs/devlogs/devlog-09-09-2026.md)
- [26/09/2026: Test data, decoder CLI and unit tests](docs/devlogs/devlog-26-09-2026.md)
- [24/10/2026: Implementing the CSV parser](docs/devlogs/devlog-24-10-2026.md)
- [05/11/2026: Implementing the CSV parser, part 1 review](docs/devlogs/devlog-05-11-2026.md)
- [07/11/2026: Additional project structure and think-through](docs/devlogs/devlog-07-11-2026.md)

## AI disclosure

The C++ in this repository is written by me. For this
project, AI has been used for the following:

- Checking the project structure
- As a rubber duck, alongside the documentation
- Flagging potential bugs and optional "even better ifs"
- Reviewing the design and researching the background for it
- Scaffolding, such as the READMEs and the devlog setup
