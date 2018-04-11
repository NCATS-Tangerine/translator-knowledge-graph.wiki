[Back](https://github.com/NCATS-Tangerine/translator-knowledge-graph/wiki/Reference-Knowledge-Beacon-as-Prototype-TKG)

# Objective

This page will document two facets of the Prototype TKG derived from the Reference Beacon

1. Existing RKB Neo4j Data Model
2. Proposed list of changes to the RKB model to align with the TKG design

## Existing RKB Neo4j Data Model

Since the RKB was developed with a different purpose in mind, there are many diverse nodes (and edges are mostly reified) that are perhaps irrelevant to the mission of the TKG. Initial iterations will blissful ignore these and we'll only provide some descriptions about relevant parts of the model: primary labels and properties.

*work-in-progress*

## Proposed Changes
A general Neo4j model is being developed and documented in a [draft specification here](https://docs.google.com/document/d/1TrvqJPe_HwmRJ5HCwZ7fsi9_mwGcwLOZ53Fnjo8Sh4E).  The RKB model node and edge properties will be recoded according. The salient features of the shared data model are:

### Nodes

Core node properties:
* *id [required]:* MUST be a CURIE, MUST use translator-mandated prefix
* *uri [optional]:* Equivalent to expansion of CURIE
* *name [required]:* Human readable name. Equivalent to rdfs:label
* *category [required]:* A semantic type from the biolink model
* *description [optional]:* Narrative text

 *Recommendations for detailed typing:*
Include a node for the relevance ontology class
Add an edge with predicate=’type’ between the node to be typed and the ontology class

### Edges

Core edge properties:
* *predicate[required]:* MUST be from minimal list
* *relation[optional]:* SHOULD be from maximal list, but reasoner-specific extensions allow
* *isDefinedBy[required]:* A CURIE/URI for the translator group that made the KG
* *providedBy[required]:* A CURIE prefix, e.g. Pharos, MGI, Monarch. The group that curated/asserted the edge

 *Additional edge properties:*
 *Id [optional]:* for hypergraphs

