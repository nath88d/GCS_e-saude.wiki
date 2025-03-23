| História de Usuários | Definição |Prioridade |
|----------|----------|----------|
| HU01 | Como paciente, eu quero realizar o cadastro no sistema para poder acessá-lo. | 3 |
| HU02 | Como paciente, eu quero realizar o login no sistema para poder acessá-lo.  | 3 |
| HU03 | Como paciente, eu quero agendar uma consulta online para possivelmente receber uma receita médica. | 2 |
| HU04 | Como paciente, eu quero enviar meu receituário médico ao sistema para adquirir os medicamentos prescritos. | 3 |
| HU05 | Como paciente, eu quero saber quais remédios eu não posso tomar de acordo com minhas alergias informadas para não comprá-los | 2 |
| HU06 | Como paciente, eu quero explorar as diferentes farmácias que vendem remédio para comparar os preços | 2 |
| HU07 | Como paciente, eu quero saber se dois ou mais remédios são contraindicados para eu não comprá-los | 1 |

# Critérios de aceitação (linguagem gherkhin)
| História de Usuários | Dado | Quando | Então |
|----------|----------|----------|--------|
| HU01 | Que o paciente não tenha feito o cadastro no sistema como paciente. | O paciente clicar na aba de cadastrar. | O sistema cadastrará os dados informados pelo paciente. |
| HU01 | Que o paciente já tenha feito o cadastro no sistema como paciente. | O paciente clicar na aba de cadastrar. | O sistema notificará o paciente que seu cadastro já foi realizado anteriormente. |
| HU02 | Que o paciente já tenha realizado seu cadastro no sistema como paciente. | O paciente clicar na aba de fazer o login como paciente. | O sistema liberará o acesso ao sistema. |
| HU02 | Que o paciente tenha digitado alguma informação de login incorreta. | O paciente clicar na aba de fazer o login como paciente. | O sistema informará que seu usuário ou senha estão incorretos. |
| HU03 | Que o paciente está logado no sistema para agendar uma consulta. | O paciente clicar na aba de consultas online. | O sistema fornecerá a data e horário disponíveis para agendamento de uma consulta médica. |
| HU03 | Que o paciente está logado no sistema e que o médico não tenha horários disponíveis para consulta. | O paciente clicar na aba de consultas online. | O sistema informará que não há médicos para atender nesta respectiva data e horário. |
| HU04 | Que o paciente esteja com o receituário médico validado em mãos. | O paciente confirmar a solicitação dos medicamentos adicionados no carrinho. | O sistema liberará a compra após a validação do receituário médico pela API do Dr. consulta. |
| HU04 | Que o paciente forneça um receituário médico inválido. | O paciente confirmar a solicitação dos medicamentos adicionados no carrinho. | O sistema notificará e bloqueará a compra informando que o receituário médico não foi validado. |
| HU05 | Que o paciente informou quais são suas alergias. | O paciente adicionar o produto ao carrinho. | O sistema informará que o remédio contém substâncias que causam alergia ao paciente. |
| HU06 | Que o paciente esteja logado no sistema. | O paciente clicar no remédio para adicionar ao carrinho. | O sistema deverá mostrar todas as farmácias que vendem esse determinado remédio com seus respectivos preços ao lado. |
| HU07 | Que o paciente adicionou dois remédios que são contraindicados ao carrinho. | O paciente clicar em finalizar compra. | O sistema enviará um alerta ao usuário dizendo que os remédios são contraindicados. |
| HU07 | Que o paciente adicionou dois remédios que não são contraindicados. | O paciente clicar em finalizar compra | O sistema não enviará nenhum alerta e o levará para a parte de pagamento. | 

HU05 e HU07-> quando -> tiver algum item no carrinho

| Número de prioridade | Definição |
| ---------- | ---------- |
| 1 | Baixa prioridade |
| 2 | Média prioridade |
| 3 | Alta prioridade |