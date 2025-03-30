# Estimativa baseada em Pontos por UC


# UC-01: Cadastrar no aplicativo

| Tipo de iteração| Descrição | Valor |
|----------|----------|----------|
| Complexa | Interface para o paciente cadastrar-se no aplicativo | 3 |
|  |                                                              | Total = 3 |


| Regras de negócio| Descrição | Valor |
|----------|----------|----------|
| Média | RN01 - O paciente deve obrigatoriamente informar o nome completo, CPF, CEP, e criar um login e senha para poder acessar o aplicativo. <br> RN02 - O e-mail para cadastro de novos pacientes deve ser único no sistema.| 2 |


| Entidades | Descrição | Valor |
|----------|----------|----------|
| Simples | Paciente | 1 |

| Tipo de manipulação de dados | Descrição | Valor |
|----------|----------|----------|
| Média | Criar o cadastro do paciente | 2 |


# UC-02: Logar no aplicativo

| Tipo de iteração| Descrição | Valor |
|----------|----------|----------|
| Complexa | Interface para o paciente logar-se no aplicativo | 3 |
|  |                                                          | Total = 3 |

| Regras de negócio| Descrição | Valor |
|----------|----------|----------|
| Simples | RN03 - O paciente previamente deve ter realizado um cadastro no aplicativo para poder acessá-lo.| 1 |

| Entidades | Descrição | Valor |
|----------|----------|----------|
| Simples | Paciente | 1 |

| Tipo de manipulação de dados | Descrição | Valor |
|----------|----------|----------|
| Simples | Valida os dados preenchidos pelo paciente e realiza a leitura dos dados já cadastrados no sistema. | 1 |





# Estimativas baseadas em PUC

| Casos de Uso| Tipo de iteração |Regras de Negócio |Entidades|Tipos de Manipulação|Total PNAs|Coeficiente|PA|DA|PUC|
|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| UC-01: Cadastrar no aplicativo | 3 (complexa) |  | 1 | 2 |  | | | | |
| UC-02: Logar no aplicativo | 3 (complexa) |  | 1 | 1 |  | | | | |
| UC-03: Enviar receituário médico | 3 (complexa) |  | 1 | 1 |  | | | | |
| UC-04: Comparar preços com diferentes farmácias | 1 (simples) |  | 2 | 1 | | | | | |
| UC-05: Adicionar um item ao carrinho |  |  |  |  |  |  |  |  |  |
| UC-06: Selecionar uma opção de frete |  |  |  |  |  |  |  |  |  |
| UC-07: Realizar o pagamento |  |  |  |  |  |  |  |  |  |