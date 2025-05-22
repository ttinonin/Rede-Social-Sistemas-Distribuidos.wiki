Este módulo atua como um servidor intermediário que conecta o backend distribuído (que utiliza ZeroMQ) ao frontend (que consome mensagens via WebSocket). Ele permite que navegadores recebam mensagens em tempo real mesmo sem suporte nativo ao protocolo ZMQ.

## Fluxo de Comunicação

[ ZeroMQ Publisher (Python) ] -> [ Gateway (Node) ] -> [ WebSocket Clients (React) ]

## Conexões

Este gateway conecta-se a um servidor ZeroMQ (ZMQ) que atua como publisher, localizado em `tcp://localhost:5556`.

Ele recebe as mensagens publicadas nesse servidor e as repassa em tempo real para o frontend, por meio de um servidor WebSocket que fica escutando na porta 6969 (`ws://localhost:6969`).

Dessa forma, o gateway funciona como um intermediário, fazendo a ponte entre a infraestrutura de mensagens distribuídas do backend (ZMQ) e a comunicação em tempo real com o cliente no navegador (WebSocket).

## Código Fonte

O código fonte para este servidor encontra-se [aqui](https://github.com/ttinonin/Rede-Social-Sistemas-Distribuidos/blob/main/chat-gateaway/server.js)