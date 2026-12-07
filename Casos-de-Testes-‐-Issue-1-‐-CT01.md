**ID:** CT-01.01

**Título:** verificar se e somente se Adms podem gerenciar editais

**Pré-condições:**
* O sistema deve estar acessível.
* Dois usuários logados, um com perfil de Administrador e um sem esses privilégios.
* Os usuários estão na tela inicial (após a tela de cadastro).
* No mínimo, um edital já criado


**Dados:**
* Usuário_1: Objeto do tipo Usuario
* Perfil: Administrador
* Usuário_2: Objeto do tipo Usuario
* Perfil: Padrao (qualquer um sem privilégios de um administrador)

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Usuário com perfil Administrador seleciona a opção para visualizar um edital. | O edital em questão é retornado e exibido. |
| 2 | Usuário com perfil Padrão tenta visualizar um edital. | O edital em questão é retornado e exibido. |
| 3 | Usuário com perfil Administrador seleciona a opção para criar um edital. | seção com um formulário de cadastro é disponibilizado, posteriormente criando o edital |
| 4 | Usuário com perfil Administrador seleciona a opção para editar um edital. | seção com um formulário de edição é disponibilizado, com os campos já preenchidos com os valores do edital existente. |
| 5 | Usuário com perfil Administrador seleciona a opção para excluir um edital. | o edital em questão é apagado e uma mensagem de confirmação deve ser exibida. "edital excluído" |
| 6 | Usuário com perfil Padrao seleciona a opção de criar um edital | Uma mensagem de "erro" deve ser retornada indicando que "você não tem permissão para gerenciar editais" o Usuário é redirecionada ao menu principal. |
| 7 | Usuário com perfil Padrao seleciona a opção de editar um edital | Uma mensagem de "erro" deve ser retornada indicando que "você não tem permissão para gerenciar editais" o Usuário é redirecionada ao menu principal. |
| 8 | Usuário com perfil Padrao seleciona a opção para excluir um edital | Uma mensagem de "erro" deve ser retornada indicando que "você não tem permissão para gerenciar editais" o Usuário é redirecionada ao menu principal. |