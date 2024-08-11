Neste glossário se encontra o dicionário da Linguagem Ubíqua. Com esta linguagem será possível comparar os termos utilizados no [event storming](https://miro.com/app/board/uXjVK5Nr1BA=/?share_link_id=11817283144) com os termos do código do projeto. No código, todos os termos foram transcritos para o inglês. 

# Termos 
* **Customer (Cliente)**: Cliente que está realizando o pedido.
  * **Document Number (CPF)**: Documento identificador do cliente.
* **Product**: Itens da lista que podem ser inseridos em um pedido.
  * **Category**: Categoria do item da lista (Product): Burger (Lanche), Side (Acompanhamento), Dessert (Sobremesa) e Drink (Bebida).
  * **Amount**: Preço do produto.
* **Order**: Pedido realizado pelo cliente.
  * **Status**: Status do pedido, é alterado em iterações realizadas pela cozinha.
    * **Received**: Status recebido, para quando é inserido um novo produto.
    * **Preparing**: Status para indicar quando o pedido passou para em preparação.
    * **Done**: Status pronto, quando a cozinha finalizar o pedido e o cliente já pode retirar.
    * **Finished**: Status finalizado, quando o cliente retirou o pedido.
  * **Amount**: Valor total do pedido.



