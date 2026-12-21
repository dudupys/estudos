# FastAPI: rotas

No FastAPI, cada rota é uma função decorada com o método e o caminho.

- `@app.get("/itens/{id}")` lê; `post` cria, `put`/`patch` atualiza, `delete` remove.
- Parâmetros de caminho vêm da URL; os de consulta vêm depois do `?`.
- Anotações de tipo viram validação automática e documentação em `/docs`.
- Modelos Pydantic definem o corpo esperado da requisição e da resposta.
- `status_code=201` sinaliza criação; `HTTPException` devolve erro com detalhe.
- Dependências (`Depends`) injetam sessão de banco, usuário atual e paginação.
- Agrupe rotas relacionadas em `APIRouter` com prefixo e tags próprios.
- Funções `async` servem para espera de rede/banco; não bloqueie o laço de eventos.

Regra prática: valide na entrada, devolva um modelo de resposta e não exponha o ORM direto.
