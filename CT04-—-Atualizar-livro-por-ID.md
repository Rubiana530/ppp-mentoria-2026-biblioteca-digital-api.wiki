Objetivo:
Validar se a API permite atualizar corretamente os dados de um livro já cadastrado.

Endpoint:
PUT /livros/{id}

Pré-condição:
Existir um livro cadastrado com o ID 1.
Dados de entrada:
ID: 1

Body:
{
  "titulo": "O Senhor dos Anéis - Edição Especial",
  "autor": "J.R.R Tolkien",
  "isbn": "9788553613379",
  "anoPublicacao": 1954,
  "categoria": "Fantasia"
}
Passos:
Acessar o Swagger da API.
Localizar PUT /livros/{id}.
Clicar em Try it out.
Informar o ID 1.
Inserir "Edição Especial " no título da requisição.
<img width="741" height="702" alt="Captura de tela 2026-08-12 173731" src="https://github.com/user-attachments/assets/f75ad826-1f1b-499f-b484-88ad534dbdc8" />

Clicar em Execute.
Validar o código HTTP e os dados retornados.

Resultado esperado:
Retornar HTTP 200.
Atualizar os dados do livro.
Manter o livro associado ao ID 1.

Resultado obtido:
O livro foi atualizado com sucesso.

A API retornou o status esperado.
Os dados alterados foram apresentados corretamente.

A resposta foi retornada em JSON.
Status: 🟢 PASSOU


