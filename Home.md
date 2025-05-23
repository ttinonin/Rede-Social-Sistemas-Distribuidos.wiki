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

Sala de conversa entre dois usuários.

```typescript
export interface Room {
    id: number;
    nome?: string;
    usuarios: User[];
}
```

## Setup e Instalação

Após clonar o repositório, siga os passos abaixo para instalar as dependências e executar cada parte do sistema.

### Client (Frontend)

1. Acesse o diretório do cliente:

```bash
cd client
```

2. Instale os pacotes necessários:

```bash
npm install
```

3. Inicie o servidor de desenvolvimento:

```bash
npm run dev
```

### Gateway (Chat)

1. Acesse o diretório do gateway:

```bash
cd chat-gateaway
```

2. Instale as dependências:

```bash
npm install
```

### Servidores

#### Instalacao

1. Acesse o diretório dos servidores:

```bash
cd server
```

2. Crie o ambiente virtual:

```bash
python -m venv venv
```

3. Ative o ambiente virtual:

```bash
.\venv\Scripts\activate
```

4. Instale os módulos necessários:

```bash
pip install -r requirements.txt
```

#### Execução

Ainda com o ambiente virtual ativado, execute o script para iniciar todos os serviços:

```bash
.\start_all.bat
```