Foi desenvolvido um servidor publisher, implementado em Python utilizando a biblioteca ZeroMQ (ZMQ). Ele atua como um distribuidor central de mensagens no padrão **Pub-Sub**, recebendo dados de múltiplos produtores via socket **PULL** (`tcp://localhost:5555`) e republicando-os para todos os assinantes via socket **PUB** (`tcp://localhost:5556`).

Este servidor e essencial para a troca de mensagens em tempo real no chat, mensagens sao publicadas aqui, por intermedio de uma API em python que sera detalhada a seguir.

## Codigo Fonte

O codo font para este servidor pode ser encontrado [aqui](https://github.com/ttinonin/Rede-Social-Sistemas-Distribuidos/blob/main/server/publishers/publisher_process.py)