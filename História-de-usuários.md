- RF01: Realizar consulta online com o paciente.

HU01- Como paciente do aplicativo, eu quero realizar uma consulta online.
•	Dado: Que a pessoa está logado no sistema como paciente para conseguir realizar uma consulta.
•	Quando: O paciente clicar na aba de consultas online.
•	Então: O sistema fornece a data e o horário disponíveis para agendamento de uma consulta médica.

•	Dado: Que a pessoa não está logada como paciente.
•	Quando: O paciente clicar na aba de consultas online.
•	Então: O sistema fornece uma notificação de erro na tela da pessoa.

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
