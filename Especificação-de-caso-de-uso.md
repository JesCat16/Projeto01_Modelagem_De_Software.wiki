| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-01: Realizar cadastro |
| **Função** | Cadastrar as pessoas no sistema |
| **Atores** | Usuário e Funcionário |
| **Pré-condição** | |
| **Pós-condição** | Guardar as informações no sistema |
| **Fluxo principal** | 1. Usuário entra na área de realização de cadastro <br> 2. Sistema mostra o formulário de cadastro pedindo: Nome, CPF, RG, email, telefone, senha, endereço e anexo de identidade. <br> 3. Usuário completa as informações. <br> 4. Sistema recebe as informações completadas. <br> 5. Sistema manda para funcionário formulário para verificação de identidade. <br> 6. Funcionário verifica as informações e confirma identidade.<br> 7. Sistema cria o usuário. <br>|
| **Fluxo alternativo** | |
| **Fluxo de exceção** | 3e1.1. Sistema notifica que não estão todos os campos preenchidos.<br> 3e1.2. Sistema volta ao fluxo principal 2.<br> <br> 6e1.1. Funcionário não verifica identidade. <br> 6e1.2. Sistema não cria o usuário.<br>
4e1.1. Sistema verifica que o CPF colocado já tem cadastro.<br> 4e1.2. Sistema notifica que já tem cadastro com esse CPF e vai para o Caso de Uso UC-02.|

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-02: Realizar login |
| **Função** | Logar as pessoas na plataforma |
| **Atores** | Usuário e Funcionário |
| **Pré-condição** | Ter cadastro |
| **Pós-condição** | Liberar o acesso à plataforma |
| **Fluxo principal** | 1. Sistema mostra o formulário de Login com os campos: CPF/email e Senha; E botões de: Realizar cadastro, Esqueci minha senha e Logar.<br> 2. Usuário completa o formulário.<br> 3. Sistema verifica as credenciais.<br> 4. Sistema loga o usuário.|
| **Fluxo alternativo** | 1a1.1. Usuário clica em Realizar Cadastro.<br> 1a1.2. Extensão para o caso de uso UC-01.<br><br> 1a2.1. Usuário clica em Esqueci minha senha.<br> 1a2.2. Sistema mostra o formulário pedindo o CPF e email do usuário.<br> 1a2.3. Sistema manda por email o link para alterar senha.<br> 1a2.4. Usuário clica no link enviado pelo email da corretora.<br> 1a2.5. Usuário muda a senha e pede a verificação de identidade (selfie).<br> 1a2.6. Sistema recebe as informações e manda apra o funcionário.<br> 1a2.7. Funcionário verifica a identidade.<br> 1a2.8. Sistema altera a senha e dispara email falando sobre a alteração.|
| **Fluxo de exceção** | 3e1.1. Sistema notifica que os campos não estão completos.<br>3e1.2. Sistema volta ao fluxo principal 1.<br><br>3e2.1. Sistema não encontra a credencial.<br>3e2.2. Sistema notifica que pode ter informações erradas ou não tem cadastro.<br>3e2.3. Sistema volta ao fluxo principal 1.|

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-03: Modificação do cadastro |
| **Função** | Modificar o cadastro |
| **Atores** | Usuário |
| **Pré-condição** | Estar logado no sistema |
| **Pós-condição** | Alterar o cadastro no sistema |
| **Fluxo principal** | 1. Usuário entra na área de modificação cadastral.<br> 2. Sistema mostra as opções de modificações.<br> 3. Usuário clica na opção desejada.<br> 4. Sistema mostra o formulário para a alteração.<br> 5. Usuário completa as informações.<br> 6. Sistema atualiza o cadastro.|
| **Fluxo alternativo** | |
| **Fluxo de exceção** | 6e1.1. Sistema não consegue atualizar.<br> 6e1.2. Sistema mostra que não consegue atualizar e para tentar novamente mais tarde.<br> 6e1.3. Sistema volta para o fluxo principal 4.<br><br> 6e2.1. Sistema notifica que o(s) campo(s) não estão completos.<br> 6e2.2. Sistema volta para o fluxo principal 4.|

| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-04: Realizar a Ordem de Compra (OC) |
| **Função** | Realizar a compra de ações na bolsa |
| **Atores** | Usuário e B3 |
| **Pré-condição** | Estar logado no sistema e ter dinheiro suficiente na carteira para comprar |
| **Pós-condição** | Comprar uma ação |
| **Fluxo principal** | 1. Usuário faz o pedido de realizar uma ordem de compra.<br> 2. Sistema faz pedido para a B3 das informações sobre a ação que se deseja realizar a ordem de compra (Compras recentes, Vendas recentes, Valor da ação).<br> 3. B3 manda essas informações para o sistema.<br> 4. Sistema mostra as informações para o Usuário.<br> 5. Usuário completa as informações necessárias (Quantidade de ações a serem compradas, Data para realizar a transação, Assinatura digital, Valor).<br> 6. Sistema confere a assinatura colocada pelo usuário.<br> 7. Sistema manda para a B3 as informações da OC.<br> 8. B3 coloca a OC na fila de compras.<br> 9. Sistema mostra que a compra foi enviada para a B3.<BR> 10. B3 notifica o sistema que a ação foi comprada. <br> 11. Sistema notifica o usuário da compra da ação.|
| **Fluxo alternativo** | 7a1.1. Sistema segura a ação até o valor desejado for atingido (caso já não seja o atual)<br> 7a1.2. Sistema volta para o fluxo principal 7.|
| **Fluxo de exceção** | 3e1.1. B3 não manda as informações por causa de problemas.<br> 3e1.2. Sistema mostra que tem um erro no sistema da B3 e para tentar novamente mais tarde.<br><br>6e1.1. Sistema verifica que a assinatura virtual não confere.<br>6e1.2. Sistema notifica o usuário que a assinatura está incorreta.<br>6e1.3. Sistema volta para o fluxo principal 2.|

Especificação | Descrição
-- | --
Identificação | UC-05: Alterar e consultar OC
Função | Realizar o cancelamento do pedido de OC
Atores | Usuário e B3
pré-condição | Estar logado no sistema e ter uma OC em andamento
pós-condição | Alterar o estado ou a OC
fluxo principal | 1. Usuário clica na OC. <br> 2. Sistema mostra opções de alteração e as informações sobre a OC. <br> 3. Usuário clica em alterar a OC.<br> 4. Sistema mostra a opção de cancelamento e alteração das informações da compra (Quantidade, preço de compra, data de realização).<br> 5. Usuário modifica o que deseja e fecha a janela.
fluxo alternativo | 2a1.1. Usuário clica em fechar a janela de consulta.<br> 2a1.2. Sistema vai para o item 5 do fluxo principal.<br> 3a1.1. Usuário clica em cancelar a ordem de compra.<br> 3a1.2. Sistema manda para a B3 o protocolo de cancelamento da OC.<br> 3a1.3. B3 cancela a OC e manda mensagem para o sistema do sucesso de   cancelamento.<br> 3a1.4. Sistema mostra mensagem de OC cancelada.
Fluxo de exceção | 3a1.3e1.1. B3 tem algum problema para cancelar a OC.<br> 3a1.3e1.2. Sistema mostra que esse protocolo deve ser feito mais tarde por   causa de problemas com a comunicação com a B3.

