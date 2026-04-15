# EnrollmentMethodsforHIVProgram - v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **EnrollmentMethodsforHIVProgram**

## ValueSet: EnrollmentMethodsforHIVProgram 

| | |
| :--- | :--- |
| *Official URL*:https://path-global-health.github.io/MERindicators/ValueSet/EnrollmentMethodsforHIVProgram | *Version*:0.1.0 |
| Draft as of 2023-09-01 | *Computable Name*:EnrollmentMethodsforHIVProgram |
| *Other Identifiers:*Accession ID: /orgs/Kenya_SMART_Guidelines/ValueSet/EnrollmentMethodsforHIVProgram/ | |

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
  "id" : "EnrollmentMethodsforHIVProgram",
  "meta" : {
    "lastUpdated" : "2023-09-01T14:06:03.742108Z"
  },
  "url" : "https://path-global-health.github.io/MERindicators/ValueSet/EnrollmentMethodsforHIVProgram",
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
    "value" : "/orgs/Kenya_SMART_Guidelines/ValueSet/EnrollmentMethodsforHIVProgram/"
  }],
  "version" : "0.1.0",
  "name" : "EnrollmentMethodsforHIVProgram",
  "title" : "EnrollmentMethodsforHIVProgram",
  "status" : "draft",
  "date" : "2023-09-01T00:14:22Z",
  "publisher" : "intellisoftkenya",
  "contact" : [{
    "name" : "intellisoftkenya",
    "telecom" : [{
      "system" : "url",
      "value" : "https://www.intellisoftkenya.com/"
    }]
  }],
  "description" : "1",
  "compose" : {
    "include" : [{
      "system" : "https://path-global-health.github.io/MERindicators/CodeSystem/EnrollmentMethods"
    }]
  }
}

```
