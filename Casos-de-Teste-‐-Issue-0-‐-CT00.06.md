**ID:** CT-00.06

**Título:** Garantir que a senha do usuário seja armazenada em hash

**Pré-condições:**
* O sistema deve estar acessível.
* O usuário está na tela de cadastro de usuários.
* O mecanismo de persistência em memória deve permitir inspeção do objeto salvo.
* A aplicação deve possuir configuração de hashing de senha (ex.: BCrypt, Argon2 ou PBKDF2).

**Dados:**
* Nome: Discente Senha Hash
* CPF: 529.982.247-25
* Função: Discente
* CH: 20h
* Plano de trabalho: plano_teste.pdf
* Senha: Senha@123

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário preenche os dados obrigatórios, informando a senha `Senha@123`, e clica em cadastrar. | O sistema cria o usuário com sucesso. |
| 2 | O testador inspeciona o objeto persistido na base em memória ou no repositório de usuários. | O campo de senha **não** deve conter o valor em texto puro `Senha@123`. |
| 3 | O testador verifica o valor armazenado e realiza a autenticação com a senha correta e com uma senha incorreta. | O valor armazenado deve ser um hash seguro, com salt, e a autenticação com a senha correta deve funcionar; com senha incorreta, deve falhar. A senha não deve ser exposta em logs ou respostas da API. |