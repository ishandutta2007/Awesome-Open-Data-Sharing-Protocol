# Awesome-Open-Data-Sharing-Protocol

# Top Open Data Sharing Protocol Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Delta Sharing, Iceberg REST Catalog & Self-Hosted Data Exchange*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Open Data Sharing Protocols**. These tools enable organizations to share live datasets across platforms, clouds, and organizational boundaries without copying data or forcing consumers onto a specific compute engine—using open REST protocols, pre-signed URLs, and metadata exchange.

**Examples** include Databricks Delta Sharing, Snowflake Open Data Sharing, Bobsled, AWS Data Exchange, Harbr, Revelate, Narrative, Vendia, Crux, Dawiso, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source foundation**, led by **Delta Sharing**—the open REST protocol for secure real-time exchange of large datasets, with Python and Spark connectors and a reference server . **Snowflake's Open Data Sharing** (powered by Apache Polaris) extends sharing to external consumers via Iceberg REST Catalog, with 40+ compatible platforms . **bytEM** offers a fully open-source (AGPL) decentralized data exchange platform built on Matrix . The gap versus SaaS is **managed governance and marketplace liquidity**—Narrative operates a data marketplace with buyer/seller discovery , Harbr provides private data marketplaces with enterprise governance , and Vendia offers multi-party ownership with bidirectional sync .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Snowflake Open Data Sharing](https://www.snowflake.com/)**  
  **GA November 2026**—extends Snowflake sharing to external consumers via **Iceberg REST Catalog (IRC)** , powered by Apache Polaris . **40+ platforms** natively read from or integrate with IRC, including Apache Spark and other Iceberg-compatible engines . **No Delta Sharing recipient-activation or credential-file process**—consumers connect through IRC-compatible clients in their existing environments . **Full sharing product experience** around IRC: Snowflake shares and listings, dedicated external consumer identities, access controls, and revocation . Shares supported **Apache Iceberg tables** and **dynamic Iceberg tables** (filtered or format-converted data) . **Best for**: Snowflake providers wanting to share live Iceberg data with external consumers who prefer to remain in their existing compute environments.

