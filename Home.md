![](https://github.com/ttinonin/Rede-Social-Sistemas-Distribuidos/blob/1ab1938bd88dcda0374fee5c1f9293a63f2e2771/client/public/images/logo-small.png)

Este é o projeto final desenvolvido para a disciplina de Sistemas Distribuídos: uma rede social onde os usuários podem realizar publicações, seguir outros usuários e conversar por meio de um chat em tempo real.

## Estrutura de mensagens

Como temos diversos servicos que trocam mensagems entre si, aqui estao as estruturas de cada tipo de mensagem que sera trocada por todo o ciclo do projeto:

### User

```javascript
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

```javascript
export interface Post {
    id: string;
    titulo: string;
    conteudo: string;
    data_criacao: Date;
    autor_id: string;
}
```

### Message

```javascript
export interface Message {
    id: number;
    autor_id: number;
    room_id: number;
    conteudo: string;
    timestamp: Date;
}
```

### Room

```javascript
export interface Room {
    id: number;
    nome?: string;
    usuarios: User[];
}
```