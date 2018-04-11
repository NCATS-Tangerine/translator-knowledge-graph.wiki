[Back](https://github.com/NCATS-Tangerine/translator-knowledge-graph/wiki/Reference-Knowledge-Beacon-as-Prototype-TKG)

# Objective

To harmonize the RKB concept type and predicate (edge) labels to the (Translator) Biolink Model ontology standards.

# Approach

The semantics of concepts in this database was simply tagged using the UMLS Metamap "Semantic Group" tags, not the fine grained UMLS semantic types.

For legacy reasons, this semantic group tagging of the *Concept* nodes in the database have two fields with identical semantic grou: *type* and *semanticGroup*. Aside from normalizing and renaming these fields to the single "*category*" (as per the new TKG data model), we will substitute the Biolink Model concept type for each Semantic Group, as per the following mapping.  The current RKB lacks the original fine grained UMLS semantic types. Were they present, then they could perhaps be captured by the proposed secondary "TYPE" edge to Concept Type annotation.

## UMLS to Biolink Concept Type Mapping

The original RKB used the simple labels from the [UMLS MetaMap Semantic Groups](https://metamap.nlm.nih.gov/Docs/SemGroups_2013.txt). A direct string replacement (using Cypher) is applied to convert these to the Biolink Model concept types.  The mapping applied is as follows:

|Code    |Description                |Biolink Term              |
|:------:|:--------------------------|:-------------------------|
|OBJC    |Objects                    |Named Thing               |
|ACTI    |Activities & Behaviors     |Activity and Behaviour    |
|ANAT    |Anatomy                    |Anatomical Entity         |
|CHEM    |Chemicals & Drugs          |Chemical Substance        |
|CONC    |Concepts & Ideas           |Information Content Entity|
|DEVI    |Devices                    |Device                    |
|DISO    |Disorders                  |Disease                   |
|GENE    |Genes & Molecular Sequences|Genomic Entity            |
|GEOG    |Geographic Areas           |Geographic Location       |
|LIVB    |Living Beings              |Organismal Entity         |
|OCCU(*) |Occupations                |Named Thing               |
|ORGA    |Organizations              |Administrative Entity     |
|PHEN    |Phenomena                  |Phenomenon                |
|PHYS    |Physiology                 |Physiology                |
|PROC    |Procedure                  |Procedure |

(*) not directly tracked in Biolink - concepts & related statements may be removed?

## Predicates

UMLS predicates will be rewritten to corresponding Translator Biolink Model predicates. Some predicates (and their corresponding statements) will be dropped for now.
