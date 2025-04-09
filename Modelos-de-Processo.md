## Processo As Is: Compra de Medicamentos
![Notação BPMN](https://raw.githubusercontent.com/nath88d/GCS_e-saude/refs/heads/main/Imagens/DiagramaASIS.drawio.png)

Atualmente, muitas pessoas precisam se deslocar até as farmácias para realizar a compra de medicamentos, o que pode ser um desafio para idosos ou para aqueles com algum tipo de deficiência que dificulte a locomoção. Com o nosso aplicativo, esse processo se torna mais acessível, permitindo que os usuários façam suas compras de forma virtual, sem sair de casa. Além disso, quando uma pessoa vai até uma farmácia física, geralmente encontra apenas uma opção de preço para o medicamento desejado. Com o nosso aplicativo, o usuário tem acesso a várias opções de preços, visualizando as farmácias e seus respectivos valores, o que possibilita a escolha pela opção mais econômica.

## Processo To Be: Compra de Medicamentos
![Notação BPMN](https://raw.githubusercontent.com/nath88d/GCS_e-saude/refs/heads/main/Imagens/DiagramaTOBE.drawio.png)

### Detalhamento das Tarefas de Processo
| Identificação | Tarefa 01 |
| -- | -- |
| Nome da Tarefa | Cadastrar no aplicativo |
| Dados de Entrada | Nome do paciente, e-mail, endereço, alergias, CPF, login e senha |
| Detalhamento do passo a passo da Tarefa | O paciente clica na aba de cadastrar e insere suas informações pessoais. <br> O sistema valida as informações fornecidas pelo paciente e, caso não tenha feito o cadastro anteriormente, efetua o registro. |
| Dados de Saída | Registrar cadastro do paciente |

| Identificação | Tarefa 02 |
| -- | -- |
| Nome da Tarefa | Logar no aplicativo |
| Dados de Entrada | Login e Senha cadastrados |
| Detalhamento do passo a passo da Tarefa | O paciente clica na aba de login e insere seu login e senha. <br> O sistema valida as informações fornecidas pelo paciente. <br> Caso estejam incorretas, exibe uma mensagem de erro; caso estejam corretas, realiza o login e permite o acesso ao sistema. |
| Dados de Saída | Realiza o login do paciente no sistema |

| Identificação | Tarefa 03 |
| -- | -- |
| Nome da Tarefa | Enviar receituário médico |
| Dados de Entrada | Receituário médico |
| Detalhamento do passo a passo da Tarefa | Caso o paciente adicione ao carrinho medicamentos que exijam receita médica, o sistema solicitará o envio da receita para que aquele medicamento possa ser adquirido. |
| Dados de Saída | Possibilidade de finalizar a compra dos medicamentos |

| Identificação | Tarefa 04 |
| -- | -- |
| Nome da Tarefa | Comparar preços |
| Dados de Entrada | ID do medicamento |
| Detalhamento do passo a passo da Tarefa | O paciente clica em um medicamento. <br> O sistema integra uma API externa de farmácias que exibe todas as farmácias que comercializam o medicamento desejado, juntamente com seus respectivos preços. |
| Dados de Saída | Preço do medicamento em diferentes farmácias |

| Identificação | Tarefa 05 |
| -- | -- |
| Nome da Tarefa | Adicionar medicamentos ao carrinho |
| Dados de Entrada | ID do medicamento |
| Detalhamento do passo a passo da Tarefa | O paciente clica no medicamento para adicionar ao carrinho. <br> O sistema adiciona o medicamento ao carrinho do paciente. |
| Dados de Saída | Preço total do carrinho |

| Identificação | Tarefa 06 |
| -- | -- |
| Nome da Tarefa | Selecionar frete |
| Dados de Entrada | Itens no carrinho |
| Detalhamento do passo a passo da Tarefa | Através da API da Loggi, consultamos o preço de diferentes tipos de entrega. |
| Dados de Saída | Os diferentes preços de frete dependendo do tipo de entrega |

| Identificação | Tarefa 07 |
| -- | -- |
| Nome da Tarefa | Realizar pagamento |
| Dados de Entrada | Itens no carrinho  |
| Detalhamento do passo a passo da Tarefa | O paciente com itens no carrinho clica na aba de finalizar compra. <br> O sistema utiliza uma API externa da Loggi para calcular automaticamente o valor do frete, baseado na escolha do paciente, e o prazo estimado de entrega com base no CEP informado. <br> O sistema exibe um resumo do pedido: itens, quantidades, preços, valor do frete (via Loggi), total e endereço de entrega. <br> O sistema utiliza uma API externa do PagSeguro para a realização da compra dos medicamentos. <br> O paciente é encaminhado à plataforma terceirizada do PagSeguro para realizar a compra. <br> Com a confirmação do PagSeguro, o sistema registra a compra, gera o número do pedido e exibe uma mensagem de confirmação ao paciente. |
| Dados de Saída | Realização da compra dos medicamentos |