# Artifacts Summary - v0.1.0

* [**Table of Contents**](toc.md)
* **Artifacts Summary**

## Artifacts Summary

This page provides a list of the FHIR artifacts defined as part of this implementation guide.

### Knowledge Artifacts: Measure 

These define measures as part of content in this implementation guide.

| | |
| :--- | :--- |
| [HIV.IND.18 People living with HIV who know their HIV status (first 95)](Measure-HIVIND18.md) | Number and % of people living with HIV who know their HIV status |
| [HIV.IND.27 People living with HIV on ART](Measure-HIVIND27.md) | Number and % of people on ART among all people living with HIV at the end of the reporting period |
| [HIV.IND.28 Total attrition from ART](Measure-HIVIND28.md) | Number and % of people living with HIV on ART at the end of the last reporting period and those newly initiating ART during the current reporting period who were not on ART at the end of the current reporting period |
| [HIV.IND.29 People living with HIV on ART who have suppressed viral load](Measure-HIVIND29.md) | % of people living with HIV on ART (for at least six months) who have virological suppression |
| [HIV.IND.30 New ART patients](Measure-HIVIND30.md) | Number of people living with HIV who initiated ART |

### Knowledge Artifacts: Libraries 

These define logic, asset collections and other libraries as part of content in this implementation guide.

| | |
| :--- | :--- |
| [FHIRCommon](Library-FHIRCommon.md) |  |
| [FHIRHelpers](Library-FHIRHelpers.md) |  |
| [HIV.IND.18 Logic](Library-HIVIND18Logic.md) | Number and % of people living with HIV who know their HIV status |
| [HIV.IND.27 Logic](Library-HIVIND27Logic.md) | Number and % of people on ART among all people living with HIV at the end of the reporting period |
| [HIV.IND.28 Logic](Library-HIVIND28Logic.md) | Number and % of people living with HIV on ART at the end of the last reporting period and those newly initiating ART during the current reporting period who were not on ART at the end of the current reporting period |
| [HIV.IND.29 Logic](Library-HIVIND29Logic.md) | % of people living with HIV on ART (for at least six months) who have virological suppression |
| [HIV.IND.30 Logic](Library-HIVIND30Logic.md) | Number of people living with HIV who initiated ART |
| [HIVCommon](Library-HIVCommon.md) |  |
| [HIVConcepts](Library-HIVConcepts.md) | Description not yet available for HIVConcepts. |
| [HIVConceptsCustom](Library-HIVConceptsCustom.md) | Description not yet available for HIVConceptsCustom. |
| [HIVConfig](Library-HIVConfig.md) | Description not yet available for HIVConfig. |
| [HIVElements](Library-HIVElements.md) | Description not yet available for HIVElements. |
| [HIVIndicatorElements](Library-HIVIndicatorElements.md) | Description not yet available for HIVIndicatorElements. |
| [WHOCommon](Library-WHOCommon.md) | Description not yet available for WHOCommon. |
| [WHOConcepts](Library-WHOConcepts.md) | Description not yet available for WHOConcepts. |
| [WHOElements](Library-WHOElements.md) | Description not yet available for WHOElements. |
| [WHOEncounterElements](Library-WHOEncounterElements.md) | Description not yet available for WHOEncounterElements. |

### Structures: Resource Profiles 

These define constraints on FHIR resources for systems conforming to this implementation guide.

| | |
| :--- | :--- |
| [ConditionProfile](StructureDefinition-ConditionProfile.md) | A clinical condition, problem, diagnosis, or other event, situation, issue, or clinical concept that has risen to a level of concern. |
| [DiagnosticReportProfile](StructureDefinition-DiagnosticReportProfile.md) | DiagnosticReport |
| [EncounterProfile](StructureDefinition-EncounterProfile.md) | An interaction between a patient and healthcare provider(s) for the purpose of providing healthcare service(s) or assessing the health status of a patient. |
| [MedicationProfile](StructureDefinition-MedicationProfile.md) | This resource is primarily used for the identification and definition of a medication for the purposes of prescribing, dispensing, and administering a medication as well as for making statements about medication use. |
| [ObservationProfile](StructureDefinition-ObservationProfile.md) | ObservationProfile |
| [PatientProfile](StructureDefinition-PatientProfile.md) | An example profile of the Patient resource. |

### Terminology: Value Sets 

These define sets of codes used by systems conforming to this implementation guide.

| | |
| :--- | :--- |
| [AdverseEvent Type](ValueSet-adverse-event-type.md) | This value set includes codes that describe the adverse event or incident that occurred or was averted. |
| [EnrollmentMethodsforHIVProgram](ValueSet-EnrollmentMethodsforHIVProgram.md) |  |
| [Entry Point](ValueSet-entry.point.md) | 0.1.0 |
| [Entry point for community-level testing](ValueSet-HIV.D.DE5.md) | 0.1.1 |
| [Entry point for facility-level testing](ValueSet-HIV.D.DE6.md) | 0.1.0 |
| [HIV Testing Services Setting](ValueSet-HTS.setting.md) | 0.1.1 |
| [History of antiretroviral therapy (situation)](ValueSet-OnARV.md) | 0.1.1 |
| [New Enrollment](ValueSet-HIV.B.DE3.md) | 0.1.0 |
| [Pregnancy Status Value Set](ValueSet-pregnancy-status-value-set.md) | The set of codes that describe one's state of pregnancy. |
| [Test result](ValueSet-HIV.D.DE7.md) | 0.1.0 |
| [Test results received](ValueSet-HIV.D.DE8.md) | 0.1.0 |
| [Transfer in](ValueSet-transfer.in.md) | 0.1.1 |

### Terminology: Code Systems 

These define new code systems used by systems conforming to this implementation guide.

| | |
| :--- | :--- |
| [CIEL](CodeSystem-CIEL.md) | 0.1.1 |
| [HIV Indicators](CodeSystem-tx-curr.md) | 0.1.1 |

### Example: Example Instances 

These are example instances that show what data produced and consumed by systems conforming with this implementation guide might look like.

| | |
| :--- | :--- |
| [HIVObservationHIVCondition](StructureMap-HIVObservationHIVCondition.md) | Kenya SMART Guidelines for HIV |
| [PatientProfileExample](Patient-PatientProfileExample.md) | An example of a patient with a license to krill. |

### Other 

These are resources that are used within this implementation guide that do not fit into one of the other categories.

| |
| :--- |
| [cqf-tooling](Device-cqf-tooling.md) |

