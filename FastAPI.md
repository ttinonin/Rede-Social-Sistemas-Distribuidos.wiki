O backend da aplicação é construído com FastAPI (Python) e estruturado com múltiplos servidores. Existe um proxy central responsável por encaminhar as requisições para os servidores apropriados — seja para criação de usuários, posts ou envio/recebimento de mensagens.

## Proxy

O proxy mantém uma lista de servidores disponíveis e redireciona as requisições do frontend para um deles. O redirecionamento é feito de forma genérica, bastando apenas especificar o caminho completo da rota desejada.

```python
@app.api_route("/{full_path:path}", methods=["POST", "GET", "DELETE", "PUT", "PATCH"])
async def proxy(full_path: str, request: Request, body: GenericBody = Body(None)):
```

Para cada servidor disponível, é feita uma tentativa de encaminhamento. Se um servidor estiver acessível, a requisição é redirecionada. Caso contrário, o erro é tratado, e o proxy tenta o próximo servidor da lista. Se nenhum estiver acessível, é retornado um erro 503.

```python
    for server in servidores_disponiveis:
        try:
            async with httpx.AsyncClient() as client:
                response = await client.request(
                    method=method,
                    url=f"{server}/{full_path}",
                    json=body.root if body else None,
                    headers=headers,
                    params=dict(request.query_params)
                )

            return Response(
                content=response.content,
                status_code=response.status_code,
                headers=dict(response.headers),
                media_type=response.headers.get("content-type")
            )

        except httpx.RequestError as e:
            return Response(
                content=f"Erro ao tentar encaminhar para {server}: {e}",
                status_code=503
            )
    return {"error": "Nenhum servidor disponível"}
```

## Usuarios

Este servidor é responsável apenas por funcionalidades relacionadas ao relacionamento entre usuários. Ele permite que um usuário siga outro e fornece a listagem de seguidores e seguidos.

```python
@router.post("/{seguidor_id}/seguir/{seguido_id}")
def seguir_usuario(seguidor_id: int, seguido_id: int):
    try:
        UserService.seguir_usuario(seguidor_id, seguido_id)
        return {"mensagem": f"Usuário {seguidor_id} agora segue o usuário {seguido_id}"}
    except ValueError as e:
        raise HTTPException(status_code=404, detail=str(e))
```

## Chat

Este servidor é responsável por armazenar as mensagens trocadas em salas de conversa. Além disso, ele replica as mensagens para um servidor publisher ZMQ, permitindo que o gateway monitore e entregue mensagens em tempo real ao frontend.

```python
@router.post("/{room_id}/messages")
def send_message(room_id: str, message_sended: MessageSchema):
    message = Message(
        conteudo=message_sended.conteudo,
        autor_id=message_sended.autor_id,
        room_id=room_id,
    )

    payload = {
        "id": message.id,
        "autor_id": message.autor_id,
        "conteudo": message.conteudo,
        "timestamp": datetime.datetime.now().isoformat(),
        "room_id": room_id
    }

    publisher_client.publish_message(room_id, payload)
    created = MessageService.criar_mensagem(message)
    return {"status": "ok", "sent_to": room_id}
```

Esse design garante persistência local das mensagens, além de integrá-las ao sistema de distribuição em tempo real via ZeroMQ.