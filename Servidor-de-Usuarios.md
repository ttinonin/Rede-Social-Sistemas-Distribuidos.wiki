Foi desenvolvido um servidor dedicado para o registro, autenticação e gerenciamento de usuários, utilizando Golang e um banco de dados SQLite.

## Rotas

Foram programadas as seguintes rotas:

* `GET - /users` Lista todos os usuários cadastrados.
* `POST - /users` Cria um novo usuário.
* `POST - /users/login` Realiza login de um usuário.
* `GET - /users/{id}` Retorna os dados de um usuário específico.
* `PUT - /users/{id}` Atualiza os dados de um usuário.
* `DELETE - /users/{id}` Remove um usuário do sistema.

## Código Fonte

O código fonte para este servidor pode ser encontrado [aqui](https://github.com/ttinonin/Rede-Social-Sistemas-Distribuidos/blob/main/server/go_social/main.go)