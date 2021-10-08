# Especificação | UC001 Realizar Pedido

## Esquema

> ![](https://cdn.discordapp.com/attachments/891495312785559589/893983808104300625/Realizar_Pedido.PNG)

## Caso de Uso

> UC001 - Realizar Pedido

## Sumário

> O Cliente usa o sistema para pesquisar os carros disponíveis, indicando a marca, ano e modelo do veículo.

## Pré-condição

> 1. Nome do Proprietário do veículo, CPF do Proprietário do veículo, número da placa do veículo, marca do veículo, modelo do veículo, cor do veículo, valor do aluguel diário do veículo, ano do veículo, CPF do cliente, Nome do cliente, endereço do cliente, número de contato do cliente, dia de início, dia de término, disponibilidade do veículo, número do pedido, dias de aluguel, disponibilidade do veículo.

> 2. CPF do cliente em dia com o SERASA.

## Fluxo Principal

> 1. Sistema solicita os dados referentes ao veículo (marca, ano e modelo do veículo).
> 2. Cliente informa os dados acima.
> 3. Sistema informa catálogo de carros filtrado pelas informações do cliente (Nome do Proprietário do veículo, CPF do Proprietário do veículo, número da placa do veículo, marca do veículo, cor do veículo, valor do aluguel diário do veículo).
> 4. Cliente Seleciona o veículo desejado.
> 5. Sistema solicita confirmação do pedido ao cliente (número do pedido, dias de aluguel, valor, dia de início).
> 6. Cliente confirma pedido.
> 7. Sistema informa status do pedido (Nome do Proprietário do veículo, CPF do Proprietário do veículo, número da placa do veículo, marca do veículo, cor do veículo, valor do aluguel diário do veículo, pedido em análise esperando confirmação da empresa).
> 8. Sistema informa ordem de pedido do cliente ao funcionário (CPF do cliente, Nome do cliente, endereço do cliente, número de contato do cliente, dia de início, dia de término, disponibilidade do veículo, modelo do carro escolhido, CPF do proprietário do veículo escolhido, disponibilidade do veículo).
> 9. Funcionário aprova confirmação do pedido.

## Fluxos Alternativos 

> 1. Cliente decide confirmar pedido.
>> Seleciona botão de confirmar pedido.
> 2. Cliente decide alterar pedido.
>> Seleciona botão home para refazer pedido.

## Fluxo de Exceção

> Nenhuma.

## Extensões

> UC009 | Carro não disponível no catálogo.

## Inclusões

> Nenhuma.

# Especificação | UC003 - Devolução do veículo

## Esquema

>![](https://cdn.discordapp.com/attachments/756727182834925589/895754620448681984/Devolucao_-_casos_de_uso.png)

## Caso de Uso

>UC003 - Devolução do veículo 

## Sumário

>O cliente é notificado sobre o fim do período de aluguel e devolve o carro.

## Pré-condição

>1.Nome do Proprietário do veículo, CPF do Proprietário do veículo, número da placa do veículo, marca do veículo, modelo do veículo, cor do veículo, valor do aluguel diário do veículo, ano do veículo, endereço que o veículo se encontra. 
>2.CPF do cliente, Nome do cliente, endereço do cliente, número de contato do cliente, dia de início, dia de término. 

## Fluxo Principal

>1.Sistema notifica usuário e funcionário sobre o término do período de aluguel.

>2.Cliente recebe notificação.

>3.Cliente devolve o carro.

>4.Cliente notifica a empresa que realizou a devolução.

>5.Funcionário entra em contato com proprietário do veículo para confirmar devolução.

>6.Funcionário confirma devolução.

>7.Funcionário deposita o pagamento para o proprietário. 

## Fluxos Alternativos 

>Nenhum.

## Fluxo de Exceção

>1.Cliente não devolve o carro.

>2.Setor jurídico é acionado.

>3.Funcionário deposita o pagamento para o proprietário. 

## Extensões

> UC010 | Usuário não responde, acionar setor jurídico

## Inclusões

> Nenhuma.

# Especificação | UC004 - Depósito de pagamento

## Esquema

>![](https://cdn.discordapp.com/attachments/756727182834925589/895754616241807440/Pagamento.png)

## Caso de Uso

>UC004 - Depósito de pagamento

## Sumário

>Funcionário efetua o pagamento ao proprietário do veículo alugado. 

## Pré-condição

>1.Nome do Proprietário do veículo, CPF do Proprietário do veículo, conta bancária do proprietário do veículo. 


## Fluxo Principal

>1.Sistema notifica proprietário sobre depósito do pagamento. 
>2.Proprietário confirma pagamento. 
>3.Funcionário encerra o processo no sistema. 

## Fluxos Alternativos 

>1.Sistema notifica proprietário sobre depósito do pagamento. 
>2.Proprietário notifica erro no pagamento. 
>3.Funcionário aciona o setor financeiro. 
>4.Setor financeiro contata proprietário. 
>5.Funcionário encerra o processo no sistema. 

## Fluxo de Exceção

>Nenhum.

## Extensões

> Nenhuma.

## Inclusões

> Nenhuma.

















