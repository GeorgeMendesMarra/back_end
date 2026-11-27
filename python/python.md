# Python no Back End

Este material apresenta como construir o **back end** de aplicações web usando **Python**. Ele foi pensado para quem já conhece o básico da linguagem e quer entender como uma API funciona do outro lado da tela: receber requisições, falar com o banco de dados, aplicar regras de negócio e devolver respostas.

Se você já viu o módulo de **Spring** neste repositório, vai notar muitos conceitos em comum. No final há uma tabela comparando os dois mundos.

---

## Sumário

1. [O que é o back end](#1-o-que-é-o-back-end)
2. [Por que Python no back end](#2-por-que-python-no-back-end)
3. [Preparando o ambiente](#3-preparando-o-ambiente)
4. [Principais frameworks](#4-principais-frameworks)
5. [Primeira API com Flask](#5-primeira-api-com-flask)
6. [API moderna com FastAPI](#6-api-moderna-com-fastapi)
7. [Acesso a banco de dados](#7-acesso-a-banco-de-dados)
8. [Estrutura de projeto](#8-estrutura-de-projeto)
9. [Autenticação e segurança](#9-autenticação-e-segurança)
10. [Testes automatizados](#10-testes-automatizados)
11. [Django em resumo](#11-django-em-resumo)
12. [Executando em produção](#12-executando-em-produção)
13. [Docker](#13-docker)
14. [Python x Spring](#14-python-x-spring)
15. [Boas práticas](#15-boas-práticas)
16. [Exercícios propostos](#16-exercícios-propostos)
17. [Referências](#17-referências)

---

## 1. O que é o back end

Em uma aplicação web existem duas grandes partes:

- **Front end:** o que roda no navegador ou no celular (HTML, CSS, JavaScript, aplicativos).
- **Back end:** o que roda no servidor. Ele recebe pedidos do front end, valida dados, consulta o banco, aplica regras e responde.

O fluxo básico é este:

```text
Cliente (navegador/app)
        │  requisição HTTP (GET /produtos)
        ▼
Servidor back end (Python)
        │  consulta SQL
        ▼
Banco de dados
        │
        ▼
Servidor monta a resposta (JSON)
        │
        ▼
Cliente recebe e exibe
```

### Conceitos que você precisa dominar

| Conceito | Explicação rápida |
|---|---|
| **HTTP** | Protocolo de comunicação da web (requisição e resposta). |
| **Métodos** | `GET` (ler), `POST` (criar), `PUT`/`PATCH` (atualizar), `DELETE` (remover). |
| **Status code** | `200` OK, `201` criado, `400` erro do cliente, `401` não autenticado, `404` não encontrado, `500` erro do servidor. |
| **JSON** | Formato de texto usado para trocar dados entre front end e back end. |
| **API REST** | Estilo de API em que cada recurso (`/produtos`, `/clientes`) tem uma URL e é manipulado pelos métodos HTTP. |
| **Rota (endpoint)** | Combinação de método + URL que executa uma função. |

---

## 2. Por que Python no back end

**Vantagens**

- Sintaxe simples e legível, ótima para quem está começando.
- Ecossistema enorme: bibliotecas para banco de dados, filas, e-mail, PDF, planilhas, etc.
- Excelente integração com **ciência de dados e Inteligência Artificial** (pandas, scikit-learn, PyTorch, TensorFlow). Um back end Python consegue servir um modelo de IA com muito pouco esforço.
- Desenvolvimento rápido: ideal para protótipos, MVPs e automações.
- Comunidade grande e muita documentação em português.

**Pontos de atenção**

- Em geral é mais lento que linguagens compiladas (Java, Go, C#) em tarefas puramente computacionais.
- Tipagem é dinâmica por padrão; use *type hints* para ganhar segurança e clareza.
- Em projetos muito grandes é preciso disciplina de arquitetura (o Python não impõe estrutura).

Na prática, a maioria dos sistemas web é limitada por **banco de dados e rede**, não pela velocidade da linguagem. Por isso Python é muito usado em empresas como Instagram, Spotify, Netflix e Dropbox.

---

## 3. Preparando o ambiente

### 3.1 Instalar o Python

Verifique se já está instalado:

```bash
python --version
# em alguns Linux/macOS: python3 --version
```

Baixe em <https://www.python.org/downloads/> caso necessário. Use uma versão atual (3.10 ou superior).

### 3.2 Ambiente virtual (`venv`)

Cada projeto deve ter seu próprio **ambiente virtual**, para que as bibliotecas de um projeto não interfiram nas de outro.

```bash
# criar a pasta do projeto
mkdir minha_api
cd minha_api

# criar o ambiente virtual
python -m venv .venv

# ativar (Windows - PowerShell)
.venv\Scripts\Activate.ps1

# ativar (Windows - CMD)
.venv\Scripts\activate.bat

# ativar (Linux / macOS)
source .venv/bin/activate
```

Quando o ambiente está ativo, o terminal mostra `(.venv)` no começo da linha.

### 3.3 Instalar dependências com `pip`

```bash
pip install fastapi "uvicorn[standard]"

# registrar as dependências do projeto
pip freeze > requirements.txt

# reinstalar em outra máquina
pip install -r requirements.txt
```

> **Dica:** nunca envie a pasta `.venv` para o GitHub. Coloque `.venv/` no arquivo `.gitignore`.

### 3.4 Editor recomendado

- **VS Code** com a extensão Python.
- **PyCharm Community** (da JetBrains).

---

## 4. Principais frameworks

Um **framework** fornece a estrutura pronta para receber requisições, definir rotas e devolver respostas, evitando que você programe tudo do zero.

| Framework | Perfil | Quando usar |
|---|---|---|
| **Flask** | Micro framework, minimalista e flexível. | Aprender os fundamentos, APIs pequenas, protótipos. |
| **FastAPI** | Moderno, rápido, validação automática e documentação gerada. | APIs REST modernas, serviços de IA, microsserviços. |
| **Django** | "Baterias incluídas": ORM, painel administrativo, autenticação, formulários. | Sistemas completos, portais, sistemas com muito CRUD. |

Sugestão de ordem de estudo: **Flask → FastAPI → Django**. O Flask ensina o que está acontecendo "por baixo"; o FastAPI mostra o jeito moderno de fazer APIs; o Django mostra como é um framework completo.

---

## 5. Primeira API com Flask

### Instalação

```bash
pip install flask
```

### Código (`app.py`)

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

# "banco de dados" em memória, apenas para estudo
produtos = [
    {"id": 1, "nome": "Teclado", "preco": 120.0},
    {"id": 2, "nome": "Mouse", "preco": 60.0},
]


@app.get("/produtos")
def listar():
    return jsonify(produtos)


@app.get("/produtos/<int:produto_id>")
def buscar(produto_id):
    for p in produtos:
        if p["id"] == produto_id:
            return jsonify(p)
    return jsonify({"erro": "Produto não encontrado"}), 404


@app.post("/produtos")
def criar():
    dados = request.get_json()
    novo = {
        "id": len(produtos) + 1,
        "nome": dados["nome"],
        "preco": dados["preco"],
    }
    produtos.append(novo)
    return jsonify(novo), 201


if __name__ == "__main__":
    app.run(debug=True)
```

### Executando

```bash
python app.py
```

Acesse <http://127.0.0.1:5000/produtos> no navegador.

### Testando o `POST` com `curl`

```bash
curl -X POST http://127.0.0.1:5000/produtos \
  -H "Content-Type: application/json" \
  -d '{"nome": "Monitor", "preco": 900}'
```

### O que aprendemos

- `@app.get(...)` e `@app.post(...)` são **decoradores** que ligam uma URL a uma função.
- `request.get_json()` lê o corpo JSON enviado pelo cliente.
- `jsonify` converte dicionários Python em resposta JSON.
- O segundo valor retornado (`404`, `201`) é o **status code**.

> **Limitação:** no Flask puro, nada valida os dados recebidos. Se o cliente esquecer o campo `nome`, a aplicação quebra. É aqui que o FastAPI brilha.

---

## 6. API moderna com FastAPI

O **FastAPI** usa *type hints* do Python e a biblioteca **Pydantic** para validar dados automaticamente e gerar documentação interativa.

### Instalação

```bash
pip install fastapi "uvicorn[standard]"
```

### Código (`main.py`)

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

app = FastAPI(title="API de Produtos", version="1.0.0")


class ProdutoEntrada(BaseModel):
    nome: str = Field(min_length=2, max_length=100)
    preco: float = Field(gt=0)


class ProdutoSaida(ProdutoEntrada):
    id: int


banco: dict[int, ProdutoSaida] = {}
proximo_id = 1


@app.get("/produtos", response_model=list[ProdutoSaida])
def listar():
    return list(banco.values())


@app.get("/produtos/{produto_id}", response_model=ProdutoSaida)
def buscar(produto_id: int):
    if produto_id not in banco:
        raise HTTPException(status_code=404, detail="Produto não encontrado")
    return banco[produto_id]


@app.post("/produtos", response_model=ProdutoSaida, status_code=201)
def criar(entrada: ProdutoEntrada):
    global proximo_id
    produto = ProdutoSaida(id=proximo_id, **entrada.model_dump())
    banco[proximo_id] = produto
    proximo_id += 1
    return produto


@app.delete("/produtos/{produto_id}", status_code=204)
def remover(produto_id: int):
    if produto_id not in banco:
        raise HTTPException(status_code=404, detail="Produto não encontrado")
    del banco[produto_id]
```

### Executando

```bash
uvicorn main:app --reload
```

- API: <http://127.0.0.1:8000/produtos>
- Documentação interativa (Swagger UI): <http://127.0.0.1:8000/docs>
- Documentação alternativa (ReDoc): <http://127.0.0.1:8000/redoc>

### O que o FastAPI faz por você

- **Valida** o corpo da requisição: se `preco` for negativo ou `nome` estiver ausente, responde `422` com a explicação do erro.
- **Converte** tipos automaticamente (`produto_id: int`).
- **Gera documentação** OpenAPI/Swagger sem nenhuma configuração extra.
- Suporta funções **assíncronas** (`async def`) para lidar com muitas requisições simultâneas.

### Parâmetros de consulta (query string)

```python
@app.get("/busca")
def buscar_por_nome(nome: str, limite: int = 10):
    # /busca?nome=teclado&limite=5
    return {"nome": nome, "limite": limite}
```

---

## 7. Acesso a banco de dados

Guardar dados em listas na memória serve apenas para estudo. Em um sistema real usamos um banco de dados (PostgreSQL, MySQL, SQLite...).

### 7.1 ORM

Um **ORM** (*Object-Relational Mapping*) permite manipular tabelas como se fossem classes Python, sem escrever SQL manualmente na maior parte do tempo.

| Biblioteca | Usada com |
|---|---|
| **SQLAlchemy** | Flask, FastAPI e qualquer projeto Python. |
| **Django ORM** | Django (já vem incluído). |
| **SQLModel** | FastAPI (combina Pydantic + SQLAlchemy). |

### 7.2 Exemplo com FastAPI + SQLAlchemy + SQLite

```bash
pip install sqlalchemy
```

**`banco.py`**

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, DeclarativeBase

URL_BANCO = "sqlite:///./loja.db"

engine = create_engine(URL_BANCO, connect_args={"check_same_thread": False})
SessionLocal = sessionmaker(bind=engine, autoflush=False)


class Base(DeclarativeBase):
    pass


def obter_sessao():
    sessao = SessionLocal()
    try:
        yield sessao
    finally:
        sessao.close()
```

**`modelos.py`**

```python
from sqlalchemy import String, Float
from sqlalchemy.orm import Mapped, mapped_column

from banco import Base


class Produto(Base):
    __tablename__ = "produtos"

    id: Mapped[int] = mapped_column(primary_key=True)
    nome: Mapped[str] = mapped_column(String(100))
    preco: Mapped[float] = mapped_column(Float)
```

**`main.py`**

```python
from fastapi import FastAPI, Depends, HTTPException
from pydantic import BaseModel, Field, ConfigDict
from sqlalchemy.orm import Session

from banco import Base, engine, obter_sessao
from modelos import Produto

Base.metadata.create_all(bind=engine)  # cria as tabelas se não existirem

app = FastAPI()


class ProdutoEntrada(BaseModel):
    nome: str = Field(min_length=2, max_length=100)
    preco: float = Field(gt=0)


class ProdutoSaida(ProdutoEntrada):
    model_config = ConfigDict(from_attributes=True)
    id: int


@app.get("/produtos", response_model=list[ProdutoSaida])
def listar(sessao: Session = Depends(obter_sessao)):
    return sessao.query(Produto).all()


@app.post("/produtos", response_model=ProdutoSaida, status_code=201)
def criar(entrada: ProdutoEntrada, sessao: Session = Depends(obter_sessao)):
    produto = Produto(**entrada.model_dump())
    sessao.add(produto)
    sessao.commit()
    sessao.refresh(produto)
    return produto


@app.get("/produtos/{produto_id}", response_model=ProdutoSaida)
def buscar(produto_id: int, sessao: Session = Depends(obter_sessao)):
    produto = sessao.get(Produto, produto_id)
    if produto is None:
        raise HTTPException(status_code=404, detail="Produto não encontrado")
    return produto
```

### 7.3 Injeção de dependência

Repare em `Depends(obter_sessao)`. O FastAPI **injeta** a sessão do banco na função automaticamente e a fecha no final. É o mesmo princípio de **injeção de dependência** do Spring, só que muito mais simples.

### 7.4 Migrações com Alembic

Quando o modelo muda (nova coluna, nova tabela), é preciso evoluir o banco sem perder dados. O **Alembic** versiona essas mudanças, assim como o Flyway faz no mundo Spring.

```bash
pip install alembic
alembic init migracoes
alembic revision --autogenerate -m "cria tabela produtos"
alembic upgrade head
```

### 7.5 Trocando para PostgreSQL

Basta mudar a URL de conexão e instalar o driver:

```bash
pip install psycopg2-binary
```

```python
URL_BANCO = "postgresql://usuario:senha@localhost:5432/loja"
```

> **Atenção:** nunca deixe usuário e senha escritos no código. Veja a seção de variáveis de ambiente.

---

## 8. Estrutura de projeto

Conforme o projeto cresce, separe as responsabilidades em camadas:

```text
minha_api/
├── app/
│   ├── __init__.py
│   ├── main.py            # cria a aplicação e registra as rotas
│   ├── config.py          # configurações e variáveis de ambiente
│   ├── banco.py           # conexão e sessão do banco
│   ├── modelos/           # classes que representam as tabelas
│   │   └── produto.py
│   ├── esquemas/          # modelos Pydantic (entrada e saída da API)
│   │   └── produto.py
│   ├── rotas/             # endpoints agrupados por recurso
│   │   └── produtos.py
│   └── servicos/          # regras de negócio
│       └── produto_servico.py
├── tests/
│   └── test_produtos.py
├── .env                   # segredos (NÃO versionar)
├── .gitignore
├── requirements.txt
└── Dockerfile
```

### Camadas

```text
Rotas (HTTP)  →  Serviços (regras de negócio)  →  Acesso a dados (ORM)  →  Banco
```

- **Rotas:** só cuidam de HTTP (receber, responder, status code).
- **Serviços:** contêm as regras do negócio (ex.: "não pode vender produto sem estoque").
- **Acesso a dados:** conversa com o banco.

Essa divisão equivale a **Controller → Service → Repository** do Spring.

### Agrupando rotas com `APIRouter`

```python
# app/rotas/produtos.py
from fastapi import APIRouter

router = APIRouter(prefix="/produtos", tags=["Produtos"])


@router.get("")
def listar():
    return []
```

```python
# app/main.py
from fastapi import FastAPI
from app.rotas import produtos

app = FastAPI()
app.include_router(produtos.router)
```

### Variáveis de ambiente

Guarde segredos e configurações em variáveis de ambiente, nunca no código.

```bash
pip install python-dotenv
```

**`.env`**

```text
URL_BANCO=postgresql://usuario:senha@localhost:5432/loja
CHAVE_SECRETA=troque-esta-chave
```

```python
import os
from dotenv import load_dotenv

load_dotenv()

URL_BANCO = os.getenv("URL_BANCO")
CHAVE_SECRETA = os.getenv("CHAVE_SECRETA")
```

E no `.gitignore`:

```text
.env
.venv/
__pycache__/
*.db
```

---

## 9. Autenticação e segurança

### 9.1 Nunca guarde senhas em texto puro

Guarde apenas o **hash** da senha, usando um algoritmo próprio para isso (bcrypt, argon2).

```bash
pip install passlib[bcrypt]
```

```python
from passlib.context import CryptContext

contexto = CryptContext(schemes=["bcrypt"], deprecated="auto")

hash_senha = contexto.hash("minha_senha")
contexto.verify("minha_senha", hash_senha)   # True
contexto.verify("outra_senha", hash_senha)   # False
```

### 9.2 Autenticação com JWT

O **JWT** (*JSON Web Token*) é um token assinado que o servidor entrega ao cliente após o login. O cliente o envia em cada requisição seguinte.

Fluxo:

```text
1. Cliente envia usuário e senha para POST /login
2. Servidor confere o hash da senha
3. Servidor devolve um token JWT assinado
4. Cliente envia o token no cabeçalho: Authorization: Bearer <token>
5. Servidor valida o token e libera ou nega o acesso
```

```bash
pip install pyjwt
```

```python
import os
from datetime import datetime, timedelta, timezone

import jwt
from fastapi import Depends, HTTPException
from fastapi.security import OAuth2PasswordBearer

CHAVE = os.getenv("CHAVE_SECRETA")
esquema = OAuth2PasswordBearer(tokenUrl="login")


def criar_token(usuario: str) -> str:
    expira = datetime.now(timezone.utc) + timedelta(minutes=30)
    return jwt.encode({"sub": usuario, "exp": expira}, CHAVE, algorithm="HS256")


def usuario_atual(token: str = Depends(esquema)) -> str:
    try:
        dados = jwt.decode(token, CHAVE, algorithms=["HS256"])
        return dados["sub"]
    except jwt.PyJWTError:
        raise HTTPException(status_code=401, detail="Token inválido ou expirado")
```

Para proteger uma rota, basta pedir a dependência:

```python
@app.get("/perfil")
def perfil(usuario: str = Depends(usuario_atual)):
    return {"usuario": usuario}
```

### 9.3 Checklist básico de segurança

- Use **HTTPS** em produção.
- Valide **toda** entrada do usuário (o Pydantic ajuda muito).
- Use ORM ou consultas parametrizadas para evitar **SQL Injection**.
- Configure **CORS** apenas para as origens que precisam acessar sua API.
- Não exponha mensagens de erro internas ao cliente.
- Mantenha as dependências atualizadas (`pip list --outdated`).
- Guarde segredos fora do código.

### 9.4 CORS no FastAPI

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## 10. Testes automatizados

Testes garantem que uma mudança nova não quebrou o que já funcionava. A ferramenta padrão é o **pytest**.

```bash
pip install pytest httpx
```

**`tests/test_produtos.py`**

```python
from fastapi.testclient import TestClient

from app.main import app

cliente = TestClient(app)


def test_listar_produtos_retorna_200():
    resposta = cliente.get("/produtos")
    assert resposta.status_code == 200
    assert isinstance(resposta.json(), list)


def test_criar_produto():
    resposta = cliente.post("/produtos", json={"nome": "Teclado", "preco": 120})
    assert resposta.status_code == 201
    assert resposta.json()["nome"] == "Teclado"


def test_preco_negativo_e_rejeitado():
    resposta = cliente.post("/produtos", json={"nome": "Mouse", "preco": -5})
    assert resposta.status_code == 422
```

Para executar:

```bash
pytest -v
```

> **Boa prática:** use um banco de dados separado (por exemplo, SQLite em memória) para os testes, para não sujar os dados reais.

---

## 11. Django em resumo

O **Django** segue a filosofia "baterias incluídas". Ele já traz ORM, migrações, autenticação, painel administrativo e proteção contra vários ataques comuns.

### Criando um projeto

```bash
pip install django
django-admin startproject loja
cd loja
python manage.py startapp produtos
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

### Modelo (`produtos/models.py`)

```python
from django.db import models


class Produto(models.Model):
    nome = models.CharField(max_length=100)
    preco = models.DecimalField(max_digits=10, decimal_places=2)

    def __str__(self):
        return self.nome
```

Depois de criar ou alterar modelos:

```bash
python manage.py makemigrations
python manage.py migrate
```

### Painel administrativo (`produtos/admin.py`)

```python
from django.contrib import admin
from .models import Produto

admin.site.register(Produto)
```

Acessando `/admin`, você ganha de graça uma tela completa de cadastro, edição e exclusão de produtos.

### APIs REST no Django

Para criar APIs (e não apenas páginas HTML), use o **Django REST Framework (DRF)**:

```bash
pip install djangorestframework
```

O DRF oferece *serializers*, *viewsets* e autenticação prontos, tornando o CRUD de uma API muito rápido.

### Estrutura do Django (padrão MTV)

| Camada | Função | Equivalente em MVC |
|---|---|---|
| **Model** | Dados e regras. | Model |
| **Template** | Interface HTML. | View |
| **View** | Lógica que processa a requisição. | Controller |

---

## 12. Executando em produção

O servidor de desenvolvimento (`app.run(debug=True)`, `runserver`, `--reload`) **não deve** ser usado em produção. Use servidores próprios:

| Tipo | Servidor | Exemplo |
|---|---|---|
| Aplicações **WSGI** (Flask, Django) | **Gunicorn** | `gunicorn app:app` |
| Aplicações **ASGI** (FastAPI, Django async) | **Uvicorn** (sozinho ou com Gunicorn) | `uvicorn main:app --host 0.0.0.0 --port 8000` |

Em geral, na frente do servidor Python fica um **proxy reverso** (Nginx, Caddy ou Traefik) que cuida de HTTPS, compressão e balanceamento.

```text
Internet → Nginx (HTTPS) → Gunicorn/Uvicorn → Aplicação Python → Banco
```

---

## 13. Docker

Docker empacota a aplicação com todas as suas dependências, garantindo que ela rode igual em qualquer máquina.

### `Dockerfile`

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### `docker-compose.yml` (API + PostgreSQL)

```yaml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      URL_BANCO: postgresql://usuario:senha@banco:5432/loja
    depends_on:
      - banco

  banco:
    image: postgres:16
    environment:
      POSTGRES_USER: usuario
      POSTGRES_PASSWORD: senha
      POSTGRES_DB: loja
    volumes:
      - dados_pg:/var/lib/postgresql/data

volumes:
  dados_pg:
```

```bash
docker compose up --build
```

> Neste exemplo a senha está escrita no arquivo apenas por simplicidade. Em um projeto real, use o arquivo `.env` ou os mecanismos de segredos da plataforma.

---

## 14. Python x Spring

Para quem já estudou o Spring neste repositório, esta tabela ajuda a fazer a ponte entre os dois mundos:

| Conceito | Spring (Java) | Python |
|---|---|---|
| Framework web | Spring MVC / Spring Boot | FastAPI, Flask, Django |
| Rotas | `@GetMapping`, `@PostMapping` | `@app.get`, `@app.post` |
| Validação | Bean Validation (`@NotNull`, `@Size`) | Pydantic (`Field`, tipos) |
| Injeção de dependência | `@Autowired`, container do Spring | `Depends` (FastAPI) |
| ORM | Spring Data JPA / Hibernate | SQLAlchemy / Django ORM |
| Migrações | Flyway / Liquibase | Alembic / `makemigrations` |
| Segurança | Spring Security | OAuth2 + JWT, Django Auth |
| Documentação da API | Springdoc / Swagger | Gerada automaticamente (FastAPI) |
| Testes | JUnit 5 + Mockito | pytest + `unittest.mock` |
| Gerenciador de dependências | Maven / Gradle | pip / Poetry / uv |
| Servidor de aplicação | Tomcat embutido | Uvicorn / Gunicorn |
| Tipagem | Estática, obrigatória | Dinâmica, *type hints* opcionais |

**Resumo da comparação:** o Spring costuma exigir mais configuração e código, mas entrega desempenho e robustez muito apreciados em grandes corporações. O Python entrega produtividade e menos código, brilhando em prototipação, serviços pequenos e integração com IA.

---

## 15. Boas práticas

1. **Um ambiente virtual por projeto.**
2. **Use *type hints*** em funções e variáveis para facilitar a leitura e a detecção de erros.
3. **Separe em camadas** (rotas, serviços, acesso a dados).
4. **Não coloque regra de negócio dentro da rota.**
5. **Segredos em variáveis de ambiente**, nunca no código ou no GitHub.
6. **Valide as entradas** e trate erros com status code corretos.
7. **Escreva testes** desde o início.
8. **Versione o banco** com migrações.
9. **Registre logs** (`logging`) em vez de usar `print`.
10. **Siga a PEP 8** (guia de estilo do Python). Ferramentas úteis: `ruff`, `black`, `flake8`.
11. **Fixe as versões** das dependências em `requirements.txt`.
12. **Documente a API** (o FastAPI já ajuda) e mantenha um `README.md` claro.

### Exemplo de logging

```python
import logging

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger(__name__)

log.info("Servidor iniciado")
log.error("Falha ao conectar no banco")
```

---

## 16. Exercícios propostos

### Nível iniciante
1. Crie uma API Flask com a rota `GET /ola/<nome>` que retorne `{"mensagem": "Olá, <nome>!"}`.
2. Crie um CRUD de **tarefas** (id, título, concluída) em memória usando FastAPI.
3. Teste todas as rotas pela documentação em `/docs`.

### Nível intermediário
4. Troque o armazenamento em memória por **SQLite** usando SQLAlchemy.
5. Adicione validações: título com no mínimo 3 caracteres.
6. Escreva testes com `pytest` para todas as rotas do CRUD.
7. Adicione filtros por query string: `GET /tarefas?concluida=true`.

### Nível avançado
8. Implemente **cadastro e login** de usuários com senha em hash e **JWT**.
9. Proteja as rotas para que cada usuário veja apenas as próprias tarefas.
10. Migre para **PostgreSQL** com **Docker Compose** e **Alembic**.
11. Crie uma rota que receba um texto e devolva uma análise feita por um modelo de IA (por exemplo, usando uma biblioteca de classificação de sentimentos).
12. Refaça o mesmo CRUD em **Django + DRF** e compare com a versão FastAPI: quantas linhas cada um exigiu?

---

## 17. Referências

- Documentação oficial do Python: <https://docs.python.org/pt-br/3/>
- FastAPI: <https://fastapi.tiangolo.com/>
- Flask: <https://flask.palletsprojects.com/>
- Django: <https://docs.djangoproject.com/>
- Django REST Framework: <https://www.django-rest-framework.org/>
- SQLAlchemy: <https://docs.sqlalchemy.org/>
- Pydantic: <https://docs.pydantic.dev/>
- Alembic: <https://alembic.sqlalchemy.org/>
- pytest: <https://docs.pytest.org/>
- Uvicorn: <https://www.uvicorn.org/>
- Gunicorn: <https://gunicorn.org/>
- PEP 8 (guia de estilo): <https://peps.python.org/pep-0008/>

---

> **Sugestão de organização no repositório:** coloque este arquivo em uma pasta `python/` ao lado da pasta `spring/`, por exemplo `python/python_back_end.md`, e use um arquivo por assunto aprofundado (FastAPI, Django, SQLAlchemy, autenticação JWT, testes com pytest, Docker) conforme o material for crescendo.
