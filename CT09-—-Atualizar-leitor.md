Objetivo:
Validar se a API permite atualizar corretamente os dados de um leitor já cadastrado.

Endpoint:
PUT /leitores/{id}

Pré-condição:
API em execução e existência de um leitor cadastrado com o ID informado.

Dados de entrada:
ID: 1
Body:
{
  "nome": "Carlos Oliveira Santos",
  "email": "carlos.santos@email.com",
  "telefone": "11977776666",
  "cpf": "98765432100"
}

Passos:
Acessar o Swagger da API.
Localizar o endpoint PUT /leitores/{id}.
Clicar em Try it out.
Informar o ID do leitor.
Inserir os dados atualizados no Body.
Alterar, por exemplo, o nome, e-mail e telefone.
Clicar em Execute.
Validar o código HTTP e os dados retornados.
Executar GET /leitores/{id} para confirmar que a alteração foi persistida.

Resultado esperado:
A API deve retornar HTTP 200 e atualizar os dados do leitor informado. Os dados alterados devem permanecer associados ao mesmo ID.

Resultado obtido:
A API retornou um HTTP 404 Leitor não encontrado.

Status do teste: Bug

<img width="1426" height="897" alt="Captura de tela 2026-08-14 005349" src="https://github.com/user-attachments/assets/64be2bc4-43b6-41ef-9df3-477e0ad75b70" />
<img width="1418" height="901" alt="Captura de tela 2026-08-14 004744" src="https://github.com/user-attachments/assets/5801f9b4-71ea-4eac-914d-c0b48d98fc35" />
<img width="1417" height="701" alt="Captura de tela 2026-08-14 004811" src="https://github.com/user-attachments/assets/f9b9c189-6321-4c67-9fb1-3aedd863d571" />




