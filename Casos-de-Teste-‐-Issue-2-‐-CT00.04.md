**ID:** CT-00.04

**Título:** Rejeitar cadastro de usuário com CPF de formato válido e dígitos verificadores inválidos

**Pré-condições:**
* O sistema deve estar acessível.
* O usuário está na tela de cadastro de usuários.
* A validação de CPF deve contemplar o algoritmo oficial de dígitos verificadores, não apenas a máscara.

**Dados:**
* Nome: Discente CPF Inválido
* CPF: 529.982.247-24
* Função: Discente
* CH: 20h
* Plano de trabalho: plano_teste.pdf
* Senha: Senha@123

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário preenche os dados obrigatórios com o CPF `529.982.247-24`, que possui formato válido, mas dígitos verificadores inválidos. | Os dados são preenchidos sem erro de máscara. |
| 2 | O usuário clica no botão cadastrar. | O sistema valida o CPF pelo algoritmo oficial e **rejeita** o cadastro. |
| 3 | O sistema processa a requisição. | O sistema exibe mensagem informando que o CPF é inválido e **não persiste** o usuário na base em memória. |