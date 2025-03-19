| História de Usuários | Definição |Prioridade |
|----------|----------|----------|
| HU01 | Como paciente do aplicativo, eu quero realizar uma consulta online para possivelmente receber uma receita médica. | 2 |
| HU02 | Como paciente, desejo enviar meu receituário médico ao sistema para adquirir os medicamentos prescritos. | 3 |
| HU03 | Como paciente, eu quero realizar o cadastro no aplicativo para acessar o aplicativo. | 3 |
| HU04 | Como paciente, eu quero realizar o login no aplicativo para acessar o aplicativo.  | 3 |
| HU05 | Como paciente, eu quero explorar as diferentes farmácias que vendem remédio para comparar os preços | 2 |
| HU06 | Como paciente, eu quero saber se dois ou mais remédios são contraindicados para eu não comprá-los | 1 |
| HU07 | Como paciente, eu quero saber quais remédios eu posso comprar para tratar as minhas alergias | 2 |

# Critérios de aceitação (linguagem gherkhin)
| História de Usuários | Dado | Quando | Então |
|----------|----------|----------|--------|
| HU01 | Que o usuário está logado no sistema como paciente para conseguir realizar uma consulta. | O paciente clicar na aba de consultas online. | O sistema fornece a data e o horário disponíveis para agendamento de uma consulta médica. |
| HU01 | Que o usuário não está logada como paciente. | O paciente clicar na aba de consultas online. | O sistema fornece uma notificação de erro na tela da pessoa. |
| HU02 | Que o usuário esteja com meu receituário médico validado em mãos. | O paciente confirmar a solicitação dos medicamentos adicionados no carrinho. | O sistema libera a compra após a validação do receituário médico pela API do dr. consulta. |
| HU02 | Que o usuário forneça um receituário médico inválido. | O paciente confirma a solicitação dos medicamentos adicionados no carrinho. | O sistema notifica e bloqueia a compra informando que o receituário médico não foi validado. |
| HU03 | Que o paciente não tenha feito o cadastro no sistema como paciente. | O paciente clicar na aba de cadastrar. | O sistema cadastrará os dados informados pelo paciente. |
| HU03 | Que o paciente tenha feito o cadastro no sistema como paciente. | O paciente clicar na aba de cadastrar e colocar suas informações. | O sistema notificará o paciente que seu cadastro já foi realizado anteriormente. |
| HU04 | Que o paciente tenha realizado o login no sistema como paciente. | O paciente clicar na aba de fazer o login como paciente. | O sistema verificará se as informações preenchidas pelo paciente são as mesmas que as cadastradas e liberará o acesso ao sistema. |
| HU04 | Que o paciente não realizou o login no sistema como paciente. | O paciente clicar na aba de fazer o login como paciente. | O sistema verificará que as informações preenchidas pelo paciente não foram cadastradas anteriormente e informará ao paciente. |
| HU05 | Que o paciente esteja logado no sistema. | O usuário clicar no remédio para adicionar ao carrinho. | O sistema deverá mostrar todas as farmácias que vendem esse determinado remédio com seus respectivos preços ao lado. |
| HU06 | Que o paciente adicionou dois remédios que são contraindicados ao carrinho. | O paciente clicar em finalizar compra. | O sistema enviará um alerta ao usuário dizendo que os remédios são contraindicados. |
| HU06 | Que o paciente adicionou dois remédios que não são contraindicados. | O paciente clicar em finalizar compra | O sistema não enviará nenhum. alerta e o levará para a parte de pagamento. | 
| HU07 | Que o paciente informou quais são suas alergias. | O paciente clicar no botão de procurar remédios. | O sistema lhe informará quais são os medicamentos ideias para tratar suas alergias. |

| Número de prioridade | Definição |
| ---------- | ---------- |
| 1 | Baixa prioridade |
| 2 | Média prioridade |
| 3 | Alta prioridade |