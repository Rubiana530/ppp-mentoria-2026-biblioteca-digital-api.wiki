Objetivo:
Validar se a API permite cadastrar um livro utilizando dados válidos.

Endpoint:
POST /livros

Pré-condição:
API em execução.

Dados de entrada:
{
  "titulo": "O Senhor dos Anéis",
  "autor": "J.R.R Tolkien",
  "isbn": "9788533613379",
  "anoPublicacao": 1954,
  "categoria": "Fantasia"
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

Status:
🟢 PASSOU

<img width="803" height="363" alt="Captura de tela 2026-08-12 160632" src="https://github.com/user-attachments/assets/b944eac0-83a5-4651-9244-076b528c4012" />
