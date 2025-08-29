# Wingent

Wingent — Provenance & facts: combines guardianship with factual auditing and result integrity.

Wingent is an organization and collection of privacy-focused tools dedicated to collecting, verifying, and maintaining factual information about domains, hosts, and resources — with strong provenance, auditability, and respect for user privacy. Our tooling is designed to power enterprise workflows, defensive intelligence, and privacy-first services.

---

## Mission
Provide reliable, auditable, and privacy-preserving systems for indexing, searching, and monitoring internet resources. Ensure provenance for every record so results are verifiable and traceable back to their sources.

---

## Projects

### Ygdrin
Purpose: Active-status monitoring and verification of domains, hosts, and URIs.  
Goal: Periodically check targets to determine whether they are live, returning expected content, or have changed state (down, redirected, removed). Maintain timestamped records and health metadata for each check.

Key features
- Scheduled probes (HTTP, TCP, DNS) with configurable intervals.  
- Change detection: content hash, status code, TLS cert changes, redirects.  
- Provenance metadata: source list, collector identity, timestamp, probe method.  
- Export formats: JSON, CSV, MariaDB-compatible schemas.  
- Integration hooks for Omnisearch/Yggdrasil to feed live-state data.

### Yggdrasil / OmniSearch
Purpose: Unified indexing and search platform for aggregated sources. (Yggdrasil is the project name used when emphasizing hierarchical, tree-like provenance; OmniSearch is used when emphasizing breadth and multi-source aggregation.)  
Goal: Import hosts, JSON/plaintext files, and MariaDB tables; store them in flexible formats; provide robust sorting, filtering, and search; preserve source references for every domain/URI record.

Key features
- Multi-source ingestion: hosts files, JSON, CSV, plain text, MariaDB.  
- Flexible storage backends: JSON store, CSV exports, MariaDB.  
- Fast search with filtering by source, date, confidence, and tags.  
- Provenance-first records: each entry includes origin, import timestamp, and any normalization steps.  
- Hooks to Ygdrin for live-status enrichment and to Wingent audit modules for integrity checks.

---

## Relationship to My Privacy DNS / Matrix
Wingent integrates and references My Privacy DNS resources as a primary reasoned database for blacklist and privacy-related datasets. My Privacy DNS (https://www.mypdns.org/ and documentation at https://kb.mypdns.org/) provides curated lists and policies used to inform blocking/labeling decisions; Wingent treats those lists as important source material and records provenance of any use.

- Why My Privacy DNS: it supplies vetted, privacy-oriented blocklists and documentation that help classify hosts/domains for privacy and security contexts.  
- How Wingent uses it: import and tag records originating from My Privacy DNS, store the exact version/date of the source, and link back to the KB/policy pages when relevant.

---

## Privacy Principles
- Anonymity: tooling does not collect or expose personally identifiable user data.  
- Source transparency: every record includes a clear reference to its originating source and import metadata.  
- Minimal retention: retention policies configurable per dataset; archival stores are separated from fast caches.  
- No third-party sale: data and provenance are maintained for integrity and defensive use, not for commercial resale.

---

## Data Model (high level)
- Record: { id, type (domain/uri/host), value, source_id, source_url, imported_at, normalized_value, tags, confidence, last_probe_at, status, metadata }  
- Source: { source_id, name, url, version, importer, imported_at }  
- ProbeResult (Ygdrin): { record_id, probed_at, protocol, status_code, content_hash, tls_fingerprint, redirect_target, notes }

---

## Naming & Meaning

- Wingent — "Wing" (movement, oversight) + "ent" (guardian/tree from Tolkien). Conveys a guardian that watches over distributed knowledge and provenance, with an emphasis on mobility and reach.

- Ygdrin — inspired by Yggdrasil (the world-tree) + "rin" suggesting a sensor/runner; denotes the active monitoring agent that traverses and reports the health of nodes.

- Yggdrasil — named for the Norse world-tree; used here to emphasize hierarchical provenance, deep historical records, and structured relationships between sources and records.

- OmniSearch — emphasizes breadth and aggregation: a search index that spans many sources and formats, returning unified, provenance-rich results.

---

## Usage & Repo Structure (suggested)
- wingent/ygdrin — active probe engine, scheduler, probe adapters.  
- wingent/yggdrasil — provenance-first store, graph relationships, archival components.  
- wingent/omnisearch — ingestion pipelines, indexing, search API, UI.  
- wingent/wingent-docs — docs, policies, KB pointers to My Privacy DNS and integration guides.

Example repo readme links should point to My Privacy DNS docs for blacklist rationale when applicable.

---

## How to contribute
- Read the CODE_OF_CONDUCT and CONTRIBUTING in wingent/wingent-docs.  
- Submit issues for data-source integrations or probe adapters.  
- Open PRs with tests and a short design note explaining provenance handling.

---

## Contact
Use the Wingent org issue tracker for coordination and integrations. Include source references when proposing imports from My Privacy DNS or other privacy lists.
