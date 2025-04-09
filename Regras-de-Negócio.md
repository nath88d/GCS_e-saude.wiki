## Cadastrar no aplicativo
- RN01: O paciente deve obrigatoriamente informar o nome completo, CPF, CEP, e criar um login e senha para poder acessar o aplicativo 
- RN02: O e-mail para cadastro de novos pacientes deve ser único no sistema.

## Logar no aplicativo
- RN03: O paciente previamente deve ter realizado um cadastro no aplicativo para poder acessá-lo.

## Enviar receituário médico
- RN04: O receituário médico deve obrigatoriamente conter: Nome completo do médico e do paciente, CRM do médico, data de emissão, medicamentos prescritos e assinatura do médico.
- RN05: O receituário médico permanecerá salvo no nosso sistema por um período de 6 meses.

## Comparar preços com diferentes farmácias
- RN06: Os preços dos medicamentos devem ser atualizados periodicamente por meio da integração com a API das farmácias parceiras.
- RN07: O sistema deve informar o nome das farmácias que possuem o medicamento, juntamente com o preço.

## Adicionar medicamentos ao carrinho
- RN08: O carrinho pode conter medicamentos que são vendidos em diferentes farmácias, porém o sistema separará os pedidos por farmácias.
- RN09: O carrinho do paciente será salvo por 7 dias.
- RN10: Medicamentos que exigem apresentação de receituário médico só serão adicionados mediante o envio e aprovação da receita correspondente.

## Selecionar frete
- RN11: O paciente poderá selecionar, editar ou cadastrar um novo endereço de entrega quando clicar no botão de finalizar a compra.
- RN12: Para cada opção de frete disponível o sistema deve exibir o valor do frete e o prazo estimado de entrega.
- RN13: O cálculo do frete será calculado via API da Loggi.

## Realizar pagamento
- RN14: O pagamento pode ser feito via cartão de crédito, débito ou Pix, via API PagSeguro.