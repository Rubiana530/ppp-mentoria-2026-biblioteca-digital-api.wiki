Objetivo:
Validar se a API permite consultar corretamente um livro cadastrado utilizando seu ID.

Endpoint:
GET /livros/{id}

Pré-condição:
API em execução e existência de um livro cadastrado com o ID informado.

Dados de entrada:

Campo | Valor
ID    | 1

Passos:
Acessar o Swagger da API.
Localizar o endpoint GET /livros/{id}.
Clicar em Try it out.
Informar o ID 1.
Clicar em Execute.
Validar o código HTTP e o corpo da resposta.
Validar se os dados retornados correspondem ao livro consultado.

Resultado esperado:
A API deve retornar HTTP 200 e apresentar os dados do livro correspondente ao ID informado em formato JSON.

Resultado obtido:
A API retornou HTTP 200 e apresentou corretamente os dados do livro O Senhor dos Anéis, correspondente ao ID 1.

Status do teste: PASSOU

<img width="1426" height="897" alt="Captura de tela 2026-08-12 172229" src="https://github.com/user-attachments/assets/1757a3ad-d1dd-4e0b-be65-6b189ead0976" />

