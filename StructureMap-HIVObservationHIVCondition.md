# HIVObservationHIVCondition - v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **HIVObservationHIVCondition**

## StructureMap: HIVObservationHIVCondition 

| | |
| :--- | :--- |
| *Official URL*:https://IntelliSOFT-Consulting.github.io/HIV-FHIR-IG/StructureMap/HIVObservationHIVCondition | *Version*:0.1.0 |
| Draft as of 2026-04-15 | *Computable Name*:HIVObservationHIVCondition |

 
declare the structure defs used 



## Resource Content

```json
{
  "resourceType" : "StructureMap",
  "id" : "HIVObservationHIVCondition",
  "url" : "https://IntelliSOFT-Consulting.github.io/HIV-FHIR-IG/StructureMap/HIVObservationHIVCondition",
  "version" : "0.1.0",
  "name" : "HIVObservationHIVCondition",
  "status" : "draft",
  "date" : "2026-04-15T16:36:49+03:00",
  "publisher" : "intellisoftkenya",
  "contact" : [{
    "name" : "intellisoftkenya",
    "telecom" : [{
      "system" : "url",
      "value" : "https://www.intellisoftkenya.com/"
    }]
  }],
  "description" : "declare the structure defs used",
  "structure" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/Bundle",
    "mode" : "source",
    "alias" : "input"
  },
  {
    "url" : "http://hl7.org/fhir/StructureDefinition/Bundle",
    "mode" : "target",
    "alias" : "output"
  }],
  "group" : [{
    "name" : "HIVObservationHIVCondition",
    "typeMode" : "none",
    "documentation" : "declare group with local vars (src, tgt) and their aliases\r\nanything ending with semicolon is a rule",
    "input" : [{
      "name" : "src",
      "type" : "input",
      "mode" : "source"
    },
    {
      "name" : "tgt",
      "type" : "output",
      "mode" : "target"
    }],
    "rule" : [{
      "name" : "setBundleType",
      "source" : [{
        "context" : "src"
      }],
      "target" : [{
        "context" : "tgt",
        "contextType" : "variable",
        "element" : "type",
        "transform" : "copy",
        "parameter" : [{
          "valueString" : "transaction"
        }]
      }]
    },
    {
      "name" : "copyPatient",
      "source" : [{
        "context" : "src",
        "element" : "entry",
        "variable" : "entry"
      }],
      "target" : [{
        "context" : "tgt",
        "contextType" : "variable",
        "element" : "entry",
        "variable" : "tentry"
      }],
      "rule" : [{
        "name" : "patientResource",
        "source" : [{
          "context" : "entry",
          "type" : "Patient",
          "element" : "resource",
          "variable" : "patient"
        }],
        "target" : [{
          "context" : "tentry",
          "contextType" : "variable",
          "element" : "resource",
          "transform" : "copy",
          "parameter" : [{
            "valueId" : "patient"
          }]
        },
        {
          "context" : "tentry",
          "contextType" : "variable",
          "element" : "request",
          "variable" : "newrequest"
        }],
        "rule" : [{
          "name" : "setFullUrl",
          "source" : [{
            "context" : "entry"
          }],
          "target" : [{
            "context" : "tentry",
            "contextType" : "variable",
            "element" : "fullUrl",
            "transform" : "evaluate",
            "parameter" : [{
              "valueString" : "'urn:uuid:' & patient.id"
            }]
          }]
        },
        {
          "name" : "setPatientRequest",
          "source" : [{
            "context" : "entry"
          }],
          "target" : [{
            "context" : "newrequest",
            "contextType" : "variable",
            "element" : "method",
            "transform" : "copy",
            "parameter" : [{
              "valueString" : "PUT"
            }]
          },
          {
            "context" : "newrequest",
            "contextType" : "variable",
            "element" : "url",
            "transform" : "evaluate",
            "parameter" : [{
              "valueString" : "'Patient/' & patient.id"
            }]
          }]
        },
        {
          "name" : "setProvenance",
          "source" : [{
            "context" : "entry"
          }],
          "target" : [{
            "context" : "tgt",
            "contextType" : "variable",
            "element" : "entry",
            "variable" : "pentry"
          },
          {
            "context" : "pentry",
            "contextType" : "variable",
            "element" : "resource",
            "variable" : "prov",
            "transform" : "create",
            "parameter" : [{
              "valueString" : "Provenance"
            }]
          },
          {
            "contextType" : "variable",
            "variable" : "pid",
            "transform" : "uuid"
          },
          {
            "context" : "pentry",
            "contextType" : "variable",
            "element" : "request",
            "variable" : "prequest"
          }],
          "rule" : [{
            "name" : "setPId",
            "source" : [{
              "context" : "patient"
            }],
            "target" : [{
              "context" : "prov",
              "contextType" : "variable",
              "element" : "id",
              "transform" : "copy",
              "parameter" : [{
                "valueId" : "pid"
              }]
            }]
          },
          {
            "name" : "setFullUrl",
            "source" : [{
              "context" : "patient"
            }],
            "target" : [{
              "context" : "pentry",
              "contextType" : "variable",
              "element" : "fullUrl",
              "transform" : "evaluate",
              "parameter" : [{
                "valueString" : "'urn:uuid:' & pid"
              }]
            }]
          },
          {
            "name" : "setrequest",
            "source" : [{
              "context" : "patient"
            }],
            "target" : [{
              "context" : "prequest",
              "contextType" : "variable",
              "element" : "method",
              "transform" : "copy",
              "parameter" : [{
                "valueString" : "PUT"
              }]
            },
            {
              "context" : "prequest",
              "contextType" : "variable",
              "element" : "url",
              "transform" : "evaluate",
              "parameter" : [{
                "valueString" : "'Provenance/' & pid"
              }]
            }]
          },
          {
            "name" : "setTarget",
            "source" : [{
              "context" : "patient"
            }],
            "target" : [{
              "context" : "prov",
              "contextType" : "variable",
              "element" : "target",
              "variable" : "ptarg"
            }],
            "rule" : [{
              "name" : "setTargetRef",
              "source" : [{
                "context" : "patient"
              }],
              "target" : [{
                "context" : "ptarg",
                "contextType" : "variable",
                "element" : "reference",
                "transform" : "evaluate",
                "parameter" : [{
                  "valueString" : "'urn:uuid:' & patient.id"
                }]
              }]
            }]
          },
          {
            "name" : "setEntity",
            "source" : [{
              "context" : "patient"
            }],
            "target" : [{
              "context" : "prov",
              "contextType" : "variable",
              "element" : "entity",
              "variable" : "entity"
            }],
            "rule" : [{
              "name" : "setRole",
              "source" : [{
                "context" : "patient"
              }],
              "target" : [{
                "context" : "entity",
                "contextType" : "variable",
                "element" : "role",
                "transform" : "copy",
                "parameter" : [{
                  "valueString" : "source"
                }]
              }]
            },
            {
              "name" : "setWhatId",
              "source" : [{
                "context" : "patient"
              }],
              "target" : [{
                "context" : "entity",
                "contextType" : "variable",
                "element" : "what",
                "variable" : "pwhat"
              }],
              "dependent" : [{
                "name" : "setProvenanceFromBundleId",
                "variable" : ["src", "pwhat"]
              }]
            }]
          }]
        },
        {
          "name" : "getOnARTObservation",
          "source" : [{
            "context" : "src",
            "element" : "entry",
            "variable" : "obsentry",
            "condition" : "resource.is(Observation) and resource.subject.exists(reference = ('Patient/' & patient.id)) and resource.code.exists(coding.exists((system = 'https://cielterminology.org') and (code = '160540')))"
          }],
          "target" : [{
            "context" : "tgt",
            "contextType" : "variable",
            "element" : "entry",
            "variable" : "newentry"
          },
          {
            "context" : "newentry",
            "contextType" : "variable",
            "element" : "resource",
            "variable" : "cond",
            "transform" : "create",
            "parameter" : [{
              "valueString" : "Condition"
            }]
          },
          {
            "contextType" : "variable",
            "variable" : "cid",
            "transform" : "uuid"
          }],
          "rule" : [{
            "name" : "setCondition",
            "source" : [{
              "context" : "obsentry",
              "element" : "resource",
              "variable" : "obs"
            }],
            "target" : [{
              "context" : "newentry",
              "contextType" : "variable",
              "element" : "fullUrl",
              "transform" : "evaluate",
              "parameter" : [{
                "valueString" : "'urn:uuid:' & cid"
              }]
            },
            {
              "context" : "newentry",
              "contextType" : "variable",
              "element" : "request",
              "variable" : "newrequest"
            }],
            "rule" : [{
              "name" : "setCId",
              "source" : [{
                "context" : "obsentry"
              }],
              "target" : [{
                "context" : "cond",
                "contextType" : "variable",
                "element" : "id",
                "transform" : "copy",
                "parameter" : [{
                  "valueId" : "cid"
                }]
              }]
            },
            {
              "name" : "setrequest",
              "source" : [{
                "context" : "obsentry"
              }],
              "target" : [{
                "context" : "newrequest",
                "contextType" : "variable",
                "element" : "method",
                "transform" : "copy",
                "parameter" : [{
                  "valueString" : "PUT"
                }]
              },
              {
                "context" : "newrequest",
                "contextType" : "variable",
                "element" : "url",
                "transform" : "evaluate",
                "parameter" : [{
                  "valueString" : "'Condition/' & cid"
                }]
              }]
            },
            {
              "name" : "setSubject",
              "source" : [{
                "context" : "patient"
              }],
              "target" : [{
                "context" : "cond",
                "contextType" : "variable",
                "element" : "subject",
                "variable" : "subject"
              }],
              "rule" : [{
                "name" : "setSubjectRef",
                "source" : [{
                  "context" : "patient"
                }],
                "target" : [{
                  "context" : "subject",
                  "contextType" : "variable",
                  "element" : "reference",
                  "transform" : "reference",
                  "parameter" : [{
                    "valueId" : "patient"
                  }]
                }]
              }]
            },
            {
              "name" : "setOnset",
              "source" : [{
                "context" : "obs",
                "element" : "effective",
                "variable" : "effective"
              }],
              "target" : [{
                "context" : "cond",
                "contextType" : "variable",
                "element" : "onset",
                "transform" : "copy",
                "parameter" : [{
                  "valueId" : "effective"
                }]
              }]
            },
            {
              "name" : "setClinicalStatus",
              "source" : [{
                "context" : "obsentry"
              }],
              "target" : [{
                "context" : "cond",
                "contextType" : "variable",
                "element" : "clinicalStatus",
                "transform" : "cc",
                "parameter" : [{
                  "valueString" : "http://terminology.hl7.org/CodeSystem/condition-clinical"
                },
                {
                  "valueString" : "active"
                },
                {
                  "valueString" : "Active"
                }]
              }]
            },
            {
              "name" : "setCode",
              "source" : [{
                "context" : "obsentry"
              }],
              "target" : [{
                "context" : "cond",
                "contextType" : "variable",
                "element" : "code",
                "transform" : "cc",
                "parameter" : [{
                  "valueString" : "http://smart.who.int/hiv/CodeSystem/HIVConcepts"
                },
                {
                  "valueString" : "HIV.B.DE116"
                },
                {
                  "valueString" : "HIV-positive"
                }]
              }]
            },
            {
              "name" : "setCategory",
              "source" : [{
                "context" : "obsentry"
              }],
              "target" : [{
                "context" : "cond",
                "contextType" : "variable",
                "element" : "category",
                "transform" : "cc",
                "parameter" : [{
                  "valueString" : "http://terminology.hl7.org/CodeSystem/condition-category"
                },
                {
                  "valueString" : "encounter-diagnosis"
                },
                {
                  "valueString" : "Encounter Diagnosis"
                }]
              }]
            },
            {
              "name" : "setProvenance",
              "source" : [{
                "context" : "obs"
              }],
              "target" : [{
                "context" : "tgt",
                "contextType" : "variable",
                "element" : "entry",
                "variable" : "pentry"
              },
              {
                "context" : "pentry",
                "contextType" : "variable",
                "element" : "resource",
                "variable" : "prov",
                "transform" : "create",
                "parameter" : [{
                  "valueString" : "Provenance"
                }]
              },
              {
                "contextType" : "variable",
                "variable" : "pid",
                "transform" : "uuid"
              },
              {
                "context" : "pentry",
                "contextType" : "variable",
                "element" : "request",
                "variable" : "prequest"
              }],
              "rule" : [{
                "name" : "setPId",
                "source" : [{
                  "context" : "obs"
                }],
                "target" : [{
                  "context" : "prov",
                  "contextType" : "variable",
                  "element" : "id",
                  "transform" : "copy",
                  "parameter" : [{
                    "valueId" : "pid"
                  }]
                }]
              },
              {
                "name" : "setFullUrl",
                "source" : [{
                  "context" : "obs"
                }],
                "target" : [{
                  "context" : "pentry",
                  "contextType" : "variable",
                  "element" : "fullUrl",
                  "transform" : "evaluate",
                  "parameter" : [{
                    "valueString" : "'urn:uuid:' & pid"
                  }]
                }]
              },
              {
                "name" : "setrequest",
                "source" : [{
                  "context" : "obs"
                }],
                "target" : [{
                  "context" : "prequest",
                  "contextType" : "variable",
                  "element" : "method",
                  "transform" : "copy",
                  "parameter" : [{
                    "valueString" : "PUT"
                  }]
                },
                {
                  "context" : "prequest",
                  "contextType" : "variable",
                  "element" : "url",
                  "transform" : "evaluate",
                  "parameter" : [{
                    "valueString" : "'Provenance/' & pid"
                  }]
                }]
              },
              {
                "name" : "setTarget",
                "source" : [{
                  "context" : "obs"
                }],
                "target" : [{
                  "context" : "prov",
                  "contextType" : "variable",
                  "element" : "target",
                  "variable" : "ptarg"
                }],
                "rule" : [{
                  "name" : "setTargetRef",
                  "source" : [{
                    "context" : "obs"
                  }],
                  "target" : [{
                    "context" : "ptarg",
                    "contextType" : "variable",
                    "element" : "reference",
                    "transform" : "evaluate",
                    "parameter" : [{
                      "valueString" : "'urn:uuid:' & cid"
                    }]
                  }]
                }]
              },
              {
                "name" : "setEntity",
                "source" : [{
                  "context" : "obs"
                }],
                "target" : [{
                  "context" : "prov",
                  "contextType" : "variable",
                  "element" : "entity",
                  "variable" : "entity"
                }],
                "rule" : [{
                  "name" : "setRole",
                  "source" : [{
                    "context" : "obs"
                  }],
                  "target" : [{
                    "context" : "entity",
                    "contextType" : "variable",
                    "element" : "role",
                    "transform" : "copy",
                    "parameter" : [{
                      "valueString" : "source"
                    }]
                  }]
                },
                {
                  "name" : "setWhatId",
                  "source" : [{
                    "context" : "obs"
                  }],
                  "target" : [{
                    "context" : "entity",
                    "contextType" : "variable",
                    "element" : "what",
                    "variable" : "pwhat"
                  }],
                  "dependent" : [{
                    "name" : "setProvenanceFromBundleId",
                    "variable" : ["src", "pwhat"]
                  }]
                }]
              }]
            }]
          }]
        },
        {
          "name" : "getVisitObservation",
          "source" : [{
            "context" : "src",
            "element" : "entry",
            "variable" : "obsentry",
            "condition" : "resource.is(Observation) and resource.subject.exists(reference = ('Patient/' & patient.id)) and resource.code.exists(coding.exists((system = 'https://cielterminology.org') and (code = '5096')))"
          }],
          "target" : [{
            "context" : "tgt",
            "contextType" : "variable",
            "element" : "entry",
            "variable" : "newentry"
          },
          {
            "context" : "newentry",
            "contextType" : "variable",
            "element" : "resource",
            "variable" : "ms",
            "transform" : "create",
            "parameter" : [{
              "valueString" : "MedicationStatement"
            }]
          },
          {
            "contextType" : "variable",
            "variable" : "msid",
            "transform" : "uuid"
          }],
          "rule" : [{
            "name" : "setMedicationStatement",
            "source" : [{
              "context" : "obsentry",
              "element" : "resource",
              "variable" : "obs"
            }],
            "target" : [{
              "context" : "newentry",
              "contextType" : "variable",
              "element" : "fullUrl",
              "transform" : "evaluate",
              "parameter" : [{
                "valueString" : "'urn:uuid:' & msid"
              }]
            },
            {
              "context" : "newentry",
              "contextType" : "variable",
              "element" : "request",
              "variable" : "newrequest"
            }],
            "rule" : [{
              "name" : "setMSId",
              "source" : [{
                "context" : "obsentry"
              }],
              "target" : [{
                "context" : "ms",
                "contextType" : "variable",
                "element" : "id",
                "transform" : "copy",
                "parameter" : [{
                  "valueId" : "msid"
                }]
              }]
            },
            {
              "name" : "setrequest",
              "source" : [{
                "context" : "obsentry"
              }],
              "target" : [{
                "context" : "newrequest",
                "contextType" : "variable",
                "element" : "method",
                "transform" : "copy",
                "parameter" : [{
                  "valueString" : "PUT"
                }]
              },
              {
                "context" : "newrequest",
                "contextType" : "variable",
                "element" : "url",
                "transform" : "evaluate",
                "parameter" : [{
                  "valueString" : "'MedicationStatement/' & msid"
                }]
              }]
            },
            {
              "name" : "setSubject",
              "source" : [{
                "context" : "patient"
              }],
              "target" : [{
                "context" : "ms",
                "contextType" : "variable",
                "element" : "subject",
                "variable" : "subject"
              }],
              "rule" : [{
                "name" : "setSubjectRef",
                "source" : [{
                  "context" : "patient"
                }],
                "target" : [{
                  "context" : "subject",
                  "contextType" : "variable",
                  "element" : "reference",
                  "transform" : "reference",
                  "parameter" : [{
                    "valueId" : "patient"
                  }]
                }]
              }]
            },
            {
              "name" : "setEffective",
              "source" : [{
                "context" : "obs",
                "type" : "dateTime",
                "element" : "effective",
                "variable" : "effective"
              }],
              "target" : [{
                "context" : "ms",
                "contextType" : "variable",
                "element" : "effective",
                "variable" : "mseffective",
                "transform" : "create",
                "parameter" : [{
                  "valueString" : "Period"
                }]
              }],
              "rule" : [{
                "name" : "setEffectiveStart",
                "source" : [{
                  "context" : "effective"
                }],
                "target" : [{
                  "context" : "mseffective",
                  "contextType" : "variable",
                  "element" : "start",
                  "transform" : "copy",
                  "parameter" : [{
                    "valueId" : "effective"
                  }]
                }]
              },
              {
                "name" : "setEffectiveEnd",
                "source" : [{
                  "context" : "effective"
                }],
                "target" : [{
                  "context" : "mseffective",
                  "contextType" : "variable",
                  "element" : "end",
                  "transform" : "evaluate",
                  "parameter" : [{
                    "valueString" : "%effective + 30 'days'"
                  }]
                }]
              }]
            },
            {
              "name" : "setStatus",
              "source" : [{
                "context" : "obsentry"
              }],
              "target" : [{
                "context" : "ms",
                "contextType" : "variable",
                "element" : "status",
                "transform" : "copy",
                "parameter" : [{
                  "valueString" : "active"
                }]
              }]
            },
            {
              "name" : "setMSReasonCode",
              "source" : [{
                "context" : "obsentry"
              }],
              "target" : [{
                "context" : "ms",
                "contextType" : "variable",
                "element" : "reasonCode",
                "transform" : "cc",
                "parameter" : [{
                  "valueString" : "http://smart.who.int/hiv/CodeSystem/HIVConcepts"
                },
                {
                  "valueString" : "HIV.H.DE47"
                },
                {
                  "valueString" : "On ART"
                }]
              }]
            },
            {
              "name" : "SetMSMedication",
              "source" : [{
                "context" : "obsentry"
              }],
              "target" : [{
                "context" : "ms",
                "contextType" : "variable",
                "element" : "medication",
                "variable" : "medication",
                "transform" : "create",
                "parameter" : [{
                  "valueString" : "CodeableConcept"
                }]
              }],
              "rule" : [{
                "name" : "setMSCoding",
                "source" : [{
                  "context" : "obsentry"
                }],
                "target" : [{
                  "context" : "medication",
                  "contextType" : "variable",
                  "element" : "coding",
                  "variable" : "coding"
                }],
                "rule" : [{
                  "name" : "setMSCoding",
                  "source" : [{
                    "context" : "obsentry"
                  }],
                  "target" : [{
                    "context" : "coding",
                    "contextType" : "variable",
                    "element" : "code",
                    "transform" : "copy",
                    "parameter" : [{
                      "valueString" : "160119"
                    }]
                  },
                  {
                    "context" : "coding",
                    "contextType" : "variable",
                    "element" : "display",
                    "transform" : "copy",
                    "parameter" : [{
                      "valueString" : "CURRENTLY TAKING ARV"
                    }]
                  },
                  {
                    "context" : "coding",
                    "contextType" : "variable",
                    "element" : "system",
                    "transform" : "copy",
                    "parameter" : [{
                      "valueString" : "https://cielterminology.org"
                    }]
                  }]
                }]
              }]
            },
            {
              "name" : "setProvenance",
              "source" : [{
                "context" : "obs"
              }],
              "target" : [{
                "context" : "tgt",
                "contextType" : "variable",
                "element" : "entry",
                "variable" : "pentry"
              },
              {
                "context" : "pentry",
                "contextType" : "variable",
                "element" : "resource",
                "variable" : "prov",
                "transform" : "create",
                "parameter" : [{
                  "valueString" : "Provenance"
                }]
              },
              {
                "contextType" : "variable",
                "variable" : "pid",
                "transform" : "uuid"
              },
              {
                "context" : "pentry",
                "contextType" : "variable",
                "element" : "request",
                "variable" : "prequest"
              }],
              "rule" : [{
                "name" : "setPId",
                "source" : [{
                  "context" : "obs"
                }],
                "target" : [{
                  "context" : "prov",
                  "contextType" : "variable",
                  "element" : "id",
                  "transform" : "copy",
                  "parameter" : [{
                    "valueId" : "pid"
                  }]
                }]
              },
              {
                "name" : "setFullUrl",
                "source" : [{
                  "context" : "obs"
                }],
                "target" : [{
                  "context" : "pentry",
                  "contextType" : "variable",
                  "element" : "fullUrl",
                  "transform" : "evaluate",
                  "parameter" : [{
                    "valueString" : "'urn:uuid:' & pid"
                  }]
                }]
              },
              {
                "name" : "setrequest",
                "source" : [{
                  "context" : "obs"
                }],
                "target" : [{
                  "context" : "prequest",
                  "contextType" : "variable",
                  "element" : "method",
                  "transform" : "copy",
                  "parameter" : [{
                    "valueString" : "PUT"
                  }]
                },
                {
                  "context" : "prequest",
                  "contextType" : "variable",
                  "element" : "url",
                  "transform" : "evaluate",
                  "parameter" : [{
                    "valueString" : "'Provenance/' & pid"
                  }]
                }]
              },
              {
                "name" : "setTarget",
                "source" : [{
                  "context" : "obs"
                }],
                "target" : [{
                  "context" : "prov",
                  "contextType" : "variable",
                  "element" : "target",
                  "variable" : "ptarg"
                }],
                "rule" : [{
                  "name" : "setTargetRef",
                  "source" : [{
                    "context" : "obs"
                  }],
                  "target" : [{
                    "context" : "ptarg",
                    "contextType" : "variable",
                    "element" : "reference",
                    "transform" : "evaluate",
                    "parameter" : [{
                      "valueString" : "'urn:uuid:' & msid"
                    }]
                  }]
                }]
              },
              {
                "name" : "setEntity",
                "source" : [{
                  "context" : "obs"
                }],
                "target" : [{
                  "context" : "prov",
                  "contextType" : "variable",
                  "element" : "entity",
                  "variable" : "entity"
                }],
                "rule" : [{
                  "name" : "setRole",
                  "source" : [{
                    "context" : "obs"
                  }],
                  "target" : [{
                    "context" : "entity",
                    "contextType" : "variable",
                    "element" : "role",
                    "transform" : "copy",
                    "parameter" : [{
                      "valueString" : "source"
                    }]
                  }]
                },
                {
                  "name" : "setWhatId",
                  "source" : [{
                    "context" : "obs"
                  }],
                  "target" : [{
                    "context" : "entity",
                    "contextType" : "variable",
                    "element" : "what",
                    "variable" : "pwhat"
                  }],
                  "dependent" : [{
                    "name" : "setProvenanceFromBundleId",
                    "variable" : ["src", "pwhat"]
                  }]
                }]
              }]
            }]
          }]
        },
        {
          "name" : "getOnARTObservation",
          "source" : [{
            "context" : "src",
            "element" : "entry",
            "variable" : "obsentry",
            "condition" : "resource.is(Observation) and resource.subject.exists(reference = ('Patient/' & patient.id)) and resource.code.exists(coding.exists((system = 'https://cielterminology.org') and (code = '159427')))"
          }],
          "target" : [{
            "context" : "tgt",
            "contextType" : "variable",
            "element" : "entry",
            "variable" : "newentry"
          },
          {
            "context" : "newentry",
            "contextType" : "variable",
            "element" : "resource",
            "variable" : "observe",
            "transform" : "create",
            "parameter" : [{
              "valueString" : "Observation"
            }]
          },
          {
            "contextType" : "variable",
            "variable" : "obsd",
            "transform" : "uuid"
          }],
          "rule" : [{
            "name" : "setHIVPositiveTest",
            "source" : [{
              "context" : "obsentry",
              "element" : "resource",
              "variable" : "obs"
            }],
            "target" : [{
              "context" : "newentry",
              "contextType" : "variable",
              "element" : "fullUrl",
              "transform" : "evaluate",
              "parameter" : [{
                "valueString" : "'urn:uuid:' & obsd"
              }]
            },
            {
              "context" : "newentry",
              "contextType" : "variable",
              "element" : "request",
              "variable" : "newrequest"
            }],
            "rule" : [{
              "name" : "setOBSd",
              "source" : [{
                "context" : "obsentry"
              }],
              "target" : [{
                "context" : "observe",
                "contextType" : "variable",
                "element" : "id",
                "transform" : "copy",
                "parameter" : [{
                  "valueId" : "obsd"
                }]
              }]
            },
            {
              "name" : "setrequest",
              "source" : [{
                "context" : "obsentry"
              }],
              "target" : [{
                "context" : "newrequest",
                "contextType" : "variable",
                "element" : "method",
                "transform" : "copy",
                "parameter" : [{
                  "valueString" : "PUT"
                }]
              },
              {
                "context" : "newrequest",
                "contextType" : "variable",
                "element" : "url",
                "transform" : "evaluate",
                "parameter" : [{
                  "valueString" : "'Observation/' & obsd"
                }]
              }]
            },
            {
              "name" : "setSubject",
              "source" : [{
                "context" : "patient"
              }],
              "target" : [{
                "context" : "observe",
                "contextType" : "variable",
                "element" : "subject",
                "variable" : "subject"
              }],
              "rule" : [{
                "name" : "setSubjectRef",
                "source" : [{
                  "context" : "patient"
                }],
                "target" : [{
                  "context" : "subject",
                  "contextType" : "variable",
                  "element" : "reference",
                  "transform" : "reference",
                  "parameter" : [{
                    "valueId" : "patient"
                  }]
                }]
              }]
            },
            {
              "name" : "setOnset",
              "source" : [{
                "context" : "obs",
                "element" : "effective",
                "variable" : "effective"
              }],
              "target" : [{
                "context" : "observe",
                "contextType" : "variable",
                "element" : "effective",
                "transform" : "copy",
                "parameter" : [{
                  "valueId" : "effective"
                }]
              }]
            },
            {
              "name" : "setCode",
              "source" : [{
                "context" : "obs",
                "element" : "code",
                "variable" : "code"
              }],
              "target" : [{
                "context" : "observe",
                "contextType" : "variable",
                "element" : "code",
                "transform" : "copy",
                "parameter" : [{
                  "valueId" : "code"
                }]
              }]
            },
            {
              "name" : "setValueNegative",
              "source" : [{
                "context" : "obs",
                "type" : "CodeableConcept",
                "element" : "value",
                "variable" : "value",
                "condition" : "coding.exists((system = 'https://cielterminology.org') and (code = '664'))"
              }],
              "target" : [{
                "context" : "observe",
                "contextType" : "variable",
                "element" : "value",
                "variable" : "val",
                "transform" : "create",
                "parameter" : [{
                  "valueString" : "CodeableConcept"
                }]
              }],
              "rule" : [{
                "name" : "setNegativeCoding",
                "source" : [{
                  "context" : "value"
                }],
                "target" : [{
                  "context" : "val",
                  "contextType" : "variable",
                  "element" : "coding",
                  "variable" : "coding"
                }],
                "rule" : [{
                  "name" : "setNegativeCC",
                  "source" : [{
                    "context" : "value"
                  }],
                  "target" : [{
                    "context" : "coding",
                    "contextType" : "variable",
                    "element" : "system",
                    "transform" : "copy",
                    "parameter" : [{
                      "valueString" : "http://smart.who.int/hiv/CodeSystem/HIVConcepts"
                    }]
                  },
                  {
                    "context" : "coding",
                    "contextType" : "variable",
                    "element" : "code",
                    "transform" : "copy",
                    "parameter" : [{
                      "valueString" : "HIV.B.DE117"
                    }]
                  },
                  {
                    "context" : "coding",
                    "contextType" : "variable",
                    "element" : "display",
                    "transform" : "copy",
                    "parameter" : [{
                      "valueString" : "HIV-negative"
                    }]
                  }]
                }]
              }]
            },
            {
              "name" : "setValuePositive1",
              "source" : [{
                "context" : "obs",
                "type" : "CodeableConcept",
                "element" : "value",
                "variable" : "value",
                "condition" : "coding.exists((system = 'https://cielterminology.org') and (code = '138571'))"
              }],
              "target" : [{
                "context" : "observe",
                "contextType" : "variable",
                "element" : "value",
                "variable" : "val",
                "transform" : "create",
                "parameter" : [{
                  "valueString" : "CodeableConcept"
                }]
              }],
              "rule" : [{
                "name" : "setPositiveCoding",
                "source" : [{
                  "context" : "value"
                }],
                "target" : [{
                  "context" : "val",
                  "contextType" : "variable",
                  "element" : "coding",
                  "variable" : "coding"
                }],
                "rule" : [{
                  "name" : "setPositiveCC",
                  "source" : [{
                    "context" : "value"
                  }],
                  "target" : [{
                    "context" : "coding",
                    "contextType" : "variable",
                    "element" : "system",
                    "transform" : "copy",
                    "parameter" : [{
                      "valueString" : "http://smart.who.int/hiv/CodeSystem/HIVConcepts"
                    }]
                  },
                  {
                    "context" : "coding",
                    "contextType" : "variable",
                    "element" : "code",
                    "transform" : "copy",
                    "parameter" : [{
                      "valueString" : "HIV.B.DE116"
                    }]
                  },
                  {
                    "context" : "coding",
                    "contextType" : "variable",
                    "element" : "display",
                    "transform" : "copy",
                    "parameter" : [{
                      "valueString" : "HIV-positive"
                    }]
                  }]
                }]
              }]
            },
            {
              "name" : "setValuePositive2",
              "source" : [{
                "context" : "obs",
                "type" : "CodeableConcept",
                "element" : "value",
                "variable" : "value",
                "condition" : "coding.exists((system = 'https://cielterminology.org') and (code = '703'))"
              }],
              "target" : [{
                "context" : "observe",
                "contextType" : "variable",
                "element" : "value",
                "variable" : "val",
                "transform" : "create",
                "parameter" : [{
                  "valueString" : "CodeableConcept"
                }]
              }],
              "rule" : [{
                "name" : "setPositiveCoding",
                "source" : [{
                  "context" : "value"
                }],
                "target" : [{
                  "context" : "val",
                  "contextType" : "variable",
                  "element" : "coding",
                  "variable" : "coding"
                }],
                "rule" : [{
                  "name" : "setPositiveCC",
                  "source" : [{
                    "context" : "value"
                  }],
                  "target" : [{
                    "context" : "coding",
                    "contextType" : "variable",
                    "element" : "system",
                    "transform" : "copy",
                    "parameter" : [{
                      "valueString" : "http://smart.who.int/hiv/CodeSystem/HIVConcepts"
                    }]
                  },
                  {
                    "context" : "coding",
                    "contextType" : "variable",
                    "element" : "code",
                    "transform" : "copy",
                    "parameter" : [{
                      "valueString" : "HIV.B.DE116"
                    }]
                  },
                  {
                    "context" : "coding",
                    "contextType" : "variable",
                    "element" : "display",
                    "transform" : "copy",
                    "parameter" : [{
                      "valueString" : "HIV-positive"
                    }]
                  }]
                }]
              }]
            },
            {
              "name" : "setStatus",
              "source" : [{
                "context" : "obsentry"
              }],
              "target" : [{
                "context" : "observe",
                "contextType" : "variable",
                "element" : "status",
                "transform" : "cc",
                "parameter" : [{
                  "valueString" : "http://hl7.org/fhir/observation-status"
                },
                {
                  "valueString" : "final"
                },
                {
                  "valueString" : "Final"
                }]
              }]
            },
            {
              "name" : "setProvenance",
              "source" : [{
                "context" : "obs"
              }],
              "target" : [{
                "context" : "tgt",
                "contextType" : "variable",
                "element" : "entry",
                "variable" : "pentry"
              },
              {
                "context" : "pentry",
                "contextType" : "variable",
                "element" : "resource",
                "variable" : "prov",
                "transform" : "create",
                "parameter" : [{
                  "valueString" : "Provenance"
                }]
              },
              {
                "contextType" : "variable",
                "variable" : "pid",
                "transform" : "uuid"
              },
              {
                "context" : "pentry",
                "contextType" : "variable",
                "element" : "request",
                "variable" : "prequest"
              }],
              "rule" : [{
                "name" : "setPId",
                "source" : [{
                  "context" : "obs"
                }],
                "target" : [{
                  "context" : "prov",
                  "contextType" : "variable",
                  "element" : "id",
                  "transform" : "copy",
                  "parameter" : [{
                    "valueId" : "pid"
                  }]
                }]
              },
              {
                "name" : "setFullUrl",
                "source" : [{
                  "context" : "obs"
                }],
                "target" : [{
                  "context" : "pentry",
                  "contextType" : "variable",
                  "element" : "fullUrl",
                  "transform" : "evaluate",
                  "parameter" : [{
                    "valueString" : "'urn:uuid:' & pid"
                  }]
                }]
              },
              {
                "name" : "setrequest",
                "source" : [{
                  "context" : "obs"
                }],
                "target" : [{
                  "context" : "prequest",
                  "contextType" : "variable",
                  "element" : "method",
                  "transform" : "copy",
                  "parameter" : [{
                    "valueString" : "PUT"
                  }]
                },
                {
                  "context" : "prequest",
                  "contextType" : "variable",
                  "element" : "url",
                  "transform" : "evaluate",
                  "parameter" : [{
                    "valueString" : "'Provenance/' & pid"
                  }]
                }]
              },
              {
                "name" : "setTarget",
                "source" : [{
                  "context" : "obs"
                }],
                "target" : [{
                  "context" : "prov",
                  "contextType" : "variable",
                  "element" : "target",
                  "variable" : "ptarg"
                }],
                "rule" : [{
                  "name" : "setTargetRef",
                  "source" : [{
                    "context" : "obs"
                  }],
                  "target" : [{
                    "context" : "ptarg",
                    "contextType" : "variable",
                    "element" : "reference",
                    "transform" : "evaluate",
                    "parameter" : [{
                      "valueString" : "'urn:uuid:' & cid"
                    }]
                  }]
                }]
              },
              {
                "name" : "setEntity",
                "source" : [{
                  "context" : "obs"
                }],
                "target" : [{
                  "context" : "prov",
                  "contextType" : "variable",
                  "element" : "entity",
                  "variable" : "entity"
                }],
                "rule" : [{
                  "name" : "setRole",
                  "source" : [{
                    "context" : "obs"
                  }],
                  "target" : [{
                    "context" : "entity",
                    "contextType" : "variable",
                    "element" : "role",
                    "transform" : "copy",
                    "parameter" : [{
                      "valueString" : "source"
                    }]
                  }]
                },
                {
                  "name" : "setWhatId",
                  "source" : [{
                    "context" : "obs"
                  }],
                  "target" : [{
                    "context" : "entity",
                    "contextType" : "variable",
                    "element" : "what",
                    "variable" : "pwhat"
                  }],
                  "dependent" : [{
                    "name" : "setProvenanceFromBundleId",
                    "variable" : ["src", "pwhat"]
                  }]
                }]
              }]
            }]
          }]
        }]
      }]
    }]
  },
  {
    "name" : "setProvenanceFromBundleId",
    "typeMode" : "none",
    "input" : [{
      "name" : "bundle",
      "type" : "input",
      "mode" : "source"
    },
    {
      "name" : "provwhat",
      "type" : "Reference",
      "mode" : "target"
    }],
    "rule" : [{
      "name" : "setWhatId",
      "source" : [{
        "context" : "bundle",
        "element" : "id",
        "variable" : "bundleid"
      }],
      "target" : [{
        "context" : "provwhat",
        "contextType" : "variable",
        "element" : "identifier",
        "variable" : "whatid"
      }],
      "rule" : [{
        "name" : "setWhatIdValue",
        "source" : [{
          "context" : "bundleid"
        }],
        "target" : [{
          "context" : "whatid",
          "contextType" : "variable",
          "element" : "value",
          "transform" : "evaluate",
          "parameter" : [{
            "valueString" : "'Bundle/' & bundleid"
          }]
        }]
      }]
    }]
  }]
}

```
