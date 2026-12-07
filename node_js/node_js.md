# 🟢 Node.js no Back-End

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat&logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![npm](https://img.shields.io/badge/npm-CB3837?style=flat&logo=npm&logoColor=white)
![Back-End](https://img.shields.io/badge/Desenvolvimento-Back--End-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

---

# 📚 Conceito

**Node.js** é um **ambiente de execução** (*runtime*) que permite rodar **JavaScript fora do navegador**, diretamente no servidor. Ele é construído sobre o motor **V8** (o mesmo do Google Chrome) e usa uma arquitetura **assíncrona, orientada a eventos e de E/S não bloqueante**.

> **Node.js não é uma linguagem nem um framework.** A linguagem é o JavaScript; o Node.js é a plataforma que o executa no servidor e fornece módulos para rede, arquivos, criptografia, processos e muito mais.

Com Node.js, o mesmo programa que escuta requisições HTTP é um **processo único e persistente**, parecido com a aplicação Java, mas com um modelo de concorrência bem diferente.

## Por que estudar Node.js?

- 🌐 **Uma linguagem só** no front end e no back end;
- ⚡ Excelente para aplicações com **muitas conexões simultâneas** e muita E/S (APIs, chats, *streaming*);
- 📦 O **npm** é um dos maiores ecossistemas de bibliotecas do mundo;
- 🧱 Possui **servidor HTTP embutido**, então é possível criar uma API sem nenhuma dependência;
- 🚀 Inicialização rápida e baixo consumo de memória para serviços pequenos.

---

# 🔄 Como Funciona

## Modelo de execução

```
┌──────────────────────────────┐
│          Cliente             │
│ Browser / App / API Client   │
└──────────────┬───────────────┘
               │  Requisição HTTP
               ▼
┌──────────────────────────────────────────────┐
│               Processo Node.js               │
│                                              │
│   ┌────────────────────────────────────┐     │
│   │  Thread principal (JavaScript)     │     │
│   │  Seu código roda AQUI, uma tarefa  │     │
│   │  por vez                           │     │
│   └──────────────┬─────────────────────┘     │
│                  │                           │
│   ┌──────────────▼─────────────────────┐     │
│   │        Event Loop (libuv)          │     │
│   │  Fila de eventos e callbacks       │     │
│   └──────────────┬─────────────────────┘     │
│                  │ delega operações lentas   │
│   ┌──────────────▼─────────────────────┐     │
│   │  Sistema operacional / Pool de     │     │
│   │  threads: rede, disco, DNS, banco  │     │
│   └────────────────────────────────────┘     │
└──────────────────────────────────────────────┘
```

**Como uma requisição é atendida:**

1. O servidor recebe a requisição e o **event loop** chama o seu *handler*;
2. Ao chamar o banco de dados, o Node **não espera parado**: registra a operação e libera a thread;
3. Enquanto o banco processa, o Node atende **outras requisições**;
4. Quando o banco responde, o event loop retoma o seu código (após o `await`);
5. A resposta é enviada ao cliente.

> Ao contrário do Java (uma thread por requisição) e do CGI/PHP tradicional (um processo por requisição), o Node.js atende **milhares de conexões com uma única thread de JavaScript**, desde que o código **não bloqueie**.

## ⚠️ A regra de ouro: não bloqueie o event loop

```js
// ❌ Bloqueia TODAS as requisições enquanto executa
function calcularPesado() {
  let soma = 0;
  for (let i = 0; i < 5_000_000_000; i++) soma += i;
  return soma;
}

// ❌ Versões síncronas travam o servidor
import { readFileSync } from 'node:fs';
const dados = readFileSync('arquivo-grande.txt');

// ✅ Versão assíncrona
import { readFile } from 'node:fs/promises';
const dados = await readFile('arquivo-grande.txt');
```

Tarefas pesadas de **CPU** (processamento de imagens, criptografia intensiva, grandes cálculos) devem ir para **`worker_threads`**, para um processo separado ou para uma fila de trabalho.

---

# ⚙️ Preparando o Ambiente

| Ferramenta | Finalidade |
| ---------- | ---------- |
| Node.js 22+ (versão LTS) | Runtime |
| npm (já incluso) | Gerenciador de pacotes |
| PostgreSQL | Banco de dados |
| Git | Controle de versão |
| curl / Postman / Insomnia | Teste de APIs |

```bash
node -v
npm -v
```

> Use sempre uma versão **LTS** (*Long Term Support*) em projetos reais. Para alternar entre versões, utilize o **nvm** ou o **fnm**.

## Criando o projeto

```bash
mkdir api-produtos && cd api-produtos
npm init -y
npm install pg
```

---

# 🧱 Fundamentos Essenciais

## Primeiro programa

```js
console.log('Olá, Back-End!');
```

```bash
node index.js
```

## Módulos ES (`import`/`export`)

Adicione `"type": "module"` ao `package.json` para usar a sintaxe moderna:

```js
// matematica.js
export function somar(a, b) {
  return a + b;
}

// index.js
import { somar } from './matematica.js';
console.log(somar(2, 3));
```

> Em módulos ES, importações locais **precisam da extensão** (`./matematica.js`). Módulos nativos usam o prefixo `node:` (`node:http`, `node:fs`).

## Assincronismo: *callbacks* → *Promises* → `async/await`

```js
import { readFile } from 'node:fs/promises';

async function lerConfig() {
  try {
    const texto = await readFile('config.json', 'utf-8');
    return JSON.parse(texto);
  } catch (erro) {
    console.error('Falha ao ler a configuração:', erro.message);
    throw erro;
  }
}
```

Executando operações independentes **em paralelo**:

```js
const [usuarios, produtos] = await Promise.all([
  buscarUsuarios(),
  buscarProdutos(),
]);
```

## Módulos nativos mais usados

| Módulo | Finalidade |
| ------ | ---------- |
| `node:http` / `node:https` | Servidor e cliente HTTP |
| `node:fs/promises` | Arquivos e diretórios |
| `node:path` | Manipulação de caminhos |
| `node:crypto` | Hash, criptografia, números aleatórios |
| `node:events` | `EventEmitter` (programação orientada a eventos) |
| `node:stream` | Processamento de dados em fluxo |
| `node:worker_threads` | Paralelismo para tarefas de CPU |
| `node:cluster` | Vários processos compartilhando uma porta |
| `node:test` | Testes automatizados |
| `node:util` | Utilitários (`promisify`, `parseArgs`) |

> A partir do Node 18, `fetch` também é nativo, sem necessidade de instalar bibliotecas para chamadas HTTP de saída.

---

# 🗂️ Estrutura do Projeto

```
api-produtos/
│
├── src/
│   ├── server.js                  # Ponto de entrada
│   ├── db.js                      # Pool de conexões
│   ├── erros.js                   # Classes de erro
│   ├── http/
│   │   └── produto-rotas.js       # Rotas / Controller
│   ├── service/
│   │   └── produto-service.js     # Regras de negócio
│   └── repository/
│       └── produto-repository.js  # Acesso ao banco
│
├── test/
│   └── produto-service.test.js
│
├── .env                           # NÃO versionar
├── .env.example
├── .gitignore
└── package.json
```

## `package.json`

```json
{
  "name": "api-produtos",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node --env-file=.env src/server.js",
    "dev": "node --watch --env-file=.env src/server.js",
    "test": "node --test"
  },
  "engines": {
    "node": ">=22"
  },
  "dependencies": {
    "pg": "^8.13.0"
  }
}
```

> 💡 O próprio Node oferece `--watch` (reinicia ao salvar) e `--env-file` (carrega o `.env`), dispensando `nodemon` e `dotenv`.

## `.env.example`

```
PORT=3000
DATABASE_URL=postgresql://usuario:senha@localhost:5432/loja
```

---

# 🗄️ Banco de Dados com PostgreSQL

## Script da tabela

```sql
CREATE TABLE produtos (
    id    BIGSERIAL      PRIMARY KEY,
    nome  VARCHAR(100)   NOT NULL,
    preco NUMERIC(10, 2) NOT NULL CHECK (preco >= 0)
);
```

## Pool de conexões

```js
// src/db.js
import pg from 'pg';

export const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,
});
```

> O `Pool` reutiliza conexões automaticamente: não é preciso abrir e fechar uma conexão a cada consulta.

## Repositório — CRUD com consultas parametrizadas

```js
// src/repository/produto-repository.js
import { pool } from '../db.js';

// "preco::float8" devolve número; sem isso o driver retorna NUMERIC como texto
const COLUNAS = 'id, nome, preco::float8 AS preco';

export async function listar() {
  const { rows } = await pool.query(`SELECT ${COLUNAS} FROM produtos ORDER BY id`);
  return rows;
}

export async function buscarPorId(id) {
  const { rows } = await pool.query(
    `SELECT ${COLUNAS} FROM produtos WHERE id = $1`,
    [id],
  );
  return rows[0] ?? null;
}

export async function criar({ nome, preco }) {
  const { rows } = await pool.query(
    `INSERT INTO produtos (nome, preco) VALUES ($1, $2) RETURNING ${COLUNAS}`,
    [nome, preco],
  );
  return rows[0];
}

export async function atualizar(id, { nome, preco }) {
  const { rows } = await pool.query(
    `UPDATE produtos SET nome = $1, preco = $2 WHERE id = $3 RETURNING ${COLUNAS}`,
    [nome, preco, id],
  );
  return rows[0] ?? null;
}

export async function excluir(id) {
  const { rowCount } = await pool.query('DELETE FROM produtos WHERE id = $1', [id]);
  return rowCount > 0;
}
```

> 🔐 **Nunca use *template strings* para inserir dados do usuário no SQL.** Os parâmetros `$1`, `$2`... são enviados separadamente ao banco e evitam **SQL Injection**. (Em `COLUNAS`, a interpolação é segura porque é uma constante do próprio código.)

## Transações

```js
import { pool } from './db.js';

export async function transferir(origem, destino, valor) {
  const cliente = await pool.connect();
  try {
    await cliente.query('BEGIN');
    await cliente.query('UPDATE contas SET saldo = saldo - $1 WHERE id = $2', [valor, origem]);
    await cliente.query('UPDATE contas SET saldo = saldo + $1 WHERE id = $2', [valor, destino]);
    await cliente.query('COMMIT');
  } catch (erro) {
    await cliente.query('ROLLBACK');
    throw erro;
  } finally {
    cliente.release();   // devolve a conexão ao pool
  }
}
```

---

# 🧠 Erros e Camada de Serviço

## Classes de erro

```js
// src/erros.js
export class ErroHttp extends Error {
  constructor(status, mensagem) {
    super(mensagem);
    this.name = 'ErroHttp';
    this.status = status;
  }
}

export class ErroValidacao extends ErroHttp {
  constructor(mensagem) {
    super(422, mensagem);
    this.name = 'ErroValidacao';
  }
}
```

## Service

```js
// src/service/produto-service.js
import * as repository from '../repository/produto-repository.js';
import { ErroValidacao } from '../erros.js';

function validar(dados) {
  const { nome, preco } = dados ?? {};

  if (typeof nome !== 'string' || nome.trim() === '' || nome.length > 100) {
    throw new ErroValidacao('Nome obrigatório (até 100 caracteres)');
  }
  if (typeof preco !== 'number' || !Number.isFinite(preco) || preco < 0) {
    throw new ErroValidacao('Preço deve ser um número maior ou igual a zero');
  }
  return { nome: nome.trim(), preco };
}

export const listar = () => repository.listar();

export const buscar = (id) => repository.buscarPorId(id);

export const criar = (dados) => repository.criar(validar(dados));

export const atualizar = (id, dados) => repository.atualizar(id, validar(dados));

export const excluir = (id) => repository.excluir(id);
```

---

# 🌐 API REST com o Módulo `http` (sem framework)

## Rotas (Controller)

```js
// src/http/produto-rotas.js
import * as service from '../service/produto-service.js';
import { ErroHttp } from '../erros.js';

const LIMITE_CORPO = 1_000_000; // 1 MB

export function enviar(res, status, corpo) {
  if (corpo === undefined) {
    res.writeHead(status);
    res.end();
    return;
  }
  const dados = JSON.stringify(corpo);
  res.writeHead(status, {
    'Content-Type': 'application/json; charset=utf-8',
    'Content-Length': Buffer.byteLength(dados),
  });
  res.end(dados);
}

async function lerJson(req) {
  const partes = [];
  let tamanho = 0;

  for await (const parte of req) {
    tamanho += parte.length;
    if (tamanho > LIMITE_CORPO) throw new ErroHttp(413, 'Corpo da requisição grande demais');
    partes.push(parte);
  }
  if (partes.length === 0) throw new ErroHttp(400, 'Corpo ausente');

  try {
    return JSON.parse(Buffer.concat(partes).toString('utf-8'));
  } catch {
    throw new ErroHttp(400, 'JSON inválido');
  }
}

export async function tratarProdutos(req, res, partes) {
  // partes = ['produtos'] ou ['produtos', '5']
  let id = null;
  if (partes.length === 2) {
    if (!/^\d+$/.test(partes[1])) throw new ErroHttp(400, 'Id inválido');
    id = Number(partes[1]);
  }

  switch (req.method) {
    case 'GET': {
      if (id === null) return enviar(res, 200, await service.listar());

      const produto = await service.buscar(id);
      if (!produto) throw new ErroHttp(404, 'Produto não encontrado');
      return enviar(res, 200, produto);
    }

    case 'POST': {
      if (id !== null) throw new ErroHttp(405, 'Método não permitido');
      const criado = await service.criar(await lerJson(req));
      return enviar(res, 201, criado);
    }

    case 'PUT': {
      if (id === null) throw new ErroHttp(400, 'Informe o id');
      const atualizado = await service.atualizar(id, await lerJson(req));
      if (!atualizado) throw new ErroHttp(404, 'Produto não encontrado');
      return enviar(res, 200, atualizado);
    }

    case 'DELETE': {
      if (id === null) throw new ErroHttp(400, 'Informe o id');
      if (!(await service.excluir(id))) throw new ErroHttp(404, 'Produto não encontrado');
      return enviar(res, 204);
    }

    default:
      throw new ErroHttp(405, 'Método não permitido');
  }
}
```

## Ponto de entrada

```js
// src/server.js
import http from 'node:http';
import { pool } from './db.js';
import { ErroHttp } from './erros.js';
import { enviar, tratarProdutos } from './http/produto-rotas.js';

const PORTA = Number(process.env.PORT ?? 3000);

const servidor = http.createServer(async (req, res) => {
  try {
    const { pathname } = new URL(req.url, 'http://localhost');
    const partes = pathname.split('/').filter(Boolean);   // "/produtos/5" -> ["produtos", "5"]

    if (partes[0] === 'produtos' && partes.length <= 2) {
      return await tratarProdutos(req, res, partes);
    }

    throw new ErroHttp(404, 'Rota não encontrada');
  } catch (erro) {
    if (erro instanceof ErroHttp) {
      return enviar(res, erro.status, { erro: erro.message });
    }
    console.error(erro);                                   // detalhes ficam só no log
    return enviar(res, 500, { erro: 'Erro interno do servidor' });
  }
});

servidor.listen(PORTA, () => {
  console.log(`Servidor em http://localhost:${PORTA}`);
});

