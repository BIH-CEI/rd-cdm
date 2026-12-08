---
search:
  boost: 10.0
---

# Class: ValueSet 


_A set of permitted codes for a data element_



<div data-search-exclude markdown="1">



URI: [https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml/class/ValueSet](https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml/class/ValueSet)





```mermaid
 classDiagram
    class ValueSet
    click ValueSet href "../../classes/ValueSet/"
      ValueSet : codes
        
          
    
        
        
        ValueSet --> "*" Coding : codes
        click Coding href "../../classes/Coding/"
    

        
      ValueSet : id
        
          
    
        
        
        ValueSet --> "1" Curie : id
        click Curie href "../http://www.w3.org/2001/XMLSchema#string/"
    

        
      ValueSet : label
        
          
    
        
        
        ValueSet --> "1" String : label
        click String href "../http://www.w3.org/2001/XMLSchema#string/"
    

        
      
```




<!-- no inheritance hierarchy -->

## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [id](../slots/id.md) | 1 <br/> [xsd:string](http://www.w3.org/2001/XMLSchema#string) | Unique identifier for the value set | direct |
| [label](../slots/label.md) | 1 <br/> [xsd:string](http://www.w3.org/2001/XMLSchema#string) | Human-readable name | direct |
| [codes](../slots/codes.md) | * <br/> [Coding](../classes/Coding.md) | List of allowed codes | direct |





## Usages

| used by | used in | type | used |
| ---  | --- | --- | --- |
| [RdCdm](../classes/RdCdm.md) | [value_sets](../slots/value_sets.md) | range | [ValueSet](../classes/ValueSet.md) |












## Identifier and Mapping Information





### Schema Source


* from schema: https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml/ValueSet |
| native | https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml/ValueSet |






## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: ValueSet
description: A set of permitted codes for a data element
from_schema: https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml
attributes:
  id:
    name: id
    description: Unique identifier for the value set
    from_schema: https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml
    domain_of:
    - CodeSystem
    - ValueSet
    range: curie
    required: true
  label:
    name: label
    description: Human-readable name
    from_schema: https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml
    domain_of:
    - Coding
    - ValueSet
    range: string
    required: true
  codes:
    name: codes
    description: List of allowed codes
    from_schema: https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml
    rank: 1000
    domain_of:
    - ValueSet
    range: Coding
    multivalued: true

```
</details>

### Induced

<details>
```yaml
name: ValueSet
description: A set of permitted codes for a data element
from_schema: https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml
attributes:
  id:
    name: id
    description: Unique identifier for the value set
    from_schema: https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml
    owner: ValueSet
    domain_of:
    - CodeSystem
    - ValueSet
    range: curie
    required: true
  label:
    name: label
    description: Human-readable name
    from_schema: https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml
    owner: ValueSet
    domain_of:
    - Coding
    - ValueSet
    range: string
    required: true
  codes:
    name: codes
    description: List of allowed codes
    from_schema: https://github.com/BIH-CEI/rd-cdm/linkml/rd_cdm.schema.yaml
    rank: 1000
    owner: ValueSet
    domain_of:
    - ValueSet
    range: Coding
    multivalued: true

```
</details></div>