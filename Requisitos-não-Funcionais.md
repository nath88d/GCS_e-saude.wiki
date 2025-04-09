**RNF01 - Segurança:** O sistema deve garantir a proteção dos dados dos usuários em conformidade com a LGPD (Lei Geral de Proteção de Dados). 

**RNF02 - Desempenho:** O tempo de resposta para ações críticas, como login, agendamento de consulta e processamento de pagamento, deve ser inferior a 3 segundos. O sistema deve suportar múltiplos acessos simultâneos sem degradação perceptível do desempenho.

**RNF03 - Confiabilidade:** O e-Saúde deve estar disponível 24/7, garantindo funcionamento contínuo sem quedas inesperadas. Caso uma API externa fique indisponível (Loggi, PagSeguro), o sistema deve manter a requisição na fila até a retomada do serviço.

**RNF04 - Interoperabilidade:** O sistema deve integrar-se de maneira eficiente com APIs externas, incluindo serviços de pagamento, validação de identidade (gov.br), e logística. A comunicação entre os serviços será realizada utilizando padrões REST ou GraphQL.

**RNF05 - Portabilidade:** O e-Saúde deve ser compatível com múltiplos dispositivos e plataformas, incluindo Android, iOS e navegadores web. O design responsivo deve garantir a melhor experiência do usuário em qualquer tela.

**RNF06 - Técnicas de desenvolvimento:** O sistema será baseado em uma arquitetura de microservices, permitindo escalabilidade e manutenção modular. O desenvolvimento seguirá boas práticas de DevOps, com deploy automatizado e monitoramento contínuo da infraestrutura.

**RNF07 - Ferramentas de desenvolvimento:** O back-end do sistema será desenvolvido em Golang, para garantir respostas rápidas para grande escala de operações. Para o nosso front-end, utilizaremos React Native para nosso aplicativo e NextJS para nosso site, garantindo alta responsividade e um ambiente virtual de fácil entendimento para os usuários.

**RNF08 - Ferramentas de armazenamento:** Para o banco de dados, utilizaremos MongoDB para armazenamento de usuários, carrinhos de compra e endereços. Sua estruturação em documentos nos permite salvar fragmentos de dados e relacionarmos eles por meio de um ID em comum.