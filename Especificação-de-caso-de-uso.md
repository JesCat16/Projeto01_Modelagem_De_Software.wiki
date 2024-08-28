| Especificação | Descrição |
| --- | --- |
| **Identificação** | UC-01: Realizar cadastro |
| **Função** | Cadastrar as pessoas no sistema |
| **Atores** | Usuário e Funcionário |
| **Pré-condição** | |
| **Pós-condição** | Guardar as informações no sistema |
| **Fluxo principal** | 1. Usuário entra na área de realização de cadastro <br> 2. Sistema mostra o formulário de cadastro pedindo: Nome, CPF, RG, email, telefone, senha, endereço e anexo de identidade. <br> 3. Usuário completa as informações. <br> 4. Sistema recebe as informações completadas. <br> 5. Sistema manda para funcionário formulário para verificação de identidade. <br> 6. Funcionário verifica as informações e confirma identidade.<br> 7. Sistema cria o usuário. <br>
|
| **Fluxo alternativo** | |
| **Fluxo de exceção** | 3e1.1. Sistema notifica que não estão todos os campos preenchidos.<br> 3e1.2. Sistema volta ao fluxo principal 2.<br> <br> 6e1.1. Funcionário não verifica identidade. <br> 6e1.2. Sistema não cria o usuário.<br>
|