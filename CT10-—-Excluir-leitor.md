Objetivo:
Validar se a API permite excluir corretamente um leitor cadastrado utilizando seu ID.

Endpoint:
DELETE /leitores/{id}

Pré-condição:
API em execução e existência de um leitor cadastrado.

Campo | Valor
   ID |  1

Passos:
Acessar o Swagger da API.

Localizar o endpoint DELETE /leitores/{id}.
Clicar em Try it out.
Informar o ID do leitor.
Clicar em Execute.
Validar o código HTTP e a mensagem retornada.
Executar GET /leitores para confirmar a exclusão.

Resultado esperado:
A API deve retornar HTTP 200 e confirmar a exclusão do leitor. Ao consultar novamente a lista, o leitor excluído não deve ser apresentado.

Resultado obtido: A API retorna HTTP Error: Not Found,

Status do teste: BUG

<img width="1431" height="870" alt="Captura de tela 2026-08-14 012228" src="https://github.com/user-attachments/assets/94d6184a-79c0-4f9a-9691-fc73aca2ee07" />
<img width="1187" height="903" alt="Captura de tela 2026-08-14 012532" src="https://github.com/user-attachments/assets/4dac7dc2-51b5-4221-ad72-e6384b224289" />



