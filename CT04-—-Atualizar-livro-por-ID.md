Objetivo:
Validar se a API permite atualizar corretamente os dados de um livro já cadastrado.

Endpoint:
PUT /livros/{id}

Pré-condição:
API em execução e existência de um livro cadastrado com o ID 1.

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
Localizar o endpoint PUT /livros/{id}.
Clicar em Try it out.
Informar o ID 1.
Inserir os novos dados no Body.
Alterar o título para O Senhor dos Anéis - Edição Especial.
Clicar em Execute.
Validar o código HTTP e os dados retornados.

Resultado esperado:
A API deve retornar HTTP 200, atualizar os dados do livro e manter o livro associado ao ID 1.

Resultado obtido:
A API retornou HTTP 200 e o livro foi atualizado com sucesso. O título alterado e os demais dados foram apresentados corretamente na resposta.

Status:
🟢 PASSOU

<img width="741" height="702" alt="Captura de tela 2026-08-12 173731" src="https://github.com/user-attachments/assets/f75ad826-1f1b-499f-b484-88ad534dbdc8" />