// Encerramento limpo (Ctrl+C, Docker, systemd)
function encerrar() {
  console.log('Encerrando...');
  servidor.close(async () => {
    await pool.end();
    process.exit(0);
  });
}
process.on('SIGINT', encerrar);
process.on('SIGTERM', encerrar);

// Rede de segurança: nunca deixe uma Promise rejeitada passar em silêncio
process.on('unhandledRejection', (motivo) => {
  console.error('Promise rejeitada sem tratamento:', motivo);
});
```

## Executando e testando

```bash
cp .env.example .env      # ajuste os dados do banco
npm run dev
```

```bash
# Listar
curl http://localhost:3000/produtos

# Criar
curl -X POST http://localhost:3000/produtos \
  -H "Content-Type: application/json" \
  -d '{"nome": "Teclado", "preco": 150.00}'

# Buscar um
curl http://localhost:3000/produtos/1

# Atualizar
curl -X PUT http://localhost:3000/produtos/1 \
  -H "Content-Type: application/json" \
  -d '{"nome": "Teclado Mecânico", "preco": 320.00}'

# Excluir
curl -X DELETE http://localhost:3000/produtos/1
```

## Códigos HTTP utilizados

| Código | Significado | Uso |
| ------ | ----------- | --- |
| `200` | OK | Consulta e atualização |
| `201` | Created | Recurso criado |
| `204` | No Content | Exclusão |
| `400` | Bad Request | JSON ou id inválido |
| `404` | Not Found | Recurso ou rota inexistente |
| `405` | Method Not Allowed | Método não suportado |
| `413` | Payload Too Large | Corpo acima do limite |
| `422` | Unprocessable Entity | Falha de validação |
| `500` | Internal Server Error | Falha inesperada |

---

# 🧰 Express — O Framework Mais Popular

Como no Java (Spring) e no PHP (Laravel), o Node tem frameworks que eliminam o código repetitivo de rotas, *parsing* de JSON e tratamento de erros.

```bash
npm install express
```

```js
// src/app-express.js
import express from 'express';
import * as service from './service/produto-service.js';
import { ErroHttp } from './erros.js';

