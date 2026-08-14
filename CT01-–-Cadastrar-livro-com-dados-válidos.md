Objetivo:
Validar se a API permite cadastrar um livro utilizando dados válidos.

Endpoint:
POST /livros

Pré-condição:
API em execução.

Dados de entrada:

{
  "id": 4,
  "titulo": "A Revolução dos Bichos",
  "autor": "George Orwell",
  "isbn": "9788535909555",
  "anoPublicacao": 1945,
  "categoria": "Ficção",
  "disponível": true
}

Passos:
Acessar o Swagger da API.
Localizar o endpoint POST /livros.
Clicar em Try it out.
Inserir os dados no Body.
Clicar em Execute.
Validar o código HTTP e o corpo da resposta.

Resultado esperado:
A API deve cadastrar o livro e retornar HTTP 201, gerar um ID para o livro e definir disponível como true.

Resultado obtido:
A API retornou HTTP 201 e o livro foi cadastrado com sucesso, com geração de ID e disponibilidade definida como true.

Status do teste:PASSOU

<img width="1420" height="807" alt="Captura de tela 2026-08-13 234430" src="https://github.com/user-attachments/assets/2ce1d9cc-fcec-408b-8512-4f3bbd3629de" />
