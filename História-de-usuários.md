| História de Usuários | Definição |Prioridade |
|----------|----------|----------|
| HU01 | Como paciente do aplicativo, eu quero realizar uma consulta online. ||
| HU02 | Como médico, eu quero poder visualizar todos os pacientes que devo atender ||
| HU03 | Como paciente, desejo enviar meu receituário médico ao sistema para adquirir os medicamentos prescritos. ||
| HU04 | Como médico, desejo identificar a autenticidade do receituário médico enviado pelo paciente. ||
| HU05 | Como entregador de remédios, eu gostaria de visualizar todos os endereços dos pacientes. ||
| HU06 | Como dono de farmácia, eu gostaria de visualizar a minha carteira de vendas. ||
| HU07 | Como paciente, eu quero realizar o cadastro no aplicativo. ||
| HU08 | Como médico, eu quero realizar o cadastro no aplicativo para realizar consultas médicas. ||
| HU09 | Como paciente, eu quero realizar o login no aplicativo.  ||
| HU10 | Como médico, eu quero realizar o login no aplicativo.  ||


# Critérios de aceitação (linguagem gherkhin)
| História de Usuários | Dado | Quando | Então |
|----------|----------|----------|--------|
| HU01 | Que a pessoa está logado no sistema como paciente para conseguir realizar uma consulta. | O paciente clicar na aba de consultas online. | O sistema fornece a data e o horário disponíveis para agendamento de uma consulta médica. |
| HU01 | Que a pessoa não está logada como paciente. | O paciente clicar na aba de consultas online. | O sistema fornece uma notificação de erro na tela da pessoa. |
| HU02 | Que o médico esteja logado no sistema como médico para poder visualizar seus pacientes. | O médico clicar na aba de visualizações de pacientes. | O sistema irá mostrar todos os pacientes e horários que o médico deve atender. |
| HU02 | Que o médico esteja logado no sistema como médico e não haja pacientes. | O médico clicar na aba de visualizações de pacientes. | O sistema  irá informar que não há pacientes no momento para ser atendido. |
| HU03 | Que a pessoa esteja com meu receituário médico validado em mãos. | O paciente confirmar a solicitação dos medicamentos adicionados no carrinho. | O sistema libera a compra após a validação do receituário médico pela API do dr. consulta. |
| HU03 | Que a pessoa forneça um receituário médico inválido. | O paciente confirma a solicitação dos medicamentos adicionados no carrinho. | O sistema notifica e bloqueia a compra informando que o receituário médico não foi validado. |
| HU04 | Que o médico receba um receituário médico válido do paciente. | O paciente fizer a solicitação de um remédio que requer receituário médico. | O profissional verifica a integridade do documento e envia a permissão ao sistema. |
| HU04 | Que o médico receba um receituário médico inválido do paciente. | O paciente fizer a solicitação de um remédio que requer receituário médico. | O profissional verifica um problema na integridade do documento e nega a solicitação do sistema. |
| HU05 | Que o entregador esteja logado em seu sistema para realizar suas entregas. | O entregador clicar na aba de endereços. | O sistema mostrará o endereço dos pacientes. |
| HU05 | Que o entregador esteja logado em seu sistema e não haja entregas para realizar. | O entregador clicar na aba de endereços. | O sistema avisará que não há endereços para entrega no momento. |
| HU06 | O dono de farmácia esteja logado no sistema. | O dono de farmácia clicar na aba de carteira. | O sistema exibirá seu saldo. |
| HU07 | O paciente não tenha feito o cadastro no sistema como paciente. | O paciente clicar na aba de cadastrar. | O sistema cadastrará os dados informados pelo paciente. |
| HU07 | O paciente tenha feito o cadastro no sistema como paciente. | O paciente clicar na aba de cadastrar e colocar suas informações. | O sistema notificará o paciente que seu cadastro já foi realizado anteriormente. |
| HU08 | O médico não tenha feito o cadastro no sistema como médico. | O médico clicar na aba de cadastrar médico. | O sistema cadastrará os dados informados pelo médico. |
| HU08 | O médico tenha feito o cadastro no sistema como médico. | O médico clicar na aba de cadastrar médico e colocar suas informações. | O sistema notificará o paciente que o cadastro já foi realizado anteriormente. |
| HU09 | O paciente tenha realizado o login no sistema como paciente. | O paciente clicar na aba de fazer o login como paciente. | O sistema verificará se as informações preenchidas pelo paciente são as mesmas que as cadastradas e liberará o acesso ao sistema. |
| HU09 | O paciente não realizou o login no sistema como paciente. | O paciente clicar na aba de fazer o login como paciente. | O sistema verificará que as informações preenchidas pelo paciente não foram cadastradas anteriormente e informará ao paciente. |
| HU10 | O médico tenha realizado o login no sistema como médico. | O médico clicar na aba de fazer o login como médico. | O sistema verificará se as informações preenchidas pelo médico são as mesmas que as cadastradas e liberará o acesso ao sistema. |
| HU10 | O médico não realizou o login no sistema como médico. | O médico clicar na aba de fazer o login como médico. | O sistema verificará se as informações preenchidas pelo médico são as mesmas que as cadastradas e liberará o acesso ao sistema. |



•	Dado: Que tenha remédio no estoque e que o produto, por algum, não chegue ao paciente
•	Quando: O paciente realizar a compra do remédio e colocar seu endereço
•	Então: O sistema enviará uma mensagem de que houve um problema com o envio do remédio