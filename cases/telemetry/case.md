---
title: Streaming telemetry platform
summary: A fleet of devices streams measurements into partitioned, durable streams that feed near-real-time alerts and a replayable history, and a hot-partition incident tests the design.
source:
  title: Solutions Architecture Handbook (release v6.0.3)
  url: https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
  section: "A.3"
---

# Streaming telemetry platform

Millions of devices emit measurements. Operators need alerts in near real time, and analysts and
engineers need the history, including the ability to replay it when a projection must be rebuilt
or a new consumer backfilled.

The platform writes every measurement to partitioned, durable event streams with schema-evolution
rules and bounded retention. Consumer groups feed a hot store for alerting and a separate
analytical store for history. The partition key is chosen for per-device ordering, which makes
skew from a few noisy devices the main risk, and the postmortem shows that risk happening.

## Documents

| Document | What it answers |
| --- | --- |
| Data architecture | Which data the platform holds, who owns it, how it flows and how long it is kept |
| Technology evaluation | Why partitioned streams rather than synchronous ingestion or a queue |
| Low-level design | How the alerting processor consumes, replays and survives poison messages |
| Postmortem | What a hot partition did to alert lag, and what changed afterwards |
| Stakeholder deck | The case in nine slides, full and condensed |

## Source

Derived from Appendix A.3 of the *Solutions Architecture Handbook* by Franz César Castro Cuba,
release v6.0.3, with section 10.1.6 that it cites, under CC BY-SA 4.0. Every figure that the
handbook does not give is listed in `assumptions.yaml` and marked illustrative.