Especificação | Descrição
-- | --
Identificação | UC-06: Realizar a Ordem de Venda (OV)
Função | Realizar a venda das ações desejadas
Atores | Usuário e B3
pré-condição | Estar logado no sistema e ter uma OC realizado
pós-condição | Receber o dinheiro da OV
fluxo principal | 1. Usuário faz o pedido de realizar uma ordem de venda.<br> 2. Sistema faz pedido para a B3 das informações sobre a ação que se deseja   realizar a ordem de venda (Compras recentes, Vendas recentes, Valor da   ação).<br> 3. B3 manda essas informações para o sistema.<br> 4. Sistema mostra as informações para o Usuário.<br> 5. Usuário completa as informações necessárias (Quantidade de ações a serem   vendidas, Data para realizar a transação, Assinatura digital).<br> 6. Sistema confere a assinatura colocada pelo usuário.<br> 7. Sistema manda para a B3 as informações da OV.<br> 8. B3 coloca a OV na fila de compras.<br> 9. Sistema mostra que a compra foi enviada para a B3. 10. B3 notifica o sistema que a ação foi vendida. <br> 11. Sistema notifica o usuário da venda da ação.
fluxo alternativo |  7a1.1. Sistema segura a ação até o valor desejado for atingido (caso já não seja o atual)<br> 7a1.2. Sistema volta para o fluxo principal 7.
Fluxo de exceção | 3e1.1. B3 não manda as informações por causa de problemas.<br> 3e1.2. Sistema mostra que tem um erro no sistema da B3 e para tentar   novamente mais tarde.<br><br> 6e1.1. Sistema verifica que a assinatura virtual não confere.<br> 6e1.2. Sistema notifica o usuário que a assinatura está incorreta.<br> 6e1.3. Sistema volta para o fluxo principal 2.

Especificação | Descrição
-- | --
Identificação | UC-07: Alterar e consultar Ordem de Venda (OV)
Função | Realizar o cancelamento da OV
Atores | Usuário e B3
pré-condição | Estar logado no sistema e ter uma OV em andamento
pós-condição | Alterar o estado ou a OV em si
fluxo principal | 1. Usuário clica na OV.<br> 2. Sistema mostra opções de alteração e as informações sobre a OV.<br> 3. Usuário clica em alterar a OV.<br> 4. Sistema mostra a opção de cancelamento e alteração das informações da venda (Quantidade, preço de venda, data de realização).<br> 5. Usuário modifica o que deseja e fecha a janela.
fluxo alternativo | 2a1.1. Usuário clica em fechar a janela de consulta.<br> 2a1.2. Sistema vai para o item 5 do fluxo principal.<br><br>3a1.1. Usuário clica em cancelar a ordem de venda.<br> 3a1.2. Sistema manda para a B3 o protocolo de cancelamento da OV.<br> 3a1.3. B3 cancela a OV e manda mensagem para o sistema do sucesso de   cancelamento.<br>3a1.4. Sistema mostra mensagem de OV cancelada.
Fluxo de exceção | 3a1.3e1.1. B3 tem algum problema para cancelar a OV.<br> 3a1.3e1.2. Sistema mostra que esse protocolo deve ser feito mais tarde por   causa de problemas com a comunicação com a B3.

Especificação | Descrição
-- | --
Identificação | UC-08: Visualizar e personalizar a carteira de ações
Função | Vizualizar a carteira de ações, alterar o layout da carteira e realizar "Negócio Rápido"
Atores | Usuário
pré-condição | Estar logado
pós-condição |  
fluxo principal | 1. Usuário clica na opção de visualizar carteira.<br> 2.  Sistema disponibilza as informações da carteira junto a opção "Negócio Rápido".<br> 3. Usuário clica na opção de "Negócio Rápido".<br> 4. Sistema mostra a opção de compra e venda de ações.
fluxo alternativo | 2a1.1. Usuário clica para   modificar a carteira.<br> 2a1.2. Sistema abre a opções de fazer pastas na carteira para agrupar do   modo que desejar.<br>2a1.3. Usuário modifica como desejar e clica em salvar.<br> 2a1.4. Sistema salva as informações.<br><br> 4a1.1. Usuário clica na opção de compra.<br> 4a1.2. Sistema leva ele para o caso de uso UC-04.<br><br> 4a2.1. Usuário clica na opção de venda.<br> 4a2.2. Sistema leva o usuário para o caso de uso UC-06.
Fluxo de exceção | 3e1.1. Usuário clica para fechar a carteira.<br> 3e1.2. Sistema fecha a carteira.

