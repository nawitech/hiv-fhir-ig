# History of antiretroviral therapy (situation) - v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **History of antiretroviral therapy (situation)**

## ValueSet: History of antiretroviral therapy (situation) (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://nawitech.github.io/hiv-fhir-ig/ValueSet/OnARV | *Version*:0.1.0 |
| Active as of 2023-09-01 | *Computable Name*:OnARV |
| *Other Identifiers:*Accession ID: /orgs/Kenya_SMART_Guidelines/ValueSet/OnARV/ | |

 
0.1.1 

 **References** 

This value set is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)

### Logical Definition (CLD)

 

### Expansion

No Expansion for this valueset (Unknown Code System)

-------

 Explanation of the columns that may appear on this page: 

| | |
| :--- | :--- |
| Level | A few code lists that FHIR defines are hierarchical - each code is assigned a level. In this scheme, some codes are under other codes, and imply that the code they are under also applies |
| System | The source of the definition of the code (when the value set draws in codes defined elsewhere) |
| Code | The code (used as the code in the resource instance) |
| Display | The display (used in the*display*element of a[Coding](http://hl7.org/fhir/R4/datatypes.html#Coding)). If there is no display, implementers should not simply display the code, but map the concept into their application |
| Definition | An explanation of the meaning of the concept |
| Comments | Additional notes about how to use the code |



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "OnARV",
  "meta" : {
    "lastUpdated" : "2024-07-02T08:44:37.713326Z"
  },
  "url" : "https://nawitech.github.io/hiv-fhir-ig/ValueSet/OnARV",
  "identifier" : [{
    "type" : {
      "coding" : [{
        "system" : "http://hl7.org/fhir/v2/0203",
        "code" : "ACSN",
        "display" : "Accession ID"
      }],
      "text" : "Accession ID"
    },
    "system" : "https://api.staging.openconceptlab.org",
    "value" : "/orgs/Kenya_SMART_Guidelines/ValueSet/OnARV/"
  }],
  "version" : "0.1.0",
  "name" : "OnARV",
  "title" : "History of antiretroviral therapy (situation)",
  "status" : "active",
  "experimental" : true,
  "date" : "2023-09-01T00:14:22Z",
  "publisher" : "intellisoftkenya",
  "contact" : [{
    "name" : "intellisoftkenya",
    "telecom" : [{
      "system" : "url",
      "value" : "https://www.intellisoftkenya.com/"
    }]
  }],
  "description" : "0.1.1",
  "compose" : {
    "include" : [{
      "system" : "http://snomed.info/sct",
      "concept" : [{
        "code" : "432101000124108",
        "display" : "History of antiretroviral therapy (situation)"
      }]
    },
    {
      "system" : "https://path-global-health.github.io/MERindicators/CodeSystem/OpenHIE",
      "concept" : [{
        "code" : "432101000124108",
        "display" : "History of antiretroviral therapy (situation)"
      }]
    },
    {
      "system" : "https://cielterminology.org",
      "concept" : [{
        "code" : "160119",
        "display" : "CURRENTLY TAKING ARV"
      }]
    }]
  }
}

```
