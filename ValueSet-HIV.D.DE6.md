# Entry point for facility-level testing - v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Entry point for facility-level testing**

## ValueSet: Entry point for facility-level testing 

| | |
| :--- | :--- |
| *Official URL*:https://nawitech.github.io/hiv-fhir-ig/ValueSet/HIV.D.DE6 | *Version*:0.1.0 |
| Active as of 2026-04-15 | *Computable Name*:Entry point for facility-level testing |

 
0.1.0 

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
  "id" : "HIV.D.DE6",
  "meta" : {
    "lastUpdated" : "2024-06-18T13:53:01.296973Z"
  },
  "url" : "https://nawitech.github.io/hiv-fhir-ig/ValueSet/HIV.D.DE6",
  "identifier" : [{
    "type" : {
      "coding" : [{
        "system" : "http://hl7.org/fhir/v2/0203",
        "code" : "ACSN",
        "display" : "Accession ID"
      }],
      "text" : "Accession ID"
    },
    "system" : "https://api.staging.openconceptlab.org"
  }],
  "version" : "0.1.0",
  "name" : "Entry point for facility-level testing",
  "title" : "Entry point for facility-level testing",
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
  "description" : "0.1.0",
  "compose" : {
    "include" : [{
      "system" : "https://fhir.staging.openconceptlab.org/orgs/Kenya_SMART_Guidelines/ValueSet/HIV.D.DE6/",
      "concept" : [{
        "code" : "emergency"
      },
      {
        "code" : "pmtct-anc1-only"
      },
      {
        "code" : "post-anc1-pregnancy"
      },
      {
        "code" : "tb"
      },
      {
        "code" : "pediatric-less-than-five-clinic"
      },
      {
        "code" : "pmtct-anc1-breastfeeding"
      },
      {
        "code" : "vct"
      },
      {
        "code" : "vmmc"
      },
      {
        "code" : "Index"
      },
      {
        "code" : "malnutrition"
      },
      {
        "code" : "inpatient"
      },
      {
        "code" : "sns"
      },
      {
        "code" : "sti"
      },
      {
        "code" : "other-pitc"
      }]
    }]
  }
}

```
