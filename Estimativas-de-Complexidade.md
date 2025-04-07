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


# UC-03: Enviar receituário médico

| Tipo de iteração| Descrição | Valor |
|----------|----------|----------|
| Complexa | Interface que exibe um alerta solicitando o envio do receituário médico caso seja adicionado um medicamento que exija prescrição. | 3 |
|  |                                                          | Total = 3 |

| Regras de negócio| Descrição | Valor |
|----------|----------|----------|
| Média | RN04 - O receituário médico deve obrigatoriamente conter: Nome completo do médico e do paciente, CRM do médico, data de emissão, medicamentos prescritos e assinatura do médico. <br> RN05 - O receituário médico permanecerá salvo no nosso sistema por um período de 6 meses.| 2 |

| Entidades | Descrição | Valor |
|----------|----------|----------|
| Simples | Paciente | 1 |


| Tipo de manipulação de dados | Descrição | Valor |
|----------|----------|----------|
| Simples | Lê e valida o receituário médico enviado pelo paciente | 1 |


# UC-04: Comparar preços

| Tipo de iteração| Descrição | Valor |
|----------|----------|----------|
| Simples  | API de farmácias parceiras | 1 |
| Complexa | Interface para o paciente verificar o preço do medicamento em diferentes farmácias | 3 |
|  |  | Total = 4 |

| Regras de negócio| Descrição | Valor |
|----------|----------|----------|
| Média | RN06 - Os preços dos medicamentos devem ser atualizados periodicamente por meio da integração com a API das farmácias parceiras. <br> RN07 - O sistema deve informar o nome das farmácias que possuem o medicamento, juntamente com o preço.| 2 |

| Entidades | Descrição | Valor |
|----------|----------|----------|
| Média | Paciente e API farmácias | 2 |

| Tipo de manipulação de dados | Descrição | Valor |
|----------|----------|----------|
| Média | Criar cada registro de medicamento a partir de seu nome e valor. | 2 |

# UC-05: Adicionar medicamentos ao carrinho

| Tipo de iteração| Descrição | Valor |
|----------|----------|----------|
| Complexa | Interface para o paciente adicionar os medicamentos em seu carrinho de compra. | 3 |
|  |                                                                                        | Total = 3 |

| Regras de negócio| Descrição | Valor |
|----------|----------|----------|
| Média | RN08 - O carrinho pode conter medicamentos que são vendidos em diferentes farmácias, porém o sistema separará os pedidos por farmácias. <br> RN09 - O carrinho do paciente será salvo por 7 dias. <br> RN10 - Medicamentos que exigem apresentação de receituário médico só serão adicionados mediante o envio e aprovação da receita correspondente.| 2 |

| Entidades | Descrição | Valor |
|----------|----------|----------|
| Simples | Paciente  | 1 |

| Tipo de manipulação de dados | Descrição | Valor |
|----------|----------|----------|
| Complexa | O paciente pode atualizar a quantidade de itens em seu carrinho de compra. | 3 |

# UC-06: Selecionar frete

| Tipo de iteração| Descrição | Valor |
|----------|----------|----------|
| Simples  | API Loggi | 1 |
| Complexa | Interface para o paciente escolher ou cadastrar um novo endereço de entrega. | 3 |
|  |                                                                                      | Total = 4 |

| Regras de negócio| Descrição | Valor |
|----------|----------|----------|
| Média | RN11 - O paciente poderá selecionar, editar ou cadastrar um novo endereço de entrega quando clicar no botão de finalizar a compra. <br> RN12 - Para cada opção de frete disponível o sistema deve exibir o valor do frete e o prazo estimado de entrega. <br> RN13 - O cálculo do frete será calculado via API da Loggi.| 2 |

| Entidades | Descrição | Valor |
|----------|----------|----------|
| Média | Paciente e API Loggi | 2 |

| Tipo de manipulação de dados | Descrição | Valor |
|----------|----------|----------|
| Simples | O sistema irá ler e identificar o endereço fornecido pelo paciente. | 1 |

# UC-07: Realizar pagamento 

| Tipo de iteração| Descrição | Valor |
|----------|----------|----------|
| Simples  | API PagSeguro | 1 |
| Complexa | Interface para o paciente finalizar a compra. | 3 |
|  |                                                       | Total = 4 |   

 
| Regras de negócio| Descrição | Valor |
|----------|----------|----------|
| Simples | RN14 - O pagamento pode ser feito via cartão de crédito, débito ou Pix, via API PagSeguro. | 1 |


| Entidades | Descrição | Valor |
|----------|----------|----------|
| Média | Paciente e API PagSeguro | 2 |

| Tipo de manipulação de dados | Descrição | Valor |
|----------|----------|----------|
| Simples | A API PagSeguro lê as informações fornecidas pelo paciente e realiza o pagamento. | 1 |


# Estimativas baseadas em PUC

| Casos de Uso| Tipo de iteração |Regras de Negócio |Entidades|Tipos de Manipulação|Total PNAs|Coeficiente|PA|DA|PUC|
|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| UC-01: Cadastrar no aplicativo | Complexa | Média | Simples | Média | 8 | 1 | 8 | 18 | 4 |
| UC-02: Logar no aplicativo | Complexa | Simples | Simples | Simples | 6 | 1 | 6 | 18 | 3 |
| UC-03: Enviar receituário médico | Complexa | Média | Simples | Simples | 7 | 1 | 7 | 18 | 3,5 |
| UC-04: Comparar preços  | Simples e Complexa | Média | Média | Média | 10 | 1 | 10 | 18 | 5 |
| UC-05: Adicionar medicamentos ao carrinho | Complexa | Média | Simples | Complexa | 9 | 1 | 9 | 18 | 4,5 |
| UC-06: Selecionar frete | Simples e Complexa | Média | Média | Simples | 9 | 1 | 9 | 18 | 4,5 |
| UC-07: Realizar pagamento | Simples e Complexa | Simples | Média | Simples | 8 | 1 | 8 | 18 | 4 |
| Total PUC:  |  |  |  |  |  |  |  |  | 28.5 |

- Total PUC = 28.5
- A produtividade média da empresa é de 20 horas/PUC
- Equipe de 4 pessoas
- Jornada de 8 horas diárias
- Valor de R$ 70,00 o valor de 1 hora de trabalho

# Estimativa de esforço
$$
\text{Esforço} = 28.5 \ \text{PUC} \times 20h = 570h
$$

# Estimativa de prazo
$$
\text{Prazo} =\frac{570h}{4 pessoas} = 142.5 \quad \Rightarrow \quad \frac{142.5}{8 horas} = 17,8125 \Rightarrow \text{18 dias + 1 dia de reunião de kickoff + 2 dias de reunião de planejamento}
$$

# Estimativa de custo
$$
\text{Custo Total} = 570h \times 70 reais = \text{39.900,00 reais}
$$

# Cronograma
![](https://github.com/nath88d/GCS_e-saude/blob/main/Captura%20de%20tela%202025-04-07%20190224.png)

# Kanban
![](https://raw.githubusercontent.com/nath88d/GCS_e-saude/refs/heads/main/kanban.png)