**ID:** CT-00.05

**Título:** Cadastro de usuário com e sem preenchimento dos campos opcionais

**Pré-condições:**
* O sistema deve estar acessível.
* O usuário está na tela de cadastro de usuários.
* Os campos opcionais da Issue 0 estão definidos no contrato da aplicação (ex.: CH e Plano de trabalho, quando aplicável).
* O CPF informado deve ser válido.

**Dados:**
* Nome: Discente Campos Opcionais
* CPF: 529.982.247-25
* Função: Discente
* CH: não informado na execução A; 20h na execução B
* Plano de trabalho: não enviado na execução A; plano_teste.pdf na execução B
* Senha: Senha@123

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Execução A: o usuário preenche apenas os campos obrigatórios, deixando os campos opcionais vazios ou não enviados, e clica em cadastrar. | O sistema cria o usuário com sucesso, sem lançar exceção por ausência dos campos opcionais. |
| 2 | Execução B: o usuário preenche os mesmos dados obrigatórios e também informa os campos opcionais, e clica em cadastrar. | O sistema cria o usuário com sucesso, sem alterar o comportamento de validação dos campos obrigatórios. |
| 3 | O sistema processa as duas requisições. | Os campos opcionais, quando presentes ou ausentes, **não impedem** a criação do usuário; os dados obrigatórios continuam sendo validados normalmente. |