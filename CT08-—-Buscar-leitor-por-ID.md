Objetivo:
Validar se a API permite consultar corretamente um leitor cadastrado utilizando seu ID.

Endpoint:
GET /leitores/{id}

Pré-condição:
API em execução e existência de um leitor cadastrado com o ID informado.

Campo | Valor  
ID    | 1

Passos:
Acessar o Swagger da API.
Localizar o endpoint GET /leitores/{id}.
Clicar em Try it out.
Informar o ID do leitor.
Clicar em Execute.
Validar o código HTTP.
Validar os dados apresentados na resposta.

Resultado esperado:
A API deve retornar HTTP 200 e apresentar os dados do leitor correspondente ao ID informado.

Resultado obtido:
API retornou HTTP 200 com a mensagem Leitor encontrado.

Status do teste: PASSOU
<img width="1420" height="912" alt="Captura de tela 2026-08-14 001239" src="https://github.com/user-attachments/assets/a57ae505-40c1-487c-9184-99c947c8b616" />
