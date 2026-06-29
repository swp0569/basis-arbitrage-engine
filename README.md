# Low-Latency Basis-Arbitrage Engine

> A sanitized engineering case study of a production trading system built in Rust during prior
> professional experience. This repository contains no source code, employer data, or
> proprietary implementation details.

## Overview

Basis arbitrage is a relative-value strategy built around temporary dislocations between
economically related cash and derivative instruments. This page focuses only on the general
systems-engineering capabilities required to operate such a strategy in real time. It does not
describe a market, instrument universe, trading signal, or execution method.

## Conceptual architecture

![Conceptual architecture](docs/architecture.svg)

The diagram is intentionally conceptual. It illustrates separation of responsibilities rather
than the topology, technologies, or connectivity of any production environment.

## Engineering highlights

- **Event-driven Rust core** — designed for predictable behavior under latency-sensitive,
  real-time workloads.
- **Explicit state ownership** — keeps decision logic deterministic and limits coordination
  across concurrent components.
- **Typed message boundaries** — separate external I/O, decision logic, risk controls, and order
  handling for testability and operational clarity.
- **Production safety** — validation, controlled shutdown, and defensive order-state handling
  reduce failure propagation.
- **Recovery and observability** — durable state recovery, liveness monitoring, and structured
  event records support reliable operation and post-trade diagnosis.

## Scope and confidentiality

The following are deliberately excluded:

- Employer, venue, market, instrument, and counterparty identifiers
- Strategy logic, execution tactics, hedging mechanics, and decision rules
- Parameters, thresholds, sizing, positions, performance, and latency measurements
- Production topology, protocols, data formats, vendors, databases, and network configuration
- Source code, configuration, logs, credentials, and other proprietary material

This portfolio repository documents transferable engineering experience only. It does not
contain or link to the proprietary implementation.
