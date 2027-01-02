# Data Architecture: Streaming Telemetry Platform

*Measurements, alerts and history: ownership, flows, quality and retention*

2026-12-10
<a id="sec-scope"></a>

# Scope

This document covers the data of the device telemetry platform: the devices and their registry, the measurements they emit, the alert rules and alerts derived from them, and the history kept for analysis and replay. Millions of devices emit measurements, and consumers need near-real-time alerting and historical replay [1]. For sizing, the example assumes 2 million devices sending one measurement every 10 seconds, about 200,000 measurements per second (illustrative). Billing and customer contracts are out of scope, except for the link between a device and its customer.

This document follows DAMA-DMBOK, 2nd edition (revised 2024). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-data_domains_and_ownership"></a>

# Data Domains and Ownership

Three domains own the data: **Fleet** owns devices and their customer link, **Telemetry** owns measurements and their schemas, and **Alerting** owns rules and alerts. Owners decide what the data means; stewards run it day to day. The owners, stewards and classifications are illustrative.

<a id="tbl-data-ownership"></a>**Table 1.** Entities per domain

| Domain | Entities | Owners | Stewards |
| :--- | ---: | :--- | :--- |
| Alerting | 2 | Operations lead | Alerting team |
| Fleet | 2 | Fleet product owner | Device registry team |
| Telemetry | 2 | Telemetry product owner | Streaming platform team |
| **Total** | **6** |  |  |

<a id="sec-conceptual_model"></a>

# Conceptual Model

A **device** emits **measurements**; each measurement conforms to one version of a **measurement schema**. An **alert rule** evaluates measurements of a device and raises **alerts**. A device belongs to one customer through the **device customer link**, which is the only confidential entity.

<a id="sec-volumes"></a>

## Volumes

Sizing follows from 200,000 measurements a second at about 200 bytes each [2]:

| Store | Holds | Approximate size | Grows with |
| :--- | :--- | :--- | :--- |
| Measurement stream | 7 days | About 24 TB, before replication | Devices, linearly |
| Raw archive | 2 years, compressed about 5:1 | About 500 TB | Devices and time |
| Analytical store | 5 years: every measurement for 90 days (about 310 TB of rows), then one row per device and minute (about 1,000 TB) | About 400 TB, compressed about 3.3:1 by column | Devices and time |
| Hot store | Device state and 90 days of alerts | Under 1 TB | Devices |
| Device registry | Every device and its customer link | A few GB | Devices |

At the growth the brief expects, about 30% more devices a year, the archive and the analytical store dominate cost; their retention is the main lever, which is why retention is set per store and reviewed yearly.

<a id="tbl-data-catalog"></a>**Table 3.** Data entity catalog

| Entity | Domain | Owner | Steward |
| :--- | :--- | :--- | :--- |
| Alert | Alerting | Operations lead | Alerting team |
| Alert rule | Alerting | Operations lead | Alerting team |
| Device | Fleet | Fleet product owner | Device registry team |
| Device customer link | Fleet | Fleet product owner | Device registry team |
| Measurement | Telemetry | Telemetry product owner | Streaming platform team |
| Measurement schema | Telemetry | Telemetry product owner | Streaming platform team |

<a id="tbl-data-classification"></a>**Table 4.** Entity classification and lifecycle

| Entity | Classification | System of record | Retention | Quality dimensions |
| :--- | :--- | :--- | :--- | :--- |
| Alert | Internal | Hot store | 90 days | Timeliness, Accuracy |
| Alert rule | Internal | Alert rule store | Until retired | Accuracy, Consistency |
| Device | Internal | Device registry | Life of the device | Uniqueness, Completeness |
| Device customer link | Confidential | Device registry | Life of the contract | Accuracy, Uniqueness |
| Measurement | Internal | Measurement stream | 7 days in the stream; 2 years in the raw archive; 5 years in the analytical store | Timeliness, Validity, Completeness |
| Measurement schema | Internal | Schema registry | Every version kept | Consistency |

<a id="sec-data_flows_and_lineage"></a>

# Data Flows and Lineage

