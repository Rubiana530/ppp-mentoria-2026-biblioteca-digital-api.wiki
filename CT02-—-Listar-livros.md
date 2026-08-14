Objetivo:
Validar se a API permite listar os livros cadastrados.

Endpoint:
GET /livros

Pré-condição:
API em execução e existência de livros cadastrados.

Dados de entrada:
Não se aplica.

Passos:
Acessar o Swagger da API.
Localizar o endpoint GET /livros.
Clicar em Try it out.
Clicar em Execute.
Validar o código HTTP e o corpo da resposta.

Resultado esperado:
A API deve retornar HTTP 200 e uma lista contendo os livros cadastrados.
Cada livro deve apresentar os campos:
id-
titulo-
autor-
isbn-
anoPublicacao-
categoria-
disponivel

Resultado obtido:
A API retornou HTTP 200 e apresentou a lista dos livros retornada com sucesso.

Status do teste: PASSOU
<img width="1417" height="822" alt="Captura de tela 2026-08-13 233159" src="https://github.com/user-attachments/assets/3c0be600-19dd-4baf-a716-1ff4fa713159" />



