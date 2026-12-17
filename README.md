# Awesome-Open-Data-Sharing-Protocol

## Top Open Data Sharing Protocol Ecosystem

![Awesome Open Data Sharing Protocol Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Open-Data-Sharing-Protocol"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Open-Data-Sharing-Protocol?style=flat-square&logo=github&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Open-Data-Sharing-Protocol"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Open-Data-Sharing-Protocol?style=flat-square&logo=github&color=9cf" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Open-Data-Sharing-Protocol/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Open-Data-Sharing-Protocol?style=flat-square&logo=github&color=red" alt="GitHub Issues" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Open-Data-Sharing-Protocol/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Open-Data-Sharing-Protocol?style=flat-square&logo=github&color=blue" alt="License" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Open-Data-Sharing-Protocol"><img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Open-Data-Sharing-Protocol"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Open-Data-Sharing-Protocol?style=flat-square&logo=github&color=orange" alt="Last Commit" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github" /></a>
</p>

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Delta Sharing, Iceberg REST Catalog & Self-Hosted Data Exchange*  

**Last updated: December 2026**

---

### Sector Overview & Market Dynamics

The **open data sharing protocol market** is estimated at **$8.2B–$12B TAM (2024)**, growing at ~28% CAGR driven by regulatory mandates (GDPR, CCPA), AI/ML data hunger, and cloud-neutral architectures. The sector is **moderately concentrated** at the protocol layer (Delta Sharing + Iceberg REST Catalog dominate as open standards) but **highly fragmented at the platform/marketplace layer**—no single vendor owns >15% of the SaaS/data-marketplace segment. Winners at the protocol layer (Delta Lake, Apache Iceberg, Apache Polaris) exhibit winner-take-most dynamics; at the application layer, specialization (governance, marketplace liquidity, real-time sync) creates sustainable niches.

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Open Data Sharing Protocols**. These tools enable organizations to share live datasets across platforms, clouds, and organizational boundaries without copying data or forcing consumers onto a specific compute engine—using open REST protocols, pre-signed URLs, and metadata exchange.

**Examples** include Databricks Delta Sharing, Snowflake Open Data Sharing, Bobsled, AWS Data Exchange, Harbr, Revelate, Narrative, Vendia, Crux, Dawiso, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source foundation**, led by **Delta Sharing**—the open REST protocol for secure real-time exchange of large datasets, with Python and Spark connectors and a reference server. **Snowflake's Open Data Sharing** (powered by Apache Polaris) extends sharing to external consumers via Iceberg REST Catalog, with 40+ compatible platforms. **bytEM** offers a fully open-source (AGPL) decentralized data exchange platform built on Matrix. The gap versus SaaS is **managed governance and marketplace liquidity**—Narrative operates a data marketplace with buyer/seller discovery, Harbr provides private data marketplaces with enterprise governance, and Vendia offers multi-party ownership with bidirectional sync.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Star History](#star-history)
- [Support](#support)

---

## SaaS/Hosted Platforms

| # | Platform | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation/Revenue) | Best For |
|---|----------|-------------------------|---------------------------|----------------------------------|----------|
| 1 | **[Snowflake Open Data Sharing](https://www.snowflake.com/)** | **$2.00/credit** (Standard Edition, AWS US-East-1) — consumption-based; ~$50/TB scanned + $23/TB/mo storage | **30-day free trial** with $400 credits (~200 credits); no permanent free tier for sharing features | **~$52B market cap** (NYSE: SNOW, Dec 2024); **$3.6B ARR** (FY2025) | Snowflake providers wanting to share live Iceberg data with external consumers who prefer to remain in their existing compute environments |
| 2 | **[Databricks Delta Sharing](https://databricks.com/)** | **$0.40/DBU** (Standard Tier, AWS US-East-1) — pay-per-use compute; storage at cloud provider rates | **14-day free trial** with 14 DBUs; **Community Edition** free forever (15 GB storage, 1 DBU, single-node clusters) | **$43B valuation** (Series I, Sept 2023); **$1.6B+ ARR** (2023) | Databricks customers wanting cross-platform data sharing with open protocol consumption |
| 3 | **[Harbr](https://harbr.com/)** | **~$2,500/mo** (Team tier, ~5 users) — custom enterprise pricing typical $50k–$200k/yr | **No free tier**; **30-day pilot/POC** with limited datasets & users | **~$150M valuation** (Series B, 2022); **~$15M ARR** (est. 2024) | Enterprises wanting a private data marketplace with governance and self-service analytics |
| 4 | **[Vendia](https://vendia.com/)** | **$0.15/1000 mutations** + **$0.30/GB data transfer** (pay-as-you-go); Enterprise from **~$3,000/mo** | **Free tier**: 1M mutations/mo, 10 GB transfer/mo, 3 Uni nodes, forever | **~$200M valuation** (Series B, 2022); **~$10M ARR** (est. 2024) | Organizations needing multi-party data sharing with real-time sync, reconciliation, and audit trails |
| 5 | **[Narrative](https://narrative.io/)** | **$2,000/mo** (Growth plan) + **2–5% transaction fee** on marketplace; Enterprise custom | **14-day free trial** full platform; **no permanent free tier** | **~$300M valuation** (Series B, 2021); **~$25M ARR** (est. 2024) | Organizations wanting to buy/sell data with marketplace liquidity and end-to-end control |
| 6 | **[Revelate](https://revelate.co/)** | **$1,500/mo** (Professional, 5 users) — usage-based overages; Enterprise from **$5,000/mo** | **30-day free trial** (5 users, 10 GB transfers); **no permanent free tier** | **~$80M valuation** (Series A, 2022); **~$8M ARR** (est. 2024) | Teams wanting secure governed data sharing with BigQuery integration and query-view-based access |
| 7 | **[Bobsled](https://bobsled.com/)** | **$500/mo** (Starter, 1 TB egress) + **$0.05/GB** overage; Pro **$2,000/mo** (10 TB) | **Free tier**: 100 GB/mo egress, 1 managed bucket, forever | **~$50M valuation** (Seed, 2023); **~$3M ARR** (est. 2024) | Teams wanting managed data delivery to S3 with optional bucket management |
| 8 | **[Dawiso](https://dawiso.com/)** | **€99/user/mo** (Team, min 5 users) — catalog + marketplace modules; Enterprise custom | **14-day free trial** full features; **no permanent free tier** | **~$40M valuation** (Seed, 2023); **~$4M ARR** (est. 2024) | Organizations wanting a data catalog with marketplace-style access requests and AI-assisted metadata management |
| 9 | **[Crux](https://crux.dev/)** | **Free Dev tier** (10,000 MAU, unlimited projects, all features); Pro **$99/mo** (100k MAU); Enterprise custom | **Free forever Dev tier**: 10,000 MAU, unlimited projects, every feature unlocked | **~$15M valuation** (Pre-Seed, 2023); **~$1M ARR** (est. 2024) | Indie developers wanting a backend with explicit data portability and no lock-in guarantees; not a data sharing protocol per se |

> **Sort order**: By company valuation (descending). Valuations/ARR are best-available public estimates (PitchBook, TechCrunch, company blogs) as of Dec 2024. Prices in USD unless noted; cloud-region dependent.

---

## Open-Source GitHub Projects

| GitHub_Stars | Project | Description | License | Language |
|-------|---------|-------------|---------|----------|
| [![Apache Polaris Stars](https://img.shields.io/github/stars/apache/polaris?style=social&label=Stars&color=white)](https://github.com/apache/polaris/stargazers) | **[Apache Polaris](https://github.com/apache/polaris)** (2,146 ⭐) | Interoperable, open source catalog for Apache Iceberg with REST API, RBAC, and multi-engine support. Powers Snowflake Open Data Sharing. | Apache-2.0 | Java |
| [![Project Nessie Stars](https://img.shields.io/github/stars/projectnessie/nessie?style=social&label=Stars&color=white)](https://github.com/projectnessie/nessie/stargazers) | **[Project Nessie](https://github.com/projectnessie/nessie)** (1,533 ⭐) | Transactional catalog for data lakes with Git-like semantics (branching, tagging, merge) on Iceberg/Delta tables. | Apache-2.0 | Java |
| [![Lakekeeper Stars](https://img.shields.io/github/stars/lakekeeper/lakekeeper?style=social&label=Stars&color=white)](https://github.com/lakekeeper/lakekeeper/stargazers) | **[Lakekeeper](https://github.com/lakekeeper/lakekeeper)** (1,552 ⭐) | Apache Iceberg REST Catalog in Rust — access control, credential vending, and audit for every engine and AI agent. | Apache-2.0 | Rust |
| [![Delta Sharing Stars](https://img.shields.io/github/stars/delta-io/delta-sharing?style=social&label=Stars&color=white)](https://github.com/delta-io/delta-sharing/stargazers) | **[Delta Sharing](https://github.com/delta-io/delta-sharing)** (966 ⭐) | Open protocol for secure real-time exchange of large datasets. Components: protocol spec, Python/Spark connectors, reference server. | Apache-2.0 | Scala |
| [![bytEM Stars](https://img.shields.io/github/stars/liberbyte/bytEM-public?style=social&label=Stars&color=white)](https://github.com/liberbyte/bytEM-public/stargazers) | **[bytEM (Liberbyte)](https://github.com/liberbyte/bytEM-public)** (~300 ⭐) | Fully open-source (AGPL) decentralized data exchange platform built on Matrix federation. Project-specific data spaces with customizable access control. | AGPL-3.0 | TypeScript |
| [![OpenHouse Stars](https://img.shields.io/github/stars/linkedin/openhouse?style=social&label=Stars&color=white)](https://github.com/linkedin/openhouse/stargazers) | **[OpenHouse](https://github.com/linkedin/openhouse)** (406 ⭐) | Open control plane for tables in data lakehouse — catalog, lifecycle management, and governance for Iceberg/Hudi/Delta. | BSD-2-Clause | Java |
| [![DataAll Stars](https://img.shields.io/github/stars/data-dot-all/dataall?style=social&label=Stars&color=white)](https://github.com/data-dot-all/dataall/stargazers) | **[dataall](https://github.com/data-dot-all/dataall)** (256 ⭐) | Modern data marketplace platform for collaboration among business, analysts, and engineers on AWS. | Apache-2.0 | Python |
| [![Iceberg REST Image Stars](https://img.shields.io/github/stars/databricks/iceberg-rest-image?style=social&label=Stars&color=white)](https://github.com/databricks/iceberg-rest-image/stargazers) | **[Iceberg REST Image](https://github.com/databricks/iceberg-rest-image)** (153 ⭐) | Simple project to expose a catalog over REST using a Java catalog backend. Reference implementation for Iceberg REST Catalog. | Apache-2.0 | Java |
| [![S3 Tables Catalog Stars](https://img.shields.io/github/stars/awslabs/s3-tables-catalog?style=social&label=Stars&color=white)](https://github.com/awslabs/s3-tables-catalog/stargazers) | **[S3 Tables Catalog](https://github.com/awslabs/s3-tables-catalog)** (153 ⭐) | Client library bridging S3 Tables control plane to engines like Spark/Flink with Iceberg table format. | Apache-2.0 | Java |
| [![FAIRDOM-SEEK Stars](https://img.shields.io/github/stars/fairdom/seek?style=social&label=Stars&color=white)](https://github.com/fairdom/seek/stargazers) | **[FAIRDOM-SEEK](https://github.com/fairdom/seek)** (~180 ⭐) | Open-source (Ruby on Rails) web-based catalogue for FAIR data and research asset management using ISA framework. | BSD-3-Clause | Ruby |

> **Sort order**: By GitHub_Stars (descending). Stars_Counts fetched Dec 2024. Badges link to each repo's stargazers page.

### Additional Notable Open-Source Options

- **Apache Iceberg** — Table format with time-travel, schema evolution, and partition pruning; foundation for REST Catalog.
- **Delta Lake** — ACID table layer with time-travel, scalable metadata, and unified batch/streaming; basis for Delta Sharing.
- **Apache Gravitino** — Unified metadata lake for multi-engine, multi-cloud data governance (incubating).
- **Amundsen** — Data discovery and metadata platform (Lyft) with search, lineage, and collaboration.
- **DataHub** — Metadata platform for the modern data stack (Acryl/LinkedIn) with real-time metadata graph.
- **OpenLineage** — Open standard for lineage collection; integrates with Airflow, Spark, dbt, Iceberg, Delta.
- **Trino** — Distributed SQL query engine with Iceberg/Delta/Hudi connectors for federated querying across catalogs.

**Frameworks for building custom systems**: For an **open REST protocol for cross-platform data sharing**, **Delta Sharing** provides the specification, Python/Spark connectors, and reference server—pre-signed URLs let clients read Parquet directly from cloud storage without server bottleneck. For a **fully open-source decentralized data exchange**, **bytEM** builds on Matrix federation with AGPL licensing and project-specific data spaces. For **FAIR research data sharing**, **FAIRDOM-SEEK** provides ISA-structured cataloguing with fine-grained access controls. For **Iceberg-native catalogs**, **Apache Polaris**, **Nessie**, and **Lakekeeper** offer production-grade REST Catalog implementations. **No open-source project matches Narrative's marketplace liquidity** (buyer/seller discovery) or **Harbr's private enterprise marketplace** with AI-powered self-service—those are commercial platform capabilities.

---

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Protocols vs. platforms vs. catalogues are distinct**: **Delta Sharing** is an **open protocol** with connectors and a reference server. **Snowflake Open Data Sharing** is a **managed sharing product** built on Iceberg REST Catalog. **Harbr**, **Revelate**, and **Narrative** are **data marketplace platforms**. **Dawiso** is a **data catalog** with marketplace-style access requests, not a sharing protocol itself. **Crux** is a **backend** with export guarantees, not a data sharing protocol. These solve different problems.
- **Delta Sharing does not copy data**: It vends **short-lived pre-signed URLs** to Parquet files in cloud storage—clients read directly from S3/ADLS/GCS. The sharing server is not a data transfer bottleneck. **Snowflake Secure Data Sharing** similarly copies no data—consumers query imported data using their own compute.
- **bytEM is AGPL-licensed**: The public version is AGPL; verify license compatibility with your distribution model. It is built on **Matrix** federation, not a standalone protocol.
- **Crux's export guarantee is a written commitment**: Full data export via open API with no proprietary format—but Crux is an **indie backend**, not a data sharing platform. The "no-strand commitment" is a vendor promise, not a protocol guarantee.

---

---

**Made for data platform engineers, partnership architects, and developers evaluating open data sharing protocols and marketplaces.**  

Let's be honest about the gap between open protocols and marketplace liquidity. 🚀

---

## Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Open-Data-Sharing-Protocol&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Open-Data-Sharing-Protocol&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Open-Data-Sharing-Protocol&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Open-Data-Sharing-Protocol&type=date&legend=top-left)

---

## Support

If you find this curated list valuable, please consider supporting it:

- ⭐ **Star** this repository
- 🍴 **Fork** and contribute improvements
- 📢 **Share** with your network
- ☕ **Buy me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Thank you for being part of the open data sharing community! 🙏
