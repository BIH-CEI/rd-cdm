# Data Model Reference

Generated from `schema/rd_cdm.yaml` (RD-CDM 2.2.0) with LinkML `gen-doc`.
Do not edit these files by hand — run `rd-cdm-docs` after changing the schema.

This documents the *container*: the classes an RD-CDM document is built from.
For the data elements and value sets themselves, see the
[Element Reference](../reference/index.md).

# ontology-based rare disease common data model (RD-CDM) harmonising international registries, FHIR, and Phenopackets



URI: https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml

Name: rd-cdm



## Classes

| Class | Description |
| --- | --- |
| [CodeSystem](classes/CodeSystem.md) | Metadata for an ontology or code system |
| [Coding](classes/Coding.md) | A code + code system reference |
| [DataElement](classes/DataElement.md) | A single data field in the RD-CDM |
| [RdCdm](classes/RdCdm.md) | Root class for the Rare Disease Common Data Model (RD-CDM) |
| [ValueSet](classes/ValueSet.md) | A set of permitted codes for a data element |



## Slots

| Slot | Description |
| --- | --- |
| [code](slots/code.md) | The code within the system |
| [code_systems](slots/code_systems.md) |  |
| [codes](slots/codes.md) | List of allowed codes |
| [data_elements](slots/data_elements.md) |  |
| [dataSpecification](slots/dataSpecification.md) | Reference or link to specification |
| [dataType](slots/dataType.md) | Data type (e |
| [description](slots/description.md) | Full textual description of the element |
| [displayLabel](slots/displayLabel.md) | An optional presentation label for user interfaces and data capture forms, us... |
| [elementCode](slots/elementCode.md) | Primary code describing the element |
| [elementCodeSystem](slots/elementCodeSystem.md) | Identifier of the code system (matches one of the `CodeSystem |
| [elementName](slots/elementName.md) | Human-readable name of the element |
| [fhirExpression_v4_0_1](slots/fhirExpression_v4_0_1.md) | FHIRPath expression for FHIR mapping |
| [homepage](slots/homepage.md) | A URL for human browsing or documentation |
| [id](slots/id.md) | The CURIE prefix used for terms in this code system (e |
| [label](slots/label.md) | The preferred label of the code in its source terminology |
| [namespace_iri](slots/namespace_iri.md) | The base namespace IRI for this ontology, used by OAKlib to expand CURIEs and... |
| [ordinal](slots/ordinal.md) | Position within the form or section |
| [phenopacketSchemaElement_v2_0](slots/phenopacketSchemaElement_v2_0.md) | Phenopacket schema path |
| [rd_cdm_date](slots/rd_cdm_date.md) | Date of the RD-CDM release |
| [rd_cdm_version](slots/rd_cdm_version.md) | Version of the RD-CDM schema |
| [recommendedDataSpec_fhir](slots/recommendedDataSpec_fhir.md) | Recommendations for FHIR profiling |
| [recommendedDataSpec_phenopackets](slots/recommendedDataSpec_phenopackets.md) | Recommended Phenopacket datatype or format |
| [replacedBy](slots/replacedBy.md) | The CURIE of the active code that a value recorded under an inactive one migr... |
| [section](slots/section.md) | Logical grouping or heading |
| [status](slots/status.md) | Lifecycle of this code against the model's terminology authority |
| [statusNote](slots/statusNote.md) | Why a code carries a non-default status, and what a consumer should do about ... |
| [system](slots/system.md) | CURIE for the code system |
| [title](slots/title.md) | A human-readable title for this code system |
| [value_sets](slots/value_sets.md) |  |
| [valueSet](slots/valueSet.md) | The `label` of the ValueSet constraining this element - not its `id` |
| [version](slots/version.md) | The release version or publication date of the ontology |


## Enumerations

| Enumeration | Description |
| --- | --- |
| [CodeStatus](enums/CodeStatus.md) | Whether a code still resolves against BioPortal, the single terminology autho... |


## Types

| Type | Description |
| --- | --- |


## Subsets

| Subset | Description |
| --- | --- |