- **[Databricks Delta Sharing](https://databricks.com/)**  
  **Open protocol for secure real-time exchange of large datasets**—share data once to reach a broad range of consumers regardless of compute platform . **Consumers connect via pandas, Tableau, Apache Spark, Rust**, or other systems supporting the open protocol—no specific compute platform required . **Data providers share a dataset once**; consumers begin using data in minutes . **REST protocol** vends short-lived pre-signed URLs to Parquet files—clients read directly from cloud storage at massive bandwidth without streaming through the server . **Best for**: Databricks customers wanting cross-platform data sharing with open protocol consumption.

- **[Bobsled](https://bobsled.com/)**  
  Data sharing platform supporting **Amazon S3** as a delivery destination with flexible control over bucket region, whether the bucket is Bobsled-managed or external, and access control . **Bobsled-managed bucket**: grant ARNs access to data in an AWS account managed by Bobsled . **External bucket**: deliver files to third-party AWS accounts for greater flexibility . **Best for**: teams wanting managed data delivery to S3 with optional bucket management.

- **[Harbr](https://harbr.com/)**  
  **Private data and AI marketplace** for enterprise-scale data democratization . **Rapid discovery**: connect data and AI from any technology to a single platform with context for discovery . **Governed access**: fine-grained permissions control who can discover/access data and how they can use it . **User self-service**: AI-powered tools for analyzing, transforming, and integrating data without engineering support . **Deploy on any cloud**; connect to any source; integrate with existing tools . **Workflows**: self-service, approval, or fully-managed with secure collaboration . **Best for**: enterprises wanting a private data marketplace with governance and self-service analytics.

- **[Revelate](https://revelate.co/)**  
  **Data marketplace platform** for secure, agnostic data sharing internally and externally . **Query Views** now support **Google BigQuery** as a data source (October 2025)—define, filter, and track consumption of live data from operational databases . **Automated Cloud Transfers** for quick, secure data transfer; **Advanced entitlement controls** for compliance and sensitive data restriction; **Data Packaging and Transformation Tools** for internal/external collaboration . **Best for**: teams wanting secure governed data sharing with BigQuery integration and query-view-based access.

- **[Narrative](https://narrative.io/)**  
  **Data collaboration platform and marketplace** with buyer/seller discovery . **Autonomy**: own your data strategy—define custom datasets, set your own price, pick your own partners . **Privacy & compliance**: transparency, control, and tools for risk management . **Data quality**: features to find and validate high-quality data . **Liquidity**: marketplace provides instant opportunities for buyers and sellers without giving up visibility or control . **Transparency**: full line of sight into participants and ecosystem mechanics . **Best for**: organizations wanting to buy/sell data with marketplace liquidity and end-to-end control.

- **[Vendia](https://vendia.com/)**  
  **Data sharing as a service** for building data-sharing networks across operational tools, data warehouses, partners, and lines of business . **Multi-party ownership** and **bidirectional connectivity**; **instant reconciliation**; **event-driven automation**; **fine-grained controls**; **built-in privacy features**; **external audit trails** . **Real-time sync** across any mix of systems, clouds, and partners—no manual reconciliation or costly IT maintenance . **Data clean rooms** for sensitive collaboration . **End-to-end transaction lineage** for tracking data as it moves . **Best for**: organizations needing multi-party data sharing with real-time sync, reconciliation, and audit trails.

- **[Crux](https://crux.dev/)**  
  **Indie backend** with open-source code on GitLab, **free Dev tier** (10,000 MAU, unlimited projects, every feature unlocked), and a **written no-strand commitment** with full data export via open API . **Export guarantee**: every record reachable via authenticated GET—players, save data, leaderboards, economy, live config, audit log—plain HTTP + JSON, no proprietary format . **No lock-in by design**: backend is open source, documents are your JSON, leaderboards are standard rows . **Best for**: indie developers wanting a backend with explicit data portability and no lock-in guarantees; not a data sharing protocol per se.

- **[Dawiso](https://dawiso.com/)**  
  **Data catalog platform** with three modules: **Agent Studio** (AI agents on metadata), **Access Gate** (approval-to-provisioning workflows), and a **data product marketplace** . **Data Product Wizard** with Business Context step; **AI Chat** scoped by permissions; **rebuilt MCP server** exposing 29 domain-specific tools . **Import from Word** (headings become hierarchy); **Sample Data** attachment for CSV/JSON browsing . **Best for**: organizations wanting a data catalog with marketplace-style access requests and AI-assisted metadata management; not a sharing protocol itself.

## Open-Source GitHub Projects

- **[Delta Sharing](https://github.com/delta-io/delta-sharing)**  
  **Open protocol for secure real-time exchange of large datasets** (Apache-2.0) . **Components**: protocol specification, **Python Connector** (pandas DataFrame or Spark DataFrame), **Apache Spark Connector** (SQL, Python, Java, Scala, R), and **reference server** for development . **How it works**: client authenticates via bearer token and queries a table; server verifies access and determines which files to vend; server generates **short-lived pre-signed URLs** for Parquet files; client reads files directly from cloud storage in parallel at massive bandwidth—**server is not a bottleneck** . **No data copying**—shares access to part of a cloud dataset, leveraging S3, ADLS, or GCS . **Streaming support**: from release 0.6.0, shared tables can be Spark Structured Streaming sources . **Best for**: organizations wanting an open REST protocol for cross-platform data sharing without data duplication.

- **[bytEM (Liberbyte)](https://github.com/liberbyte/bytEM-public)**  
  **AGPL public version** (October 2025) of a fully open-source data exchange and management platform built on **Matrix** (+150M users, ~17M rooms, ~64k servers) . **Decentralized data ownership with centralized standards**: organizations maintain control over their data spaces while sharing metadata, licensing, and workflow policies . **Project-specific data spaces** with customizable access control; data can be shared, published, and combined automatically or on-demand, including AI-supported or dynamically generated data products . **Federated network** of bytEM instances enables global data supply/demand matching . **Best for**: organizations wanting a fully open-source (AGPL) decentralized data exchange platform with Matrix federation and no vendor lock-in.

### Additional Strong Open-Source Options

- **FAIRDOM-SEEK** — Open-source (Ruby on Rails) web-based catalogue for **FAIR data and research asset management** . Uses **ISA (Investigation-Study-Assay)** framework for contextual structure; fine-grained access controls from private collaboration to public release; versioning with persistent identifiers; interlinking and provenance via DOI/PubMed ID . **Best for**: research organizations wanting FAIR data sharing with structured metadata; not a general-purpose enterprise data sharing protocol.

**Frameworks for building custom systems**: For an **open REST protocol for cross-platform data sharing**, **Delta Sharing** provides the specification, Python/Spark connectors, and reference server—pre-signed URLs let clients read Parquet directly from cloud storage without server bottleneck . For a **fully open-source decentralized data exchange**, **bytEM** builds on Matrix federation with AGPL licensing and project-specific data spaces . For **FAIR research data sharing**, **FAIRDOM-SEEK** provides ISA-structured cataloguing with fine-grained access controls . **No open-source project matches Narrative's marketplace liquidity** (buyer/seller discovery) or **Harbr's private enterprise marketplace** with AI-powered self-service—those are commercial platform capabilities.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Protocols vs. platforms vs. catalogues are distinct**: **Delta Sharing** is an **open protocol** with connectors and a reference server . **Snowflake Open Data Sharing** is a **managed sharing product** built on Iceberg REST Catalog . **Harbr**, **Revelate**, and **Narrative** are **data marketplace platforms**. **Dawiso** is a **data catalog** with marketplace-style access requests, not a sharing protocol itself . **Crux** is a backend with export guarantees, not a data sharing protocol . These solve different problems.
- **Delta Sharing does not copy data**: It vends **short-lived pre-signed URLs** to Parquet files in cloud storage—clients read directly from S3/ADLS/GCS . The sharing server is not a data transfer bottleneck . **Snowflake Secure Data Sharing** similarly copies no data—consumers query imported data using their own compute .
- **bytEM is AGPL-licensed**: The public version is AGPL; verify license compatibility with your distribution model . It is built on **Matrix** federation, not a standalone protocol .
- **Crux's export guarantee is a written commitment**: Full data export via open API with no proprietary format—but Crux is an **indie backend**, not a data sharing platform . The "no-strand commitment" is a vendor promise, not a protocol guarantee.

---

**Made for data platform engineers, partnership architects, and developers evaluating open data sharing protocols and marketplaces.**  
Let's be honest about the gap between open protocols and marketplace liquidity.
