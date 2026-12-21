# Awesome-Log-Management-Analytics

# Top Log Management & Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on High-Throughput Log Ingestion, S3/Object-Storage Log Engines, OpenTelemetry Pipelines, Real-Time Tail & SIEM Analytics*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Log Management & Analytics**. These systems collect, parse, index, compress, search, and alert on terabytes of structured and unstructured application, infrastructure, Kubernetes, and security logs—offering sub-second full-text and SQL/LogQL querying, live tailing, anomaly detection, and low-cost object-storage retention.

**Examples** include Dynatrace Log Management and Analytics, Splunk, Datadog Log Management, Sumo Logic, Logz.io, Coralogix, Axiom, Better Stack Logs, Mezmo, and Elastic Cloud (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for high-scale log storage and search engines (Grafana Loki, OpenObserve, VictoriaLogs, SigNoz, Quickwit, ZincObserve, ClickHouse, OpenSearch, Graylog), high-speed telemetry shippers and parsers (Vector, Fluent Bit, Fluentd, OpenTelemetry Collector, Logstash), and lightweight container/CLI log viewers (Dozzle, lnav) — ideal for SREs, DevOps engineers, and security teams building petabyte-scale, cost-efficient log platforms.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace Log Management and Analytics](https://dynatrace.com)**  
  Enterprise log analytics powered by Grail massively parallel processing and Davis AI, unifying petabyte-scale logs with traces, metrics, and security events without index schemas.

- **[Splunk Cloud Platform](https://splunk.com)**  
  Industry-standard enterprise log analytics, operational intelligence, and SIEM platform featuring SPL search, real-time alerting, and machine learning anomaly detection.

- **[Datadog Log Management](https://datadoghq.com)**  
  Cloud-scale log ingestion and analytics platform decoupling ingestion from indexing (Logging without Limits) with Live Tail, Flex Logs, and APM/RUM correlation.

- **[Sumo Logic](https://sumologic.com)**  
  Cloud-native continuous intelligence platform uniting multi-cloud log analytics, automated log pattern clustering (LogReduce), and cloud SIEM security monitoring.

- **[Logz.io](https://logz.io)**  
  Managed cloud observability platform built on OpenSearch, Prometheus, and Jaeger enhanced with AI-driven Cognitive Insights and automated log parsing.

- **[Coralogix](https://coralogix.com)**  
  Full-stack observability and log analytics platform utilizing Streama stateful streaming architecture to analyze, alert, and archive logs directly in customer S3 buckets.

- **[Axiom](https://axiom.co)**  
  Serverless, high-ingest log management and event analytics platform engineered for 100% event retention on object storage with fast APL querying.

- **[Better Stack Logs (formerly Logtail)](https://betterstack.com)**  
  ClickHouse-powered developer log management platform offering SQL log querying, live tailing, anomaly alerts, and native incident management integration.

- **[Mezmo (formerly LogDNA)](https://mezmo.com)**  
  Telemetry pipeline and cloud log management platform enabling real-time log routing, PII redaction, volume reduction, and live streaming tail views.

- **[Elastic Cloud (Elasticsearch & Kibana)](https://elastic.co)**  
  Managed search and observability platform providing high-speed full-text log indexing, Elastic Agent ingestion, Kibana dashboards, and security analytics.

## Open-Source GitHub Projects

- **[Grafana Loki (`grafana/loki`)](https://github.com)**  
  Apache-2.0 horizontally scalable, multi-tenant log aggregation system inspired by Prometheus that indexes only metadata labels and stores compressed log chunks in S3, GCS, or Azure Blob.

- **[OpenObserve (`openobserve/openobserve`)](https://github.com)**  
  High-performance Rust observability platform for logs, metrics, and traces storing compressed Parquet files on S3/MinIO with SQL/PromQL search and ~140x lower storage costs than Elasticsearch.

- **[VictoriaLogs (`VictoriaMetrics/VictoriaLogs`)](https://github.com)**  
  Fast, resource-efficient open-source log database from VictoriaMetrics featuring LogsQL querying, automatic field indexing, and minimal RAM/disk footprint.

- **[Quickwit (`quickwit-oss/quickwit`)](https://github.com)**  
  Cloud-native, Rust-based distributed search engine built directly on object storage (S3, GCS, Azure) delivering sub-second full-text log and trace searches with decoupled compute and storage.

- **[OpenSearch (`opensearch-project/OpenSearch`)](https://github.com)**  
  Apache-2.0 community-driven distributed search and analytics engine paired with OpenSearch Dashboards for full-text log indexing, PPL querying, and SIEM security analytics.

- **[SigNoz (`SigNoz/signoz`)](https://github.com)**  
  OpenTelemetry-native full-stack observability suite backed by ClickHouse providing fast SQL-based log filtering, live tailing, and one-click correlation with distributed traces.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  
  High-throughput column-oriented OLAP database widely deployed as the storage backend for ultra-fast, petabyte-scale structured log analytics and SQL querying.

- **[Graylog Open (`Graylog2/graylog2-server`)](https://github.com)**  
  Established centralized log management platform combining GELF/Syslog/Beats ingestion pipelines, stream routing, role-based access control, and alerting dashboards.

- **[HyperDX (`hyperdxio/hyperdx`)](https://github.com)**  
  Open-source developer-friendly observability platform built on ClickHouse and OpenTelemetry unifying logs, traces, metrics, and session replays with intuitive search.

- **[Parseable (`parseablehq/parseable`)](https://github.com)**  
  Lightweight, cloud-native Rust log analytics engine storing ingested JSON/OTLP logs directly in Apache Parquet format on S3-compatible object stores with SQL querying.

- **[Vector (`vectordotdev/vector`)](https://github.com)**  
  High-performance, memory-safe Rust observability data pipeline for collecting, parsing (VRL), redacting PII, and routing logs across 50+ sources and destinations.

- **[Fluent Bit (`fluent/fluent-bit`)](https://github.com)**  
  CNCF graduated ultra-lightweight C log and metrics processor/forwarder engineered for Kubernetes DaemonSets, edge nodes, and high-throughput stream processing.

- **[Fluentd (`fluent/fluentd`)](https://github.com)**  
  CNCF graduated unified logging layer decoupling data sources from backend systems with 1,000+ community plugins for log parsing, buffering, and routing.

- **[OpenTelemetry Collector (`open-telemetry/opentelemetry-collector`)](https://github.com)**  
  CNCF vendor-neutral telemetry agent and gateway receiving, transforming, and exporting structured OTLP logs alongside traces and metrics.

- **[Logstash (`elastic/logstash`)](https://github.com)**  
  Server-side data processing pipeline ingesting logs from multiple sources simultaneously, transforming records with Grok filters, and shipping to downstream stores.

- **[Dozzle (`amir20/dozzle`)](https://github.com)**  
  Lightweight, zero-storage real-time web log viewer for Docker and Kubernetes containers featuring instant regex search, multi-host streaming, and split-screen tailing.

- **[lnav - Logfile Navigator (`tstack/lnav`)](https://github.com)**  
  Advanced terminal-based log file viewer automatically detecting timestamps and formats, merging rotated/compressed logs chronologically, and enabling SQL queries over raw logs.

### Additional Strong Open-Source Options

- **[Grafana Alloy (`grafana/alloy`)](https://github.com)** for an OpenTelemetry Collector distribution with native Prometheus, Loki, and Pyroscope pipelines.
- **[Syslog-ng (`syslog-ng/syslog-ng`)](https://github.com)** and **[Rsyslog (`rsyslog/rsyslog`)](https://github.com)** for battle-tested, high-speed Linux system and network device log collection and forwarding.
- **[Uptrace (`uptrace/uptrace`)](https://github.com)** for an OpenTelemetry APM and log management tool backed by ClickHouse with clean SQL-like query syntax.
- **[Kibana / OpenSearch Dashboards (`opensearch-project/OpenSearch-Dashboards`)](https://github.com)** for interactive log exploration, Discover views, and real-time operational visualizations.
- **[Stern (`stern/stern`)](https://github.com)** and **[Kubetail (`kubetail-org/kubetail`)](https://github.com)** for multi-pod, color-coded Kubernetes log tailing in the CLI and browser.

**Frameworks for building custom systems**: Combine **Fluent Bit / Vector / OpenTelemetry Collector** (for log shipping & PII scrubbing) with **Grafana Loki / OpenObserve / VictoriaLogs** (for S3-backed log storage) and **Grafana** (for unified querying & alerting) for a petabyte-scale, low-cost open-source log analytics stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
