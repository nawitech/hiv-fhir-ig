# CIEL - v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **CIEL**

## CodeSystem: CIEL (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://nawitech.github.io/hiv-fhir-ig/CodeSystem/CIEL | *Version*:0.1.0 |
| Active as of 2026-04-15 | *Computable Name*:CIEL |
| *Other Identifiers:*Accession ID: /orgs/Kenya_SMART_Guidelines/CodeSystem/CIEL/ | |

 
0.1.1 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "CIEL",
  "meta" : {
    "lastUpdated" : "2024-06-10T13:12:40.540000Z"
  },
  "language" : "en",
  "url" : "https://nawitech.github.io/hiv-fhir-ig/CodeSystem/CIEL",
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
    "value" : "/orgs/Kenya_SMART_Guidelines/CodeSystem/CIEL/"
  }],
  "version" : "0.1.0",
  "name" : "CIEL",
  "title" : "CIEL",
  "status" : "active",
  "experimental" : true,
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
  "caseSensitive" : false,
  "content" : "complete",
  "count" : 97,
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
    "code" : "1065",
    "display" : "YES",
    "designation" : [{
      "language" : "en",
      "value" : "YES"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "1066",
    "display" : "NO",
    "designation" : [{
      "language" : "en",
      "value" : "NO"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "1067",
    "display" : "Unknown",
    "designation" : [{
      "language" : "en",
      "value" : "Unknown"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "1434",
    "display" : "Currently pregnant",
    "designation" : [{
      "language" : "en",
      "value" : "Currently pregnant"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "138405",
    "display" : "Human immunodeficiency virus (HIV) disease",
    "designation" : [{
      "language" : "en",
      "value" : "Human immunodeficiency virus (HIV) disease"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "160119",
    "display" : "CURRENTLY TAKING ARV",
    "designation" : [{
      "language" : "en",
      "value" : "CURRENTLY TAKING ARV"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "116128",
    "display" : "Malaria",
    "designation" : [{
      "language" : "en",
      "value" : "Malaria"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "160540",
    "display" : "Method of enrollment",
    "designation" : [{
      "language" : "en",
      "value" : "Method of enrollment"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "160542",
    "display" : "Outpatient department",
    "designation" : [{
      "language" : "en",
      "value" : "Outpatient department"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "1193",
    "display" : "CURRENT DRUGS USED",
    "designation" : [{
      "language" : "en",
      "value" : "CURRENT DRUGS USED"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "5096",
    "display" : "RETURN VISIT DATE",
    "designation" : [{
      "language" : "en",
      "value" : "RETURN VISIT DATE"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "160104",
    "display" : "Efavirenz / Lamivudine / Stavudine",
    "designation" : [{
      "language" : "en",
      "value" : "Efavirenz / Lamivudine / Stavudine"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "160105",
    "display" : "Efavirenz / Stavudine / Zidovudine",
    "designation" : [{
      "language" : "en",
      "value" : "Efavirenz / Stavudine / Zidovudine"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "160124",
    "display" : "Efavirenz / Lamivudine / Zidovudine",
    "designation" : [{
      "language" : "en",
      "value" : "Efavirenz / Lamivudine / Zidovudine"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "161361",
    "display" : "efavirenz / lamivudine / tenofovir disoproxil",
    "designation" : [{
      "language" : "en",
      "value" : "efavirenz / lamivudine / tenofovir disoproxil"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "161363",
    "display" : "lamivudine / stavudine",
    "designation" : [{
      "language" : "en",
      "value" : "lamivudine / stavudine"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "161364",
    "display" : "Lamivudine / tenofovir disoproxil",
    "designation" : [{
      "language" : "en",
      "value" : "Lamivudine / tenofovir disoproxil"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "1652",
    "display" : "Lamivudine / nevirapine / zidovudine",
    "designation" : [{
      "language" : "en",
      "value" : "Lamivudine / nevirapine / zidovudine"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "5424",
    "display" : "Other antiretroviral drug",
    "designation" : [{
      "language" : "en",
      "value" : "Other antiretroviral drug"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "5811",
    "display" : "Unknown antiretroviral drug",
    "designation" : [{
      "language" : "en",
      "value" : "Unknown antiretroviral drug"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "630",
    "display" : "Lamivudine / zidovudine",
    "designation" : [{
      "language" : "en",
      "value" : "Lamivudine / zidovudine"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "103166",
    "display" : "Abacavir / lamivudine",
    "designation" : [{
      "language" : "en",
      "value" : "Abacavir / lamivudine"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "70056",
    "display" : "Abacavir",
    "designation" : [{
      "language" : "en",
      "value" : "Abacavir"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "71647",
    "display" : "Atazanavir",
    "designation" : [{
      "language" : "en",
      "value" : "Atazanavir"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "74807",
    "display" : "Didanosine",
    "designation" : [{
      "language" : "en",
      "value" : "Didanosine"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "75523",
    "display" : "Efavirenz",
    "designation" : [{
      "language" : "en",
      "value" : "Efavirenz"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "75628",
    "display" : "Efavirenz",
    "designation" : [{
      "language" : "en",
      "value" : "Efavirenz"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "77995",
    "display" : "Indinavir",
    "designation" : [{
      "language" : "en",
      "value" : "Indinavir"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "78643",
    "display" : "Lamivudine",
    "designation" : [{
      "language" : "en",
      "value" : "Lamivudine"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "79040",
    "display" : "Lopinavir",
    "designation" : [{
      "language" : "en",
      "value" : "Lopinavir"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "792",
    "display" : "Lamivudine / nevirapine / stavudine",
    "designation" : [{
      "language" : "en",
      "value" : "Lamivudine / nevirapine / stavudine"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "794",
    "display" : "Lopinavir / ritonavir",
    "designation" : [{
      "language" : "en",
      "value" : "Lopinavir / ritonavir"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "80487",
    "display" : "Nelfinavir",
    "designation" : [{
      "language" : "en",
      "value" : "Nelfinavir"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "80586",
    "display" : "Nevirapine",
    "designation" : [{
      "language" : "en",
      "value" : "Nevirapine"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "83412",
    "display" : "Ritonavir",
    "designation" : [{
      "language" : "en",
      "value" : "Ritonavir"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "84309",
    "display" : "Stavudine",
    "designation" : [{
      "language" : "en",
      "value" : "Stavudine"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "84795",
    "display" : "Tenofovir",
    "designation" : [{
      "language" : "en",
      "value" : "Tenofovir"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "86663",
    "display" : "Zidovudine",
    "designation" : [{
      "language" : "en",
      "value" : "Zidovudine"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "01234",
    "display" : "Tenofovir / Lamivudine / Dolutegravir",
    "designation" : [{
      "language" : "en",
      "value" : "Tenofovir / Lamivudine / Dolutegravir"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860127",
    "display" : "No",
    "definition" : "Generic answer to a question.",
    "designation" : [{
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
    }]
  },
  {
    "code" : "9860131",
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
    }]
  },
  {
    "code" : "9860133",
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
    }]
  },
  {
    "code" : "9860135",
    "display" : "Transit patient",
    "definition" : "A patient who is being seen outside of their regular care setting temporarily to receive medication refills, etc.",
    "designation" : [{
      "language" : "en",
      "value" : "Transient patient"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Transit patient"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860137",
    "display" : "re-enroll",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "re-enroll"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860143",
    "display" : "Treatment end date",
    "designation" : [{
      "language" : "en",
      "value" : "Date treatment stopped"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Treatment end date"
    },
    {
      "language" : "es",
      "value" : "Fecha en la que se suspendió el tratamiento"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Question"
    },
    {
      "code" : "datatype",
      "valueString" : "Date"
    }]
  },
  {
    "code" : "9860145",
    "display" : "Transferred out",
    "definition" : "Patient transferred out to other services",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Transferred out"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Transférer au"
    },
    {
      "language" : "fr",
      "value" : "Reféré vers"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Transfere deyò"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860147",
    "display" : "Died",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Died"
    },
    {
      "language" : "es",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Muerte"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Dècédé\t"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "mouri"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "State"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860151",
    "display" : "Treatment interrupted/stopped",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Treatment interrupted/stopped"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Finding"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860153",
    "display" : "ARV regimen/code for drugs collected",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "ARV regimen/code for drugs collected"
    },
    {
      "language" : "en",
      "value" : "ARV regimen/code for drugs dispensed"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Finding"
    },
    {
      "code" : "datatype",
      "valueString" : "Coded"
    }]
  },
  {
    "code" : "9860155",
    "display" : "Antiretroviral treatment start date",
    "definition" : "When were the antiretroviral drugs started for the patient?",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Antiretroviral treatment start date"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "SHORT"
      },
      "value" : "ARV start date"
    },
    {
      "language" : "en",
      "value" : "ART start date"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Date de début des antirétroviraux"
    },
    {
      "language" : "en",
      "value" : "Date antiretrovirals started"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Antiretwoviral tretman dat kòmansman"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Finding"
    },
    {
      "code" : "datatype",
      "valueString" : "Date"
    }]
  },
  {
    "code" : "9860157",
    "display" : "Toxicity, drug",
    "definition" : "Adverse reaction to a drug (oral, parenteral, topical).",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Toxicity, drug"
    },
    {
      "language" : "es",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "efecto adverso"
    },
    {
      "language" : "en",
      "value" : "Drug poisoning"
    },
    {
      "language" : "en",
      "value" : "Drug toxicity"
    },
    {
      "language" : "es",
      "value" : "toxicidad por droga"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Toxicité au médicaments"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Medikaman toksik"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Diagnosis"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860159",
    "display" : "Regimen failure",
    "definition" : "Failure of a therapy or treatment to achieve its end points.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Regimen failure"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Échec du traitement"
    },
    {
      "language" : "es",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Falla de tratamiento"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Echek rejim"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Finding"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860161",
    "display" : "Cannot afford treatment",
    "definition" : "Patient unable to pay for treatment.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Cannot afford treatment"
    },
    {
      "language" : "es",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "No puede costear el tratamiento"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Pouvez pas offrir un traitement"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Pa kapab peye tretman"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Finding"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860163",
    "display" : "Isoniazid / pyrazinamide / rifampin",
    "definition" : "Combination drug also known as Rifater.  Used in the early treatment of tuberculosis.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Isoniazid / pyrazinamide / rifampin"
    },
    {
      "language" : "en",
      "value" : "Rifater"
    },
    {
      "language" : "en",
      "value" : "Rifampicin isoniazid and pyrazinamide"
    },
    {
      "language" : "es",
      "value" : "Rifampicina+isoniazida+pirazinamida"
    },
    {
      "language" : "es",
      "value" : "Rifampicina, isoniazida y pirazinamida"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Drug"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860165",
    "display" : "Weight change",
    "definition" : "Alteration in a patient's weight.  Could represent either a weight gain or loss.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Weight change"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Finding"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860167",
    "display" : "Unknown",
    "definition" : "Generic answer to a question.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Unknown"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Ne sait pas"
    },
    {
      "language" : "fr",
      "value" : "Inconnu"
    },
    {
      "language" : "rw",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Ntabizi"
    },
    {
      "language" : "es",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Desconocido"
    },
    {
      "language" : "es",
      "value" : "Desconocida"
    },
    {
      "language" : "sw",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Haijulikani"
    },
    {
      "language" : "ru",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Не известно"
    },
    {
      "language" : "bn",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "জানিনা"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Enkoni"
    },
    {
      "language" : "ur",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "معلوم نہیں"
    },
    {
      "language" : "km",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "មិនដឹង"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860169",
    "display" : "Ethambutol and isoniazid",
    "definition" : "Combination drug used to treat tuberculosis, often used with other drugs.  It's also known as Ethizide.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Ethambutol and isoniazid"
    },
    {
      "language" : "en",
      "value" : "Ethizide"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "SHORT"
      },
      "value" : "Ethambutol / isoniazid"
    },
    {
      "language" : "es",
      "value" : "Clorhidrato de etambutol+isoniazida"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Drug"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860171",
    "display" : "Rifampicin isoniazid pyrazinamide and ethambutol",
    "definition" : "Fixed-dose combination drug used to treat tuberculosis.  Also known as Rifafour.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Rifampicin isoniazid pyrazinamide and ethambutol"
    },
    {
      "language" : "en",
      "value" : "Rifafour"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Drug"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860173",
    "display" : "Reason antiretrovirals stopped",
    "definition" : "Question on encounter form.  Part of the plan gathers a reason for stopping ARVs.  This concept captures that information.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Reason antiretrovirals stopped"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Antirétroviraux raison d'arrêt"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Rezon dwog antiretwoviral te sispann"
    },
    {
      "language" : "en",
      "value" : "Reason ARVs stopped"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Question"
    },
    {
      "code" : "datatype",
      "valueString" : "Coded"
    }]
  },
  {
    "code" : "9860175",
    "display" : "Tuberculosis treatment started",
    "definition" : "Part of the encounter form plan. Answers are drugs started at the end of the particular encounter.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Tuberculosis treatment started"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Question"
    },
    {
      "code" : "datatype",
      "valueString" : "Coded"
    }]
  },
  {
    "code" : "9860177",
    "display" : "Change formulation",
    "definition" : "Answer on encounter form.  Implies that a patient's current drugs will be changed to meet a new formulation.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Change formulation"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Changement de formulation"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc Order"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860179",
    "display" : "Completed total PMTCT",
    "definition" : "Answer to question.  Implies that a person completed a course of total prevention of mother to child transmission therapy.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Completed total PMTCT"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Traitement PTME complete"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Fini ak PTME"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Finding"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860181",
    "display" : "Rifampicin and isoniazid",
    "definition" : "Combination drug also known as Rifinah. Used in the early treatment of tuberculosis.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Rifampicin and isoniazid"
    },
    {
      "language" : "en",
      "value" : "Rifinah"
    },
    {
      "language" : "es",
      "value" : "Rifampicina+isoniazida"
    },
    {
      "language" : "es",
      "value" : "Rifampicina e isoniazida"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Drug"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860183",
    "display" : "Currently pregnant",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Currently pregnant"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Femme enceinte"
    },
    {
      "language" : "sw",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Ujauzito wa sasa"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "SHORT"
      },
      "value" : "Currently pregnant"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Fanm ensent"
    },
    {
      "language" : "es",
      "value" : "Embarazo confirmado"
    },
    {
      "language" : "es",
      "value" : "Paciente actualmente embarazada"
    },
    {
      "language" : "es",
      "value" : "Embarazada"
    },
    {
      "language" : "es",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Actualmente embarazada"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Finding"
    },
    {
      "code" : "datatype",
      "valueString" : "Boolean"
    }]
  },
  {
    "code" : "9860185",
    "display" : "Medications unavailable",
    "definition" : "Drugs/medications unavailable for use to treat patient. A reason for not receiving/taking medications.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Medications unavailable"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "SHORT"
      },
      "value" : "Meds Unavailable"
    },
    {
      "language" : "en",
      "value" : "Drugs unavailable"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Médicaments non disponibles"
    },
    {
      "language" : "en",
      "value" : "Drugs out of stock"
    },
    {
      "language" : "en",
      "value" : "Medications out of stock"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Medikaman pa disponib"
    },
    {
      "language" : "es",
      "value" : "Fármaco no disponible - no hay reserva"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Question"
    },
    {
      "code" : "datatype",
      "valueString" : "Coded"
    }]
  },
  {
    "code" : "9860187",
    "display" : "Inpatient care or hospitalization",
    "definition" : "none",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Inpatient care or hospitalization"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Patient hospitalisé"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Entène lopital"
    },
    {
      "language" : "es",
      "value" : "Cuidado de paciente hospitalizado"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc Order"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860189",
    "display" : "Other",
    "definition" : "A generic, descriptive answer which is a handwritten, non-coded response to a question.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Other non-coded"
    },
    {
      "language" : "fr",
      "value" : "Autre"
    },
    {
      "language" : "sw",
      "value" : "Nyinginezo"
    },
    {
      "language" : "es",
      "value" : "Otro no codificado"
    },
    {
      "language" : "en",
      "value" : "Other"
    },
    {
      "language" : "ht",
      "value" : "Lòt"
    },
    {
      "language" : "ht",
      "value" : "LÒT SAN-KÒD"
    },
    {
      "language" : "ht",
      "value" : "Lòt ki pa-kode"
    },
    {
      "language" : "fr",
      "value" : "Autre et non codé"
    },
    {
      "language" : "km",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "ផ្សេងៗ"
    },
    {
      "language" : "ne",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "अन्य"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860191",
    "display" : "Isoniazid",
    "definition" : "A crystalline antibacterial compound (C6H7N3O) used in the treatment of tuberculosis. ",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Isoniazid"
    },
    {
      "language" : "en",
      "value" : "Nydrazid"
    },
    {
      "language" : "en",
      "value" : "Soniazio"
    },
    {
      "language" : "en",
      "value" : "Tubizid"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "SHORT"
      },
      "value" : "INH"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Isoniazid"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "izoniazid"
    },
    {
      "language" : "ht",
      "value" : "Isoniazid"
    },
    {
      "language" : "es",
      "value" : "Isoniacida"
    },
    {
      "language" : "es",
      "value" : "Isoniazida"
    },
    {
      "language" : "es",
      "value" : "Isonicotinilhidrazina"
    },
    {
      "language" : "es",
      "value" : "Ácido isonicotínco hidrazina"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Drug"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860193",
    "display" : "Ethambutol",
    "definition" : "Anti-mycobaterial drug used to treat active tuberculosis. Always used with other antimycobacterial agents.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Ethambutol"
    },
    {
      "language" : "en",
      "value" : "Myambutol"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "SHORT"
      },
      "value" : "E"
    },
    {
      "language" : "vi",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Ethambutol"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Ethambutol"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Ethambutol"
    },
    {
      "language" : "es",
      "value" : "Etambutol"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Drug"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860195",
    "display" : "Streptomycin",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Streptomycin"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "SHORT"
      },
      "value" : "S"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Streptomycine\t"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Streptomysin"
    },
    {
      "language" : "es",
      "value" : "Estreptomicina"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Drug"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860197",
    "display" : "Pyrazinamide",
    "definition" : "Antituberculosis agent used to treat patients with active tuberculosis, usually in combination with other agents.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Pyrazinamide"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "SHORT"
      },
      "value" : "Z"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Pyrazinamide"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Pyrazinamide"
    },
    {
      "language" : "es",
      "value" : "Pirazinamida"
    },
    {
      "language" : "es",
      "value" : "Amida de ácido pirazinoico"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Drug"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860199",
    "display" : "Refusal of treatment by patient",
    "definition" : "Patient or client refusal of or resistance to medical, psychological, or psychiatric treatment. (APA, Thesaurus of Psychological Index Terms, 8th ed.)",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Refusal of treatment by patient"
    },
    {
      "language" : "es",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "rechazo del tratamiento por el paciente"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Refus de traitement par le patient"
    },
    {
      "language" : "en",
      "value" : "Patient refused treatment"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Pasyan pa vle pran medikaman"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Diagnosis"
    },
    {
      "code" : "datatype",
      "valueString" : "Boolean"
    }]
  },
  {
    "code" : "9860201",
    "display" : "Planned treatment interruption",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Planned treatment interruption"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "SHORT"
      },
      "value" : "Planned rx interruption"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860203",
    "display" : "Non-compliance with treatment or therapy",
    "definition" : "Not following the prescribed course of therapy or not taking prescribed medicines.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Non-compliance with treatment or therapy"
    },
    {
      "language" : "en",
      "value" : "Non-adherence with treatment or therapy"
    },
    {
      "language" : "en",
      "value" : "Poor adherence with treatment or therapy"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Le non-respect d'un traitement ou d'une thérapie"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Ki pa konfòm avèk tretman oswa terapi"
    },
    {
      "language" : "es",
      "value" : "Incumplimiento del paciente - general"
    },
    {
      "language" : "es",
      "value" : "Adherencia del paciente nula - general"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Finding"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860205",
    "display" : "Treatment never started - patient refused",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Treatment never started - patient refused"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Traitement jamais commencer - patient refus"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Tretman pa janm kòmanse - pasyan refize"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "State"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860207",
    "display" : "Other patient decision",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Other patient decision"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860209",
    "display" : "Patient age",
    "definition" : "Generic answer to a question.  For example, a patient stops a medication because of his or her age.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Patient age"
    },
    {
      "language" : "es",
      "value" : "Factor etario"
    },
    {
      "language" : "es",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Edad del paciente"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860211",
    "display" : "Gender identity",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Gender identity"
    },
    {
      "language" : "es",
      "value" : "Identidad de género"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Question"
    },
    {
      "code" : "datatype",
      "valueString" : "Coded"
    }]
  },
  {
    "code" : "9860213",
    "display" : "Identifies as male gender",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "SHORT"
      },
      "value" : "Male"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Identifies as male gender"
    },
    {
      "language" : "es",
      "value" : "Se identifica como género masculino"
    },
    {
      "language" : "es",
      "value" : "Identidad de género masculino"
    },
    {
      "language" : "es",
      "value" : "Identidad masculina"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Finding"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860215",
    "display" : "Identifies as female gender",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "SHORT"
      },
      "value" : "Female"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Identifies as female gender"
    },
    {
      "language" : "es",
      "value" : "Se identifica como género femenino"
    },
    {
      "language" : "es",
      "value" : "Identidad de género femenino"
    },
    {
      "language" : "es",
      "value" : "Identidad femenina"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Finding"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860217",
    "display" : "Male to female transsexual",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Male to female transsexual"
    },
    {
      "language" : "es",
      "value" : "Transexual, mujer a hombre"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Finding"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860219",
    "display" : "Female to male transsexual",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Female to male transsexual"
    },
    {
      "language" : "es",
      "value" : "Cirugía intersexual, conversión de sexo femenino a sexo masculino"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Finding"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860221",
    "display" : "Identifies as non-binary gender",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Identifies as non-binary gender"
    },
    {
      "language" : "es",
      "value" : "Se identifica como género no binario"
    },
    {
      "language" : "es",
      "value" : "Identidad de género no binario"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Finding"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860223",
    "display" : "Female gender",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Female gender"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Sexe féminin"
    },
    {
      "language" : "en",
      "value" : "Female"
    },
    {
      "language" : "ru",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Женщины"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Sèks fi"
    },
    {
      "language" : "km",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "ស្រី"
    },
    {
      "language" : "es",
      "value" : "Mujer"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860225",
    "display" : "Restart medication",
    "designation" : [{
      "language" : "es",
      "value" : "Reinicio de la medicación"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Restart medication"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Procedure"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860227",
    "display" : "Currently breastfeeding child",
    "definition" : "Question on encounter form: \"Is the child currently being breastfed?\"",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Currently breastfeeding child"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Allaitement de l'enfant en cours"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Ap bay tete nan moman a"
    },
    {
      "language" : "fr",
      "value" : "Allaite actuellement"
    },
    {
      "language" : "es",
      "value" : "Amamantamiento (madre)"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Question"
    },
    {
      "code" : "datatype",
      "valueString" : "Coded"
    }]
  },
  {
    "code" : "9860229",
    "display" : "New patient identifier",
    "definition" : "Link to new patient identifier if patient has transferred out of facility",
    "designation" : [{
      "language" : "en",
      "value" : "New patient ID"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "New patient identifier"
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
    "code" : "9860231",
    "display" : "Reason for lost to follow up",
    "definition" : "Why the patient did not follow up with the health care?",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Reason for lost to follow up"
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
    "code" : "9860233",
    "display" : "Health facility",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Health facility"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Centre médical"
    },
    {
      "language" : "es",
      "value" : "Institución sanitaria"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860235",
    "display" : "Community",
    "definition" : "People with whom the client lives in the same geographical area or neighborhood",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Community"
    },
    {
      "language" : "id",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Masyarakat"
    },
    {
      "language" : "es",
      "value" : "Comunidad"
    },
    {
      "language" : "es",
      "value" : "Comunidad (contexto social)"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860237",
    "display" : "mobile voluntary counseling and testing program",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "SHORT"
      },
      "value" : "mobile VCT program"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "mobile voluntary counseling and testing program"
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
    "code" : "9860239",
    "display" : "Home based HIV testing program",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Home based HIV testing program"
    },
    {
      "language" : "en",
      "use" : {
        "code" : "SHORT"
      },
      "value" : "HCT program"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Programme de dépistage du VIH à domicile"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Pwogram tès VIH sante kominote"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860241",
    "display" : "HIV positive",
    "definition" : "Includes the spectrum of human immunodeficiency virus infections that range from asymptomatic seropositivity, thru AIDS-related complex (ARC), to acquired immunodeficiency syndrome (AIDS).",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "HIV positive"
    },
    {
      "language" : "es",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "virus de la inmunodeficiencia humana positivo"
    },
    {
      "language" : "fr",
      "value" : "Séropositif"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Virus de l'immunodéficience humaine positif"
    },
    {
      "language" : "vi",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Tích cực HIV"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Diagnosis"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9860243",
    "display" : "Negative",
    "definition" : "Response to a finding or test result.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Negative"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Négatif"
    },
    {
      "language" : "en",
      "value" : "(-)"
    },
    {
      "language" : "en",
      "value" : "-"
    },
    {
      "language" : "en",
      "value" : "Neg"
    },
    {
      "language" : "es",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Negativo"
    },
    {
      "language" : "es",
      "value" : "Negativa"
    },
    {
      "language" : "es",
      "value" : "Neg"
    },
    {
      "language" : "es",
      "value" : "(-)"
    },
    {
      "language" : "sw",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Hasi"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Négatif"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Misc"
    },
    {
      "code" : "datatype",
      "valueString" : "N/A"
    }]
  },
  {
    "code" : "9921831",
    "display" : "HIV program end date",
    "definition" : "Question on encounter form. The date the patient was removed from the HIV program.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "HIV program end date"
    },
    {
      "language" : "fr",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Date de fin du programme VIH"
    },
    {
      "language" : "ht",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Dat fini ak pwogram VIH"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Question"
    },
    {
      "code" : "datatype",
      "valueString" : "Datetime"
    }]
  },
  {
    "code" : "5240",
    "display" : "Lost to followup",
    "definition" : "Patients that are lost to followup.. boolean question.",
    "designation" : [{
      "language" : "en",
      "use" : {
        "code" : "FULLY_SPECIFIED"
      },
      "value" : "Lost to followup"
    }],
    "property" : [{
      "code" : "conceptclass",
      "valueString" : "Question"
    },
    {
      "code" : "datatype",
      "valueString" : "Boolean"
    }]
  }]
}

```
