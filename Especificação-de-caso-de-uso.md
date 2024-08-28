| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-01: Realizar cadastro |
| **Função** | Cadastrar as pessoas no sistema |
| **Atores** | Usuário e Funcionário |
| **Pré-condição** | |
| **Pós-condição** | Guardar as informações no sistema |
| **Fluxo principal** | 1. Usuário entra na área de realização de cadastro <br> 2. Sistema mostra o formulário de cadastro pedindo: Nome, CPF, RG, email, telefone, senha, endereço e anexo de identidade. <br> 3. Usuário completa as informações. <br> 4. Sistema recebe as informações completadas. <br> 5. Sistema manda para funcionário formulário para verificação de identidade. <br> 6. Funcionário verifica as informações e confirma identidade.<br> 7. Sistema cria o usuário. <br>|
| **Fluxo alternativo** | |
| **Fluxo de exceção** | 3e1.1. Sistema notifica que não estão todos os campos preenchidos.<br> 3e1.2. Sistema volta ao fluxo principal 2.<br> <br> 6e1.1. Funcionário não verifica identidade. <br> 6e1.2. Sistema não cria o usuário.<br>|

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