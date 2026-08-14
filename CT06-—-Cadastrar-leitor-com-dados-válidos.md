Objetivo:
Validar se a API permite cadastrar um leitor utilizando dados válidos.

Endpoint:
POST /leitores

Pré-condição:
API em execução.

Dados de entrada:
{
  "nome": "Carlos Oliveira",
  "email": "carlos.oliveira@email.com",
  "telefone": "11988887777",
  "cpf": "98765432100"
}
Passos:
Acessar o Swagger da API.
Localizar o endpoint POST /leitores.
Clicar em Try it out.
Inserir os dados no Body.
Clicar em Execute.
Validar o código HTTP e o corpo da resposta.

Resultado esperado:
A API deve cadastrar o leitor e retornar HTTP 201, gerando um ID para o leitor.

Resultado obtido:
A API retornou HTTP 201 e apresentou a mensagem Leitor cadastrado com sucesso.

Status do teste: PASSOU
<img width="1417" height="795" alt="Captura de tela 2026-08-13 201550" src="https://github.com/user-attachments/assets/b18aaf10-6a75-41a8-bdbc-9a10456fe77b" />


