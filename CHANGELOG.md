# Changelog

All notable changes to this project will be documented in this file.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

Seven entities defined by LOG now have IRIs in the LOG namespace. This is an identifier-breaking change. Update references in downstream ontologies, RDF data, SHACL shapes, and SPARQL queries using the mapping below.

| Entity | Previous IRI | New IRI |
| --- | --- | --- |
| geospatial site | `https://w3id.org/pmd/co/PMD_0040029` | `https://w3id.org/pmd/log/LOG_5000000` |
| geospatial location | `https://w3id.org/pmd/co/PMD_0040030` | `https://w3id.org/pmd/log/LOG_5000001` |
| specifies role | `https://w3id.org/pmd/co/PMD_0040121` | `https://w3id.org/pmd/log/LOG_5000002` |
| role specified by | `https://w3id.org/pmd/co/PMD_0040122` | `https://w3id.org/pmd/log/LOG_5000003` |
| GS1 GLN Specifications | `https://w3id.org/pmd/co/PMD_0040128` | `https://w3id.org/pmd/log/LOG_5000004` |
| supply chain objective specification | `https://w3id.org/pmd/co/PMD_0040129` | `https://w3id.org/pmd/log/LOG_5000005` |
| storage function | `https://w3id.org/pmd/co/PMD_0040151` | `https://w3id.org/pmd/log/LOG_5000006` |

The declarations, annotations, and logical axioms are preserved under this mapping. The GS1 GLN Specifications individual remains an instance of `LOG_1000010` (location identification scheme) and the value in the GLN restriction on `LOG_1000009`.

Use the [CSV mapping](migrations/pmdco-to-log.csv) to migrate data and schemas that use these IRIs as legacy LOG terms. Check the provenance of each match before applying the mapping to a mixed dataset. Match exact IRIs, including when written as prefixed names in Turtle or SPARQL. Apply the mapping to RDF and ontology references, SHACL shapes, SPARQL queries, and any application configuration that uses the old IRIs. Validate the migrated data with the updated shapes and check for remaining legacy LOG references. Rebuild derived indexes or materialized graphs from the migrated inputs.

Regenerate the ontology distributions from the updated editable source using the normal LOG build before release or downstream adoption. Use the regenerated distribution together with the migrated data.

Future IOF reuse could be evaluated for the [geospatial site class](https://spec.industrialontologies.org/portal/release/202603/supplychain/GeospatialSite.html) and the [GS1 GLN Specifications individual](https://github.com/iofoundry/ontology/blob/Release_202603/supplychain/SupplyChain.rdf). The relevant questions are the fit with LOG's axioms and the effect of introducing an IOF dependency.

## [1.0.0] - 2026-04-17

### First release

The PMD Logistics Application Ontology (LOG) is a BFO- and IOF-conformant ontology
for logistics and supply chain management in the materials science and engineering domain.

#### Origin

LOG originates from a need to model logistics and supply chain processes within the
[Platform MaterialDigital (PMD)](https://www.materialdigital.de/) ecosystem in a way
that is interoperable with existing PMD ontologies and compatible with industrial standards.
The ontology was developed at Fraunhofer IWM and adopts the
[IOF Supply Chain Module](https://spec.industrialontologies.org/ontology/supplychain/Metadatasupplychain/supplychainModule)
as its primary source, extending and aligning it to the
[PMD Core Ontology (PMDCo)](https://w3id.org/pmd/co) 3.0.0.
Development was supported by the PMD-X project EDCar (Förderkennzeichen: 13XPM504B).

#### What it covers

- **Organizations and roles** — business organizations, suppliers, manufacturers, carriers,
  freight forwarders and their BFO-aligned roles; integrated with W3C ORG vocabulary
- **Persons** — modeled via FOAF, linked to organizations through `org:Membership` and `org:Post`
- **Locations and premises** — physical premises, geospatial sites with WGS84 coordinates,
  ship-from/ship-to locations, supply chain nodes
- **Shipments and cargo** — shipment, load, cargo, lot, traceable resource unit,
  bill of lading, purchase order
- **Transport** — transport process, seaway, airway, shipping route, multimodal chains
- **Facilities** — facility, storage facility, distribution center, warehouse
- **Agreements** — commercial service agreement, bill of lading, framework contracts
- **Processes** — transport, receiving, warehousing, packaging, procurement, selling,
  manufacturing, supply chain processes
- **Plan specifications** — shipment plan, warehousing plan, supply chain plan

#### Usage patterns (SHACL-validated)

Four real-world usage patterns with annotated example data are included,
each validated with [pyshacl](https://github.com/RDFLib/pySHACL):

| Pattern | Scenario |
|---------|----------|
| [Shipment by Sea](patterns/shipment-by-sea/) | Steel coil shipment Baosteel → Volkswagen via COSCO |
| [Contract Negotiation](patterns/contract-negotiation/) | Annual steel supply framework agreement |
| [Warehouse Receiving](patterns/warehouse-receiving/) | Steel coils received at DB Schenker Hamburg |
| [Multimodal Transport](patterns/multimodal-transport/) | Multi-leg transport chain |

#### Ontology artifacts

| File | Description |
|------|-------------|
| `log.owl` / `log.ttl` | Full ontology with all imports merged |
| `log-base.owl` / `log-base.ttl` | Base ontology without imports |
| `log-simple.owl` / `log-simple.ttl` | Simplified profile |
| `log-full.owl` / `log-full.ttl` | Full reasoned version |
