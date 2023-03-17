Levantamento de requisitos:

1. Utilize os artefatos produzidos até agora para realizar o levantamento dos principais requisitos do sistema proposto;
Para realizar o levantamento dos principais requisitos do sistema proposto, analisamos os documentos de visão feitos, onde continham informações gerais, Diagramas de Casos de Uso, Diagramas de Sequência e os Protótipos de Interface de Usuário. Além de fazer reuniões com o grupo, como Brainstorms.


2. Vocês podem realizar uma coleta colaborativa entre os componentes do grupo. Experimente fazer uma rodada sozinhos, levem seus requisitos para a reunião e definam os requisitos de forma colaborativa.
2.1 REQUISITOS FUNCIONAIS
O sistema Mack Off-line trata do gerenciamento da seguinte forma:
Usuário:
O usuário (cliente) deve confirmar o pedido.
O usuário pode creditar periodicamente crédito na sua conta.
A Mack Off-Line deve gerar relatórios gerenciais mensais que mostram todos os pedidos feitos.
 
Sistema:
●  	O sistema deve permitir que o cliente tenha acesso apenas ao catálogo de produtos disponíveis.
●  	O sistema deve gerar a cada dia para o administrador e estabelecimento lista de pedidos.
●  	O sistema deve gerar a cada dia uma lista de erros para manutenção.
●  	O sistema deve possuir autenticação de 2 etapas, para segurança de identificação do usuário.
●  	O sistema deve permitir alocações com no mínimo de 30 minutos de antecedência.
●  	O sistema deve informar o tempo médio de preparação do pedido.
●  	O sistema deve limitar o tempo de 15 minutos de antecedência para o cancelamento do pedido.
Deverá estabelecer uma taxa de multa para usuários que não cancelam ou realizam pagamento.
●  	O sistema deve informar e registrar a multa a ser cobrada.
 
2.2 REQUISITOS NÃO FUNCIONAIS 
C1. Confiabilidade 
●      
●      O sistema deve fazer backup dos arquivos/pedidos do sistema.
●      O usuário deve ser capaz de acessar o sistema por meio de login e senha.
●      O sistema deve ser capaz de recuperar os dados perdidos da última operação que realizou em caso de falha.
C2. Eficiência
 
●      O sistema deve ser capaz de responder aos comandos on-line em menos de 5 segundos.
●      O sistema deve realizar a impressão de relatórios solicitados dentro de no máximo 30 segundos após sua requisição.
●      O sistema deve cancelar o pedido caso não haja confirmação até 2 dias úteis do pedido.
●      O sistema deve gerar no último dia útil de cada mês um resumo das locações feitas.
●     O Mack Off-line deve estar disponível diariamente para o usuário, 24h por dia (segunda-feira a segunda-feira).
 
C3. Portabilidade
 
●      O  sistema deve ser executado em computadores Intel Core i3 ou superior com  sistema operacional Windows 7 ou acima.
●  O sistema deve ser capaz de armazenar os dados em base de dados Oracle ou Sybase.

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-cb186269-7fff-6d33-9fbd-170e2572b172"><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#212529;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Especificação de requisitos:</span></p><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"><br /></p><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#212529;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">1. </span><span style="font-size:12pt;font-family:Arial;color:#212529;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Os requisitos do sistema devem ser formalizados em uma </span><span style="font-size:12pt;font-family:Arial;color:#212529;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">especificação de requisitos;&nbsp;</span></p><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"><br /></p><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#212529;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">2.</span><span style="font-size:12pt;font-family:Arial;color:#212529;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> O template das </span><span style="font-size:12pt;font-family:Arial;color:#212529;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">especificações suplementares</span><span style="font-size:12pt;font-family:Arial;color:#212529;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> pode ser utilizado para construir a especificação;&nbsp;</span></p><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"><br /></p><p dir="ltr" style="line-height:1.7999999999999998;text-align: center;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:12pt 0pt 12pt 0pt;"><span style="font-size:18pt;font-family:Arial;color:#212529;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Especificação Suplementar</span></p><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:12pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#212529;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Histórico de Revisões</span></p><div dir="ltr" style="margin-left:0pt;" align="left">

Versão | Data | Descrição | Autor(es)
-- | -- | -- | --
Minuta da concepção | 16/03/2023 | Primeira minuta. A ser refinada, principalmente durante a elaboração. | Beatriz, Emily, Giovana, Giulia, Sofia

</div><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"><br /></p><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"><br /></p><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial;color:#212529;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">● OBS: Todos os itens devem estar disponibilizados em uma única página da Wiki do projeto.</span></p></b><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>