const app = express();
app.use(express.json({ limit: '1mb' }));            // lê o corpo JSON automaticamente

app.get('/produtos', async (req, res) => {
  res.json(await service.listar());
});

app.get('/produtos/:id(\\d+)', async (req, res) => {
  const produto = await service.buscar(Number(req.params.id));
  if (!produto) throw new ErroHttp(404, 'Produto não encontrado');
  res.json(produto);
});

app.post('/produtos', async (req, res) => {
  res.status(201).json(await service.criar(req.body));
});

app.delete('/produtos/:id(\\d+)', async (req, res) => {
  if (!(await service.excluir(Number(req.params.id)))) {
    throw new ErroHttp(404, 'Produto não encontrado');
  }
  res.status(204).end();
});

// Middleware de erro (sempre por último)
app.use((erro, req, res, next) => {
  if (erro instanceof ErroHttp) return res.status(erro.status).json({ erro: erro.message });
  console.error(erro);
  res.status(500).json({ erro: 'Erro interno do servidor' });
});

app.listen(3000, () => console.log('Express em http://localhost:3000'));
```

> No **Express 5**, erros lançados em funções `async` são encaminhados automaticamente ao *middleware* de erro. Em versões anteriores, era necessário capturá-los manualmente.

## Principais frameworks e bibliotecas

| Nome | Característica |
| ---- | -------------- |
| **Express** | Minimalista e o mais difundido |
| **Fastify** | Alto desempenho, validação por *schema* embutida |
| **Koa** | Enxuto, criado pela equipe do Express |
| **Hono** | Ultraleve, roda em vários ambientes (Node, Deno, Bun, edge) |
| **NestJS** | Arquitetura em módulos com decoradores; lembra o Spring |
| **Prisma / Drizzle / Sequelize / TypeORM** | ORMs e *query builders* (equivalentes ao JPA/Hibernate) |

---

# 🔐 Segurança

## Armazenando senhas (módulo `crypto` nativo)

```js
// src/seguranca/senhas.js
import { scrypt, randomBytes, timingSafeEqual } from 'node:crypto';
import { promisify } from 'node:util';

