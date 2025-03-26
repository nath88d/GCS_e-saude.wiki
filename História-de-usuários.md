| História de Usuários | Definição |Prioridade |
|----------|----------|----------|
| HU01 | Como paciente, eu quero realizar o cadastro no sistema para poder acessá-lo. | 3 |
| HU02 | Como paciente, eu quero realizar o login no sistema para poder acessá-lo.  | 3 |
| HU03 | Como paciente, eu quero agendar uma consulta online para possivelmente receber uma receita médica. | 1 |
| HU04 | Como paciente, eu quero enviar meu receituário médico ao sistema para adquirir os medicamentos prescritos. | 2 |
| HU05 | Como paciente, eu quero explorar as diferentes farmácias que vendem remédio para comparar os preços. | 2 |
| HU06 | Como paciente, eu quero adicionar um item ao carrinho para posteriormente comprá-lo. | 3 |
| HU07 | Como paciente, eu quero selecionar a melhor opção de frete para melhor adequar as minhas necessidades (preço ou prazo). | 3 |
| HU08 | Como paciente, eu quero realizar o pagamento para adquirir meus medicamentos com o menor preço. | 3 |

# Critérios de aceitação (linguagem gherkhin)
| História de Usuários | Dado | Quando | Então |
|----------|----------|----------|--------|
| HU01 | Que o paciente não tenha feito o cadastro no sistema como paciente. | O paciente clicar na aba de cadastrar. | O sistema cadastrará os dados informados pelo paciente. |
| HU01 | Que o paciente já tenha feito o cadastro no sistema como paciente. | O paciente clicar na aba de cadastrar. | O sistema notificará o paciente que seu cadastro já foi realizado anteriormente. |
| HU02 | Que o paciente já tenha realizado seu cadastro no sistema como paciente. | O paciente clicar na aba de fazer o login como paciente. | O sistema liberará o acesso ao sistema. |
| HU02 | Que o paciente tenha digitado alguma informação de login incorreta. | O paciente clicar na aba de fazer o login como paciente. | O sistema informará que seu login ou senha estão incorretos. |
| HU03 | Que o paciente está logado no sistema para agendar uma consulta. | O paciente clicar na aba de consultas online. | O sistema fornecerá a data e horário disponíveis para agendamento de uma consulta médica. |
| HU03 | Que o paciente está logado no sistema e que o médico não tenha horários disponíveis para consulta. | O paciente clicar na aba de consultas online. | O sistema informará que não há médicos para atender nesta respectiva data e horário. |
| HU04 | Que o paciente esteja com o receituário médico validado em mãos. | O paciente confirmar a solicitação dos medicamentos adicionados no carrinho. | O sistema liberará a compra após a validação do receituário médico pela API do Dr. consulta. |
| HU04 | Que o paciente forneça um receituário médico inválido. | O paciente confirmar a solicitação dos medicamentos adicionados no carrinho. | O sistema notificará e bloqueará a compra informando que o receituário médico não foi validado. |
| HU05 | Que o paciente esteja logado no sistema. | O paciente clicar no remédio para adicionar ao carrinho. | O sistema deverá mostrar todas as farmácias que vendem esse determinado remédio com seus respectivos preços ao lado. |
| HU06 | Que o paciente não tenha um carrinho salvo. | O paciente clicar em qualquer medicamento para adicionar ao carrinho. | O sistema criará e adicionará o medicamento a um novo carrinho |
| HU06 | Que o paciente tenha um carrinho salvo. | O paciente clicar em qualquer medicamento para adicionar ao carrinho. | O sistema adicionará o medicamento ao carrinho |
| HU07 | Que o paciente tenha clicado em finalizar compra. | O paciente digitar as suas informações de endereço. | O sistema disponibilizará opções de entrega com preço e prazo. |
| HU08 | Que o paciente tenha selecionado sua opção de entrega (frete). | O paciente colocar suas informações de pagamento. | O sistema confirmará o pagamento e enviará um número de pedido. |

| Número de prioridade | Definição |
| ---------- | ---------- |
| 1 | Baixa prioridade |
| 2 | Média prioridade |
| 3 | Alta prioridade |