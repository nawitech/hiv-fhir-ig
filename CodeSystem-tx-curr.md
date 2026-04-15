# HIV Indicators - v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **HIV Indicators**

## CodeSystem: HIV Indicators 

| | |
| :--- | :--- |
| *Official URL*:https://app.staging.openconceptlab.org/#/orgs/Kenya_SMART_Guidelines/sources/tx_curr | *Version*:0.1.0 |
| Active as of 2026-04-15 | *Computable Name*:HIV-Indicators |
| *Other Identifiers:*Accession ID: /orgs/Kenya_SMART_Guidelines/CodeSystem/tx_curr/ | |

 
0.1.1 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "tx-curr",
  "meta" : {
    "lastUpdated" : "2024-07-16T12:55:55.565774Z"
  },
  "language" : "en",
  "url" : "https://app.staging.openconceptlab.org/#/orgs/Kenya_SMART_Guidelines/sources/tx_curr",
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
    "value" : "/orgs/Kenya_SMART_Guidelines/CodeSystem/tx_curr/"
  }],
  "version" : "0.1.0",
  "name" : "HIV-Indicators",
  "title" : "HIV Indicators",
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
  "content" : "complete",
  "count" : 37,
  "property" : [{
    "code" : "conceptclass",
    "uri" : "https://api.staging.openconceptlab.org/orgs/OCL/sources/Classes/concepts",
    "description" : "Standard list of concept classes.",
    "type" : "string"
  },
  {
    "code" : "datatype",
    "uri" : "https://api.staging.openconceptlab.org/orgs/OCL/sources/Datatypes/concepts",
    "description" : "Standard list of concept datatypes.",
    "type" : "string"
  },
  {
    "code" : "inactive",
    "uri" : "http://hl7.org/fhir/concept-properties",
    "description" : "True if the concept is not considered active.",
    "type" : "Coding"
  }],
  "concept" : [{
    "code" : "discontinuation_date",
    "display" : "Discontinuation date",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Discontinuation date"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "Date"
    },
    {
      "code" : "inactive",
      "valueBoolean" : true
    }]
  },
  {
    "code" : "9860125",
    "display" : "New client",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "New client"
    },
    {
      "language" : "en",
      "value" : "New patient"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Question"
    },
    {
      "code" : "datatype",
      "valueString" : "Coded"
    },
    {
      "code" : "inactive",
      "valueBoolean" : true
    }]
  },
  {
    "code" : "9860119",
    "display" : "Transfer in date",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Transfer in date"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Question"
    },
    {
      "code" : "datatype",
      "valueString" : "Date"
    },
    {
      "code" : "inactive",
      "valueBoolean" : true
    }]
  },
  {
    "code" : "9860123",
    "display" : "Yes",
    "definition" : "Generic answer to a question.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Yes"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Oui"
    },
    {
      "language" : "rw",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Yego"
    },
    {
      "language" : "ti",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "እወ"
    },
    {
      "language" : "es",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Sí"
    },
    {
      "language" : "ru",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Да"
    },
    {
      "language" : "en",
      "value" : "True"
    },
    {
      "language" : "fr",
      "value" : "Vrai"
    },
    {
      "language" : "es",
      "value" : "Verdadero"
    },
    {
      "language" : "it",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Sì"
    },
    {
      "language" : "it",
      "value" : "Vero"
    },
    {
      "language" : "pt",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Sim"
    },
    {
      "language" : "pt",
      "value" : "Verdadeiro"
    },
    {
      "language" : "bn",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "হ্যাঁ"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Wi"
    },
    {
      "language" : "ht",
      "value" : "Vre"
    },
    {
      "language" : "ur",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "ہاں"
    },
    {
      "language" : "km",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "បាទ"
    },
    {
      "language" : "km",
      "value" : "ចាស"
    },
    {
      "language" : "ne",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "हुन्छ"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    },
    {
      "code" : "inactive",
      "valueBoolean" : true
    }]
  },
  {
    "code" : "9860121",
    "display" : "No",
    "definition" : "Generic answer to a question.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "No"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Non"
    },
    {
      "language" : "rw",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Muzima"
    },
    {
      "language" : "ti",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "ኣይትጥቀምን"
    },
    {
      "language" : "es",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "No"
    },
    {
      "language" : "ru",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Нет"
    },
    {
      "language" : "en",
      "value" : "False"
    },
    {
      "language" : "fr",
      "value" : "Faux"
    },
    {
      "language" : "es",
      "value" : "Falso"
    },
    {
      "language" : "it",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "No"
    },
    {
      "language" : "it",
      "value" : "Falso"
    },
    {
      "language" : "pt",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Não"
    },
    {
      "language" : "pt",
      "value" : "Falso"
    },
    {
      "language" : "bn",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "না"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Non"
    },
    {
      "language" : "ht",
      "value" : "Fo"
    },
    {
      "language" : "ur",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "نہیں"
    },
    {
      "language" : "km",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "ទេ"
    },
    {
      "language" : "ne",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "हुँदैन"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    },
    {
      "code" : "inactive",
      "valueBoolean" : true
    }]
  },
  {
    "code" : "patient_age_group",
    "display" : "Patient Age group",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Patient Age group"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "Coded"
    }]
  },
  {
    "code" : "new_enrollment",
    "display" : "New Enrollment",
    "definition" : "Indication of whether the patient is newly initiating ART during the reporting period.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "New Enrollment"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "Boolean"
    }]
  },
  {
    "code" : "current_on_art",
    "display" : "Current on ART (TX_CURR)",
    "definition" : "Identifies patients currently receiving ongoing ART treatment.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Current on ART (TX_CURR)"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "Boolean"
    }]
  },
  {
    "code" : "date_of_art_initiation",
    "display" : "Date of ART Initiation",
    "definition" : "Date the patient started ART",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Date of ART Initiation"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "Date"
    }]
  },
  {
    "code" : "previous_art_experience",
    "display" : "Previous ART experience",
    "definition" : "Capture if the patient has ever been on ART before.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Previous ART experience"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "Text"
    }]
  },
  {
    "code" : "reason-for-treatment-interruption",
    "display" : "Reason for treatment interruption",
    "definition" : "Could be collected for patients restarting treatment.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Reason for treatment interruption"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "Coded"
    }]
  },
  {
    "code" : "HIV.C.DE2",
    "display" : "TX_CURR at Beginning of Period",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "TX_CURR at Beginning of Period"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "Numeric"
    }]
  },
  {
    "code" : "HIV.C.DE3",
    "display" : "Date of Last Expected Contact",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Date of Last Expected Contact"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "Date"
    }]
  },
  {
    "code" : "HIV.C.DE4",
    "display" : "Date Last Seen",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Date Last Seen"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "Date"
    }]
  },
  {
    "code" : "HIV.C.DE6",
    "display" : "Duration of Treatment Interruption",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Duration of Treatment Interruption"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "Date"
    }]
  },
  {
    "code" : "HIV.C.DE7",
    "display" : "Date LTF Identified",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Date LTF Identified"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "Date"
    }]
  },
  {
    "code" : "HIV.D.DE3",
    "display" : "HIV testing services visit",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "HIV testing services visit"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "HIV.D.DE4",
    "display" : "HTS Setting",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "HTS Setting"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "Text"
    }]
  },
  {
    "code" : "HIV.D.DE5",
    "display" : "Entry point for community-level testing",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Entry point for community-level testing"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "Coded"
    }]
  },
  {
    "code" : "community-based",
    "display" : "Community Based",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Community Based"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "other-community-based-testing",
    "display" : "Other community-based testing",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Other community-based testing"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "HIV.D.DE6",
    "display" : "Entry point for facility-level testing",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Entry point for facility-level testing"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "Coded"
    }]
  },
  {
    "code" : "Index",
    "display" : "Index",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Index"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "emergency",
    "display" : "Emergency",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Emergency"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "inpatient",
    "display" : "Inpatient",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Inpatient"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "malnutrition",
    "display" : "Malnutrition",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Malnutrition"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "pediatric-less-than-five-clinic",
    "display" : "Pediatric <5 Clinic",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Pediatric <5 Clinic"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "pmtct-anc1-only",
    "display" : "PMTCT [ANC1-Only]",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "PMTCT [ANC1-Only]"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "post-anc1-pregnancy",
    "display" : "PMTCT [Post ANC1: Pregnancy/L&D]",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "PMTCT [Post ANC1: Pregnancy/L&D]"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "pmtct-anc1-breastfeeding",
    "display" : "PMTCT [Post ANC1: Breastfeeding]",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "PMTCT [Post ANC1: Breastfeeding]"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "sns",
    "display" : "SNS",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "SNS"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "sti",
    "display" : "STI",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "STI"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "tb",
    "display" : "TB",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "TB"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "vct",
    "display" : "VCT",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "VCT"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "vmmc",
    "display" : "VMMC",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "VMMC"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "other-pitc",
    "display" : "Other PITC",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "Fully-Specified"
      },
      "value" : "Other PITC"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "None"
    }]
  },
  {
    "code" : "9921305",
    "display" : "index",
    "definition" : "Refers to a document providing an index for the current document.",
    "designation" : [{
      "language" : "en",
      "value" : "index"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  }]
}

```