const scryptAsync = promisify(scrypt);

export async function gerarHash(senha) {
  const salt = randomBytes(16);
  const hash = await scryptAsync(senha, salt, 64);
  return `${salt.toString('base64')}:${hash.toString('base64')}`;
}

export async function verificar(senha, armazenado) {
  const [saltB64, hashB64] = armazenado.split(':');
  const esperado = Buffer.from(hashB64, 'base64');
  const hash = await scryptAsync(senha, Buffer.from(saltB64, 'base64'), esperado.length);
  return timingSafeEqual(hash, esperado);          // comparação em tempo constante
}
```

> Use a versão **assíncrona** (`scrypt`), pois a síncrona (`scryptSync`) bloquearia o event loop.

## Checklist de segurança

| Ameaça | Proteção em Node.js |
| ------ | ------------------- |
| **SQL Injection** | Consultas parametrizadas (`$1`, `$2`) |
| **XSS** | Escapar dados ao gerar HTML; definir `Content-Type` correto; cabeçalho CSP |
| **Senhas expostas** | `scrypt` (nativo), Argon2 ou bcrypt via biblioteca |
| **Corpo gigante (DoS)** | Limitar o tamanho do corpo (`express.json({ limit })` ou verificação manual) |
| **Bloqueio do event loop** | Evitar APIs `*Sync` e laços pesados; usar `worker_threads` |
| **Dependências vulneráveis** | `npm audit`, manter o `package-lock.json`, atualizar regularmente |
| **Pacotes maliciosos** | Revisar o que instala; fixar versões; preferir pacotes mantidos e conhecidos |
| **Injeção de comandos** | Nunca passar entrada a `child_process.exec`; use `execFile` com lista de argumentos |
| **Poluição de protótipo** | Validar o JSON recebido; não mesclar objetos do cliente em objetos internos |
| **ReDoS** | Evitar expressões regulares complexas aplicadas a entradas não confiáveis |
| **Segredos no código** | Variáveis de ambiente; `.env` fora do Git |
| **CORS** | Configurar explicitamente as origens permitidas |
| **Cabeçalhos de segurança** | **Helmet** (no Express) |
| **Limite de requisições** | *Rate limiting* (`express-rate-limit`, Nginx) |
| **Tráfego em texto aberto** | HTTPS, geralmente via proxy reverso (Nginx, Caddy) |
| **Falhas silenciosas** | Tratar `unhandledRejection` e `uncaughtException`; reiniciar via gerenciador de processos |

## `.gitignore` recomendado

```
node_modules/
.env
*.log
.DS_Store
.idea/
.vscode/
```

> ⚠️ **Versione o `package-lock.json`**, mas nunca o `node_modules/` nem o `.env`. Mantenha um `.env.example` sem valores reais.

---

# 🧪 Testes

O Node possui **executor de testes nativo** (`node:test`) e biblioteca de asserções (`node:assert`):

```js
// test/produto-service.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { criar } from '../src/service/produto-service.js';

