Objetivo:
Validar se a API permite consultar corretamente um livro cadastrado utilizando seu ID.

Endpoint:
GET /livros/{id}

Pré-condição:
Existir um livro cadastrado na API com o ID informado.

Dados de entrada:
Campo ID
Valor 1

Passos:
Acessar o Swagger da API.
Localizar o endpoint GET /livros/{id}.
Clicar em Try it out.
Informar o ID 1.
Clicar em Execute.
Validar o código HTTP e o corpo da resposta.

Resultado esperado:
Retornar HTTP 200.
Retornar o livro correspondente ao ID informado.
Os dados do livro devem estar corretos.
A resposta deve estar no formato JSON.

Resultado obtido:
HTTP 200 
Livro O Senhor dos Anéis retornado corretamente 
ID 1 retornado corretamente 
<img width="1426" height="897" alt="Captura de tela 2026-08-12 172229" src="https://github.com/user-attachments/assets/1757a3ad-d1dd-4e0b-be65-6b189ead0976" />

Dados do livro apresentados em JSON 

Status: 🟢 PASSOU
