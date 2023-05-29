![ComponentDiagram1](https://github.com/emilymorimoto/Trab-desenv-de-sistemas-II/assets/111714314/0789f4aa-54fe-474a-b0f5-4e5e84cd6510)

Interface PROVEDORA: outros componentes e classes interagem com o componente. As interfaces provedoras descrevem os serviços providos por um componente.

Interface REQUERIDA: depende de outros componentes para exercer e realizar suas funções. Descrevem o que certo componente precisa para executar suas tarefas.


## SGBD (provedora)
* GerenciadorLogins: armazena dados de todos os usuários cadastrados.
* GeradorRelatorios: armazena todos os dados referentes às entradas e saídas dentro de um período programado.
* GerenciadorEstoque: armazena todos os dados dos produtos.
* Autenticador: armazena todos os dados confidenciais do sistema.
## GerenciadorEstoque (provedora)
* GerenciamentoVenda: acesso aos dados dos produtos disponíveis.
## GerenciadorLogins (provedora)
* ConsoleCliente: armazena todos os dados dos cadastros dos clientes.
* ConsoleEstabelecimento: armazena todos os dados cadastrais dos estabelecimentos.
## GerenciamentoVenda (provedora)
* Token: organização e notifica o usuário sobre o status do pedido.
## ValidadorPagamento (provedora)
* GerenciamentoVenda: Acesso aos dados do pagamento, é necessário saber a descrição do pedido e o total a ser quitado.
* Firewall: proteger todo o processo de pagamento.
## Firewall (provedora)
* Pagamento: recebe proteção do Firewall durante todo o processo de pagamento.
## ConsoleCliente (provedora)
* ClienteMobile: ter acesso a interface própria do cliente.
## ConsoleEstabelecimento (provedora)
* EstabelecimentoDesktop: ter acesso a interface própria do estabelecimento.

