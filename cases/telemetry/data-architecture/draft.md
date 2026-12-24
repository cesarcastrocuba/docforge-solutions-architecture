---
title: "Data Architecture: Streaming Telemetry Platform"
doc_type: data-architecture
subtitle: "Measurements, alerts and history: ownership, flows, quality and retention"
organisation: "Device telemetry platform"
language: en
date: "2026-12-10"
data:
  entities: "data/entities.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Data architecture lead"
  reviewers:
    - "Streaming platform team"
    - "Alerting team"
  approvers:
    - "Head of data platform"
    - "Data protection officer"
  history:
    - version: "1.0.0"
      date: "2026-03-13"
      author: "Data architecture lead"
      changes: "First approved version"
    - version: "1.1.0"
      date: "2026-12-10"
      author: "Data architecture lead"
      changes: "Volumes per store; quality thresholds with owners; personal data and erasure; access by role; how data leaves each store; the re-keying change from the postmortem"
---

# Scope {#sec-scope}

This document covers the data of the device telemetry platform: the devices and their registry, the measurements they emit, the alert rules and alerts derived from them, and the history kept for analysis and replay. Millions of devices emit measurements, and consumers need near-real-time alerting and historical replay [@telemetry-handbook-a3]. For sizing, the example assumes 2 million devices sending one measurement every 10 seconds, about 200,000 measurements per second (illustrative). Billing and customer contracts are out of scope, except for the link between a device and its customer.

<!-- standards -->

# Data Domains and Ownership {#sec-data_domains_and_ownership}

Three domains own the data: **Fleet** owns devices and their customer link, **Telemetry** owns measurements and their schemas, and **Alerting** owns rules and alerts. Owners decide what the data means; stewards run it day to day. The owners, stewards and classifications are illustrative.

<!-- data-ownership -->

# Conceptual Model {#sec-conceptual_model}

A **device** emits **measurements**; each measurement conforms to one version of a **measurement schema**. An **alert rule** evaluates measurements of a device and raises **alerts**. A device belongs to one customer through the **device customer link**, which is the only confidential entity.

## Volumes {#sec-volumes}

Sizing follows from 200,000 measurements a second at about 200 bytes each [@telemetry-assumptions]:

| Store | Holds | Approximate size | Grows with |
| :--- | :--- | :--- | :--- |
| Measurement stream | 7 days | About 24 TB, before replication | Devices, linearly |
| Raw archive | 2 years, compressed about 5:1 | About 500 TB | Devices and time |
| Analytical store | 5 years: every measurement for 90 days (about 310 TB of rows), then one row per device and minute (about 1,000 TB) | About 400 TB, compressed about 3.3:1 by column | Devices and time |
| Hot store | Device state and 90 days of alerts | Under 1 TB | Devices |
| Device registry | Every device and its customer link | A few GB | Devices |

At the growth the brief expects, about 30% more devices a year, the archive and the analytical store dominate cost; their retention is the main lever, which is why retention is set per store and reviewed yearly.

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
- **Uniqueness:** each measurement carries a device sequence number, so a replayed or duplicated measurement is recognised and not counted twice [@telemetry-handbook-10-1-6]. On 24 November this kept a day of resent gateway data out of the history.

| Dimension | Measure | Threshold | Owner |
| :--- | :--- | :--- | :--- |
| Validity | Share of measurements sent to the dead-letter stream | Under 0.1% a day; a schema version above 1% alerts its owner | Streaming platform team |
| Timeliness | End-to-end alert lag, per partition | Under 30 seconds for 99% of measurements | Alerting team |
| Completeness | Difference in counts per device and hour, stream against analytical store | Zero after the loader's retry window | Streaming platform team |
| Uniqueness | Measurements with a repeated sequence number in the analytical store | Zero | Streaming platform team |
| Accuracy | Alerts on devices the registry marks retired | Zero | Device registry team |

The thresholds are illustrative [@telemetry-assumptions].

# Metadata {#sec-metadata}

Every measurement schema is registered with its version and its compatibility mode. The catalog above records each entity's owner, steward, classification, system of record and retention. Stream topics carry their partition key and the ordering it guarantees.

# Security and Classification {#sec-security_and_classification}

Measurements, alerts and rules are internal. The device customer link is confidential: only the device registry holds it, and the analytical store sees a pseudonymous device identifier instead. Devices authenticate to ingestion with their own credentials, which the registry can revoke.

Where a monitored site is a person's home, the device customer link is personal data, and so is the measurement history once it can be tied back to that home. The design keeps the tie in one place: the registry. Erasure of a customer removes the link. For a business site that is enough. For a home it is not, because a pattern of energy use can itself point to a household, so three more steps follow: the device's state and alerts leave the hot store, its rows are deleted from the analytical store, and the key that encrypts that site's archive files is destroyed. The stream forgets within 7 days. The data protection officer has agreed this approach [@telemetry-assumptions].

| Role | Device registry | Stream and hot store | Analytical store | Raw archive |
| :--- | :--- | :--- | :--- | :--- |
| Customer operations | Read, own customers | Alerts, own customers | — | — |
| Analysts | — | — | Read, pseudonymous | Read on request |
| Platform engineers | Administer | Administer | Administer | Administer |
| Alerting processor | Read device status | Read and write | — | — |

# Retention and Lifecycle {#sec-retention_and_lifecycle}

Retention on the streams is bounded; history older than it is read from the raw archive, which is the backfill path when a consumer needs history older than retention [@telemetry-handbook-10-1-6]. The periods are illustrative: the stream keeps 7 days, the raw archive 2 years, the analytical store 5 years and the hot store 90 days of alerts.

| Store | How data leaves it | Checked by |
| :--- | :--- | :--- |
| Stream | Segments older than 7 days are deleted by the stream | Retention setting in configuration review |
| Raw archive | Lifecycle rule deletes objects after 2 years; files of homes are written with a key per site, so that destroying the key erases them | Monthly count of objects past their age |
| Analytical store | Partitions by month dropped after 5 years | Yearly retention review |
| Hot store | Alerts expire after 90 days | Store's expiry setting |
| Device registry | A retired device's customer link is removed at contract end | Registry audit each quarter |

# Integration and Interoperability {#sec-integration_and_interoperability}

Producers and consumers agree on schemas, not on code. A schema change must be backward compatible, so existing consumers keep reading while new ones adopt the new version; an incompatible change is a new topic. Consumers read the stream at their own offsets and can re-read within retention [@telemetry-handbook-10-1-6], so a new consumer is added without touching producers.

The hot-partition incident changes one agreement: gateway measurements will be keyed by gateway and sensor (postmortem action AI-03), so ordering is kept per sensor rather than per gateway. The gateway numbers its measurements in one sequence; the part of it that belongs to one sensor still increases, so the sequence check keeps working, provided that each sensor has its own state row and its own last sequence number. With one row per gateway, a sensor read from a fast partition would raise the number, and the check would then drop valid measurements of a sensor on a slower one. The low-level design therefore splits the rows before it changes the key. The alert rules compare readings of one sensor, so they are unaffected; any consumer that relied on a gateway's order across its sensors must say so before the change. The schema registry records the key and the ordering it guarantees for each topic, so this change is visible to every consumer.
