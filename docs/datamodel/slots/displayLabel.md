---
search:
  boost: 5.0
---

# Slot: displayLabel 


_An optional presentation label for user interfaces and data capture forms, used where the terminology's preferred label is unhelpful to a data entrant (for example `XX` for `Karyotype 46, XX`). Never validated against the terminology._

__



<div data-search-exclude markdown="1">



URI: [https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml/slot/displayLabel](https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml/slot/displayLabel)
<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Coding](../classes/Coding.md) | A code + code system reference |  no  |






## Properties

### Type and Range

| Property | Value |
| --- | --- |
| Range | [xsd:string](http://www.w3.org/2001/XMLSchema#string) |
| Domain Of | [Coding](../classes/Coding.md) |

### Cardinality and Requirements

| Property | Value |
| --- | --- |
### Slot Characteristics

| Property | Value |
| --- | --- |
| Owner | [Coding](../classes/Coding.md) |












## Identifier and Mapping Information





### Schema Source


* from schema: https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml/displayLabel |
| native | https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml/displayLabel |




## LinkML Source

<details>
```yaml
name: displayLabel
description: 'An optional presentation label for user interfaces and data capture
  forms, used where the terminology''s preferred label is unhelpful to a data entrant
  (for example `XX` for `Karyotype 46, XX`). Never validated against the terminology.

  '
from_schema: https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml
rank: 1000
owner: Coding
domain_of:
- Coding
range: string

```
</details></div>