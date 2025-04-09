## Diagrama de Casos de Uso
![Notação UML](https://raw.githubusercontent.com/nath88d/GCS_e-saude/refs/heads/main/Imagens/DiagramaCasosDeUso.drawio.png)

## Especificações dos Casos de Uso
### UC-01: Cadastrar no aplicativo
| Identificação | UC-01 Cadastrar no aplicativo |
| -- | -- |
| Descrição | Cadastrar o paciente no sistema |
| Ator | Paciente |
| Pré-condição | O paciente deve obrigatoriamente informar o nome completo, CPF, CEP, e criar um login e senha para poder acessar o aplicativo. <br> O e-mail para cadastro de novos pacientes deve ser único no sistema. |
| Pós-condição | O usuário possuir um cadastro no sistema |
| Fluxo Principal | 1- O paciente clica na aba de cadastrar <br> 2- O sistema exibe o formulário de cadastro <br> 3- O usuário preenche os campos do formulário <br> 4- O usuário clica no botão de cadastrar <br> 5- O sistema valida os dados inseridos <br> 6- O sistema salva o cadastro do paciente <br> 7- O sistema exibe uma mensagem de cadastro realizado com sucesso <br> 8- O paciente é redirecionado para a tela de login |
| Fluxo Alternativo | 5a- O sistema exibe uma mensagem de erro nos dados inseridos <br> 5b- O paciente corrige os dados e retorna ao passo 4 do fluxo principal |
| Fluxo de Excesso | 6a- O sistema exibe uma mensagem de erro informando que o cadastro já fora realizado com o e-mail inserido <br> 6b- O caso de uso é pausado até o usuário fornecer um novo e-mail ou vá para a tela de login. |

### UC-02: Logar no aplicativo
| Identificação | UC-02 Logar no aplicativo |
| -- | -- |
| Descrição | Permitir que um usuário cadastrado acesse o sistema |
| Ator | Paciente |
| Pré-condição | O paciente previamente deve ter realizado um cadastro no aplicativo para poder acessá-lo. |
| Pós-condição | O paciente acessa o sistema |
| Fluxo Principal | 1- O paciente clica na aba de fazer login <br> 2- O sistema exibe os campos de login e senha <br> 3- O usuário preenche os campos <br> 4- O usuário clica no botão de logar <br> 5- O sistema valida os dados inseridos <br> 6- O sistema loga o paciente no sistema <br> 7- O paciente é redirecionado para a página inicial do aplicativo |
| Fluxo Alternativo | 5a- Se as credenciais preenchidas pelo usuário não estiverem de acordo com as cadastradas, o sistema exibe uma mensagem de erro dizendo que usuário ou senha estão incorretos. <br> 5b- O paciente corrige os dados e retorna ao passo 4 do fluxo principal |
| Fluxo de Excesso | - |

### UC-03: Enviar receituário médico
| Identificação | UC-03 Enviar receituário médico |
| -- | -- |
| Descrição | Validar o receituário médico enviado pelo paciente |
| Ator | Paciente |
| Pré-condição | O paciente deverá estar logado <br> O receituário médico deve obrigatoriamente conter: Nome completo do médico e do paciente, CRM do médico, data de emissão, medicamentos prescritos e assinatura do médico |
| Pós-condição | Possibilidade de compra dos medicamentos que precisam de prescrição médica |
| Fluxo Principal | 1- O paciente adiciona medicamentos ao carrinho <br> 2- O sistema verifica se os medicamentos adicionados necessitam de prescrição médica <br> 3- O sistema disponibiliza um campo para o upload do receituário médico <br> 4- O paciente encaminha o receituário nesse campo <br> 5- O sistema valida o envio e associa o receituário aos respectivos medicamentos no carrinho. <br> 6- O paciente pode continuar adicionando itens no carrinho |
| Fluxo Alternativo | 4a- O sistema verifica e informa o paciente que o receituário médico é inválido, ou que os itens inseridos no carrinho não condizem com os prescritos no receituário e remove-os do carrinho. <br> 4b- Retorna ao passo 6 do fluxo principal |
| Fluxo de Excesso | - |

### UC-04: Comparar preços
| Identificação | UC-04 Comparar preços |
| -- | -- |
| Descrição | O sistema exibe o preço do medicamento em diferentes farmácias |
| Ator | Paciente |
| Pré-condição | O paciente deve estar logado no aplicativo <br> O paciente ter clicado em algum medicamento para adicionar no carrinho |
| Pós-condição | O paciente ter acesso aos diferentes preços |
| Fluxo Principal | 1- O paciente clica no medicamento <br> 2- O sistema integra uma API externa de farmácias que exibe todas as farmácias que comercializam o medicamento desejado, juntamente com seus respectivos preços. |
| Fluxo Alternativo | - |
| Fluxo de Excesso | - |

### UC-05: Adicionar medicamentos ao carrinho
| Identificação | UC-05 Adicionar medicamentos ao carrinho |
| -- | -- |
| Descrição | O sistema adiciona ao carrinho os remédios selecionados pelo paciente. |
| Ator | Paciente |
| Pré-condição | O paciente deve estar logado no aplicativo |
| Pós-condição | - |
| Fluxo Principal | 1- O paciente clica no medicamento. <br> 2- O sistema adiciona os medicamentos no carrinho. |
| Fluxo Alternativo | - |
| Fluxo de Excesso | - |

### UC-06: Selecionar frete
| Identificação | UC-06 Selecionar frete |
| -- | -- |
| Descrição | O sistema mostra os diferentes fretes gerados pela API da Loggi |
| Ator | Paciente e API Loggi |
| Pré-condição | O paciente deve estar logado no aplicativo <br> O paciente deve ter finalizado a compra com itens em seu carrinho |
| Pós-condição | - |
| Fluxo Principal | 1- O paciente com itens no carrinho clica na aba de finalizar compra. <br> 2- O paciente coloca o seu CEP e endereço <br> 3- O sistema utiliza uma API externa da Loggi para calcular automaticamente o valor do frete e o prazo estimado de entrega com base no CEP informado. <br> 4- O paciente escolhe um dos fretes informados pela API da Loggi. |
| Fluxo Alternativo | - |
| Fluxo de Excesso | - |

### UC-07: Realizar pagamento
| Identificação | UC-07 Realizar pagamento |
| -- | -- |
| Descrição | Realizar a compra dos medicamentos |
| Ator | Paciente e API PagSeguro |
| Pré-condição | O paciente deve estar logado no aplicativo <br> O paciente deve ter selecionado uma das opções de frete |
| Pós-condição | O sistema registra a compra, gera o número do pedido e exibe uma mensagem de confirmação ao paciente. |
| Fluxo Principal | 1- O paciente escolhe o método de pagamento (via PagSeguro). <br> 2- O sistema utiliza uma API externa do PagSeguro para a realização da compra dos medicamentos. <br> 3- O sistema registra a compra, gera o número do pedido e exibe uma mensagem de confirmação ao paciente. <br> 4- O sistema exibe um resumo do pedido: itens, quantidades, preços, valor do frete (via Loggi), total e endereço de entrega. |
| Fluxo Alternativo | 2a - A compra não foi aprovada pelo PagSeguro <br> 2b - Voltar para etapa 1 |
| Fluxo de Excesso | - |