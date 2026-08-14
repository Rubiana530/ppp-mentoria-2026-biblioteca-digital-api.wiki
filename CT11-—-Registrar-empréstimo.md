Objetivo:
Validar se a API permite registrar corretamente um empréstimo para um livro e um leitor existentes.

Endpoint:
POST /emprestimos

Pré-condição:  
API em execução.
Existência de um livro cadastrado.
Livro deve estar disponível.
Existência de um leitor cadastrado.
Livro não pode possuir outro empréstimo ativo.
Dados de entrada:
{
  "livroId": 1,
  "leitorId": 1
}

Passos:
Acessar o Swagger da API.
Localizar o endpoint POST /emprestimos.
Clicar em Try it out.
Informar o livroId e o leitorId.
Clicar em Execute.
Validar o código HTTP e o corpo da resposta.
Verificar a situação do livro após o empréstimo.

Resultado esperado:
A API deve retornar HTTP 201 e registrar o empréstimo.
A API deve associar o livro ao leitor;
registrar a data do empréstimo;
calcular automaticamente a data de devolução considerando 15 dias corridos;
alterar a disponibilidade do livro para false.

Resultado obtido: A API retornou HTTP 201.O empréstimo foi registrado com sucesso, conforme os dados apresentados na resposta.
ID do empréstimo: 1
ID do livro: 1
ID do leitor: 1
Data do empréstimo: 2026/08/14
Data prevista para devolução: 2026/08/29

Status do teste: PASSOU

<img width="890" height="828" alt="Captura de tela 2026-08-14 020513" src="https://github.com/user-attachments/assets/4c828213-91fe-4fc2-a306-61a9cd91a7d4" />
