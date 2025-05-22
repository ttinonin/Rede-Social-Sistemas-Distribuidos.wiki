![](https://github.com/ttinonin/Rede-Social-Sistemas-Distribuidos/blob/1ab1938bd88dcda0374fee5c1f9293a63f2e2771/client/public/images/logo-small.png)

Este é o projeto final desenvolvido para a disciplina de Sistemas Distribuídos: uma rede social onde os usuários podem realizar publicações, seguir outros usuários e conversar por meio de um chat em tempo real.

## Estrutura de mensagens

Como o sistema envolve múltiplos serviços se comunicando entre si (por HTTP, WebSocket e ZeroMQ), é fundamental manter consistência nos formatos das mensagens. Abaixo estão os **schemas** utilizados ao longo do projeto.

### User

Representa um usuário da plataforma.

```typescript
export interface User {
    id: number;
    username: string;
    email: string;
    nome_completo?: string;
    bio?: string;
    foto_perfil_url?: string;
}
```

### Post

Representa uma publicação feita por um usuário.

```typescript
export interface Post {
    id: string;
    titulo: string;
    conteudo: string;
    data_criacao: Date;
    autor_id: string;
}
```

### Message

Mensagem trocada entre usuários em tempo real (chat).

```typescript
export interface Message {
    id: number;
    autor_id: number;
    room_id: number;
    conteudo: string;
    timestamp: Date;
}
```

### Room

Sala de conversa entre dois ou mais usuários.

```typescript
export interface Room {
    id: number;
    nome?: string;
    usuarios: User[];
}
```