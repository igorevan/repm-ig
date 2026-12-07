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
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Composition_ff8b75a1-0f88-4118-ac76-5cce91d85e2f\"> </a><p class=\"res-header-id\"><b>Narrativa gerada: Composition ff8b75a1-0f88-4118-ac76-5cce91d85e2f</b></p><a name=\"ff8b75a1-0f88-4118-ac76-5cce91d85e2f\"> </a><a name=\"hcff8b75a1-0f88-4118-ac76-5cce91d85e2f\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Perfil: <a href=\"StructureDefinition-RNDSRegistroEletronicoPrescricaoMedicamentos.html\">Registro Eletrônico da Prescrição de Medicamentos - REPM</a></p></div><p><b>status</b>: Final</p><p><b>type</b>: <span title=\"Códigos:{http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoDocumento REPM}\">Registro Eletrônico da Prescrição de Medicamento</span></p><p><b>date</b>: 2026-06-15</p><p><b>author</b>: Identifier: <code>http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0</code>/2492555</p><p><b>title</b>: Registro Eletrônico da Prescrição de Medicamentos</p></div>"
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
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Condition_8f1adde5-1d9d-4638-9389-53643121ab2b\"> </a><p class=\"res-header-id\"><b>Narrativa gerada: Condition 8f1adde5-1d9d-4638-9389-53643121ab2b</b></p><a name=\"8f1adde5-1d9d-4638-9389-53643121ab2b\"> </a><a name=\"hc8f1adde5-1d9d-4638-9389-53643121ab2b\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\">Última atualização: 2026-03-25 17:37:55-0300</p><p style=\"margin-bottom: 0px\">Perfil: <a href=\"StructureDefinition-BRProblemaDiagnostico.html\">ProblemaDiagnóstico</a></p></div><p><b>code</b>: <span title=\"Códigos:{http://www.saude.gov.br/fhir/r4/CodeSystem/BRCID10 I10}\">Hipertensão essencial (primária)</span></p><p><b>subject</b>: Identifier: <code>http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0</code>/08228438117</p></div>"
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
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Condition_a94e4d55-51b1-4650-ba6c-bd1bd6ac6d52\"> </a><p class=\"res-header-id\"><b>Narrativa gerada: Condition a94e4d55-51b1-4650-ba6c-bd1bd6ac6d52</b></p><a name=\"a94e4d55-51b1-4650-ba6c-bd1bd6ac6d52\"> </a><a name=\"hca94e4d55-51b1-4650-ba6c-bd1bd6ac6d52\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\">Última atualização: 2026-03-25 17:37:55-0300</p><p style=\"margin-bottom: 0px\">Perfil: <a href=\"StructureDefinition-BRProblemaDiagnostico.html\">ProblemaDiagnóstico</a></p></div><p><b>code</b>: <span title=\"Códigos:{http://www.saude.gov.br/fhir/r4/CodeSystem/BRCIAP2 L18}\">Dores musculares</span></p><p><b>subject</b>: Identifier: <code>http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0</code>/08228438117</p></div>"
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
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"MedicationRequest_ec918ffe-23e1-42bc-8eb4-5f32fc6200d7\"> </a><p class=\"res-header-id\"><b>Narrativa gerada: MedicationRequest ec918ffe-23e1-42bc-8eb4-5f32fc6200d7</b></p><a name=\"ec918ffe-23e1-42bc-8eb4-5f32fc6200d7\"> </a><a name=\"hcec918ffe-23e1-42bc-8eb4-5f32fc6200d7\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Perfil: <a href=\"StructureDefinition-RNDSPrescricaoMedicamento.html\">Prescrição de Medicamento - RNDS</a></p></div><p><b>identifier</b>: <code>http://www.saude.gov.br/fhir/r4/NamingSystem/prescription-item-id</code>/ec918ffe-23e1-42bc-8eb4-5f32fc6200d7</p><p><b>status</b>: Active</p><p><b>intent</b>: Order</p><p><b>category</b>: <span title=\"Códigos:{http://terminology.hl7.org/CodeSystem/medicationrequest-category community}\">Community</span></p><p><b>medication</b>: <a href=\"Bundle-example-repm-01-sucesso.html#urn-uuid-2128aca6-3538-4a70-afbf-a383b27ccd9c\">Medication Acetilcisteína 600mg Comprimido efervescente</a></p><p><b>subject</b>: Identifier: <code>http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0</code>/08228438117</p><p><b>supportingInformation</b>: Identifier: <code>http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0</code>/18243951083</p><p><b>authoredOn</b>: 2026-06-15 07:21:52-0300</p><p><b>requester</b>: <a href=\"Bundle-example-repm-01-sucesso.html#urn-uuid-6d8d2486-0d15-4e6d-bd63-a732eb9f80e0\">Anonymous Practitioner (Tax ID number: 05507028141): MEDICO DA ESTRATEGIA DE SAUDE DA FAMILIA at Unnamed Organization (https://saude.gov.br/sid/cnes#2492555)</a></p><p><b>groupIdentifier</b>: <code>http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-3061</code>/ae2f417f-963d-460a-ab7a-68d7285cb5c3</p><blockquote><p><b>dosageInstruction</b></p><p><b>text</b>: Posologia: 1 comprimido, pela noite.</p><p><b>timing</b>: Contagem 1  times, Noite, Uma vez</p><p><b>route</b>: <span title=\"Códigos:{http://www.saude.gov.br/fhir/r4/CodeSystem/BRViaAdministracao 10907}\">Oral</span></p><h3>DoseAndRates</h3><table class=\"grid\"><tr><td style=\"display: none\">-</td><td><b>Dose[x]</b></td></tr><tr><td style=\"display: none\">*</td><td>1.0 Comprimido<span style=\"background: LightGoldenRodYellow\"> (Detalhes: Unidade de Medida código19 = 'Comprimido')</span></td></tr></table></blockquote><h3>DispenseRequests</h3><table class=\"grid\"><tr><td style=\"display: none\">-</td><td><b>ValidityPeriod</b></td><td><b>Quantity</b></td></tr><tr><td style=\"display: none\">*</td><td>2026-06-15 00:00:00+0000 --&gt; 2026-06-24 00:00:00+0000</td><td>10</td></tr></table></div>"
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
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Medication_2128aca6-3538-4a70-afbf-a383b27ccd9c\"> </a><p class=\"res-header-id\"><b>Narrativa gerada: Medication 2128aca6-3538-4a70-afbf-a383b27ccd9c</b></p><a name=\"2128aca6-3538-4a70-afbf-a383b27ccd9c\"> </a><a name=\"hc2128aca6-3538-4a70-afbf-a383b27ccd9c\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Perfil: <a href=\"StructureDefinition-RNDSMedicamento.html\">Medicamento</a></p></div><p><b>code</b>: <span title=\"Códigos:{http://www.saude.gov.br/fhir/r4/CodeSystem/BRObmVMP @brasil24441574805}\">Dimesilato de Lisdexanfetamina 30mg Cápsula</span></p><p><b>form</b>: <span title=\"Códigos:{http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida 19}\">Comprimido</span></p></div>"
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
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"MedicationRequest_5923026f-c64b-42b7-81b8-c282c7822828\"> </a><p class=\"res-header-id\"><b>Narrativa gerada: MedicationRequest 5923026f-c64b-42b7-81b8-c282c7822828</b></p><a name=\"5923026f-c64b-42b7-81b8-c282c7822828\"> </a><a name=\"hc5923026f-c64b-42b7-81b8-c282c7822828\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Perfil: <a href=\"StructureDefinition-RNDSPrescricaoMedicamento.html\">Prescrição de Medicamento - RNDS</a></p></div><p><b>identifier</b>: <code>http://www.saude.gov.br/fhir/r4/NamingSystem/prescription-item-id</code>/5923026f-c64b-42b7-81b8-c282c7822828</p><p><b>status</b>: Active</p><p><b>intent</b>: Order</p><p><b>category</b>: <span title=\"Códigos:{http://terminology.hl7.org/CodeSystem/medicationrequest-category community}\">Community</span></p><p><b>medication</b>: <a href=\"Bundle-example-repm-01-sucesso.html#urn-uuid-caeae3db-3336-4d2d-b66c-502a062007b4\">Medication Dimesilato de Lisdexanfetamina 30mg Cápsula</a></p><p><b>subject</b>: Identifier: <code>http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0</code>/08228438117</p><p><b>supportingInformation</b>: Identifier: <code>http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0</code>/18243951083</p><p><b>authoredOn</b>: 2026-06-15 07:21:52-0300</p><p><b>requester</b>: <a href=\"Bundle-example-repm-01-sucesso.html#urn-uuid-6d8d2486-0d15-4e6d-bd63-a732eb9f80e0\">Anonymous Practitioner (Tax ID number: 05507028141): MEDICO DA ESTRATEGIA DE SAUDE DA FAMILIA at Unnamed Organization (https://saude.gov.br/sid/cnes#2492555)</a></p><p><b>groupIdentifier</b>: <code>http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-3061</code>/ae2f417f-963d-460a-ab7a-68d7285cb5c3</p><blockquote><p><b>dosageInstruction</b></p><p><b>text</b>: Posologia: 1 comprimido, a cada 12 horas.</p><p><b>timing</b>: Contagem 1  times, Uma vez</p><p><b>route</b>: <span title=\"Códigos:{http://www.saude.gov.br/fhir/r4/CodeSystem/BRViaAdministracao 10907}\">Oral</span></p><h3>DoseAndRates</h3><table class=\"grid\"><tr><td style=\"display: none\">-</td><td><b>Dose[x]</b></td></tr><tr><td style=\"display: none\">*</td><td>1.0 Comprimido<span style=\"background: LightGoldenRodYellow\"> (Detalhes: Unidade de Medida código19 = 'Comprimido')</span></td></tr></table></blockquote><h3>DispenseRequests</h3><table class=\"grid\"><tr><td style=\"display: none\">-</td><td><b>ValidityPeriod</b></td><td><b>Quantity</b></td></tr><tr><td style=\"display: none\">*</td><td>2026-06-15 00:00:00+0000 --&gt; 2026-06-19 00:00:00+0000</td><td>10</td></tr></table></div>"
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
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Medication_caeae3db-3336-4d2d-b66c-502a062007b4\"> </a><p class=\"res-header-id\"><b>Narrativa gerada: Medication caeae3db-3336-4d2d-b66c-502a062007b4</b></p><a name=\"caeae3db-3336-4d2d-b66c-502a062007b4\"> </a><a name=\"hccaeae3db-3336-4d2d-b66c-502a062007b4\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Perfil: <a href=\"StructureDefinition-RNDSMedicamento.html\">Medicamento</a></p></div><p><b>code</b>: <span title=\"Códigos:{http://www.saude.gov.br/fhir/r4/CodeSystem/BRObmVMP @brasil27983500460}\">Acetilcisteína 600mg Comprimido efervescente</span></p><p><b>form</b>: <span title=\"Códigos:{http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida 19}\">Comprimido</span></p></div>"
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
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"MedicationRequest_9da5eb87-f7a6-4ca1-ac8a-830e03d61a60\"> </a><p class=\"res-header-id\"><b>Narrativa gerada: MedicationRequest 9da5eb87-f7a6-4ca1-ac8a-830e03d61a60</b></p><a name=\"9da5eb87-f7a6-4ca1-ac8a-830e03d61a60\"> </a><a name=\"hc9da5eb87-f7a6-4ca1-ac8a-830e03d61a60\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Perfil: <a href=\"StructureDefinition-RNDSPrescricaoMedicamento.html\">Prescrição de Medicamento - RNDS</a></p></div><p><b>identifier</b>: <code>http://www.saude.gov.br/fhir/r4/NamingSystem/prescription-item-id</code>/5923026f-c64b-42b7-81b8-c282c7822828</p><p><b>status</b>: Active</p><p><b>intent</b>: Order</p><p><b>category</b>: <span title=\"Códigos:{http://terminology.hl7.org/CodeSystem/medicationrequest-category community}\">Community</span></p><p><b>medication</b>: <a href=\"Bundle-example-repm-01-sucesso.html#urn-uuid-6b4d738a-6de7-4f5d-92b1-23512f4555e9\">Medication Dipirona Monoidratada 500mg comprimido</a></p><p><b>subject</b>: Identifier: <code>http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0</code>/08228438117</p><p><b>supportingInformation</b>: Identifier: <code>http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0</code>/18243951083</p><p><b>authoredOn</b>: 2026-06-15 07:21:52-0300</p><p><b>requester</b>: <a href=\"Bundle-example-repm-01-sucesso.html#urn-uuid-6d8d2486-0d15-4e6d-bd63-a732eb9f80e0\">Anonymous Practitioner (Tax ID number: 05507028141): MEDICO DA ESTRATEGIA DE SAUDE DA FAMILIA at Unnamed Organization (https://saude.gov.br/sid/cnes#2492555)</a></p><p><b>groupIdentifier</b>: <code>http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-3061</code>/ae2f417f-963d-460a-ab7a-68d7285cb5c3</p><blockquote><p><b>dosageInstruction</b></p><p><b>text</b>: Posologia: 1 comprimido, a cada 6 horas.</p><p><b>patientInstruction</b>: SE DOR OU FEBRE.</p><p><b>timing</b>: Contagem 1  times, Uma vez</p><p><b>route</b>: <span title=\"Códigos:{http://www.saude.gov.br/fhir/r4/CodeSystem/BRViaAdministracao 10907}\">Oral</span></p><h3>DoseAndRates</h3><table class=\"grid\"><tr><td style=\"display: none\">-</td><td><b>Dose[x]</b></td></tr><tr><td style=\"display: none\">*</td><td>1.0 Comprimido<span style=\"background: LightGoldenRodYellow\"> (Detalhes: Unidade de Medida código19 = 'Comprimido')</span></td></tr></table></blockquote><h3>DispenseRequests</h3><table class=\"grid\"><tr><td style=\"display: none\">-</td><td><b>ValidityPeriod</b></td><td><b>Quantity</b></td></tr><tr><td style=\"display: none\">*</td><td>2026-06-15 00:00:00+0000 --&gt; 2026-06-19 00:00:00+0000</td><td>10</td></tr></table></div>"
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
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Medication_6b4d738a-6de7-4f5d-92b1-23512f4555e9\"> </a><p class=\"res-header-id\"><b>Narrativa gerada: Medication 6b4d738a-6de7-4f5d-92b1-23512f4555e9</b></p><a name=\"6b4d738a-6de7-4f5d-92b1-23512f4555e9\"> </a><a name=\"hc6b4d738a-6de7-4f5d-92b1-23512f4555e9\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Perfil: <a href=\"StructureDefinition-RNDSMedicamento.html\">Medicamento</a></p></div><p><b>code</b>: <span title=\"Códigos:{http://www.saude.gov.br/fhir/r4/CodeSystem/BRObmVMP @brasil20832536006}\">Dipirona Monoidratada 500mg comprimido</span></p><p><b>form</b>: <span title=\"Códigos:{http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida 19}\">Comprimido</span></p></div>"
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
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"PractitionerRole_6d8d2486-0d15-4e6d-bd63-a732eb9f80e0\"> </a><p class=\"res-header-id\"><b>Narrativa gerada: PractitionerRole 6d8d2486-0d15-4e6d-bd63-a732eb9f80e0</b></p><a name=\"6d8d2486-0d15-4e6d-bd63-a732eb9f80e0\"> </a><a name=\"hc6d8d2486-0d15-4e6d-bd63-a732eb9f80e0\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Perfil: <a href=\"StructureDefinition-RNDSLotacaoProfissional.html\">RNDSLotacaoProfissional</a></p></div><p style=\"border: 1px #661aff solid; background-color: #e6e6ff; padding: 10px;\">Anonymous Practitioner (Tax ID number: 05507028141): MEDICO DA ESTRATEGIA DE SAUDE DA FAMILIA at Unnamed Organization (https://saude.gov.br/sid/cnes#2492555)</p><hr/><table class=\"grid\"><tr><td style=\"background-color: #f3f5da\" title=\"O registo está ativo\">Ativo:</td><td colspan=\"3\">true</td></tr><tr><td style=\"background-color: #f3f5da\" title=\"The practitioner who is able to provide the services in this role\">Practitioner:</td><td colspan=\"3\"><a href=\"Bundle-example-repm-01-sucesso.html#urn-uuid-d22b4781-92d0-42be-82ed-4f8c7a285e2c\">Anonymous Practitioner (Tax ID number: 05507028141)</a></td></tr><tr><td style=\"background-color: #f3f5da\" title=\"The organization where the practitioner performs the roles\">Organization:</td><td colspan=\"3\"><a href=\"Bundle-example-repm-01-sucesso.html#urn-uuid-a21d5e5b-9443-4b5f-8b6e-866317682293\">Unnamed Organization (https://saude.gov.br/sid/cnes#2492555)</a></td></tr><tr><td style=\"background-color: #f3f5da\" title=\"Roles which this practitioner is authorized to perform for the organization\">Role:</td><td colspan=\"3\"><span title=\"Códigos:{http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO 225142}\">MEDICO DA ESTRATEGIA DE SAUDE DA FAMILIA</span></td></tr></table></div>"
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
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Practitioner_d22b4781-92d0-42be-82ed-4f8c7a285e2c\"> </a><p class=\"res-header-id\"><b>Narrativa gerada: Practitioner d22b4781-92d0-42be-82ed-4f8c7a285e2c</b></p><a name=\"d22b4781-92d0-42be-82ed-4f8c7a285e2c\"> </a><a name=\"hcd22b4781-92d0-42be-82ed-4f8c7a285e2c\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Perfil: <a href=\"StructureDefinition-RNDSProfissional.html\">Profissional RNDS</a></p></div><p style=\"border: 1px #661aff solid; background-color: #e6e6ff; padding: 10px;\">Anonymous Practitioner (Tax ID number: 05507028141)</p><hr/><table class=\"grid\"><tr><td style=\"background-color: #f3f5da\" title=\"O registo está ativo\">Ativo:</td><td colspan=\"3\">true</td></tr><tr><td style=\"background-color: #f3f5da\" title=\"Other Id (see the one above)\">Other Id:</td><td colspan=\"3\">Temporary Medical Record Number/31248</td></tr></table></div>"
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
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Organization_a21d5e5b-9443-4b5f-8b6e-866317682293\"> </a><p class=\"res-header-id\"><b>Narrativa gerada: Organization a21d5e5b-9443-4b5f-8b6e-866317682293</b></p><a name=\"a21d5e5b-9443-4b5f-8b6e-866317682293\"> </a><a name=\"hca21d5e5b-9443-4b5f-8b6e-866317682293\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Perfil: <a href=\"StructureDefinition-RNDSEstabelecimentoSaude.html\">Estabelecimento de Saúde RNDS</a></p></div><p style=\"border: 1px #661aff solid; background-color: #e6e6ff; padding: 10px;\">Unnamed Organization (https://saude.gov.br/sid/cnes#2492555)</p><hr/><table class=\"grid\"><tr><td style=\"background-color: #f3f5da\" title=\"O registo está ativo\">Ativo:</td><td colspan=\"3\">true</td></tr></table></div>"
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
