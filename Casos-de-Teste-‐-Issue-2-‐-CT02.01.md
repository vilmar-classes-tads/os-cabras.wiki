**ID:** CT-02.01

**Título:** Tentativa de gerenciamento de projeto por usuário não-coordenador

**Pré-condições:**
*   O sistema deve estar acessível.
*   O usuário está autenticado com um perfil que **não** possui a função de Coordenador (ex: Discente).
*   Existe pelo menos um projeto cadastrado no sistema.

**Dados:**
*   Nome: Discente Teste
*   CPF: 333.333.333-33
*   Função: Discente
*   CH: 20h
*   Plano de trabalho: plano_discente.pdf

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário acessa a lista de projetos disponíveis. | A lista de projetos é exibida. |
| 2 | O usuário seleciona um projeto e tenta executar uma ação de gerenciamento (ex: editar ou excluir). | O sistema deve verificar as permissões do usuário. |
| 3 | O sistema processa a requisição. | O sistema deve **negar** a ação, exibir uma mensagem de erro informando que "apenas coordenadores podem gerenciar projetos" e manter o projeto inalterado. |