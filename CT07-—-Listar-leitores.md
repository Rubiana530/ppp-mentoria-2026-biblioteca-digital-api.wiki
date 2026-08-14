Objetivo:
Validar se a API permite listar corretamente os leitores cadastrados.

Endpoint:
GET /leitores

Pré-condição:
API em execução e existência de pelo menos um leitor cadastrado.

Dados de entrada:
Não se aplica.

Passos:
Acessar o Swagger da API.
Localizar o endpoint GET /leitores.
Clicar em Try it out.
Clicar em Execute.
Validar o código HTTP e o corpo da resposta.
Verificar se os leitores cadastrados são apresentados corretamente.

Resultado esperado:
A API deve retornar HTTP 200 e uma lista contendo os leitores cadastrados.
Cada leitor deve apresentar seus dados cadastrados, incluindo:
id-
nome-
email-
telefone-
cpf.

Resultado obtido:
Retornando HTTP 200 e uma lista contendo os leitores cadastrados, incluindo:
id
nome
email
telefone
cpf

Status do teste: PASSOU

<img width="1421" height="805" alt="Captura de tela 2026-08-14 000104" src="https://github.com/user-attachments/assets/6c9f150b-b131-4341-959a-287178de2c8b" />
.





