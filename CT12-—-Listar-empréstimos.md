Objetivo:
Validar se a API permite listar corretamente os empréstimos cadastrados.

Endpoint:
GET /empréstimos

Pré-condição:
API em execução e existência de pelo menos um empréstimo cadastrado.

Dados de entrada:
Não se aplica.

Passos:
Acessar o Swagger da API.
Localizar o endpoint GET /empréstimos

Clicar em Try it out.
Clicar em Execute.
Validar o código HTTP.
Validar os dados apresentados na resposta.

Resultado esperado:
A API deve retornar HTTP 200 e apresentar a lista de empréstimos cadastrados.
A resposta deve apresentar as informações referentes aos empréstimos, incluindo, conforme implementado na API:
ID do empréstimo;
ID do livro;
ID do leitor;
data do empréstimo;
data prevista para devolução;
Situação/status do empréstimo.

Resultado obtido: A API retornou HTTP 200 e apresentou corretamente 2 empréstimos cadastrados.
Foram apresentados os seguintes dados:
ID do empréstimo
ID do livro
ID do leitor
Data do empréstimo
Data prevista para devolução

Status: PASSOU

<img width="1187" height="677" alt="Captura de tela 2026-08-14 021541" src="https://github.com/user-attachments/assets/f35c840d-d41f-4ec8-8aa0-6b0e19fb02d6" />
