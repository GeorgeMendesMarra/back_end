# 🐘 PHP no Back-End

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![Back-End](https://img.shields.io/badge/Desenvolvimento-Back--End-blue)
![PDO](https://img.shields.io/badge/PDO-MySQL%20%7C%20PostgreSQL-4479A1?style=flat)
![Composer](https://img.shields.io/badge/Composer-885630?style=flat&logo=composer&logoColor=white)

---

# 📚 Conceito

**PHP** (*PHP: Hypertext Preprocessor*) é uma linguagem de programação interpretada, criada para o desenvolvimento web **do lado servidor**. O código PHP é executado no servidor, processa a requisição (regras de negócio, acesso a banco de dados, autenticação) e devolve ao cliente apenas o resultado: HTML, JSON, XML ou outro formato.

> **O navegador nunca vê o código PHP. Ele recebe somente a resposta gerada pelo servidor.**

Hoje o PHP é utilizado em larga escala na web (WordPress, Laravel, Symfony, Moodle, entre outros) e é uma alternativa ao ecossistema Java (Spring) apresentado nos demais módulos deste repositório.

---

# 🔄 Como o PHP funciona no Back-End

```
┌──────────────────────────────┐
│          Cliente             │
│ Browser / App / API Client   │
└──────────────┬───────────────┘
               │  Requisição HTTP (GET, POST, PUT, DELETE)
               ▼
┌──────────────────────────────┐
│       Servidor Web           │
│   Apache / Nginx / php -S    │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│      Interpretador PHP       │
│  (PHP-FPM / mod_php / CLI)   │
│  Regras de negócio, rotas    │
└──────────────┬───────────────┘
               │  PDO
               ▼
┌──────────────────────────────┐
│       Banco de Dados         │
│   MySQL / PostgreSQL / etc.  │
└──────────────────────────────┘
```

**Ciclo de vida de uma requisição:**

1. O cliente envia uma requisição HTTP;
2. O servidor web repassa a requisição ao interpretador PHP;
3. O script é executado (valida dados, consulta o banco, aplica regras);
4. O PHP gera a resposta (HTML ou JSON);
5. A resposta é devolvida ao cliente e o processo termina.

> Diferente de aplicações Java (Spring Boot), em que a aplicação permanece em execução, no PHP tradicional **cada requisição inicia e encerra a execução do script** (modelo *shared nothing*).

---

# ⚙️ Preparando o Ambiente

## Requisitos

| Ferramenta | Finalidade |
| ---------- | ---------- |
| PHP 8.2+   | Interpretador da linguagem |
| Composer   | Gerenciador de dependências |
| MySQL ou PostgreSQL | Banco de dados |
| Git        | Controle de versão |

## Verificando a instalação

```bash
php -v
composer -V
```

## Servidor embutido para estudos

O PHP possui um servidor de desenvolvimento embutido, sem necessidade de instalar Apache ou Nginx:

```bash
php -S localhost:8000 -t public
```

Acesse `http://localhost:8000` no navegador.

> ⚠️ O servidor embutido é **somente para desenvolvimento**. Em produção, use Nginx ou Apache com PHP-FPM.

---

# 🧱 Fundamentos Essenciais

## Primeiro script

```php
<?php
declare(strict_types=1);

$nome = "Mundo";

echo "Olá, {$nome}!";
```

## Tipos, funções e arrays

```php
<?php
declare(strict_types=1);

function somar(int $a, int $b): int
{
    return $a + $b;
}

$aluno = [
    'nome'  => 'Maria',
    'curso' => 'Computação',
    'notas' => [8.5, 9.0, 7.5],
];

$media = array_sum($aluno['notas']) / count($aluno['notas']);

echo "Média de {$aluno['nome']}: " . number_format($media, 2);
```

## Programação Orientada a Objetos

```php
<?php
declare(strict_types=1);

namespace App\Model;

class Usuario
{
    public function __construct(
        private int $id,
        private string $nome,
        private string $email,
    ) {}

    public function getId(): int      { return $this->id; }
    public function getNome(): string { return $this->nome; }
    public function getEmail(): string { return $this->email; }
}
```

---

# 📨 Recebendo Requisições

## Superglobais principais

| Variável | Conteúdo |
| -------- | -------- |
| `$_GET`     | Parâmetros da URL (`?id=10`) |
| `$_POST`    | Dados de formulários |
| `$_SERVER`  | Informações da requisição (método, URI, cabeçalhos) |
| `$_FILES`   | Arquivos enviados (upload) |
| `$_SESSION` | Dados de sessão do usuário |
| `$_COOKIE`  | Cookies enviados pelo cliente |

## Lendo um corpo JSON

Em APIs, os dados normalmente chegam como JSON, e não em `$_POST`:

```php
<?php
$corpo = file_get_contents('php://input');
$dados = json_decode($corpo, true);

if (!is_array($dados)) {
    http_response_code(400);
    echo json_encode(['erro' => 'JSON inválido']);
    exit;
}
```

## Respondendo com JSON

```php
<?php
header('Content-Type: application/json; charset=utf-8');
http_response_code(200);

echo json_encode([
    'status'  => 'ok',
    'mensagem' => 'Requisição processada',
], JSON_UNESCAPED_UNICODE);
```

---

# 🗄️ Acesso a Banco de Dados com PDO

O **PDO** (*PHP Data Objects*) é a interface padrão para acesso a bancos de dados em PHP, independente do SGBD.

## Conexão

```php
<?php
declare(strict_types=1);

function conectar(): PDO
{
    $dsn = 'mysql:host=localhost;dbname=loja;charset=utf8mb4';

    return new PDO($dsn, 'usuario', 'senha', [
        PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
        PDO::ATTR_EMULATE_PREPARES   => false,
    ]);
}
```

## CRUD com *Prepared Statements*

```php
<?php
$pdo = conectar();

// CREATE
$stmt = $pdo->prepare('INSERT INTO produtos (nome, preco) VALUES (:nome, :preco)');
$stmt->execute(['nome' => 'Teclado', 'preco' => 150.00]);
$id = (int) $pdo->lastInsertId();

// READ (um registro)
$stmt = $pdo->prepare('SELECT * FROM produtos WHERE id = :id');
$stmt->execute(['id' => $id]);
$produto = $stmt->fetch();

// READ (todos)
$produtos = $pdo->query('SELECT * FROM produtos')->fetchAll();

// UPDATE
$stmt = $pdo->prepare('UPDATE produtos SET preco = :preco WHERE id = :id');
$stmt->execute(['preco' => 175.00, 'id' => $id]);

// DELETE
$stmt = $pdo->prepare('DELETE FROM produtos WHERE id = :id');
$stmt->execute(['id' => $id]);
```

> 🔐 **Nunca concatene variáveis do usuário diretamente no SQL.** Use sempre *prepared statements* para evitar **SQL Injection**.

## Transações

```php
<?php
try {
    $pdo->beginTransaction();

    $pdo->prepare('UPDATE contas SET saldo = saldo - :v WHERE id = :id')
        ->execute(['v' => 100, 'id' => 1]);

    $pdo->prepare('UPDATE contas SET saldo = saldo + :v WHERE id = :id')
        ->execute(['v' => 100, 'id' => 2]);

    $pdo->commit();
} catch (Throwable $e) {
    $pdo->rollBack();
    throw $e;
}
```

---

# 🌐 Construindo uma API REST Simples

## Estrutura de pastas

```
api/
│
├── public/
│   └── index.php          # Ponto de entrada (front controller)
│
├── src/
│   ├── Config/
│   │   └── Database.php
│   ├── Controller/
│   │   └── ProdutoController.php
│   ├── Model/
│   │   └── Produto.php
│   └── Repository/
│       └── ProdutoRepository.php
│
├── vendor/                # Dependências (gerado pelo Composer)
├── .env                   # Variáveis de ambiente (NÃO versionar)
├── .gitignore
└── composer.json
```

## `composer.json` com autoload PSR-4

```json
{
    "name": "aluno/api-produtos",
    "require": {
        "php": ">=8.2"
    },
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    }
}
```

```bash
composer dump-autoload
```

## Repositório (camada de persistência)

```php
<?php
declare(strict_types=1);

namespace App\Repository;

use PDO;

class ProdutoRepository
{
    public function __construct(private PDO $pdo) {}

    public function listar(): array
    {
        return $this->pdo->query('SELECT * FROM produtos')->fetchAll();
    }

    public function buscarPorId(int $id): ?array
    {
        $stmt = $this->pdo->prepare('SELECT * FROM produtos WHERE id = :id');
        $stmt->execute(['id' => $id]);

        return $stmt->fetch() ?: null;
    }

    public function criar(string $nome, float $preco): int
    {
        $stmt = $this->pdo->prepare(
            'INSERT INTO produtos (nome, preco) VALUES (:nome, :preco)'
        );
        $stmt->execute(['nome' => $nome, 'preco' => $preco]);

        return (int) $this->pdo->lastInsertId();
    }
}
```

## Ponto de entrada com roteamento básico

```php
<?php
// public/index.php
declare(strict_types=1);

require __DIR__ . '/../vendor/autoload.php';

use App\Repository\ProdutoRepository;

header('Content-Type: application/json; charset=utf-8');

$pdo = new PDO('mysql:host=localhost;dbname=loja;charset=utf8mb4', 'usuario', 'senha', [
    PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
]);

$repo   = new ProdutoRepository($pdo);
$metodo = $_SERVER['REQUEST_METHOD'];
$rota   = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);

try {
    // GET /produtos
    if ($metodo === 'GET' && $rota === '/produtos') {
        echo json_encode($repo->listar(), JSON_UNESCAPED_UNICODE);
        exit;
    }

    // GET /produtos/{id}
    if ($metodo === 'GET' && preg_match('#^/produtos/(\d+)$#', $rota, $m)) {
        $produto = $repo->buscarPorId((int) $m[1]);

        if ($produto === null) {
            http_response_code(404);
            echo json_encode(['erro' => 'Produto não encontrado']);
            exit;
        }

        echo json_encode($produto, JSON_UNESCAPED_UNICODE);
        exit;
    }

    // POST /produtos
    if ($metodo === 'POST' && $rota === '/produtos') {
        $dados = json_decode(file_get_contents('php://input'), true);

        if (empty($dados['nome']) || !isset($dados['preco']) || !is_numeric($dados['preco'])) {
            http_response_code(422);
            echo json_encode(['erro' => 'Informe nome e preco válidos']);
            exit;
        }

        $id = $repo->criar((string) $dados['nome'], (float) $dados['preco']);

        http_response_code(201);
        echo json_encode(['id' => $id], JSON_UNESCAPED_UNICODE);
        exit;
    }

    http_response_code(404);
    echo json_encode(['erro' => 'Rota não encontrada']);
} catch (Throwable $e) {
    error_log($e->getMessage());
    http_response_code(500);
    echo json_encode(['erro' => 'Erro interno do servidor']);
}
```

## Testando a API

```bash
php -S localhost:8000 -t public

# Listar
curl http://localhost:8000/produtos

# Criar
curl -X POST http://localhost:8000/produtos \
  -H "Content-Type: application/json" \
  -d '{"nome": "Mouse", "preco": 89.90}'
```

## Códigos HTTP mais utilizados

| Código | Significado | Uso típico |
| ------ | ----------- | ---------- |
| `200` | OK | Consulta realizada com sucesso |
| `201` | Created | Recurso criado |
| `204` | No Content | Exclusão sem corpo de resposta |
| `400` | Bad Request | Requisição malformada |
| `401` | Unauthorized | Não autenticado |
| `403` | Forbidden | Sem permissão |
| `404` | Not Found | Recurso inexistente |
| `422` | Unprocessable Entity | Dados inválidos |
| `500` | Internal Server Error | Falha inesperada no servidor |

---

# 🔐 Autenticação e Sessões

## Armazenando senhas corretamente

```php
<?php
// Cadastro
$hash = password_hash($senhaDigitada, PASSWORD_DEFAULT);
// Salve $hash no banco, nunca a senha original

// Login
if (password_verify($senhaDigitada, $hashDoBanco)) {
    // Credenciais válidas
}
```

## Sessão

```php
<?php
session_start();

// Após validar as credenciais
session_regenerate_id(true);   // evita fixação de sessão
$_SESSION['usuario_id'] = $usuario['id'];

// Em páginas protegidas
if (!isset($_SESSION['usuario_id'])) {
    http_response_code(401);
    exit('Não autenticado');
}

// Logout
$_SESSION = [];
session_destroy();
```

> Em APIs sem estado (*stateless*), a alternativa mais comum à sessão é o uso de **tokens JWT**, geralmente com a biblioteca `firebase/php-jwt`, instalada via Composer.

---

# 🛡️ Segurança

| Ameaça | Proteção em PHP |
| ------ | --------------- |
| **SQL Injection** | Prepared statements (PDO) |
| **XSS** | `htmlspecialchars($texto, ENT_QUOTES, 'UTF-8')` ao exibir dados em HTML |
| **CSRF** | Token CSRF em formulários e cookies com `SameSite` |
| **Senhas expostas** | `password_hash()` e `password_verify()` |
| **Fixação de sessão** | `session_regenerate_id(true)` após o login |
| **Upload malicioso** | Validar tipo/tamanho e salvar fora da pasta pública |
| **Vazamento de erros** | `display_errors=Off` em produção; registrar em log |
| **Credenciais no código** | Variáveis de ambiente (`.env`) fora do repositório |

## Validação de entrada

```php
<?php
$email = filter_var($_POST['email'] ?? '', FILTER_VALIDATE_EMAIL);
$idade = filter_var($_POST['idade'] ?? '', FILTER_VALIDATE_INT, [
    'options' => ['min_range' => 0, 'max_range' => 120],
]);

if ($email === false || $idade === false) {
    http_response_code(422);
    exit('Dados inválidos');
}
```

## Arquivo `.gitignore` recomendado

```
/vendor/
.env
*.log
.idea/
.vscode/
```

> ⚠️ **Nunca envie senhas, chaves de API ou o arquivo `.env` para o GitHub.** Versione apenas um `.env.example` sem valores reais.

---

# 📦 Composer e Dependências

O **Composer** é o gerenciador de dependências do PHP, equivalente ao Maven/Gradle no Java.

```bash
composer init                          # cria o composer.json
composer require vlucas/phpdotenv      # instala uma biblioteca
composer install                       # instala as dependências do projeto
composer update                        # atualiza as dependências
```

## Lendo variáveis de ambiente

```php
<?php
require __DIR__ . '/vendor/autoload.php';

$dotenv = Dotenv\Dotenv::createImmutable(__DIR__);
$dotenv->load();

$host = $_ENV['DB_HOST'];
$base = $_ENV['DB_NAME'];
```

Exemplo de `.env.example`:

```
DB_HOST=localhost
DB_NAME=loja
DB_USER=
DB_PASS=
```

---

# 🏛️ Organização em Camadas

Assim como no Spring, a separação de responsabilidades torna o código mais legível e fácil de manter:

```
Requisição
    │
    ▼
┌────────────┐   valida entrada, devolve resposta HTTP
│ Controller │
└─────┬──────┘
      ▼
┌────────────┐   regras de negócio
│  Service   │
└─────┬──────┘
      ▼
┌────────────┐   acesso a dados (PDO)
│ Repository │
└─────┬──────┘
      ▼
  Banco de Dados
```

| Camada | Responsabilidade |
| ------ | ---------------- |
| **Controller** | Receber a requisição, validar, devolver a resposta |
| **Service** | Aplicar as regras de negócio |
| **Repository** | Executar consultas e persistir dados |
| **Model / Entity** | Representar os dados do domínio |

---

# 🧰 Frameworks PHP

Para projetos reais, é comum utilizar um framework em vez de construir tudo manualmente.

| Framework | Característica |
| --------- | -------------- |
| **Laravel** | O mais popular; Eloquent ORM, rotas, autenticação, filas e migrations |
| **Symfony** | Baseado em componentes reutilizáveis; muito usado em sistemas corporativos |
| **Slim** | Microframework ideal para APIs enxutas |
| **CodeIgniter** | Leve e simples de aprender |

## Exemplo equivalente em Laravel

```php
<?php
// routes/api.php
use App\Http\Controllers\ProdutoController;
use Illuminate\Support\Facades\Route;

Route::apiResource('produtos', ProdutoController::class);
```

```php
<?php
// app/Http/Controllers/ProdutoController.php
namespace App\Http\Controllers;

use App\Models\Produto;
use Illuminate\Http\Request;

class ProdutoController extends Controller
{
    public function index()
    {
        return Produto::all();
    }

    public function store(Request $request)
    {
        $dados = $request->validate([
            'nome'  => 'required|string|max:100',
            'preco' => 'required|numeric|min:0',
        ]);

        return response()->json(Produto::create($dados), 201);
    }
}
```

---

# ⚖️ PHP × Java (Spring)

| Aspecto | PHP | Java (Spring) |
| ------- | --- | ------------- |
| **Modelo de execução** | Um ciclo por requisição | Aplicação sempre em execução |
| **Tipagem** | Dinâmica (com tipos opcionais) | Estática e forte |
| **Persistência** | PDO, Eloquent, Doctrine | JPA / Hibernate / Spring Data |
| **Dependências** | Composer | Maven / Gradle |
| **Framework principal** | Laravel, Symfony | Spring Boot |
| **Hospedagem** | Simples e barata | Exige servidor de aplicação ou JVM |
| **Curva de aprendizado** | Mais suave no início | Mais estruturada e verbosa |
| **Uso comum** | Sites, CMS, APIs, e-commerce | Sistemas corporativos de grande porte |

---

# ✅ Boas Práticas

- Use `declare(strict_types=1);` em todos os arquivos;
- Siga o padrão **PSR-12** de estilo de código;
- Utilize **autoload PSR-4** e namespaces;
- Sempre use **prepared statements**;
- Valide e sanitize **toda** entrada do usuário;
- Não exiba erros ao usuário em produção; registre em log;
- Mantenha segredos fora do código (`.env`);
- Separe regras de negócio de acesso a dados e de apresentação;
- Escreva testes com **PHPUnit**;
- Use análise estática (**PHPStan** ou **Psalm**).

---

# 🧪 Ferramentas Úteis

| Ferramenta | Finalidade |
| ---------- | ---------- |
| **PHPUnit** | Testes automatizados |
| **PHPStan / Psalm** | Análise estática de código |
| **PHP-CS-Fixer** | Padronização do código (PSR-12) |
| **Xdebug** | Depuração |
| **Postman / Insomnia / curl** | Teste de APIs |
| **Docker** | Ambiente de desenvolvimento padronizado |

---

# 🎯 Quando Usar PHP no Back-End

✅ **Indicado para:**

- Sites e sistemas web de pequeno e médio porte;
- APIs REST;
- Lojas virtuais e CMS (WordPress, WooCommerce);
- Projetos com hospedagem simples e de baixo custo;
- Prototipagem rápida e projetos acadêmicos.

⚠️ **Avaliar com cuidado em:**

- Processamento intensivo de longa duração;
- Aplicações com comunicação em tempo real em larga escala;
- Sistemas que exigem forte tipagem e modularidade corporativa (onde Java/Spring costuma ser preferido).

---

# 🗺️ Roteiro de Estudos

```
PHP
 │
 ├── Sintaxe e fundamentos
 │
 ├── Programação Orientada a Objetos
 │
 ├── PDO e banco de dados (MySQL / PostgreSQL)
 │
 ├── Composer, namespaces e PSR-4
 │
 ├── APIs REST e JSON
 │
 ├── Autenticação, sessões e segurança
 │
 ├── Testes (PHPUnit)
 │
 └── Framework (Laravel / Symfony)
```

---

# 📖 Referências

- [Manual oficial do PHP](https://www.php.net/manual/pt_BR/)
- [PHP: The Right Way](https://phptherightway.com/)
- [Composer](https://getcomposer.org/)
- [PSR — PHP Standards Recommendations (PHP-FIG)](https://www.php-fig.org/psr/)
- [Documentação do Laravel](https://laravel.com/docs)
- [Documentação do Symfony](https://symfony.com/doc/current/index.html)
- [OWASP — Top 10](https://owasp.org/www-project-top-ten/)

---

## 🐘 PHP • 🏗️ Back-End • 🗄️ PDO • 📦 Composer • 🌐 APIs REST
