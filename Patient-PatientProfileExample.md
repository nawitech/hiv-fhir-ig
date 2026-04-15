# PatientProfileExample - v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **PatientProfileExample**

## Example Patient: PatientProfileExample

Profile: [PatientProfile](StructureDefinition-PatientProfile.md)

James Pond (no stated gender), DoB Unknown

-------



## Resource Content

```json
{
  "resourceType" : "Patient",
  "id" : "PatientProfileExample",
  "meta" : {
    "profile" : ["https://nawitech.github.io/hiv-fhir-ig/StructureDefinition/PatientProfile"]
  },
  "name" : [{
    "family" : "Pond",
    "given" : ["James"]
  }]
}

```
