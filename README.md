![Awesome Log Management & Analytics](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Log-Management-Analytics/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Log-Management-Analytics?style=social" alt="GitHub stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📜 Awesome-Log-Management-Analytics

## 🚀 Top Log Management & Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on High-Throughput Log Ingestion, S3/Object-Storage Log Engines, OpenTelemetry Pipelines, Real-Time Tail & SIEM Analytics*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Log Management & Analytics**. These systems collect, parse, index, compress, search, and alert on terabytes of structured and unstructured application, infrastructure, Kubernetes, and security logs—offering sub-second full-text and SQL/LogQL querying, live tailing, anomaly detection, and low-cost object-storage retention.

**Examples** include Dynatrace Log Management and Analytics, Splunk, Datadog Log Management, Sumo Logic, Logz.io, Coralogix, Axiom, Better Stack Logs, Mezmo, and Elastic Cloud (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for high-scale log storage and search engines (Elasticsearch, ClickHouse, SigNoz, Grafana Loki, OpenObserve, OpenSearch, Quickwit, VictoriaLogs, Graylog), high-speed telemetry shippers and parsers (Vector, Logstash, Fluentd, Fluent Bit, OpenTelemetry Collector), and lightweight container/CLI log viewers (Dozzle, lnav, Stern, Kubetail) — ideal for SREs, DevOps engineers, and security teams building petabyte-scale, cost-efficient log platforms.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global log management and analytics market is estimated at **$4.1B–$4.56B in 2026** (up from ~$3.76B–$3.9B in 2025), growing at an **11%–15% CAGR** driven by cloud-native adoption, AI-assisted observability, and security compliance. The sector is **moderately fragmented** rather than winner-take-all: while enterprise leaders like Datadog, Splunk, Dynatrace, and Elastic hold significant share, fierce competition from specialized cloud-native platforms (Coralogix, Axiom, Better Stack) and S3-backed open-source engines keeps barriers to entry low and innovation decentralized.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog Log Management](https://datadoghq.com)** | Cloud-scale log ingestion and analytics platform decoupling ingestion from indexing (Logging without Limits) with Live Tail, Flex Logs, and APM/RUM correlation. | **$0.10/GB** ingested + **~$1.06/M events** (3-day retention) | **14-day free trial** (full platform evaluation, no credit card); permanent free tier excludes log management | **~$73B–$74B** Market Cap (~$4.28B TTM revenue) |
| **[Splunk Cloud Platform](https://splunk.com)** | Industry-standard enterprise log analytics, operational intelligence, and SIEM platform featuring SPL search, real-time alerting, and machine learning anomaly detection. | **~$1,800+/GB/day annually** (Ingest pricing, includes 90-day storage) | **15-day free trial** (up to **5 GB/day** ingest, no credit card) | **$28B** (Acquired by Cisco; ~$4.22B annual revenue) |
| **[Dynatrace Log Management and Analytics](https://dynatrace.com)** | Enterprise log analytics powered by Grail massively parallel processing and Davis AI, unifying petabyte-scale logs with traces, metrics, and security events without index schemas. | **$0.20/GiB** ingest & process + **$0.0007/GiB-day** retention | **15–30 day free trial** (core platform access; no permanent free tier) | **~$13B** Market Cap (~$2.2B TTM revenue) |
| **[Elastic Cloud (Elasticsearch & Kibana)](https://elastic.co)** | Managed search and observability platform providing high-speed full-text log indexing, Elastic Agent ingestion, Kibana dashboards, and security analytics. | **$99/month** (Standard Hosted tier, 120 GB storage across 2 zones) | **14-day free trial** (Search, Observability & Security; no permanent free tier) | **~$8.4B** Market Cap (~$1.74B FY26 revenue) |
| **[Sumo Logic](https://sumologic.com)** | Cloud-native continuous intelligence platform uniting multi-cloud log analytics, automated log pattern clustering (LogReduce), and cloud SIEM security monitoring. | Credit-based (Essentials/Enterprise via quote) | **Free tier:** ~20 daily credits, **7-day retention**, 3 users; **30-day free trial** (~1 GB/day, 30-day retention, 20 users) | **$1.7B** (Acquired by Francisco Partners; ~$240M–$250M ARR) |
| **[Coralogix](https://coralogix.com)** | Full-stack observability and log analytics platform utilizing Streama stateful streaming architecture to analyze, alert, and archive logs directly in customer S3 buckets. | **$0.42/GB** logs (or **$0.17/GB** compliance storage; $1.50/unit) | **Free tier:** **5 GB/month** across logs, metrics & traces; **14-day free trial** (full enterprise access) | **$1.6B** Valuation (>$100M ARR) |
| **[Mezmo (formerly LogDNA)](https://mezmo.com)** | Telemetry pipeline and cloud log management platform enabling real-time log routing, PII redaction, volume reduction, and live streaming tail views. | **~$0.20/GB** ingested + **~$0.20/GB** retained monthly (legacy from $10/mo) | **30-day free trial** (log ingestion, live tail, pipelines & alerts) | **~$370M–$393M** Valuation (~$110M–$118M raised) |
| **[Logz.io](https://logz.io)** | Managed cloud observability platform built on OpenSearch, Prometheus, and Jaeger enhanced with AI-driven Cognitive Insights and automated log parsing. | **~$0.92/GB/day** (7-day retention; entry configs from **$38/mo**) | **14-day free trial** (constrained daily/monthly data & AI budgets, no credit card) | **~$294.6M** Valuation (~$121.9M raised) |
| **[Better Stack Logs (formerly Logtail)](https://betterstack.com)** | ClickHouse-powered developer log management platform offering SQL log querying, live tailing, anomaly alerts, and native incident management integration. | **$29/month** base (+ **~$0.15/GB** ingest, **$0.08/GB/mo** retention) | **Free forever:** **3 GB logs** (3-day retention), 30 GB metrics, 10 uptime monitors | **~$74M–$93M** Valuation (~$3.4M–$4M ARR) |
| **[Axiom](https://axiom.co)** | Serverless, high-ingest log management and event analytics platform engineered for 100% event retention on object storage with fast APL querying. | **$25/month** (includes 1 TB ingest, 100 GB-hrs query, 100 GB storage) | **Always Free (Personal):** **500 GB/month** ingest, **25 GB** storage, **30-day retention**, 10 GB-hrs query | **~$41M+** Total Funding (Private scale-up) |

## 🛠️ Open-Source GitHub Projects

- **[Elasticsearch (`elastic/elasticsearch`)](https://github.com/elastic/elasticsearch)** [![GitHub stars](https://img.shields.io/github/stars/elastic/elasticsearch?style=social&color=white)](https://github.com/elastic/elasticsearch/stargazers)  
  Distributed, RESTful search and analytics engine at the heart of the Elastic Stack, powering high-speed full-text log indexing, aggregations, and SIEM workflows.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  High-throughput column-oriented OLAP database widely deployed as the storage backend for ultra-fast, petabyte-scale structured log analytics and SQL querying.

- **[SigNoz (`SigNoz/signoz`)](https://github.com/SigNoz/signoz)** [![GitHub stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  OpenTelemetry-native full-stack observability suite backed by ClickHouse providing fast SQL-based log filtering, live tailing, and one-click correlation with distributed traces.

- **[Grafana Loki (`grafana/loki`)](https://github.com/grafana/loki)** [![GitHub stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Apache-2.0 horizontally scalable, multi-tenant log aggregation system inspired by Prometheus that indexes only metadata labels and stores compressed log chunks in S3, GCS, or Azure Blob.

- **[OpenObserve (`openobserve/openobserve`)](https://github.com/openobserve/openobserve)** [![GitHub stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  High-performance Rust observability platform for logs, metrics, and traces storing compressed Parquet files on S3/MinIO with SQL/PromQL search and ~140x lower storage costs than Elasticsearch.

- **[Vector (`vectordotdev/vector`)](https://github.com/vectordotdev/vector)** [![GitHub stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  High-performance, memory-safe Rust observability data pipeline for collecting, parsing (VRL), redacting PII, and routing logs across 50+ sources and destinations.

- **[Dozzle (`amir20/dozzle`)](https://github.com/amir20/dozzle)** [![GitHub stars](https://img.shields.io/github/stars/amir20/dozzle?style=social&color=white)](https://github.com/amir20/dozzle/stargazers)  
  Lightweight, zero-storage real-time web log viewer for Docker and Kubernetes containers featuring instant regex search, multi-host streaming, and split-screen tailing.

- **[Logstash (`elastic/logstash`)](https://github.com/elastic/logstash)** [![GitHub stars](https://img.shields.io/github/stars/elastic/logstash?style=social&color=white)](https://github.com/elastic/logstash/stargazers)  
  Server-side data processing pipeline ingesting logs from multiple sources simultaneously, transforming records with Grok filters, and shipping to downstream stores.

- **[OpenSearch (`opensearch-project/OpenSearch`)](https://github.com/opensearch-project/OpenSearch)** [![GitHub stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  Apache-2.0 community-driven distributed search and analytics engine paired with OpenSearch Dashboards for full-text log indexing, PPL querying, and SIEM security analytics.

- **[Fluentd (`fluent/fluentd`)](https://github.com/fluent/fluentd)** [![GitHub stars](https://img.shields.io/github/stars/fluent/fluentd?style=social&color=white)](https://github.com/fluent/fluentd/stargazers)  
  CNCF graduated unified logging layer decoupling data sources from backend systems with 1,000+ community plugins for log parsing, buffering, and routing.

- **[Quickwit (`quickwit-oss/quickwit`)](https://github.com/quickwit-oss/quickwit)** [![GitHub stars](https://img.shields.io/github/stars/quickwit-oss/quickwit?style=social&color=white)](https://github.com/quickwit-oss/quickwit/stargazers)  
  Cloud-native, Rust-based distributed search engine built directly on object storage (S3, GCS, Azure) delivering sub-second full-text log and trace searches with decoupled compute and storage.

- **[lnav - Logfile Navigator (`tstack/lnav`)](https://github.com/tstack/lnav)** [![GitHub stars](https://img.shields.io/github/stars/tstack/lnav?style=social&color=white)](https://github.com/tstack/lnav/stargazers)  
  Advanced terminal-based log file viewer automatically detecting timestamps and formats, merging rotated/compressed logs chronologically, and enabling SQL queries over raw logs.

- **[HyperDX (`hyperdxio/hyperdx`)](https://github.com/hyperdxio/hyperdx)** [![GitHub stars](https://img.shields.io/github/stars/hyperdxio/hyperdx?style=social&color=white)](https://github.com/hyperdxio/hyperdx/stargazers)  
  Open-source developer-friendly observability platform built on ClickHouse and OpenTelemetry unifying logs, traces, metrics, and session replays with intuitive search.

- **[Fluent Bit (`fluent/fluent-bit`)](https://github.com/fluent/fluent-bit)** [![GitHub stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  CNCF graduated ultra-lightweight C log and metrics processor/forwarder engineered for Kubernetes DaemonSets, edge nodes, and high-throughput stream processing.

- **[Graylog Open (`Graylog2/graylog2-server`)](https://github.com/Graylog2/graylog2-server)** [![GitHub stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers)  
  Established centralized log management platform combining GELF/Syslog/Beats ingestion pipelines, stream routing, role-based access control, and alerting dashboards.

- **[OpenTelemetry Collector (`open-telemetry/opentelemetry-collector`)](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers)  
  CNCF vendor-neutral telemetry agent and gateway receiving, transforming, and exporting structured OTLP logs alongside traces and metrics.

- **[Stern (`stern/stern`)](https://github.com/stern/stern)** [![GitHub stars](https://img.shields.io/github/stars/stern/stern?style=social&color=white)](https://github.com/stern/stern/stargazers)  
  Multi-pod and multi-container log tailing CLI tool for Kubernetes with color-coded output and regex pod filtering.

- **[Uptrace (`uptrace/uptrace`)](https://github.com/uptrace/uptrace)** [![GitHub stars](https://img.shields.io/github/stars/uptrace/uptrace?style=social&color=white)](https://github.com/uptrace/uptrace/stargazers)  
  OpenTelemetry APM and log management tool backed by ClickHouse with clean SQL-like query syntax.

- **[Grafana Alloy (`grafana/alloy`)](https://github.com/grafana/alloy)** [![GitHub stars](https://img.shields.io/github/stars/grafana/alloy?style=social&color=white)](https://github.com/grafana/alloy/stargazers)  
  OpenTelemetry Collector distribution with native Prometheus, Loki, and Pyroscope pipelines.

- **[VictoriaLogs (`VictoriaMetrics/VictoriaLogs`)](https://github.com/VictoriaMetrics/VictoriaLogs)** [![GitHub stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaLogs?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaLogs/stargazers)  
  Fast, resource-efficient open-source log database from VictoriaMetrics featuring LogsQL querying, automatic field indexing, and minimal RAM/disk footprint.

- **[Parseable (`parseablehq/parseable`)](https://github.com/parseablehq/parseable)** [![GitHub stars](https://img.shields.io/github/stars/parseablehq/parseable?style=social&color=white)](https://github.com/parseablehq/parseable/stargazers)  
  Lightweight, cloud-native Rust log analytics engine storing ingested JSON/OTLP logs directly in Apache Parquet format on S3-compatible object stores with SQL querying.

- **[Syslog-ng (`syslog-ng/syslog-ng`)](https://github.com/syslog-ng/syslog-ng)** [![GitHub stars](https://img.shields.io/github/stars/syslog-ng/syslog-ng?style=social&color=white)](https://github.com/syslog-ng/syslog-ng/stargazers)  
  Battle-tested, high-speed Linux system and network device log collection, parsing, and forwarding daemon.

- **[Rsyslog (`rsyslog/rsyslog`)](https://github.com/rsyslog/rsyslog)** [![GitHub stars](https://img.shields.io/github/stars/rsyslog/rsyslog?style=social&color=white)](https://github.com/rsyslog/rsyslog/stargazers)  
  Rocket-fast system for log processing on Linux and Unix systems with modular input/output plugins and RELP support.

- **[OpenSearch Dashboards (`opensearch-project/OpenSearch-Dashboards`)](https://github.com/opensearch-project/OpenSearch-Dashboards)** [![GitHub stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch-Dashboards?style=social&color=white)](https://github.com/opensearch-project/OpenSearch-Dashboards/stargazers)  
  Interactive log exploration, Discover views, and real-time operational visualizations for OpenSearch clusters.

- **[Kubetail (`kubetail-org/kubetail`)](https://github.com/kubetail-org/kubetail)** [![GitHub stars](https://img.shields.io/github/stars/kubetail-org/kubetail?style=social&color=white)](https://github.com/kubetail-org/kubetail/stargazers)  
  Real-time logging dashboard for Kubernetes clusters enabling multi-pod log tailing in the browser and CLI.

**🧩 Frameworks for building custom systems**: Combine **Fluent Bit / Vector / OpenTelemetry Collector** (for log shipping & PII scrubbing) with **Grafana Loki / OpenObserve / VictoriaLogs** (for S3-backed log storage) and **Grafana** (for unified querying & alerting) for a petabyte-scale, low-cost open-source log analytics stack.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Submit a pull request!

## ⭐ Star History

#[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Log-Management-Analytics&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Log-Management-Analytics&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Log-Management-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Log-Management-Analytics&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome-Log-Management-Analytics**! If you found this curated list helpful, please consider **starring ⭐, forking 🍴, and sharing 📢** this repository with your team and community.

☕ If you'd like to support my work, you can buy me a coffee via my **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)**!

## ⚠️ Disclaimer

This list is for informational purposes only. Pricing, features, and company metrics are subject to change; always verify details on the official vendor or project websites.