test('não cria produto sem nome', async () => {
  await assert.rejects(() => criar({ nome: '  ', preco: 10 }), { name: 'ErroValidacao' });
});

test('não cria produto com preço negativo', async () => {
  await assert.rejects(() => criar({ nome: 'Mouse', preco: -1 }), { name: 'ErroValidacao' });
});

test('não cria produto com preço em texto', async () => {
  await assert.rejects(() => criar({ nome: 'Mouse', preco: '10' }), { name: 'ErroValidacao' });
});
```

```bash
npm test
```

> Como a validação acontece **antes** de qualquer acesso ao banco, esses testes não precisam de conexão. Para testar o repositório, use um banco de teste ou **Testcontainers**. Outras opções populares: **Vitest**, **Jest** e **Supertest** (testes HTTP).

---

# 🚀 Escalando e Colocando em Produção

## Um processo, vários núcleos

Como a thread de JavaScript é única, um processo usa **um núcleo de CPU**. Para aproveitar a máquina inteira:

| Estratégia | Como |
| ---------- | ---- |
| **`node:cluster`** | Vários processos *workers* compartilhando a mesma porta |
| **PM2** | Gerenciador de processos com modo *cluster*, reinício automático e logs |
| **Contêineres** | Várias réplicas (Docker/Kubernetes) atrás de um balanceador |
| **`worker_threads`** | Tarefas de CPU em threads separadas dentro do mesmo processo |

## Boas práticas de implantação

- Defina `NODE_ENV=production`;
- Execute atrás de um **proxy reverso** (Nginx, Caddy) com HTTPS;
- Use `npm ci` (instalação reprodutível a partir do `package-lock.json`);
- Rode como **usuário sem privilégios**;
- Exponha um *endpoint* de saúde (`/health`) para monitoramento;
- Registre logs estruturados (ex.: **pino**);
- Trate sinais `SIGTERM`/`SIGINT` para encerramento limpo.

## Exemplo de `Dockerfile`

```dockerfile
FROM node:22-alpine
WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY src ./src

