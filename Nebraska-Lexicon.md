Nebraska Lexicon is oncology-focused [SNOMED CT edition](https://confluence.ihtsdotools.org/display/DOCGLOSS/SNOMED+CT+edition). It is undergoing the process of inclusion in OMOP CDM Standardized vocabularies for the purpose of having mapping context for Oncology-specific clinical terms (such as [CAP](CAP) protocols).

Nebraska Lexicon contains both new concepts that are absent from SNOMED CT International Edition and extended logical definition for already existing concepts through application of detailed attributes.

During implementation of the Nebraska Lexicon, 2 possible pathways were considered:

## Implementation Pathway 1 (implemented)

All Nebraska Lexicon concepts are added to Standardized vocabularies, regardless of if they have active SNOMED counterparts or not. Concepts that share codes with SNOMED concepts are made non-standard and are mapped to their SNOMED counterparts. Concepts that are specific to Nebraska Lexicon are kept standard.

All Nebraska Lexicon concepts have attribute definition assigned to them in concept_relationship table regardless of if they have SNOMED counterparts. Nebraska Lexicon concepts have equivalence relations to concepts originating from CAP protocols, which may or may note coincide with mapping relations.

### Pros:
* Attribute definitions are preserved both for Nebraska Lexicon and SNOMED concepts, even when it differs
* Nebraska and SNOMED concepts are clearly distinct, avoiding most version conflicts
* Version mismatch does not cause user-space problems
* Possibility to maintain Nebraska Lexicon separately from SNOMED updates
### Cons:
* Full duplication of most SNOMED codes
* Standard concepts are split between different Vocabularies in OMOP CDM.

## Implementation Pathway 2
SNOMED Vocabulary in OMOP CDM is already formed from SNOMED International, US and UK editions. It is possible to use Nebraska Lexicon release files to implement them as yet another source for SNOMED vocabulary.

### Pros:
* Effortless and seamless implementation
* Absence of codes duplication
* Support of SNOMED vocabulary is already streamlined process
### Cons:
* Version mismatch between main SNOMED sources and Nebraska Lexicon concepts may lead to duplication of standard concepts
* Attributive definitions are different in Nebraska Lexicon and SNOMED, both in content and rules
* Unstable release cycle of Nebraksa Lexicon may delay regular SNOMED updates

## Reasons Pathway 1 was chosen
Most important reason we did stick to Pathway 1 was to preserve extended attribute definitions of Nebraska Lexicon for concepts in Observable Entity subhierarchy. Also since newer versions of Nebraska Lexicon are 
