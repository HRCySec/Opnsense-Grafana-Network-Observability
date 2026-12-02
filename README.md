# OPNsense Grafana Network Observability

<img width="1200" height="627" alt="bonus_landscape_hero_1200x627" src="https://github.com/user-attachments/assets/24713ed9-c017-4a44-b9f4-cd9851d8c9f7" />


A self-hosted network observability project that turns OPNsense firewall telemetry into enriched, searchable, and visual network context using **Grafana Alloy**, **Loki**, **LogQL**, **Grafana**, and GeoIP/ASN data.

## Project Goal

This project started with a simple objective: **visualize where homelab firewall traffic is going**.

That goal evolved into a broader network-observability workflow:

- Collect OPNsense firewall events centrally.
- Parse useful fields from `filterlog` telemetry.
- Enrich public IP addresses with geographic and network-owner context.
- Store the resulting events in Loki.
- Query the data with LogQL.
- Build Grafana panels that make destination patterns easier to investigate.
- Preserve the ability to pivot from a visualization back to the underlying firewall event.

The focus is visibility and investigation context—not automatically labeling external traffic as malicious.

## Architecture

```mermaid
flowchart LR
    A["OPNsense<br/>filterlog"] -->|"Syslog"| B["Grafana Alloy"]
    C["GeoIP / ASN Data"] --> B
    B -->|"Parsed + Enriched Events"| D["Grafana Loki"]
    D -->|"LogQL"| E["Grafana"]
    E --> F["Geomap"]
    E --> G["Destination / Country Panels"]
    E --> H["Event Investigation"]
```

### Data flow

```text
OPNsense
   |
   | firewall syslog
   v
Grafana Alloy
   |
   | parse filterlog fields
   | GeoIP enrichment
   | organization / ASN context
   v
Grafana Loki
   |
   | LogQL
   v
Grafana
   |
   +--> Geomap
   +--> Destination IP summaries
   +--> Country summaries
   +--> Enriched event tables
   +--> Raw-log investigation
```

More detail is available in [docs/architecture.md](docs/architecture.md).

## Technology Stack

| Component | Role |
| --- | --- |
| **OPNsense** | Firewall/router and source of firewall telemetry |
| **Grafana Alloy** | Receives syslog, parses fields, enriches events, and forwards them |
| **Grafana Loki** | Central log storage and query backend |
| **LogQL** | Queries and filters Loki log data |
| **Grafana** | Dashboards, tables, and geographical visualization |
| **GeoIP / ASN data** | Adds city, country, and network-owner context to public IP addresses |
| **Docker / Docker Compose** | Hosts the observability components in the homelab |

## What the Pipeline Does

OPNsense `filterlog` events contain network metadata such as:

- Firewall action
- Direction
- Source IP
- Source port
- Destination IP
- Destination port
- Protocol and interface context

Grafana Alloy receives those events and turns the raw firewall telemetry into structured data that is easier to query and visualize.

Typical enriched fields include:

```text
action
direction
source_ip
source_port
destination_ip
destination_port
organization
city
country
```

Public addresses can then be enriched with geographic and ownership context before the completed event is forwarded to Loki.

## GeoIP Enrichment with Grafana Alloy




Alloy uses GeoIP data to add location context to parsed firewall events. In the configuration shown above, a GeoLite2 City database is referenced by the processing stage and the extracted values are preserved as structured fields.

This provides fields such as:

- City
- Country name
- Country code
- Latitude and longitude for mapping

The enrichment occurs before the event is forwarded to Loki, which means the resulting fields can be queried, filtered, grouped, and visualized later in Grafana.

Private RFC1918 addresses do not have meaningful public GeoIP locations, so geographic visualizations focus on public addresses.

## Enriched Firewall Events

<img width="1080" height="1350" alt="02_enriched_firewall_events" src="https://github.com/user-attachments/assets/ec8f619a-33dc-4865-a198-46c801415ea1" />


The enriched event view combines the original network information with additional context such as:

- Destination IP
- Destination port
- Organization / network-owner context
- City
- Country

This makes an event more useful during investigation than an IP address alone.

For example, instead of seeing only a destination IP, the same event can provide context indicating that the address belongs to infrastructure operated by organizations such as a cloud or Internet service provider.

Internal source IP addresses shown in public-facing screenshots are intentionally redacted.

