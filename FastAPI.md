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
```python