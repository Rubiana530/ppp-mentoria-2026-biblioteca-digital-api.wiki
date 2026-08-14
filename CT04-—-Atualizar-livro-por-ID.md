Objetivo:
Validar se a API permite atualizar corretamente os dados de um livro já cadastrado.

Endpoint:
PUT /livros/{id}

Pré-condição:
API em execução e existência de um livro cadastrado com o ID 4.

Dados de entrada:
ID: 1

Body:
{
  "titulo": "A Revolução dos Bichos - edição especial",
  "autor": "George Orwell",
  "isbn": "9788535909555",
  "anoPublicacao": 1945,
  "categoria": "Ficção"
}

Passos:
Acessar o Swagger da API.
Localizar o endpoint PUT /livros/{id}.
Clicar em Try it out.
Informar o ID 1.
Inserir os novos dados no Body.
Alterar o título para "A Revolução dos Bichos- Edição Especial".
Clicar em Execute.
Validar o código HTTP e os dados retornados.

Resultado esperado:
A API deve retornar HTTP 200, atualizar os dados do livro e manter o livro associado ao ID 4.

Resultado obtido:
A API retornou HTTP 200 e o livro foi atualizado com sucesso. O título alterado e os demais dados foram apresentados corretamente na resposta.

Status do teste: PASSOU

<img width="1417" height="842" alt="Captura de tela 2026-08-13 235011" src="https://github.com/user-attachments/assets/c9477777-28bc-4754-b88e-3a67dd708d5a" />


