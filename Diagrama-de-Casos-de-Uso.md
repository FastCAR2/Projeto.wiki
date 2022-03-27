![](https://cdn.discordapp.com/attachments/891495312785559589/957653463951614032/Casos_de_uso.drawio.png)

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

# Especificação | UC002 Realizar Cadastro Proprietário

## Esquema
> ![](https://cdn.discordapp.com/attachments/884563806250995714/953087878064373801/cadastro.png)

## Identificação
> UC021 - Realizar Cadastro Proprietário

## Função
> O proprietário cadastra suas informações pessoais e seu veículo no sistema.

## Atores
> Proprietário

## Pré-condição
> 1. Titular da conta possuir todos os dados exigidos e acesso a internet.
> 2. Veículo estar regularizado junto ao orgão responsavel no país.

## Pós-condição
> Cadastro pessoal realizado com sucesso.
> Cadastro veículo realizado com sucesso.

## Fluxo Principal
> 1. Sistema solicita dados pessoais.
> 2. Titular preenche dados pessoais.
> 3. Sistema consulta se informações estão corretas e se existe CPF. [FS002]
> 4. Sistema solicita dados veículares.
> 5. Titular preenche dados do veículo.
> 6. Sistema consulta se informações estão corretas e se situação junto ao detran esta ok. [FS003]
> 7. Sistema confirma cadastro e solicita que titular confirme via link por e-mail ativação da conta.
> 8. Titular acessa link e ativa conta. [FS004]
> 9. Sistema informa que conta foi ativada com sucesso.

## Fluxos Secundário [FS002]
> Titular preenche informações incorretas.

## Fluxos Secundário [FS003]
> Veículo tem debitos pendentes.

## Fluxos Secundário [FS004]
> Titular não acessa link de ativação.

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.

# Especificação | UC022 Realizar Cadastro Cliente

## Esquema
> ![](https://cdn.discordapp.com/attachments/884563806250995714/953087878064373801/cadastro.png)

## Identificação
> UC002 - Realizar Cadastro Proprietário

## Função
> O cliente cadastra suas informações pessoais no sistema.

## Atores
> Cliente

## Pré-condição
> 1. Titular da conta possuir todos os dados exigidos e acesso a internet.

## Pós-condição
> Cadastro pessoal realizado com sucesso.

## Fluxo Principal
> 1. Sistema solicita dados pessoais.
> 2. Titular preenche dados pessoais.
> 3. Sistema consulta se informações estão corretas e se existe CPF. [FS005]
> 4. Sistema confirma cadastro e solicita que titular confirme via link por e-mail ativação da conta.
> 5. Titular acessa link e ativa conta. [FS006]
> 6. Sistema informa que conta foi ativada com sucesso.

## Fluxos Secundário [FS005]
> Titular preenche informações incorretas.

## Fluxos Secundário [FS006]
> Titular não acessa link de ativação.

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.

# Especificação | UC003 Pagamento

## Esquema
> ![](https://cdn.discordapp.com/attachments/884563806250995714/953094895634120724/pagamento.png)

## Identificação
> UC003 - Pagamento

## Função
> O cliente realiza um pagamento referente ao aluguel contratado.

## Atores
> Cliente

## Pré-condição
> 1. Contrato de aluguel já tenha sido finalizado.
> 2. Veículo já tenha sido devolvido.

## Pós-condição
> Pagamento realizado com sucesso.

## Fluxo Principal
> 1. Sistema busca valores financeiros pendentes.
> 2. Sistema informa boletos para cada pendencia financeira.
> 3. Cliente realiza pagamento. [FS007]
> 4. Sistema da baixa no pagamento.
> 5. Sistema informa situação fical OK.

## Fluxos Secundário [FS007]
> Cliente não realiza pagamento.
>> Caso cliente não realize pagamento em determinado tempo sistema gera cobrança nos orgãos cabiveis.

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.

# Especificação | UC004 Verificar pedido

## Esquema
> ![](https://cdn.discordapp.com/attachments/884563806250995714/953099294381052044/verificar_pedido.png)

## Identificação
> UC004 - Verificar pedido

## Função
> O proprietário checa se existe algum pedido de aluguel para seu veículo.
> O funcionário também tem autonomia para checar pedidos em qualquer proprietário.

## Atores
> Funcionário
> Proprietário

## Pré-condição
> 1. Proprietario tenha cadastro ativo.
> 2. Veículo esteja com cadastro ativo.
> 3. Proprietário e funcionário estejam corretamente logados no sistema.

## Pós-condição
> Consulta em suposto pedido ré realizado com sucesso.

## Fluxo Principal
> 1. Proprietario/Funcionario fazem login no sistema. [FS008]
> 2. Proprietario/Funcionario acessam a consulta de pedidos.
> 3. Sistema consulta possíveis pedidos.
> 4. Sistema informa pedidos disponíveis.

## Fluxos Secundário [FS008]
> Proprietario/Funcionarionão não conseguem realizar login.
>> Caso proprietario/funcionarionão não consiga realizar o login, o sistema trava inpedindo por alguns segundos novas tentativas.

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.

# Especificação | UC005 Verificar cadastro

## Esquema
> ![](https://cdn.discordapp.com/attachments/884563806250995714/953453412773691432/verifica.png)

## Identificação
> UC005 - Verificar cadastro

## Função
> O proprietário confere se o sistema não deixou nenhum erro relacionado a entrada de dados do cadastro.

## Atores
> Funcionário

## Pré-condição
> 1. Proprietario tenha cadastro ativo.
> 2. Cliente tenha cadastro ativo.
> 3. Funcionário esteja corretamente logado no sistema.

## Pós-condição
> Cadastro permanece correto ou é modificado.

## Fluxo Principal
> 1. Funcionario fazem login no sistema. [FS009]
> 2. Funcionario acessam o cadastro.
> 3. Funcionari checa informações.

## Fluxos Secundário [FS009]
> Funcionarionão não conseguem realizar login.

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.

# Especificação | UC006 Notificar termino aluguel

## Esquema
> ![](https://cdn.discordapp.com/attachments/884563806250995714/953464003861049395/notificar_termino_aluguel.png)

## Identificação
> UC006 - Notificar termino aluguel

## Função
> O funcionario checa se todos os alugueis em em atraso ou proximos de atrasar ja foram notificados pelo sistema.

## Atores
> Funcionário

## Pré-condição
> 1. Aluguel ter sido realizado com sucesso.
> 2. Veículo ainda esteja em posso do cliente.
> 3. Data final esteja próxima ou vencida.

## Pós-condição
> Cliente é notificado por algum meio de comunicação cadastrado sobre data de vencimento e situação atual.

## Fluxo Principal
> 1. Funcionario fazem login no sistema. [FS010]
> 2. Funcionario acessa o sistema.
> 3. Funcionario checa informações. [FS011]
> 4. Funcionario re-envia informações para cliente. [FS012]

## Fluxos Secundário [FS010]
> Funcionarionão não conseguem realizar login.

## Fluxos Secundário [FS011]
> Informações fiscais estão incorretas.

## Fluxos Secundário [FS012]
> Cliente não recebe notificação.

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.

# Especificação | UC007 Pagar proprietário

## Esquema
> ![](https://cdn.discordapp.com/attachments/884563806250995714/953465336299135026/pagamento_proprietario.png)

## Identificação
> UC007 - Checar pagamento ao proprietário

## Função
> O funcionario checa se todos os alugueis realizados foram pagos pelo sistema.

## Atores
> Funcionário

## Pré-condição
> 1. Aluguel ter sido realizado com sucesso.
> 2. Veículo já tenha sido devolvido ao proprietário.
> 3. Dados bancários do proprietário estejam corretos.

## Pós-condição
> Proprietário é informado que o valor ja foi depositado em conta cadastrada.

## Fluxo Principal
> 1. Funcionario fazem login no sistema. [FS013]
> 2. Funcionario acessa o sistema.
> 3. Funcionario checa informações. [FS014]
> 4. Funcionario autorizada pagamento na conta cadastrada. [FS015]

## Fluxos Secundário [FS013]
> Funcionarionão não conseguem realizar login.

## Fluxos Secundário [FS014]
> Informações bancárias estão incorretas.

## Fluxos Secundário [FS015]
> Proprietário não recebe valor por outras questões.

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.