## Firewall Traffic Visualization

<img width="1080" height="1350" alt="01_firewall_traffic_visualization" src="https://github.com/user-attachments/assets/4b3d283f-04e0-4e84-b566-afb3cf09be56" />


Grafana turns the enriched Loki data into a higher-level view of network activity.

The dashboard includes:

- A geographical map of public destination activity
- Top destination IP addresses
- Destination-country summaries
- Enriched event tables
- Drill-down context for investigation

The map is intended to answer questions such as:

> Where are systems in the homelab communicating, and which destinations appear most frequently?

Geographic location is contextual information only. A country, city, or ASN is not by itself evidence that a connection is malicious.

## Example LogQL Filtering

A useful pattern for the map is to parse the structured event and remove records without usable country information:

```logql
{job="opnsense"}
| json
| dst_geoip_country_name != "<no value>"
```

At a high level, this:

1. Selects the OPNsense log stream.
2. Parses the event as JSON.
3. Keeps events with usable destination-country enrichment.

## Important Design Choice: Loki Label Cardinality

IP addresses and ports can have a very large number of unique values.

Making every source IP, destination IP, source port, and destination port a Loki label would create unnecessary high-cardinality streams and can hurt Loki performance.

For this project, those values are better kept as structured log fields that can still be parsed and queried when needed.

Low-cardinality metadata—such as a stable job identifier—is a better fit for Loki labels.

## Investigation Workflow

The dashboard is designed to be a starting point rather than the end of an investigation.

```text
Dashboard observation
       |
       v
Interesting destination
       |
       v
Review GeoIP / organization context
       |
       v
Check port and direction
       |
       v
Query Loki for matching events
       |
       v
Inspect original OPNsense telemetry
       |
       v
Identify the internal workload responsible
```

This workflow helped reinforce the difference between **network-level visibility** and **workload-level attribution**.

A firewall can show which internal address initiated a connection, but additional host/container telemetry may still be required to determine exactly which application or Docker container generated it.

## What I Learned

This project provided hands-on experience with several areas of observability and network security:

### Firewall telemetry

Understanding how OPNsense firewall events can be forwarded and used outside the firewall itself.

### Log processing

Using Grafana Alloy to receive syslog, parse fields, transform data, and perform enrichment before storage.

### Centralized logging

Using Loki as a central location for firewall telemetry rather than investigating events only on the source device.

### LogQL

Building queries that parse structured data, filter values, and prepare log results for visualization.

### GeoIP and ASN context

Using enrichment to make a destination IP more understandable by adding location and network-owner information.

### Grafana transformations and visualization

Turning repeated raw events into summarized panels and map markers that make network patterns easier to recognize.

### Investigation thinking

Using visualizations to identify an interesting event and then pivoting back to the underlying logs for evidence.

## Security and Privacy

This repository is intended for public-facing documentation without exposing sensitive homelab information.

The following should never be committed:

- Passwords
- API keys
- Authentication tokens
- Private keys
- GeoIP download credentials
- Session cookies
- Other secrets

Public screenshots should also be reviewed for internal addressing or other environment-specific details that should remain private.

The screenshots included here have sensitive internal source-IP information redacted where appropriate.

## Repository Layout

```text
.
├── README.md
├── docs/
│   └── architecture.md
└── screenshots/
    ├── hero-firewall-traffic-visualization.webp
    ├── firewall-traffic-visualization.webp
    ├── enriched-firewall-events.webp
    └── geoip-alloy-configuration.webp
```

The repository currently focuses on documenting the architecture, implementation concepts, and resulting visualizations. Complete deployment configuration should only be added after it has been sanitized and verified against the current running environment.

## Future Improvements

Potential next steps include:

- Container-level outbound connection attribution
- DNS-query correlation
- Additional protocol/application context
- Grafana alerting
- Threat-intelligence enrichment for investigation
- Improved dashboard drill-down workflows
- Log-retention and storage tuning
- Additional workload telemetry for Docker containers

A particularly useful next stage is correlating an outbound connection with the exact Docker container or workload that generated it.

## Disclaimer

GeoIP location, ASN ownership, destination country, or an unfamiliar external IP should not independently be treated as evidence of malicious activity.

These data points provide **investigation context**, not a threat verdict.
