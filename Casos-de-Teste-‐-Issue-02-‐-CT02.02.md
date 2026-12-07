**ID:** CT-02.02

**Título:** Tentativa de edição de rascunho por usuário não-coordenador

**Pré-condições:**
*   O sistema deve estar acessível.
*   O usuário está autenticado com um perfil que **não** é Coordenador (ex: Discente).
*   Existe um projeto com o status **"Rascunho"** cadastrado no sistema.

**Dados:**
*   Nome: Discente Teste
*   CPF: 333.333.333-33
*   Função: Discente
*   CH: 20h
*   Plano de trabalho: plano_discente.pdf

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário acessa a lista de projetos e localiza um projeto com status "Rascunho". | O projeto é localizado. |
| 2 | O usuário tenta abrir o projeto para edição. | O sistema deve verificar as permissões e o status do projeto. |
| 3 | O sistema processa a requisição. | O sistema deve **negar** a edição, exibir uma mensagem de erro informando que "apenas coordenadores podem editar rascunhos" e manter o projeto inalterado. |