USER node
ENV NODE_ENV=production
EXPOSE 3000
CMD ["node", "src/server.js"]
```

---

# ⚖️ Node.js × PHP × Java × CGI

| Aspecto | Node.js | PHP (FPM) | Java sem framework | CGI |
| ------- | ------- | --------- | ------------------ | --- |
| **Linguagem** | JavaScript / TypeScript | PHP | Java | Qualquer |
| **Modelo de execução** | Processo persistente | Processos persistentes (pool) | Processo persistente (JVM) | Processo por requisição |
| **Concorrência** | Event loop, thread única de JS | Um processo por requisição | Várias threads | Um processo por requisição |
| **Tipo de E/S** | Assíncrona e não bloqueante | Síncrona e bloqueante | Síncrona (virtual threads ajudam) | Síncrona |
| **Estado em memória entre requisições** | Sim (compartilhado) | Não | Sim (compartilhado) | Não |
| **Melhor desempenho em** | E/S intensiva, muitas conexões | Sites e CMS | CPU e sistemas corporativos | — |
| **Ponto fraco** | Tarefas pesadas de CPU | Estado e *real-time* | Verbosidade | Desempenho |
| **Gerenciador de pacotes** | npm | Composer | Maven / Gradle | — |
| **Servidor HTTP embutido** | Sim (`node:http`) | Apenas para desenvolvimento | Sim (`HttpServer`) | Não |
| **Tipagem** | Dinâmica (TypeScript opcional) | Dinâmica (tipos opcionais) | Estática e forte | Depende |
| **Frameworks principais** | Express, Fastify, NestJS | Laravel, Symfony | Spring Boot | — |
| **Tempo real (WebSocket)** | Natural | Possível, menos comum | Possível | Inviável |

---

# ✅ Boas Práticas

- Use **`async/await`** e trate erros com `try/catch`;
- **Nunca bloqueie o event loop**: evite `*Sync` e laços pesados nas rotas;
- Separe **rotas → serviço → repositório**;
- Use **consultas parametrizadas** em 100% dos acessos ao banco;
- **Valide** toda entrada (manualmente ou com **Zod**, **Joi**, **Ajv**);
- Configure por **variáveis de ambiente**, nunca por valores fixos no código;
- Use **pool de conexões** e encerre-o ao finalizar o processo;
- Defina **limites** de tamanho de corpo e de tempo de resposta;
- Padronize as respostas de erro em JSON e não exponha detalhes internos;
- Escreva **testes** (`node:test`, Vitest ou Jest);
- Considere **TypeScript** para projetos maiores;
- Use **ESLint** e **Prettier** para padronizar o código;
- Audite as dependências com **`npm audit`** e mantenha-as atualizadas.

---

# 🎯 Quando Usar Node.js

✅ **Indicado para:**

- APIs REST e GraphQL;
- Aplicações em **tempo real** (chats, notificações, jogos, painéis ao vivo);
- Microsserviços e *backends for frontend* (BFF);
- Aplicações com muita E/S (integrações, *proxies*, agregação de APIs);
- *Streaming* de dados e arquivos;
- Ferramentas de linha de comando e automações;
- Equipes que já dominam JavaScript;
- Projetos que compartilham código entre front end e back end.

⚠️ **Avalie com cuidado quando:**

- Houver processamento **intensivo de CPU** (vídeo, cálculo científico), exceto com `worker_threads` ou serviços dedicados;
- O sistema for corporativo, extenso e exigir tipagem forte e padronização rígida (Java/Spring ou NestJS com TypeScript podem ser melhores);
- A equipe não tiver experiência com programação assíncrona.

---

# 🗺️ Roteiro de Estudos

```
JavaScript
 │
 ├── Sintaxe moderna (ES2015+), módulos, closures
 │
 ├── Assincronismo (callbacks, Promises, async/await)
 │
 ├── Node.js: módulos nativos, event loop, streams
 │
 ├── npm e gerenciamento de dependências
 │
 ├── HTTP e APIs REST com node:http
 │
 ├── Banco de dados (PostgreSQL, MongoDB) e ORMs
 │
 ├── Autenticação (JWT, sessões) e segurança
 │
 ├── Testes automatizados
 │
 ├── TypeScript
 │
 ├── Frameworks (Express, Fastify, NestJS)
 │
 └── Deploy (Docker, CI/CD, PM2, Nginx) ✅
```

---

# 📖 Referências

- [Documentação oficial do Node.js](https://nodejs.org/docs/latest/api/)
- [Guias de aprendizado — nodejs.org](https://nodejs.org/en/learn)
- [Calendário de versões e LTS](https://nodejs.org/en/about/previous-releases)
- [node-postgres (`pg`)](https://node-postgres.com/)
- [Express](https://expressjs.com/)
- [Fastify](https://fastify.dev/)
- [NestJS](https://nestjs.com/)
- [MDN — JavaScript](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)
- [Node.js Best Practices (comunidade)](https://github.com/goldbergyoni/nodebestpractices)
- [OWASP — Top 10](https://owasp.org/www-project-top-ten/)

---

## 🟢 Node.js • 🏗️ Back-End • ⚡ Event Loop • 📦 npm • 🌐 APIs REST
