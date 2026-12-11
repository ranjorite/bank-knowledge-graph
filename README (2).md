# Bank onboarding knowledge graph

**Live demo:** https://ranjorite.github.io/bank-knowledge-graph/

An interactive demo of retail account opening at a typical retail bank. It is modelled as one BIAN-aligned knowledge graph covering the legacy core, the mobile app, agentic AI document review, the medallion data platform and the address master that every app reads from.

All people, IDs, addresses and accounts are synthetic. Everything runs in the browser from a single `index.html`.

## What it shows

| Tab | What you can do |
|---|---|
| Explore | Browse parties, agreements, accounts, KYC cases and AI decisions as a graph, with issues highlighted |
| Process | Follow the end-to-end flow from the app through integration and the bronze, silver and gold layers to analytics |
| Ask the graph | Run business questions live, such as onboarding funnel, KYC exceptions, customer-count reconciliation and unique addresses |
| AI review | Review agentic AI decisions with agent version, field confidence and reason codes; refer, approve or override as a person |
| Address master | Collapse 21 free-text legacy address rows into 8 verified addresses, run a steward queue and move consumers to an Address API |
| Data quality | SHACL-style rules evaluated live, with fixes you can apply |
| Lineage | Trace an attribute from source column through mapping to canonical property and API or event field |
| BIAN map | Service-domain map of the estate, showing duplication, gaps and misalignment |

## How it's built

- **Method:** pay-as-you-go method from Sequeda and Lassila, *Designing and Building Enterprise Knowledge Graphs* (2021), in five iterations
- **Ontology:** OWL with SKOS code lists, aligned to BIAN service domains and FIBO
- **Mappings:** 33 R2RML maps, each named after its mapping pattern
- **Build:** materialised with morph-kgc, reasoned with OWL 2 RL, validated with SHACL plus 37 source-to-graph count checks
- **Queries:** business questions answered as SPARQL data products
- **Standards referenced:** BIAN How-to Guide v6.0 and ISO 19160 for addressing

The ontology, mappings, rules and source SQL can be read inside the app under **How it's built**.

Built by Renjith.
