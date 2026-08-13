Objetivo:
Validar se a API permite excluir corretamente um livro cadastrado utilizando seu ID.

Endpoint:
DELETE /livros/{id}

Pré-condição:
API em execução e existência de um livro cadastrado com o ID informado.

Campo | Valor 
ID    | 5

Confirme no GET /livros qual ID você deseja excluir antes de executar.

Passos:
Acessar o Swagger da API.
Localizar o endpoint DELETE /livros/{id}.
Clicar em Try it out.
Informar o ID do livro.
Clicar em Execute.
Validar o código HTTP e a mensagem retornada.
Executar o GET /livros para confirmar que o livro não está mais disponível.

Resultado esperado:
A API deve retornar HTTP 200 e confirmar a exclusão do livro. Ao consultar novamente a lista de livros, o livro excluído não deve ser apresentado.

Resultado obtido:
A API retornou HTTP 200 e apresentou e mensagem de livro excluído.

Status: 🟢 PASSOU


<img width="743" height="463" alt="Captura de tela 2026-08-13 200138" src="https://github.com/user-attachments/assets/d56d7ba4-4c12-43bc-95ba-c48d99f66717" />