Especificação | Descrição
-- | --
Identificação | UC-09: Visualizar o extrato
Função | Visualizar o extrato
Atores | Usuário
pré-condição | Estar logado
pós-condição |  
fluxo principal | 1. Usuário clica para ver o extrato.<br> 2. Sistema mostra o extrato de transações.
fluxo alternativo | 2a1.1. Usuário clica em cima de uma das transações.<br> 2a1.1. Sistema vai ou para Uc (visualizar compra) ou UC (visualizar venda)
Fluxo de exceção |  

Especificação | Descrição
-- | --
Identificação | UC-10: Exibir Ativos da Bolsa
Função | Exibir as altas e baixas da bolsa
Atores | Usuário e B3
pré-condição | Estar logado
pós-condição |  
fluxo principal | 1. Usuário clica na área de visualização de altas e baixas da bolsa.<br> 2. Sistema leva o usuário para a página.<br> 3. Sistema faz o pedido para a B3 das informações das altas e baixas.<br> 4. B3 disponibiliza as altas e baixas da bolsa.<br> 5. Sistema mostra para o usuário as altas e baixas.
fluxo alternativo |  
Fluxo de exceção |  

Especificação | Descrição
-- | --
Identificação | UC-11: Desenvolver sugestões
Função | Desenvolver sugestões de ações
Atores | Usuário
pré-condição | Estar logado
pós-condição |  
fluxo principal | 1. Usuário clica na área da   carteira. <br> 2. Sistema leva usuário a página. <br> 3. Sistema mostra na página susgestões de ações para compra.
fluxo   alternativo
Fluxo de exceção | 3e1.1. Sistema não consegue criar susgestões. <br> 3e1.2. Sistema mostra mensagem "Não foi possível criar sugestões, tente novamente mais tarde"

Especificação | Descrição
-- | --
Identificação | UC-12: Alertar por e-mail
Função | Alertar o usuário por e-mail
Atores |  
pré-condição | Ter cadastro
pós-condição | Receber alerta
fluxo principal | 1. Sistema recebe um alerta. <br> 2. Sistem cria um cria E-mail sobre alerta para o usuário     <br> 3. Sistema envia o E-mail para o usuário.
fluxo   alternativo |
Fluxo de   exceção |

Especificação | Descrição
-- | --
Identificação | UC-13: Criar guia do iniciante
Função | Criar um guia para iniciantes
Atores | Funcionário e usuário
pré-condição | Estar logado e ser novo
pós-condição | Saber usar o serviço
fluxo principal | 1. Funcionário cria o guia de iniciante para ser usado na primeira vez que é aberto o serviço. <br> 2. Funcionário manda para o sistema. <br> 3. Usuário loga pela primeira vez. <br> 4. Sistema dá a opção de ler o guia de iniciante. <br> 5. Usuário clica para ler o guia.
fluxo   alternativo |
Fluxo de exceção | 5e1.1. Usuário clica em opção "Não quero ler o guia". <br> 5e1.2.Sistema fecha a aba do guia.

Especificação | Descrição
-- | --
Identificação | UC-14: Apresentar a data e hora do último login
Função | Apresentar a data e hora do último login
Atores | Usuário
pré-condição | Estar logado e já ter logado antes
pós-condição |  
fluxo principal | 1. Usuário clica na aréa de vizualização da atividade da conta. <br> 2. Sistema busca última data e hora em que se efetuou o login. <br> 3. Sistema mostra a data e hora recebido na busca.
fluxo   alternativo |
Fluxo de exceção | 2e1.1. Sistema não consegue   buscar data e hora. <br> 2e1.2. Sistema apresenta mensagem "Não foi encontrada ultima data e hora de login, tente novamente mais tarde".






