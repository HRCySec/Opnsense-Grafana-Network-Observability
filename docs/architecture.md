# Architecture

## Overview

The project separates firewall-event collection, processing, storage, and visualization into distinct components:

```mermaid
flowchart LR
    A["OPNsense<br/>Firewall Events"] -->|"Syslog"| B["Grafana Alloy"]
    C["GeoIP / ASN Data"] --> B
    B -->|"Structured Events"| D["Grafana Loki"]
    D -->|"LogQL Queries"| E["Grafana"]
```

This separation keeps each component focused on a specific responsibility and makes the pipeline easier to troubleshoot.

## Component Responsibilities

### OPNsense

OPNsense is the telemetry source. Firewall `filterlog` events provide the underlying network observations, including action, direction, addresses, ports, protocol, and interface-related data.

### Grafana Alloy

Alloy is the processing layer.

Its responsibilities include:

1. Listening for forwarded syslog.
2. Parsing useful fields from OPNsense events.
3. Preserving structured values needed for later queries.
4. Performing GeoIP and network-owner enrichment for public addresses.
5. Forwarding the processed event to Loki.

In the historical homelab deployment, the Alloy syslog listener used port `1514`, and the GeoIP database was mounted under `/etc/alloy/geoip`. These are documented project values rather than requirements for every deployment.

### Grafana Loki

Loki provides centralized log storage and LogQL querying.

A key design consideration is label cardinality. Highly variable values such as IP addresses and ports are kept as event fields rather than being promoted indiscriminately to Loki labels.

This preserves queryability while avoiding a large number of unique log streams.

### Grafana

Grafana is the visualization and investigation layer.

The project uses it to present:

- Geographical destination activity
- Top destination IPs
- Country summaries
- Enriched firewall-event tables
- Log drill-down and investigation views

## Event Model

A processed event can contain fields in several categories.

| Category | Examples |
| --- | --- |
| Firewall decision | action, direction |
| Network endpoints | source IP, destination IP |
| Transport data | source port, destination port |
| GeoIP | city, country, country code, latitude, longitude |
| Network ownership | organization / ASN context |

The exact set of fields depends on the OPNsense event format and enrichment stages being used.

## Processing Flow

```text
1. OPNsense generates a firewall event
2. Event is forwarded by syslog
3. Alloy receives the event
4. Firewall fields are parsed
5. Public IP data is enriched
6. The structured event is sent to Loki
7. Grafana queries Loki with LogQL
8. Panels aggregate or display the result
9. An analyst can pivot back to the raw event
```

## Why Enrich Before Storage?

Performing enrichment in the processing pipeline means Grafana does not need to perform a new external lookup every time a dashboard is rendered.

The event arrives in Loki with the context needed for later filtering and visualization.

This also produces a consistent set of fields that can be reused across multiple dashboard panels.

## Verification Approach

The pipeline can be verified layer by layer:

1. Confirm OPNsense is generating the expected firewall events.
2. Confirm Alloy is receiving syslog.
3. Confirm parsing produces the expected source/destination fields.
4. Confirm enrichment appears only where public IP data is available.
5. Confirm Alloy successfully forwards to Loki.
6. Confirm Loki queries return the structured fields.
7. Confirm Grafana panels display the expected results.
8. Confirm a dashboard observation can be traced back to its underlying log event.

Testing each layer independently makes it easier to distinguish a collection problem from a parsing, enrichment, storage, or visualization problem.

## Security Notes

- Do not place GeoIP credentials or other secrets directly in repository configuration.
- Redact sensitive internal addressing before publishing screenshots when appropriate.
- Keep management interfaces private.
- Treat GeoIP and ASN data as supporting context rather than a security verdict.
