This markdown file is for AI - see llms.txt

# Abstract - Guia de Implementação do Registro Eletrônico de Prescrição de Medicamentos (REPM) da RNDS v1.0.0

## Abstract

### Introduction

The Implementation Guide for the Electronic Medication Prescription Record (REPM) of the [National Health Data Network (RNDS)](https://www.gov.br/saude/pt-br/composicao/seidigi/rnds) provides guidance for the standardized exchange of medication prescription information in Brazil. It is intended for health authorities at the state, municipal, and Federal District levels, healthcare organizations, software developers, and system integrators responsible for connecting local health information systems to the RNDS. This guide defines the requirements for representing and exchanging REPM documents using the [HL7 FHIR R4 standard](https://hl7.org/fhir/R4/). 

### Contextualization

The RNDS is the Brazilian Ministry of Health's platform for exchanging health information across public and private healthcare services. It supports access to patients' clinical histories, coordination between healthcare providers, and continuity of care, while preserving the privacy, integrity, and auditability of health information. It also enables individuals to access their own health data through the SUS Digital platforms.

The REPM establishes a standardized minimum set of clinical information about medication prescriptions issued during a healthcare encounter. It includes patient identification and, when applicable, the identification of the person responsible for the patient; the clinical reasons for prescribing; the prescribing professional and healthcare establishment; and the prescribed medications, doses, treatment duration, frequency of use, and additional instructions. Standardized medication identification through the Brazilian Medication Ontology (OBM) supports consistent interpretation and processing across health information systems.

This guide presents the REPM information and computational models, including the FHIR profiles, terminology bindings, and document structure required for implementation. It also describes credentialing, authentication, security requirements, and RESTful service operations for submitting and managing prescription records in the RNDS. Validation guidance and examples help integrators assess conformance and prepare their systems for the testing and production environments.

By standardizing the exchange of medication prescription information, the REPM supports safer prescribing, better communication between healthcare providers, and continuity of treatment. It also helps reduce manual data entry and integration effort, while enabling the aggregation and analysis of prescription data to support healthcare management, decision-making, and knowledge generation.

