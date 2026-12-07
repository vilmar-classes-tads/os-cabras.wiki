**ID:** CT-02.03

**Título:** Tentativa de edição de projeto já submetido (status diferente de "Em Correção")

**Pré-condições:**
*   O sistema deve estar acessível.
*   O usuário está autenticado como **Coordenador** (para isolar o teste da regra de permissão).
*   Existe um projeto com o status **"Submetido"** (e que **não** está "Em Correção") cadastrado no sistema.

**Dados:**
*   Nome: Coordenador Teste
*   CPF: 111.111.111-11
*   Função: Coordenador
*   CH: 40h
*   Plano de trabalho: plano_coordenacao.pdf

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O coordenador acessa a lista de projetos e localiza um projeto com status "Submetido". | O projeto é localizado. |
| 2 | O coordenador tenta editar o projeto. | O sistema deve verificar o status do projeto. |
| 3 | O sistema processa a requisição. | O sistema deve **bloquear** a edição, lançar uma exceção (ou exibir mensagem) informando que "projetos submetidos não podem ser editados, exceto se estiverem em status de correção" e manter o projeto inalterado. |