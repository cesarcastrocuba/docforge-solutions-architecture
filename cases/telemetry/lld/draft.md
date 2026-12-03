---
title: "Low-Level Design: Alerting Processor"
subtitle: "Detailed design of the alerting consumer of the streaming telemetry platform"
doc_type: lld
system: "Device telemetry platform"
component: "Alerting processor"
version: "1.0.0"
status: "review"
owner: "Alerting team"
requirements: "data/requirements.csv"
language: en
date: "2026-12-03"
diagram_style: cloud
document_control:
  version: "1.0.0"
  status: "In review"
  owner: "Alerting team"
  reviewers:
    - "Streaming platform team"
    - "Principal architect"
  approvers:
    - "Head of platform engineering"
  history:
    - version: "1.0.0"
      date: "2026-12-03"
      author: "Alerting team"
      changes: "First version for review"
---

# Introduction {#sec-introduction}

The alerting processor turns the measurement stream into device state and alerts. This document records how it is built and how it behaves under replay, poison messages and hot partitions.

<!-- standards -->

## Purpose {#sec-purpose}

This document designs the alerting processor: the consumer that reads device measurements from the measurement stream, keeps each device's state and raises alerts in near real time. It is written for the engineers who build and run it.

## Scope {#sec-scope}

In scope are the processor's components, its use of the stream, its state, replay and error handling. Ingestion, the history loader and the stores' own design are out of scope; the data architecture describes them.

## References {#sec-references}

The technology evaluation that chose partitioned event streams, the data architecture, and the handbook passages cited below.

# Design Stakeholders and Concerns {#sec-stakeholders}

| Stakeholder | Concern |
| :--- | :--- |
| Operators | Alerts arrive within the lag objective and are not duplicated |
| Alerting team | The processor can be replayed to rebuild state after a defect |
| Streaming platform team | The processor keeps up with its partitions and does not stall them |
| Security engineering | No customer identity reaches the processor |

# Context {#sec-context}

Millions of devices emit measurements, and operators need near-real-time alerting [@telemetry-handbook-a3]. Measurements arrive on the measurement stream, partitioned by device identifier, so one device's measurements are in order within its partition [@telemetry-handbook-10-1-6]. The processor runs as one consumer group: each partition is read by exactly one instance at a time.

# Composition {#sec-composition}

@fig-lld-composition shows the processor's components. The partition consumer reads measurements and commits offsets; the sequence check drops stale and duplicated measurements; the rule evaluator applies the alert rules to the device's state; the poison handler sends what cannot be processed to the dead-letter stream.

```diagram
type: c4-component
id: fig-lld-composition
title: "Alerting processor"
alt: "Inside the alerting processor, the partition consumer reads measurements from the measurement stream and passes them to the sequence check, which passes current measurements to the rule evaluator; the evaluator reads alert rules, reads and writes device state and alerts in the hot store; the partition consumer sends measurements it cannot process to the poison handler, which writes them to the dead-letter stream."
style: classic
legend: auto
contrast: aa
boundaries:
  - {id: processor, label: "Alerting processor", contains: [consumer, seq, evaluator, poison]}
elements:
  - {id: stream, kind: queue, external: true, label: "Measurement stream", technology: "Partitioned log", description: "Keyed by device", at: [0, 0]}
  - {id: consumer, kind: component, label: "Partition consumer", technology: "Consumer group member", description: "Reads and commits offsets", at: [1, 0]}
  - {id: seq, kind: component, label: "Sequence check", technology: "Library", description: "Drops stale and duplicate", at: [1, 1]}
  - {id: evaluator, kind: component, label: "Rule evaluator", technology: "Library", description: "Deterministic rules", at: [1, 2]}
  - {id: poison, kind: component, label: "Poison handler", technology: "Library", description: "Isolates bad messages", at: [2, 0]}
  - {id: dlq, kind: queue, external: true, label: "Dead-letter stream", technology: "Partitioned log", description: "Kept for review", at: [2, 3]}
  - {id: rules, kind: database, external: true, label: "Alert rules", technology: "Rule store", description: "Versioned", at: [0, 2]}
  - {id: hot, kind: database, external: true, label: "Hot store", technology: "Wide-column store", description: "Device state and alerts", at: [1, 3]}
relations:
  - {from: stream, to: consumer, label: "Measurements", technology: "Stream protocol"}
  - {from: consumer, to: seq, label: "Next measurement"}
  - {from: seq, to: evaluator, label: "Current only"}
  - {from: evaluator, to: hot, label: "State, alerts"}
  - {from: rules, to: evaluator, label: "Rules"}
  - {from: consumer, to: poison, label: "Failed"}
  - {from: poison, to: dlq, label: "Writes"}
```

