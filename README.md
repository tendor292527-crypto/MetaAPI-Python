# UtilMeta Python Framework

<img src="https://utilmeta.com/img/logo-main-gradient.png" style="width: 200px" alt="">

[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](https://github.com/tendor292527-crypto/MetaAPI-Python/blob/main/LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/tendor292527-crypto/MetaAPI-Python/test.yaml?branch=main&label=CI)](https://github.com/tendor292527-crypto/MetaAPI-Python/actions?query=branch%3Amain+)

**UtilMeta** is a progressive backend meta-framework for server applications in Python, built on Python type annotations to declare APIs and ORM queries effortlessly. It supports major Python web frameworks as backends and can be adopted progressively.

- Source: https://github.com/tendor292527-crypto/MetaAPI-Python
- Author: Xulin Zhou (@voidZXL)

## Requirements

- Python >= 3.8

## Install

```bash
pip install -U utilmeta
```

## Quick Start

Create a simple API and run it with a backend adapter:

```python
from utilmeta import UtilMeta
from utilmeta.core import api
import django

class RootAPI(api.API):
    @api.get
def hello(self):
        return 'world'

service = UtilMeta(
    __name__,
    name='demo',
    backend=django,  # or flask / starlette / tornado / sanic
    api=RootAPI,
    route='/api'
)

app = service.application()  # WSGI/ASGI app

if __name__ == '__main__':
    service.run()
```

## Declarative API + ORM Example

```python
from utilmeta.core import api, orm
from .models import User, Article
from django.db import models

class UserSchema(orm.Schema[User]):
    username: str
    articles_num: int = models.Count('articles')

class ArticleSchema(orm.Schema[Article]):
    id: int
    author: UserSchema
    content: str

class ArticleAPI(api.API):
    async def get(self, id: int) -> ArticleSchema:
        return await ArticleSchema.ainit(id)
```

Request: `GET /article?id=1`

Response:

```json
{
  "id": 1,
  "author": {
    "username": "alice",
    "articles_num": 3
  },
  "content": "hello world"
}
```

UtilMeta generates optimized ORM queries, avoids N+1 query problems, and auto-documents via OpenAPI.

## Supported Backends

- Django (and DRF)
- Flask (and APIFlask)
- FastAPI (Starlette)
- Sanic
- Tornado

## Example Project (mini_blog)

```bash
pip install -U utilmeta
git clone https://github.com/tendor292527-crypto/MetaAPI-Python
cd utilmeta-py/examples/mini_blog
meta migrate
meta run   # or python server.py
```

Expected startup output:

```
| UtilMeta (version) starting service [blog]
|     version: 0.1.0
|       stage: ● debug
|     backend: fastapi (version) | asynchronous
|    base url: http://127.0.0.1:8080
```

Visit the operations API at:

`http://127.0.0.1:8080/ops`

Docs platform example:

`https://ops.utilmeta.com/localhost?local_node=http://127.0.0.1:8080/ops`

## Documentation

1. Tutorials
   - BMI calculator: https://docs.utilmeta.com/py/en/tutorials/bmi-calc
   - User auth: https://docs.utilmeta.com/py/en/tutorials/user-auth
   - Realworld blog: https://docs.utilmeta.com/py/en/tutorials/realworld-blog
2. Guides
   - Request handling: https://docs.utilmeta.com/py/en/guide/handle-request
   - API routing: https://docs.utilmeta.com/py/en/guide/api-route
   - Schema query: https://docs.utilmeta.com/py/en/guide/schema-query
   - Auth: https://docs.utilmeta.com/py/en/guide/auth
   - Client SDK: https://docs.utilmeta.com/py/en/guide/client
   - Config & run: https://docs.utilmeta.com/py/en/guide/config-run
   - Ops & monitoring: https://docs.utilmeta.com/py/en/guide/ops

## Project Structure

- `utilmeta/` core package
- `examples/` demo apps (mini_blog, user_auth, bmi_calc)
- `docs/` site content (English/Chinese)
- `tests/` automated tests across auth, api, orm, client, ops

## Contribution

1. Fork repository
2. Create feature branch
3. Run tests: `pytest -q`
4. Open PR with summary, test plan

## License

Apache-2.0
