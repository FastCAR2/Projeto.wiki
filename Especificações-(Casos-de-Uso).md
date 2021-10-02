# Especificação | UC001 Realizar Pedido

## Esquema

> ![](https://cdn.discordapp.com/attachments/891495312785559589/893983808104300625/Realizar_Pedido.PNG)

## Caso de Uso

> UC001 - Realizar Pedido

## Sumário

> O Cliente usa o sistema para pesquisar os carros disponíveis, indicando a marca, ano e modelo do veículo.

## Pré-condição

> 1. Nome do Proprietário do veículo, CPF do Proprietário do veículo, número da placa do veículo, marca do veículo, cor do veículo, valor do aluguel diário do veículo.

> 2. CPF do cliente em dia com o SERASA.

 Fluxo Principal  1. Sistema solicita os dados referentes a passagem (dados de origem e destino, data e quantidade de passageiros)  2.Cliente informa os dados referentes à passagem:  ida e volta (ou somente ida);  cidades de origem e de destino;  data de ida e volta (ou somente ida);  quantidade de adultos;  quantidade de crianças.  3. Sistema valida os dados do critério de busca.  4. Sistema verifica disponibilidade de assentos nos vôos correspondentes.  5. Sistema calcula valor da passagem dos vôos disponíveis que satisfazem os dados informados.  6. Sistema exibe vôos disponíveis (data e número do vôo, hora de saída e chegada, escalas e/ou conexões, preço e taxas de embarque);  7. Cliente seleciona vôo de ida ou vôos de ida/volta de interesse.  8. Sistema exibe os detalhes do vôo selecionado e o contrato.  9. Cliente escolhe sair do sistema. O caso de uso é encerrado.



