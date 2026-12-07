# Modelo de Informação - Guia de Implementação do Registro Eletrônico de Prescrição de Medicamentos (REPM) da RNDS v1.0.0

## Modelo de Informação

### Público Alvo

O público-alvo do guia do Registro Eletrônico de Prescrição de Medicamentos (REPM) são os gestores e profissionais ligados aos Estados, Municípios, Distrito Federal, estabelecimentos de saúde e empresas privadas que desenvolvem e fornecem soluções e softwares na área da saúde. Eles são responsáveis por implementar e operar sistemas de interoperabilidade com a RNDS.

Este grupo engloba:

* **Gestores de estabelecimentos de saúde**, que precisam entender os processos de credenciamento e acesso aos serviços da RNDS.
* **Desenvolvedores de software e integradores**, que necessitam das orientações técnicas para garantir a conformidade dos sistemas.
* **Profissionais de saúde e técnicos envolvidos** na transmissão e recepção de informações de prescrição de medicamentos.

### Objetivo

O objetivo desse guia é de orientá-los sobre as especificações técnicas, requisitos de segurança, fluxos de integração e interoperabilidade para o envio e gestão do Registro Eletrônico de Prescrição de Medicamentos (REPM) na plataforma RNDS, promovendo maior qualidade e eficiência na área da saúde.

### Marcos Legais

A [Portaria GM/MS Nº 6.100, de 17 de dezembro de 2024](https://bvsms.saude.gov.br/bvs/saudelegis/gm/2024/prt6100_18_12_2024.html), institui os modelos de informação de Registro Eletrônico da Prescrição de Medicamentos (REPM) e de Registro Eletrônico de Dispensação ou Fornecimento de Medicamentos (REDFM) no âmbito da Rede Nacional de Dados em Saúde (RNDS).

### Modelo de Informação

 O modelo de informação é uma representação conceitual e canônica, onde os elementos referentes a um documento específico são modelados em seções e blocos de dados, com seus respectivos tipos de dados a serem informados. Também são apresentadas as referências para o uso de recursos terminológicos, da seguinte maneira: 

*  **Nível**: indica a relação de dependência do elemento aos demais. Um número maior significa que aquele item depende ou está subordinado ao de número menor e anterior a ele no modelo. Assim, um elemento de nível 2 é subitem de um elemento de nível 1, um de nível 3 é subitem de um de nível 2 e assim sucessivamente; 
*  **Seção/Item**: nome do bloco (seção) ou da informação a ser enviada; 
*  **Tipo de dado**: descreve o tipo de dado a ser preenchido, ou seja, a forma de representar o elemento; 
* **Ocorrência**: descreve o número mínimo e máximo de vezes que o elemento deve/pode ocorrer. Demonstra a obrigatoriedade e a quantidade de ocorrências do elemento:
*  **Conceito/Observações**: conceitua ou esclarece a forma de utilizar o elemento; 
*  **Mapeamento Computacional - FHIR**: relaciona o atributo do Modelo Informacional com o Modelo Computacional no padrão HL7 FHIR. 

### Blocos do Modelo de Informação

 Segue abaixo o modelo de informação para o REPM: 

