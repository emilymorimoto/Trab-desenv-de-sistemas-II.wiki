
![SequenceDiagram2_grasp](https://github.com/emilymorimoto/Trab-desenv-de-sistemas-II/assets/111714314/07383b91-0fd4-468c-ba82-08425a19dd73)
## Criador:
* controlePedido cria Registradora
* controlePedido cria Token
* Venda cria Pagamento

Motivo: Criamos estas novas instâncias para implementar um método que satisfaça as responsabilidades de determinada classe. Também para gerar menor dependência para facilitar a manutenção, além de garantir acoplamento baixo.
Especialista na Informação

## Registradora: Sabe quando pedido foi finalizado
* Pagamento: Sabe as formas de pagamento, subtotal, total, confirmação do pagamento
* Lanchonete: Sabe os pedidos prontos, os status dos pedidos e pedidos em espera. 

Motivo: baixo acoplamento e Coesão Alta permitem o encapsulamento das informações e a diminuição das requisições de serviços externos.

## Acoplamento Baixo
*  finalizarPedido
*  realizarPagamento
*  efetuarPagamento

Motivo: elementos são independentes e com isso, não sofrem com alterações em outros componentes e podem ser reutilizados e de fácil compreensão. 

## Controlador
* controlePedido
		
Motivo: aumenta as possibilidades de reutilização e de interfaces plugáveis, assim, gerando melhor visualização das atividades e operações do sistema.

## Coesão Alta
* Registradora
* Venda
* Pagamento

Motivo: facilidade de compreensão, capacidade de ser reutilizar e fácil manutenção de forma simplificada.

