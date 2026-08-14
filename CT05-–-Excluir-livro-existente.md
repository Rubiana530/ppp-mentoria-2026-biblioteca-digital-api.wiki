Objetivo:
Validar se a API permite excluir corretamente um livro cadastrado utilizando seu ID.

Endpoint:
DELETE /livros/{id}

Pré-condição:
API em execução e existência de um livro cadastrado com o ID informado.

Campo | Valor 
ID    | 3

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
A API retornou HTTP 200 e apresentou uma mensagem de livro removido com sucesso.

Status do teste: PASSOU


<img width="1418" height="883" alt="Captura de tela 2026-08-13 234038" src="https://github.com/user-attachments/assets/ddddf778-d05a-4620-a53d-c2fb64552150" />