[Figure 1](#fig-data-flow) shows the flows. Ingestion checks each measurement against the device registry and writes it to the measurement stream. Two consumer groups read the stream independently: the alerting processor keeps device state and alerts in the hot store, and the history loader writes the analytical store, which analysts query, and the raw archive. The hot store for alerting is kept apart from the analytical store for history [1].

<a id="fig-data-flow"></a>

![Devices send measurements to ingestion, which checks device status in the device registry and writes validated measurements to the measurement stream. The alerting processor reads measurements by device and writes alerts and device state to the hot store, which operators read. The history loader reads the stream, writes history rows to the analytical store, and exchanges raw files with the raw archive, which it reads back for backfill.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Telemetry data flow

Lineage runs from the device identifier and the schema version carried by every measurement. A row in the analytical store or an alert can be traced to the stream partition and offset it came from.

<a id="sec-master_and_reference_data"></a>

# Master and Reference Data

The device registry is the master for devices and their customer link. Ingestion rejects a measurement from a device the registry does not know or has retired, so no store holds data for an unknown device. Alert rules are reference data, versioned in their own store and read by the alerting processor.

<a id="sec-data_quality"></a>

# Data Quality

- **Validity:** ingestion checks each measurement against its schema version; a measurement that fails goes to a dead-letter stream with the reason, never into the stores.
- **Timeliness:** the end-to-end lag from device to alert is measured against its service level objective [1].
- **Completeness:** the history loader reconciles counts per device and hour between the stream and the analytical store.
- **Uniqueness:** each measurement carries a device sequence number, so a replayed or duplicated measurement is recognised and not counted twice [3]. On 24 November this kept a day of resent gateway data out of the history.

| Dimension | Measure | Threshold | Owner |
| :--- | :--- | :--- | :--- |
| Validity | Share of measurements sent to the dead-letter stream | Under 0.1% a day; a schema version above 1% alerts its owner | Streaming platform team |
| Timeliness | End-to-end alert lag, per partition | Under 30 seconds for 99% of measurements | Alerting team |
| Completeness | Difference in counts per device and hour, stream against analytical store | Zero after the loader's retry window | Streaming platform team |
| Uniqueness | Measurements with a repeated sequence number in the analytical store | Zero | Streaming platform team |
| Accuracy | Alerts on devices the registry marks retired | Zero | Device registry team |

The thresholds are illustrative [2].

<a id="sec-metadata"></a>

# Metadata

Every measurement schema is registered with its version and its compatibility mode. The catalog above records each entity's owner, steward, classification, system of record and retention. Stream topics carry their partition key and the ordering it guarantees.

<a id="sec-security_and_classification"></a>

# Security and Classification

Measurements, alerts and rules are internal. The device customer link is confidential: only the device registry holds it, and the analytical store sees a pseudonymous device identifier instead. Devices authenticate to ingestion with their own credentials, which the registry can revoke.

Where a monitored site is a person's home, the device customer link is personal data, and so is the measurement history once it can be tied back to that home. The design keeps the tie in one place: the registry. Erasure of a customer removes the link. For a business site that is enough. For a home it is not, because a pattern of energy use can itself point to a household, so three more steps follow: the device's state and alerts leave the hot store, its rows are deleted from the analytical store, and the key that encrypts that site's archive files is destroyed. The stream forgets within 7 days. The data protection officer has agreed this approach [2].

| Role | Device registry | Stream and hot store | Analytical store | Raw archive |
| :--- | :--- | :--- | :--- | :--- |
| Customer operations | Read, own customers | Alerts, own customers | — | — |
| Analysts | — | — | Read, pseudonymous | Read on request |
| Platform engineers | Administer | Administer | Administer | Administer |
| Alerting processor | Read device status | Read and write | — | — |

<a id="sec-retention_and_lifecycle"></a>

# Retention and Lifecycle

Retention on the streams is bounded; history older than it is read from the raw archive, which is the backfill path when a consumer needs history older than retention [3]. The periods are illustrative: the stream keeps 7 days, the raw archive 2 years, the analytical store 5 years and the hot store 90 days of alerts.

| Store | How data leaves it | Checked by |
| :--- | :--- | :--- |
| Stream | Segments older than 7 days are deleted by the stream | Retention setting in configuration review |
| Raw archive | Lifecycle rule deletes objects after 2 years; files of homes are written with a key per site, so that destroying the key erases them | Monthly count of objects past their age |
| Analytical store | Partitions by month dropped after 5 years | Yearly retention review |
| Hot store | Alerts expire after 90 days | Store's expiry setting |
| Device registry | A retired device's customer link is removed at contract end | Registry audit each quarter |

<a id="sec-integration_and_interoperability"></a>

# Integration and Interoperability

Producers and consumers agree on schemas, not on code. A schema change must be backward compatible, so existing consumers keep reading while new ones adopt the new version; an incompatible change is a new topic. Consumers read the stream at their own offsets and can re-read within retention [3], so a new consumer is added without touching producers.

The hot-partition incident changes one agreement: gateway measurements will be keyed by gateway and sensor (postmortem action AI-03), so ordering is kept per sensor rather than per gateway. The gateway numbers its measurements in one sequence; the part of it that belongs to one sensor still increases, so the sequence check keeps working, provided that each sensor has its own state row and its own last sequence number. With one row per gateway, a sensor read from a fast partition would raise the number, and the check would then drop valid measurements of a sensor on a slower one. The low-level design therefore splits the rows before it changes the key. The alert rules compare readings of one sensor, so they are unaffected; any consumer that relied on a gateway's order across its sensors must say so before the change. The schema registry records the key and the ordering it guarantees for each topic, so this change is visible to every consumer.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.3: Streaming telemetry platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. DocForge solutions architecture examples (2026). *Telemetry case: illustrative assumptions (cases/telemetry/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 10.1.6: Event streaming, partitioning and replay*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch10-integration-architecture.qmd
