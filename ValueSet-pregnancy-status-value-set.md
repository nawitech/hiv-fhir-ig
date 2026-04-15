# Pregnancy Status Value Set - v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Pregnancy Status Value Set**

## ValueSet: Pregnancy Status Value Set 

| | |
| :--- | :--- |
| *Official URL*:http://hl7.org/fhir/us/covid19library/ValueSet/pregnancy-status-value-set | *Version*:0.1.0 |
| Active as of 2021-12-08 | *Computable Name*:PregnancyStatusVS |
| **Copyright/Legal**: This value set includes content from SNOMED CT, which is copyright © 2002+ International Health Terminology Standards Development Organisation (IHTSDO), and distributed by agreement between IHTSDO and HL7. Implementer use of SNOMED CT is not covered by this agreement | |

 
The set of codes that describe one's state of pregnancy. 

 **References** 

This value set is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)

### Logical Definition (CLD)

 

### Expansion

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
  "id" : "pregnancy-status-value-set",
  "url" : "http://hl7.org/fhir/us/covid19library/ValueSet/pregnancy-status-value-set",
  "version" : "0.1.0",
  "name" : "PregnancyStatusVS",
  "title" : "Pregnancy Status Value Set",
  "status" : "active",
  "date" : "2021-12-08T02:47:19+00:00",
  "publisher" : "intellisoftkenya",
  "contact" : [{
    "name" : "intellisoftkenya",
    "telecom" : [{
      "system" : "url",
      "value" : "https://www.intellisoftkenya.com/"
    }]
  }],
  "description" : "The set of codes that describe one's state of pregnancy.",
  "copyright" : "This value set includes content from SNOMED CT, which is copyright © 2002+ International Health Terminology Standards Development Organisation (IHTSDO), and distributed by agreement between IHTSDO and HL7. Implementer use of SNOMED CT is not covered by this agreement",
  "compose" : {
    "include" : [{
      "system" : "http://snomed.info/sct",
      "concept" : [{
        "code" : "77386006",
        "display" : "Patient currently pregnant (finding)"
      },
      {
        "code" : "60001007",
        "display" : "Not pregnant (finding)"
      }]
    }]
  }
}

```
