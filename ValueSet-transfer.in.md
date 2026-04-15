# Transfer in - v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Transfer in**

## ValueSet: Transfer in 

| | |
| :--- | :--- |
| *Official URL*:https://nawitech.github.io/hiv-fhir-ig/ValueSet/transfer.in | *Version*:0.1.0 |
| Active as of 2026-04-15 | *Computable Name*:Transfer in |
| *Other Identifiers:*Accession ID: /orgs/Kenya_SMART_Guidelines/ValueSet/transfer.in/ | |

 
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
  "id" : "transfer.in",
  "meta" : {
    "lastUpdated" : "2024-07-02T09:14:51.685596Z"
  },
  "url" : "https://nawitech.github.io/hiv-fhir-ig/ValueSet/transfer.in",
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
    "value" : "/orgs/Kenya_SMART_Guidelines/ValueSet/transfer.in/"
  }],
  "version" : "0.1.0",
  "name" : "Transfer in",
  "title" : "Transfer in",
  "status" : "active",
  "date" : "2026-04-15T16:36:49+03:00",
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
      "system" : "https://app.staging.openconceptlab.org/transfer.in",
      "concept" : [{
        "code" : "1065"
      },
      {
        "code" : "1066"
      },
      {
        "code" : "9860127"
      },
      {
        "code" : "9860129"
      }]
    }]
  }
}

```
