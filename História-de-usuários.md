| História de Usuários | Definição |
|----------|----------|
| HU01 | Como paciente do aplicativo, eu quero realizar uma consulta online. |
| HU02 | Como paciente, desejo enviar meu receituário médico ao sistema para adquirir os medicamentos prescritos. |
| HU03 | Dado 8 |


| História de Usuários | Dado | Quando | Então |
|----------|----------|----------|--------|
| HU01 | Que a pessoa está logado no sistema como paciente para conseguir realizar uma consulta. | O paciente clicar na aba de consultas online. | O sistema fornece a data e o horário disponíveis para agendamento de uma consulta médica. |
| HU01 | Que a pessoa não está logada como paciente. | O paciente clicar na aba de consultas online. | O sistema fornece uma notificação de erro na tela da pessoa. |
| HU02 | Que a pessoa esteja com meu receituário médico validado em mãos. | O paciente confirma a solicitação dos medicamentos adicionados no carrinho. | O sistema libera a compra após a validação do receituário médico pela API do dr. consulta. |
| HU0  |  |  |  |
| HU0  |  |  |  |
| HU0  |  |  |  |
| HU0  |  |  |  |



- RF02: Receber e validar receita médica. 
HU02- Como paciente, desejo enviar meu receituário médico ao sistema para adquirir os medicamentos prescritos.
•	Dado: Que a pessoa esteja com meu receituário médico validado em mãos.
•	Quando: O paciente confirma a solicitação dos medicamentos adicionados no carrinho.
•	Então: O sistema libera a compra após a validação do receituário médico pela API do dr. consulta.

•	Dado: Que a pessoa forneça um receituário médico inválido.
•	Quando: O paciente confirma a solicitação dos medicamentos adicionados no carrinho.
•	Então: O sistema notifica e bloqueia a compra informando que o receituário médico não foi validado.




HU03- Como médico, desejo identificar a autenticidade do receituário médico enviado pelo paciente.
•	Dado: Que o médico receba um receituário médico válido do paciente.
•	Quando: O paciente faz a solicitação de um remédio que requer receituário médico.
•	Então: O profissional verifica a integridade do documento e envia a permissão ao sistema.

•	Dado: Que o médico receba um receituário médico inválido do paciente.
•	Quando: O paciente faz a solicitação de um remédio que requer receituário médico.
•	Então: O profissional verifica um problema na integridade do documento e nega a solicitação do sistema.	


HU03 – Como médico, eu quero visualizar as consultas pelas quais erei atender
•	Dado: Que a pessoa está logada como médico e tem consultas para atender 
•	Quando: O médico clica na aba de consultas
•	Então: O sistema disponibiliza as consultas disponíveis

•	Dado: Que a pessoa está logada como médico e não há consultas para atender
•	Quando: O médico clica na aba de consultas
•	Então: O sistema avisa que não há consultas para atender

HU04 – Como entregador de remédios, eu gostaria de visualizar todos os endereços dos pacientes
•	Dado: Que o paciente tenha efetuado a compra de algum remédio
•	Quando: O paciente
•	Então: O remédio será entregue

•	Dado: Que não tenha o remédio em estoque
•	Quando: O paciente adicionar o remédio em seu carrinho
•	Então: O sistema enviará uma mensagem de que não há aquele remédio em estoque

•	Dado: Que tenha remédio no estoque e que o produto, por algum, não chegue ao paciente
•	Quando: O paciente realizar a compra do remédio e colocar seu endereço
•	Então: O sistema enviará uma mensagem de que houve um problema com o envio do remédio


HU00: Como dono de farmácia, eu gostaria de visualizar a minha carteira de vendas
•	Dado: O dono de farmácia esteja logado no sistema
•	Quando: O dono de farmácia clicar na aba de carteira
•	Então: O sistema exibirá seu saldo


