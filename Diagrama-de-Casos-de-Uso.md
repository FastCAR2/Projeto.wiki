![](https://cdn.discordapp.com/attachments/891495312785559589/949732785046847488/caso-de-uso.png)

***

## **Processos dos Atores**

### Cliente

Realiza Cadastro, Consulta catálogo, Realiza pagamento.

### Proprietário

Realiza Cadastro pessoal e do veículo, consulta status do cadastro e se há pedidos.

### Funcionário

Chega cadastro do cliente e proprietário, adiciona veículo ao catálogo, bloqueia o cadastro do cliente e proprietário caso aconteça alguma divergência, informa ao cliente se o carro solicitado encontra-se disponível, notifica status do pedido ao proprietário, notifica o cliente quando o aluguel está próximo de encerra, transfere o dinheiro do aluguel para o proprietário, aciona setor jurídico caso o cliente não responde para confirmar a devolução do veículo.

***

# Especificação | UC001 Realizar Pedido

## Esquema

> ![](https://cdn.discordapp.com/attachments/891495312785559589/896508996087873546/passo1.png)

## Identificação

> UC001 - Realizar Pedido

## Função

> O Cliente solicita um carro em função do catálogo.

## Atores

> Cliente

## Pré-condição

> 1. Nome do Proprietário do veículo, CPF do Proprietário do veículo, número da placa do veículo, marca do veículo, modelo do veículo, cor do veículo, valor do aluguel diário do veículo, ano do veículo, CPF do cliente, Nome do cliente, endereço do cliente, número de contato do cliente, dia de início, dia de término, disponibilidade do veículo, número do pedido, dias de aluguel, disponibilidade do veículo.

> 2. CPF do cliente em dia com o SERASA.

## Pós-condição

> Pedido selecionado com sucesso.

## Fluxo Principal

> 1. Sistema solicita os dados referentes ao veículo (marca, ano e modelo do veículo).
> 2. Cliente informa os dados acima.
> 3. Sistema informa catálogo de carros filtrado pelas informações do cliente (Nome do Proprietário do veículo, CPF do Proprietário do veículo, número da placa do veículo, marca do veículo, cor do veículo, valor do aluguel diário do veículo).
> 4. Cliente Seleciona o veículo desejado.
> 5. Sistema solicita confirmação do pedido ao cliente (número do pedido, dias de aluguel, valor, dia de início).
> 6. Cliente confirma pedido. [FS001]
> 7. Sistema informa status do pedido (Nome do Proprietário do veículo, CPF do Proprietário do veículo, número da placa do veículo, marca do veículo, cor do veículo, valor do aluguel diário do veículo, pedido em análise esperando confirmação da empresa).

## Fluxos Secundário [FS001]

> Cliente decide alterar pedido.
> Seleciona botão home para refazer pedido.

## Extensões

> Nenhuma.

## Inclusões

> Nenhuma.