# Especificação | UC001 Realizar Pedido

## Esquema

> ![](https://cdn.discordapp.com/attachments/891495312785559589/896508996087873546/passo1.png)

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

## Fluxos Alternativos 

> 1. Cliente decide confirmar pedido.
>> Seleciona botão de confirmar pedido.
> 2. Cliente decide alterar pedido.
>> Seleciona botão home para refazer pedido.

## Fluxo de Exceção

> Nenhuma.

## Extensões

> Nenhuma.

## Inclusões

> Nenhuma.

># Especificação | UC002 - Cadastro de veículo

## Esquema
![](https://media.discordapp.net/attachments/884563806250995717/898368572718456862/espec_caso_de_uso_proprietario.png)

> UC002 - Realizar cadastro

## Sumário

> O proprietário cadastra seu veículo no catálogo e aguarda pedidos.

## Pré-condição

> 1. Dados pessoais(Nome, CPF, Endereço, Dados bancários).
> 2. dados do veículo(marca, modelo, placa, cor, RENAVAM, documentação).

## Fluxo Principal

> 1. Sistema solicita os dados referentes ao proprietário (nome, cpf, endereço e dados bancários).
> 1. Sistema solicita os dados referentes ao veículo (marca, ano e modelo do veículo, placa e renavam).
> 2. Proprietário preenche os dados acima.
> 3. Sistema cadastra o veículo.
> 4. Sistema deixa o cadastro em aguardo até um funcionário aprova-lo.

## Fluxos Alternativos 

> 1. Proprietário preenche informações erradas e o sistema notifica.
> 2. Proprietário cancela cadastro antes de ser aprovado.

## Fluxo de Exceção

> Nenhuma.

## Extensões

> Nenhuma.

## Inclusões

> Nenhuma.

# Especificação | UC003 - Devolução do veículo

## Esquema

>![](https://media.discordapp.net/attachments/756727182834925589/897311006282379294/Untitled_Diagram.png)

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