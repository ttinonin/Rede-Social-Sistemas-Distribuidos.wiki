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

Para a troca de mensagens em tempo real, foi adotada uma arquitetura com múltiplos servidores. Um dos servidores atua como publisher, responsável por disseminar as mensagens enviadas. No entanto, como navegadores não conseguem atuar diretamente como subscribers devido a limitações do protocolo HTTP/2 e da biblioteca ZeroMQ (ZMQ), foi necessário um intermediário.

Assim, o frontend se comunica com um servidor gateway, que faz a ponte entre o WebSocket e o backend com ZMQ. Esse gateway permite que o cliente receba mensagens em tempo real via WebSocket e, ao mesmo tempo, envie mensagens para outro servidor responsável por publicá-las na rede.

### Envio de mensagem

O envio de mensagens é feito através de uma requisição HTTP para o servidor publisher:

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

### Recebimento de mensagens

O recebimento das mensagens é feito via WebSocket conectado ao servidor gateway. Cada mensagem recebida possui um tópico que identifica a sala de origem, e apenas mensagens da sala atual são exibidas:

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

## Posts

A funcionalidade de publicações (posts) foi implementada com uma arquitetura simples. As requisições são feitas diretamente para o servidor localizado em http://127.0.0.1:9000, utilizando métodos HTTP via Axios.

Abaixo estão dois exemplos principais de interação com os posts: criação e listagem.

```typescript
export const createPost = async (
    titulo: string,
    conteudo: string, 
    autor_id: number, 
): Promise<Post> => {
    const res = await api.post<Post>("/posts/", { titulo, conteudo, autor_id });
    return res.data;
};

export const getPosts = async (): Promise<Post[]> => {
    const response = await api.get("/posts/");
    return response.data;
};
```

## Login e SignUp

A autenticação foi implementada de forma básica, por meio de requisições HTTP para um servidor escrito em Golang. O sistema permite tanto a criação de novos usuários quanto o login de usuários existentes.

Após a autenticação, os dados do usuário são armazenados em um contexto React utilizando um hook personalizado, o que facilita o acesso às informações do usuário logado em qualquer parte da aplicação.

```javascript
export const signUp = async (username: string, email: string, password: string, pfp: string): Promise<User> => {

    const res = await userApi.post<User>("/users", { 
        username, 
        email, 
        "senha": password,
        "nome_completo": "",
        "bio": "",
        "foto_perfil_url": pfp,
        "data_criacao": new Date()
    });
    return res.data;
};

const newUser = await signUp(username, email, password, pfps[Math.floor(Math.random() * pfps.length)]);
setUser(newUser);
```

## Seguidores

A funcionalidade de seguir outros usuários foi implementada de forma simples no cliente. Quando um usuário decide seguir outro, é feita uma requisição HTTP para um servidor implementado em Python, que registra a relação de follow no backend.

```javascript
export const follow = async (followerId: number|undefined, followingId: number|undefined) => {
    const res = await api.post(`/users/${followerId}/seguir/${followingId}`);
}
```