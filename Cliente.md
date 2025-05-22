# Cliente

O cliente da rede social foi desenvolvido utilizando React, aproveitando sua flexibilidade para criar uma interface agradável e sua facilidade de comunicação com múltiplos servidores. Foram utilizadas as bibliotecas Axios e React Query para lidar com as requisições e o gerenciamento de dados.

## Rotas

Foram desenvolvidas algumas das seguintes rotas para a utilizacao da aplicacao:

#### Authenticacao

ATENCAO: Por simplicidade e foco no sistema distribuído de troca de mensagens, não foram implementadas medidas de segurança como autenticação via JWT. As rotas de criação e login de usuários foram feitas de forma básica.

* `/signup` - Criação de um novo usuário.
* `/login` - Login de um usuário já cadastrado.

#### Social

* `/` - Página principal, exibe os posts de todos os usuários.
* `/social` - Mostra quem o usuário logado segue e quem o segue.
* `/chat` - Lista de usuários com quem é possível trocar mensagens.
* `/chat/{id}` - Sala de conversa entre o usuário logado e outro usuário.
* `/profile` - Perfil do usuário logado.
* `/profile/{id}` - Perfil de outro usuário, com a opção de segui-lo.