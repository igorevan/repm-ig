This markdown file is for AI - see llms.txt

# Modelo Computacional - Guia de Implementação do Registro Eletrônico de Prescrição de Medicamentos (REPM) da RNDS v1.0.0

## Modelo Computacional

### Modelo Computacional

 Para a modelagem do modelo computacional do Registro Eletrônico de Prescrição de Medicamentos (REPM), foram mapeados os campos do Modelo de Informação (MI) aos recursos do [FHIR R4](https://hl7.org/fhir/R4/). Assim, foi realizada a modelagem fechada dos perfis de modo a atender o contexto nacional.

Foi criado um [Projeto Rede Nacional de Dados em Saúde](https://simplifier.net/redenacionaldedadosemsaude/), na plataforma [SIMPLIFIER.NET](https://simplifier.net/), para a publicação e distribuição dos perfis relacionados aos documentos computacionais em produção na rede.

### Bundle de Envio do REPM

O diagrama abaixo apresenta o pacote *Bundle* no qual é condensado o REPM, referenciando todos os dados relevantes para caracterizar um Registro Eletrônico de Prescrição de Medicamentos.

 **Figura 1 - Diagrama do *Bundle* do REPM** 

### Recursos FHIR

 O modelo computacional do REPM é definido pelo perfil [ RNDSRegistroEletronicoPrescricaoMedicamentos](StructureDefinition-RNDSRegistroEletronicoPrescricaoMedicamentos.md) [`Composition`] e os demais Recursos FHIR apresentados abaixo.

| | |
| :--- | :--- |
| Composition | `[RNDSRegistroEletronicoPrescricaoMedicamentos](StructureDefinition-RNDSRegistroEletronicoPrescricaoMedicamentos.md)` |
| MedicationRequest | `[RNDSPrescricaoMedicamento](StructureDefinition-RNDSPrescricaoMedicamento.md)` |
| Medication | `[RNDSMedicamento](StructureDefinition-RNDSMedicamento.md)` |
| Condition | `[BRProblemaDiagnostico](StructureDefinition-BRProblemaDiagnostico.md)` |
| PractitionerRole | `[RNDSLotacaoProfissional](StructureDefinition-RNDSLotacaoProfissional.md)` |
| Practitioner | `[RNDSProfissional](StructureDefinition-RNDSProfissional.md)` |
| Organization | `[RNDSEstabelecimentoSaude](StructureDefinition-RNDSEstabelecimentoSaude.md)` |

Perfis dos tipos *ValueSet* e *CodeSystem* estão associados a recursos terminológicos. No contexto do REPM e nos domínios utilizados, foram criados *CodeSystems* específicos definidos pelo [Comitê Gestor de Saúde Digital (CGSD)](https://www.gov.br/saude/pt-br/acesso-a-informacao/participacao-social/conselhos-e-orgaos-colegiados/cgsd).

Vale destacar que os perfis terminológicos podem passar por atualizações e versionamentos com periodicidade específica de cada domínio, por isso é importante acompanhar a disponibilização dessas atualizações no projeto [RNDS no Simplifier](https://simplifier.net/redenacionaldedadosemsaude). 

Note que na estrutura dos perfis há elementos com bindings para *ValueSets* que apontam para *CodeSystems*. Já no JSON (`Bundle`), o elemento “*system*” sempre indicará os *CodeSystems* relacionados aos códigos (“*value*”) indicados pelo integrador (autor do registro).

