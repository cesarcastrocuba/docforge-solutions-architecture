---
title: "Data Architecture: Streaming Telemetry Platform"
doc_type: data-architecture
subtitle: "Measurements, alerts and history: ownership, flows, quality and retention"
organisation: "Device telemetry platform"
language: en
date: "2026-12-03"
data:
  entities: "data/entities.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Data architecture lead"
  reviewers:
    - "Streaming platform team"
    - "Alerting team"
  approvers:
    - "Head of platform engineering"
  history:
    - version: "1.0.0"
      date: "2026-12-03"
      author: "Data architecture lead"
      changes: "First approved version"
---

# Scope {#sec-scope}

This document covers the data of the device telemetry platform: the devices and their registry, the measurements they emit, the alert rules and alerts derived from them, and the history kept for analysis and replay. Millions of devices emit measurements, and consumers need near-real-time alerting and historical replay [@telemetry-handbook-a3]. For sizing, the example assumes 2 million devices sending one measurement every 10 seconds, about 200,000 measurements per second (illustrative). Billing and customer contracts are out of scope, except for the link between a device and its customer.

<!-- standards -->

# Data Domains and Ownership {#sec-data_domains_and_ownership}

Three domains own the data: **Fleet** owns devices and their customer link, **Telemetry** owns measurements and their schemas, and **Alerting** owns rules and alerts. Owners decide what the data means; stewards run it day to day. The owners, stewards and classifications are illustrative.

<!-- data-ownership -->

# Conceptual Model {#sec-conceptual_model}

A **device** emits **measurements**; each measurement conforms to one version of a **measurement schema**. An **alert rule** evaluates measurements of a device and raises **alerts**. A device belongs to one customer through the **device customer link**, which is the only confidential entity.

<!-- data-catalog -->

# Data Flows and Lineage {#sec-data_flows_and_lineage}

@fig-data-flow shows the flows. Ingestion checks each measurement against the device registry and writes it to the measurement stream. Two consumer groups read the stream independently: the alerting processor keeps device state and alerts in the hot store, and the history loader writes the analytical store, which analysts query, and the raw archive. The hot store for alerting is kept apart from the analytical store for history [@telemetry-handbook-a3].

```diagram
type: dataflow
id: fig-data-flow
title: "Telemetry data flow"
alt: "Devices send measurements to ingestion, which checks device status in the device registry and writes validated measurements to the measurement stream. The alerting processor reads measurements by device and writes alerts and device state to the hot store, which operators read. The history loader reads the stream, writes history rows to the analytical store, and exchanges raw files with the raw archive, which it reads back for backfill."
orientation: landscape
elements:
  - {id: devices, kind: external, label: "Devices", at: [1, 0]}
  - {id: ingest, kind: process, label: "1. Ingestion", at: [1, 1]}
  - {id: stream, kind: store, label: "D1 Measurement stream", at: [1, 2]}
  - {id: alerting, kind: process, label: "2. Alerting processor", at: [1, 3]}
  - {id: hot, kind: store, label: "D2 Hot store", at: [0, 3]}
  - {id: registry, kind: store, label: "D4 Device registry", at: [0, 1]}
  - {id: loader, kind: process, label: "3. History loader", at: [2, 2]}
  - {id: analytics, kind: store, label: "D3 Analytical store", at: [2, 3]}
  - {id: operators, kind: external, label: "Operators", at: [0, 2]}
  - {id: archive, kind: store, label: "D5 Raw archive", at: [2, 1]}
relations:
  - {from: devices, to: ingest, label: "measurements"}
  - {from: registry, to: ingest, label: "device status"}
  - {from: ingest, to: stream, label: "validated"}
  - {from: stream, to: alerting, label: "by device"}
  - {from: alerting, to: hot, label: "alerts, state"}
  - {from: hot, to: operators, label: "alerts"}
  - {from: stream, to: loader, label: "measurements"}
  - {from: loader, to: analytics, label: "history rows"}
  - {from: loader, to: archive, label: "raw files"}
  - {from: archive, to: loader, label: "backfill"}
```

Lineage runs from the device identifier and the schema version carried by every measurement. A row in the analytical store or an alert can be traced to the stream partition and offset it came from.

# Master and Reference Data {#sec-master_and_reference_data}

The device registry is the master for devices and their customer link. Ingestion rejects a measurement from a device the registry does not know or has retired, so no store holds data for an unknown device. Alert rules are reference data, versioned in their own store and read by the alerting processor.

# Data Quality {#sec-data_quality}

- **Validity:** ingestion checks each measurement against its schema version; a measurement that fails goes to a dead-letter stream with the reason, never into the stores.
- **Timeliness:** the end-to-end lag from device to alert is measured against its service level objective [@telemetry-handbook-a3].
- **Completeness:** the history loader reconciles counts per device and hour between the stream and the analytical store.
- **Uniqueness:** each measurement carries a device sequence number, so a replayed or duplicated measurement is recognised and not counted twice [@telemetry-handbook-10-1-6].

# Metadata {#sec-metadata}

Every measurement schema is registered with its version and its compatibility mode. The catalog above records each entity's owner, steward, classification, system of record and retention. Stream topics carry their partition key and the ordering it guarantees.

# Security and Classification {#sec-security_and_classification}

Measurements, alerts and rules are internal. The device customer link is confidential: only the device registry holds it, and the analytical store sees a pseudonymous device identifier instead. Devices authenticate to ingestion with their own credentials, which the registry can revoke.

# Retention and Lifecycle {#sec-retention_and_lifecycle}

Retention on the streams is bounded; history older than it is read from the raw archive, which is the backfill path when a consumer needs history older than retention [@telemetry-handbook-10-1-6]. The periods are illustrative: the stream keeps 7 days, the raw archive 2 years, the analytical store 5 years and the hot store 90 days of alerts.

# Integration and Interoperability {#sec-integration_and_interoperability}

Producers and consumers agree on schemas, not on code. A schema change must be backward compatible, so existing consumers keep reading while new ones adopt the new version; an incompatible change is a new topic. Consumers read the stream at their own offsets and can re-read within retention [@telemetry-handbook-10-1-6], so a new consumer is added without touching producers.
