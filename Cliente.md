O cliente da rede social foi desenvolvido utilizando React, aproveitando sua flexibilidade para criar uma interface agradável e sua facilidade de comunicação com múltiplos servidores. Foram utilizadas as bibliotecas Axios e React Query para lidar com as requisições e o gerenciamento de dados.

## Rotas

Foram desenvolvidas algumas das seguintes rotas para a utilizacao da aplicacao:

### Autenticação

ATENCAO: Por simplicidade e foco no sistema distribuído de troca de mensagens, não foram implementadas medidas de segurança como autenticação via JWT. As rotas de criação e login de usuários foram feitas de forma básica.

* `/signup` - Criação de um novo usuário.
* `/login` - Login de um usuário já cadastrado.

### Social

* `/` - Página principal, exibe os posts de todos os usuários.
* `/social` - Mostra quem o usuário logado segue e quem o segue.
* `/chat` - Lista de usuários com quem é possível trocar mensagens.
* `/chat/{id}` - Sala de conversa entre o usuário logado e outro usuário.
* `/profile` - Perfil do usuário logado.
* `/profile/{id}` - Perfil de outro usuário, com a opção de segui-lo.

## Chat

Para a troca de mensagens, ja existe um servidor que atua como publisher, porem como o navegador nao e capaz de atuar como subscriber devido a limitacoes o protocolo HTTP2 e a biblioteca ZMQ, o frontend consome de um servidor que atua como gateaway para ler as mensagens em tempo real utilizando a biblioteca WebSocket, ao mesmo tempo que envia requisices para outro servidor para publicar as mensagens.

### Envio de mensagem

```javascript
const payload = {
            room_id: roomId,
            conteudo: message,
            autor_id: user.id,
};

fetch(`http://127.0.0.1:9000/chat/${roomId}/messages`, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(payload),
});
```

### Leitura de mensagens

```javascript
 const socket = new WebSocket("ws://localhost:6969");

    socket.onopen = () => {
        console.log("[WebSocket] Conectado");
    };

    socket.onmessage = (event) => {
        try {
            const data = JSON.parse(event.data); // { topic, content }
            const mensagem = JSON.parse(data.content); // { autor_id, conteudo, timestamp }

            const topicRoomId = data.topic.replace("room_", "");
            if (topicRoomId === roomId) {
                setRealtimeMessages((prev) => [...prev, mensagem]);
            } else {
                console.log("[WS] Mensagem de outra sala ignorada");
            }
        } catch (err) {
            console.error("Erro ao parsear mensagem:", err);
        }
    };
```