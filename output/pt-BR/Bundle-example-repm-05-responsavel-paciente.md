This markdown file is for AI - see llms.txt

# Bundle 5 de exemplo do REPM - Guia de Implementação do Registro Eletrônico de Prescrição de Medicamentos (REPM) da RNDS v1.0.0

## Exemplo Bundle: Bundle 5 de exemplo do REPM



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "example-repm-05-responsavel-paciente",
  "identifier" : {
    "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-12345",
    "value" : "36646634-dc6c-44dc-af3b-69813c74ae15"
  },
  "type" : "document",
  "timestamp" : "2026-06-15T07:21:52.321-03:00",
  "entry" : [{
    "fullUrl" : "urn:uuid:ff8b75a1-0f88-4118-ac76-5cce91d85e2f",
    "resource" : {
      "resourceType" : "Composition",
      "id" : "ff8b75a1-0f88-4118-ac76-5cce91d85e2f",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSRegistroEletronicoPrescricaoMedicamentos"]
      },
      "status" : "final",
      "type" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoDocumento",
          "code" : "REPM"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "08228438117"
        }
      },
      "date" : "2026-06-15",
      "author" : [{
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
          "value" : "2492555"
        }
      }],
      "title" : "Registro Eletrônico da Prescrição de Medicamentos",
      "section" : [{
        "title" : "Motivo(s) da Prescrição",
        "code" : {
          "coding" : [{
            "system" : "http://loinc.org",
            "code" : "75310-3"
          }]
        },
        "entry" : [{
          "reference" : "urn:uuid:8f1adde5-1d9d-4638-9389-53643121ab2b"
        },
        {
          "reference" : "urn:uuid:a94e4d55-51b1-4650-ba6c-bd1bd6ac6d52"
        }]
      },
      {
        "title" : "Medicamentos Prescritos",
        "code" : {
          "coding" : [{
            "system" : "http://loinc.org",
            "code" : "57828-6"
          }]
        },
        "entry" : [{
          "reference" : "urn:uuid:ec918ffe-23e1-42bc-8eb4-5f32fc6200d7"
        },
        {
          "reference" : "urn:uuid:5923026f-c64b-42b7-81b8-c282c7822828"
        },
        {
          "reference" : "urn:uuid:9da5eb87-f7a6-4ca1-ac8a-830e03d61a60"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:8f1adde5-1d9d-4638-9389-53643121ab2b",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "8f1adde5-1d9d-4638-9389-53643121ab2b",
      "meta" : {
        "lastUpdated" : "2026-03-25T17:37:55-03:00",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProblemaDiagnostico"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCID10",
          "code" : "I10"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "08228438117"
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:a94e4d55-51b1-4650-ba6c-bd1bd6ac6d52",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "a94e4d55-51b1-4650-ba6c-bd1bd6ac6d52",
      "meta" : {
        "lastUpdated" : "2026-03-25T17:37:55-03:00",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProblemaDiagnostico"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCIAP2",
          "code" : "L18"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "08228438117"
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:ec918ffe-23e1-42bc-8eb4-5f32fc6200d7",
    "resource" : {
      "resourceType" : "MedicationRequest",
      "id" : "ec918ffe-23e1-42bc-8eb4-5f32fc6200d7",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSPrescricaoMedicamento"]
      },
      "identifier" : [{
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/prescription-item-id",
        "value" : "ec918ffe-23e1-42bc-8eb4-5f32fc6200d7"
      }],
      "status" : "active",
      "intent" : "order",
      "category" : [{
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/medicationrequest-category",
          "code" : "community"
        }]
      }],
      "medicationReference" : {
        "reference" : "urn:uuid:2128aca6-3538-4a70-afbf-a383b27ccd9c"
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "08228438117"
        }
      },
      "supportingInformation" : [{
        "id" : "responsible-for-the-patient",
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "18243951083"
        }
      }],
      "authoredOn" : "2026-06-15T07:21:52.321-03:00",
      "requester" : {
        "reference" : "urn:uuid:6d8d2486-0d15-4e6d-bd63-a732eb9f80e0"
      },
      "groupIdentifier" : {
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-3061",
        "value" : "ae2f417f-963d-460a-ab7a-68d7285cb5c3"
      },
      "dosageInstruction" : [{
        "text" : "Posologia: 1 comprimido, pela noite.",
        "timing" : {
          "repeat" : {
            "count" : 1,
            "countMax" : 10,
            "frequency" : 1,
            "when" : ["NIGHT"]
          }
        },
        "route" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRViaAdministracao",
            "code" : "10907"
          }]
        },
        "doseAndRate" : [{
          "doseQuantity" : {
            "value" : 1.0,
            "unit" : "Comprimido",
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
            "code" : "19"
          }
        }]
      }],
      "dispenseRequest" : {
        "validityPeriod" : {
          "start" : "2026-06-15T00:00:00Z",
          "end" : "2026-06-24T00:00:00Z"
        },
        "quantity" : {
          "value" : 10
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:2128aca6-3538-4a70-afbf-a383b27ccd9c",
    "resource" : {
      "resourceType" : "Medication",
      "id" : "2128aca6-3538-4a70-afbf-a383b27ccd9c",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSMedicamento"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRObmVMP",
          "code" : "@brasil24441574805"
        }]
      },
      "form" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
          "code" : "19"
        }]
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:5923026f-c64b-42b7-81b8-c282c7822828",
    "resource" : {
      "resourceType" : "MedicationRequest",
      "id" : "5923026f-c64b-42b7-81b8-c282c7822828",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSPrescricaoMedicamento"]
      },
      "identifier" : [{
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/prescription-item-id",
        "value" : "5923026f-c64b-42b7-81b8-c282c7822828"
      }],
      "status" : "active",
      "intent" : "order",
      "category" : [{
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/medicationrequest-category",
          "code" : "community"
        }]
      }],
      "medicationReference" : {
        "reference" : "urn:uuid:caeae3db-3336-4d2d-b66c-502a062007b4"
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "08228438117"
        }
      },
      "supportingInformation" : [{
        "id" : "responsible-for-the-patient",
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "18243951083"
        }
      }],
      "authoredOn" : "2026-06-15T07:21:52.321-03:00",
      "requester" : {
        "reference" : "urn:uuid:6d8d2486-0d15-4e6d-bd63-a732eb9f80e0"
      },
      "groupIdentifier" : {
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-3061",
        "value" : "ae2f417f-963d-460a-ab7a-68d7285cb5c3"
      },
      "dosageInstruction" : [{
        "text" : "Posologia: 1 comprimido, a cada 12 horas.",
        "timing" : {
          "repeat" : {
            "count" : 1,
            "countMax" : 10,
            "frequency" : 1
          }
        },
        "route" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRViaAdministracao",
            "code" : "10907"
          }]
        },
        "doseAndRate" : [{
          "doseQuantity" : {
            "value" : 1.0,
            "unit" : "Comprimido",
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
            "code" : "19"
          }
        }]
      }],
      "dispenseRequest" : {
        "validityPeriod" : {
          "start" : "2026-06-15T00:00:00Z",
          "end" : "2026-06-19T00:00:00Z"
        },
        "quantity" : {
          "value" : 10
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:caeae3db-3336-4d2d-b66c-502a062007b4",
    "resource" : {
      "resourceType" : "Medication",
      "id" : "caeae3db-3336-4d2d-b66c-502a062007b4",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSMedicamento"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRObmVMP",
          "code" : "@brasil27983500460"
        }]
      },
      "form" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
          "code" : "19"
        }]
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:9da5eb87-f7a6-4ca1-ac8a-830e03d61a60",
    "resource" : {
      "resourceType" : "MedicationRequest",
      "id" : "9da5eb87-f7a6-4ca1-ac8a-830e03d61a60",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSPrescricaoMedicamento"]
      },
      "identifier" : [{
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/prescription-item-id",
        "value" : "5923026f-c64b-42b7-81b8-c282c7822828"
      }],
      "status" : "active",
      "intent" : "order",
      "category" : [{
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/medicationrequest-category",
          "code" : "community"
        }]
      }],
      "medicationReference" : {
        "reference" : "urn:uuid:6b4d738a-6de7-4f5d-92b1-23512f4555e9"
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "08228438117"
        }
      },
      "supportingInformation" : [{
        "id" : "responsible-for-the-patient",
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "18243951083"
        }
      }],
      "authoredOn" : "2026-06-15T07:21:52.321-03:00",
      "requester" : {
        "reference" : "urn:uuid:6d8d2486-0d15-4e6d-bd63-a732eb9f80e0"
      },
      "groupIdentifier" : {
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-3061",
        "value" : "ae2f417f-963d-460a-ab7a-68d7285cb5c3"
      },
      "dosageInstruction" : [{
        "text" : "Posologia: 1 comprimido, a cada 6 horas.",
        "patientInstruction" : "SE DOR OU FEBRE.",
        "timing" : {
          "repeat" : {
            "count" : 1,
            "countMax" : 20,
            "frequency" : 1
          }
        },
        "route" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRViaAdministracao",
            "code" : "10907"
          }]
        },
        "doseAndRate" : [{
          "doseQuantity" : {
            "value" : 1.0,
            "unit" : "Comprimido",
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
            "code" : "19"
          }
        }]
      }],
      "dispenseRequest" : {
        "validityPeriod" : {
          "start" : "2026-06-15T00:00:00Z",
          "end" : "2026-06-19T00:00:00Z"
        },
        "quantity" : {
          "value" : 10
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:6b4d738a-6de7-4f5d-92b1-23512f4555e9",
    "resource" : {
      "resourceType" : "Medication",
      "id" : "6b4d738a-6de7-4f5d-92b1-23512f4555e9",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSMedicamento"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRObmVMP",
          "code" : "@brasil20832536006"
        }]
      },
      "form" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
          "code" : "19"
        }]
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:6d8d2486-0d15-4e6d-bd63-a732eb9f80e0",
    "resource" : {
      "resourceType" : "PractitionerRole",
      "id" : "6d8d2486-0d15-4e6d-bd63-a732eb9f80e0",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSLotacaoProfissional"]
      },
      "active" : true,
      "practitioner" : {
        "reference" : "urn:uuid:d22b4781-92d0-42be-82ed-4f8c7a285e2c"
      },
      "organization" : {
        "reference" : "urn:uuid:a21d5e5b-9443-4b5f-8b6e-866317682293"
      },
      "code" : [{
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
          "code" : "225142"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:d22b4781-92d0-42be-82ed-4f8c7a285e2c",
    "resource" : {
      "resourceType" : "Practitioner",
      "id" : "d22b4781-92d0-42be-82ed-4f8c7a285e2c",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSProfissional"]
      },
      "identifier" : [{
        "type" : {
          "coding" : [{
            "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code" : "TAX"
          }]
        },
        "system" : "https://saude.gov.br/sid/cpf",
        "value" : "05507028141"
      },
      {
        "type" : {
          "coding" : [{
            "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code" : "MRT"
          }]
        },
        "system" : "https://saude.gov.br/sid/rms",
        "value" : "31248"
      }],
      "active" : true
    }
  },
  {
    "fullUrl" : "urn:uuid:a21d5e5b-9443-4b5f-8b6e-866317682293",
    "resource" : {
      "resourceType" : "Organization",
      "id" : "a21d5e5b-9443-4b5f-8b6e-866317682293",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSEstabelecimentoSaude"]
      },
      "identifier" : [{
        "system" : "https://saude.gov.br/sid/cnes",
        "value" : "2492555"
      }],
      "active" : true
    }
  }],
  "signature" : {
    "type" : [{
      "system" : "urn:iso-astm:E1762-95:2013",
      "code" : "1.2.840.10065.1.12.1.1",
      "display" : "Author's Signature"
    }],
    "when" : "2026-03-25T19:29:56.888Z",
    "who" : {
      "display" : "Certificado Digital IntegraICP"
    },
    "data" : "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"
  }
}

```