# Logical Structure {#sec-logical_structure}

The processor is one deployable built from four modules. Only the partition consumer knows about the stream; the sequence check and the rule evaluator are pure functions of the measurement and the device state, which is what makes replay deterministic.

# Interfaces {#sec-interfaces}

| Interface | Direction | Contract |
| :--- | :--- | :--- |
| Measurement stream | In | Measurement schema, registered with backward compatibility; key is the device identifier |
| Alert rules | In | Versioned rule set, reloaded when a new version is published |
| Hot store | Out | Device state row per device; alert rows per device and time |
| Dead-letter stream | Out | The original measurement, the partition and offset, and the failure reason |

# Information {#sec-information}

The device state holds the last sequence number applied, the values the rules need, and the open alerts. Every measurement carries its device identifier, its schema version and a device sequence number; the processor compares sequence numbers to reject stale updates [@telemetry-handbook-10-1-6].

# Interaction {#sec-interaction}

@fig-lld-interaction shows a replay. The operator resets the consumer group's offsets for a partition to a point in time; the processor reads the measurements again, the sequence check lets through only those newer than the stored state, and the rule evaluator rebuilds state and alerts. Replay rebuilds projections only if handlers are deterministic and side effects are protected [@telemetry-handbook-10-1-6], so notifications are not sent again during a replay.

```diagram
type: sequence
id: fig-lld-interaction
title: "Replay of one partition"
alt: "The operator resets the partition offset to a time; the partition consumer reads measurements again from the stream and, after the sequence check, passes only those newer than the stored state to the rule evaluator, which rewrites device state and alerts without notifying; the consumer commits the new offset and the operator compares the rebuilt state with the original."
style: classic
participants:
  - {id: operator, kind: person, label: "Operator"}
  - {id: stream, kind: queue, label: "Measurement stream"}
  - {id: evaluator, kind: container, label: "Rule evaluator"}
  - {id: consumer, kind: container, label: "Partition consumer"}
messages:
  - {from: operator, to: stream, label: "Reset offset to a time"}
  - {from: consumer, to: stream, label: "Read from the offset"}
  - {from: stream, to: consumer, label: "Measurements", kind: reply}
  - {from: consumer, to: evaluator, label: "Only newer than stored state"}
  - {from: evaluator, to: evaluator, label: "Rewrite state, no notification"}
  - {from: consumer, to: stream, label: "Commit offset"}
  - {from: operator, to: evaluator, label: "Compare with original state"}
```

# State Dynamics {#sec-state_dynamics}

A device's alert moves from **clear** to **raised** when a rule fires, to **acknowledged** when an operator takes it, and back to **clear** when the rule stops firing. During a replay the same transitions run, but raising an alert does not notify anyone.

# Algorithms {#sec-algorithms}

For each measurement: if its sequence number is not greater than the stored one, drop it; otherwise apply each rule to the new values and the stored state, write the new state and any alert changes in one write, then commit the offset. Because the write and the offset commit are separate, a crash between them replays the measurement, and the sequence check makes that harmless.

# Resources {#sec-resources}

@fig-lld-deployment shows the processor on Google Cloud in europe-west1 (Belgium), as an illustration. Devices reach ingestion through the load balancer; the stream and both processors run on GKE; the hot store is Bigtable, the analytical store BigQuery and the raw archive Cloud Storage, which the history loader both writes and reads back for backfill. Cloud Monitoring collects consumer lag per partition.

