---
search:
  boost: 2.0
---


# Enum: AffectedStatusValueSet 




_Permitted codes for Affected Status Value Set v2.2.0 (value set GA4GH:pedigree.person.affected_status)._



<div data-search-exclude markdown="1">

URI: [rdcdm:AffectedStatusValueSet](https://github.com/BIH-CEI/rd-cdm/AffectedStatusValueSet)

## Permissible Values
| Value | Meaning | Description |
| --- | --- | --- |
| GA4GH:MISSING | GA4GH:MISSING | It is not known whether the family member is affected |
| GA4GH:UNAFFECTED | GA4GH:UNAFFECTED | The family member is not affected |
| GA4GH:AFFECTED | GA4GH:AFFECTED | The family member is affected |




## Slots

| Name | Description |
| ---  | --- |
| [6.4.16_Family_Member_Affected_Status](6.4.16_Family_Member_Affected_Status.md) | Whether the family member is affected by the rare disease of the individual, ... |










## Identifier and Mapping Information





### Schema Source


* from schema: https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm_profile.yaml






## LinkML Source

<details>
```yaml
name: AffectedStatusValueSet
description: Permitted codes for Affected Status Value Set v2.2.0 (value set GA4GH:pedigree.person.affected_status).
from_schema: https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm_profile.yaml
rank: 1000
permissible_values:
  GA4GH:MISSING:
    text: GA4GH:MISSING
    description: It is not known whether the family member is affected
    meaning: GA4GH:MISSING
  GA4GH:UNAFFECTED:
    text: GA4GH:UNAFFECTED
    description: The family member is not affected
    meaning: GA4GH:UNAFFECTED
  GA4GH:AFFECTED:
    text: GA4GH:AFFECTED
    description: The family member is affected
    meaning: GA4GH:AFFECTED

```
</details>

</div>