```diagram
type: deployment
id: fig-lld-deployment
title: "Deployment on Google Cloud (illustration)"
alt: "Devices reach ingestion on GKE through Cloud Load Balancing; ingestion appends to the measurement stream on GKE; the alerting processor on GKE reads it and writes Bigtable; the history loader on GKE reads it, writes BigQuery and exchanges files with Cloud Storage for archive and backfill; Cloud Monitoring collects consumer lag."
orientation: landscape
relation_labels: technology
merge_reverse: true
spacing: auto
contrast: aa
icon_theme: gcp
elements:
  - {id: devices, kind: system, external: true, label: "Devices", description: "Millions of devices", at: [0, 0]}
  - {id: lb, kind: container, label: "Load balancer", technology: "Cloud Load Balancing", description: "Device TLS endpoint", icon: gcp/cloud-load-balancing, at: [0, 1]}
  - {id: ingest, kind: container, label: "Ingestion", technology: "GKE", description: "Validates and appends", icon: gcp/gke, at: [0, 2]}
  - {id: stream, kind: queue, label: "Measurement stream", technology: "Partitioned log on GKE", icon: gcp/gke, at: [0, 3]}
  - {id: alerting, kind: container, label: "Alerting processor", technology: "GKE", description: "This design", icon: gcp/gke, at: [1, 3]}
  - {id: hot, kind: database, label: "Hot store", technology: "Bigtable", icon: gcp/bigtable, at: [1, 2]}
  - {id: loader, kind: container, label: "History loader", technology: "GKE", description: "History and archive", icon: gcp/gke, at: [0, 4]}
  - {id: analytics, kind: database, label: "Analytical store", technology: "BigQuery", icon: gcp/bigquery, at: [1, 4]}
  - {id: archive, kind: database, label: "Raw archive", technology: "Cloud Storage", icon: gcp/cloud-storage, at: [2, 4]}
  - {id: monitoring, kind: container, label: "Lag monitoring", technology: "Cloud Monitoring", description: "Lag per partition", icon: gcp/cloud-monitoring, at: [2, 3]}
nodes:
  - {id: project, label: "Google Cloud project", technology: "europe-west1", icon: gcp/project, contains: [lb, ingest, stream, alerting, hot, loader, analytics, archive, monitoring]}
relations:
  - {from: devices, to: lb, label: "Measurements", technology: "HTTPS 443"}
  - {from: lb, to: ingest, label: "Requests", technology: "HTTPS"}
  - {from: ingest, to: stream, label: "Appends"}
  - {from: stream, to: alerting, label: "Reads", technology: "Consumer group"}
  - {from: alerting, to: hot, label: "State, alerts", technology: "Bigtable API"}
  - {from: stream, to: loader, label: "Reads"}
  - {from: loader, to: analytics, label: "History", technology: "Batch load"}
  - {from: loader, to: archive, label: "Raw files", technology: "Object API"}
  - {from: archive, to: loader, label: "Backfill", technology: "Object API"}
  - {from: alerting, to: monitoring, label: "Lag", technology: "Metrics"}
```

The partition count sets the parallelism ceiling [@telemetry-handbook-10-1-6]: with 256 partitions (illustrative), at most 256 instances read at once, and adding instances beyond that adds nothing. At about 200,000 measurements per second (illustrative), each partition carries under 1,000 per second when keys spread evenly.

# Error Handling {#sec-error_handling}

- **Poison message:** a measurement that fails to parse or to evaluate goes to the dead-letter stream with its partition, offset and reason, and the partition moves on. Poison messages are part of the verification [@telemetry-handbook-a3].
- **Hot store unavailable:** the consumer stops committing offsets and retries with backoff; the backlog waits in the stream, within retention.
- **Lag over the objective:** an alert fires on consumer lag per partition, so a hot partition shows up before operators notice late alerts.

# Configuration {#sec-configuration}

| Setting | Value | Note |
| :--- | :--- | :--- |
| Consumer group | One for the processor | Each partition read by one instance |
| Partitions read | 256 (illustrative) | Fixed by the stream; the ceiling on instances |
| Lag alert | Above 30 s end to end, the objective for 99% of measurements (illustrative) | Per partition |
| Notifications during replay | Off | Side effects protected |

# Test Approach {#sec-test_approach}

The tests follow the handbook's verification list: load-test hot partitions, backpressure, reprocessing, poison messages, schema compatibility and end-to-end lag SLOs [@telemetry-handbook-a3]. The replay test rebuilds a projection to the same state [@telemetry-handbook-10-1-6]. The traceability table names each test.

# Traceability {#sec-traceability}

<!-- lld-traceability -->
