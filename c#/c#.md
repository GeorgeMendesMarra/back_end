# C# no Back End

Este material apresenta como construir o **back end** de aplicações web usando **C#** e a plataforma **.NET**. Ele foi pensado para quem já conhece o básico da linguagem (ou de Java) e quer entender como uma API funciona do outro lado da tela: receber requisições, falar com o banco de dados, aplicar regras de negócio e devolver respostas.

Se você já viu os módulos de **Spring** e de **Python** neste repositório, vai notar muitos conceitos em comum. No final há uma tabela comparando os três mundos.

---

## Sumário

1. [O que é o back end](#1-o-que-é-o-back-end)
2. [Por que C# e .NET no back end](#2-por-que-c-e-net-no-back-end)
3. [Preparando o ambiente](#3-preparando-o-ambiente)
4. [Principais tecnologias](#4-principais-tecnologias)
5. [Primeira API com Minimal API](#5-primeira-api-com-minimal-api)
6. [API com Controllers](#6-api-com-controllers)
7. [Acesso a banco de dados com Entity Framework Core](#7-acesso-a-banco-de-dados-com-entity-framework-core)
8. [Estrutura de projeto](#8-estrutura-de-projeto)
9. [Autenticação e segurança](#9-autenticação-e-segurança)
10. [Testes automatizados](#10-testes-automatizados)
11. [ASP.NET Core MVC e Razor Pages em resumo](#11-aspnet-core-mvc-e-razor-pages-em-resumo)
12. [Executando em produção](#12-executando-em-produção)
13. [Docker](#13-docker)
14. [C# x Python x Spring](#14-c-x-python-x-spring)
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
Servidor back end (C# / ASP.NET Core)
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

## 2. Por que C# e .NET no back end

**Vantagens**

- Linguagem moderna, fortemente tipada e muito produtiva, com recursos como `async/await`, LINQ, *records* e *pattern matching*.
- **.NET** é multiplataforma: roda em Windows, Linux e macOS, e é de código aberto.
- Excelente desempenho: o ASP.NET Core está entre os frameworks web mais rápidos do mercado.
- Ferramentas de primeira linha (Visual Studio, VS Code, JetBrains Rider).
- Ecossistema completo: ORM, autenticação, injeção de dependência, documentação de API e testes, tudo integrado.
- Muito usado em empresas, bancos, governo e sistemas corporativos, o que representa boa oferta de vagas.
- Mesma linguagem pode ser usada em back end, desktop (WPF, WinForms, MAUI), jogos (Unity) e nuvem (Azure).

**Pontos de atenção**

- A curva de aprendizado inicial é um pouco maior que a do Python, por ser tipada e mais estruturada.
- O ecossistema é muito associado ao universo Microsoft (embora funcione bem fora dele).
- Há várias formas de fazer a mesma coisa (Minimal API, Controllers, MVC, Razor Pages), o que pode confundir no começo.

Para quem já conhece **Java**, a transição é suave: a sintaxe, o paradigma de orientação a objetos e até a arquitetura em camadas são muito parecidos.

---

## 3. Preparando o ambiente

### 3.1 Instalar o .NET SDK

Baixe o **.NET SDK** em <https://dotnet.microsoft.com/download> (use a versão LTS mais recente). Depois verifique:

```bash
dotnet --version
```

### 3.2 Editor recomendado

- **Visual Studio Community** (Windows, gratuito e completo).
- **VS Code** com a extensão *C# Dev Kit* (Windows, Linux e macOS).
- **JetBrains Rider** (multiplataforma, versão gratuita para uso não comercial).

### 3.3 Criar o primeiro projeto

O comando `dotnet` faz quase tudo pelo terminal:

```bash
# criar uma pasta e um projeto de API web
mkdir MinhaApi
cd MinhaApi
dotnet new web -n MinhaApi

# executar
cd MinhaApi
dotnet run
```

Outros modelos úteis:

| Comando | Cria |
|---|---|
| `dotnet new web` | Projeto web mínimo (Minimal API). |
| `dotnet new webapi` | API com Controllers e Swagger. |
| `dotnet new mvc` | Aplicação MVC com páginas HTML. |
| `dotnet new console` | Aplicação de console. |
| `dotnet new xunit` | Projeto de testes. |
| `dotnet new gitignore` | Arquivo `.gitignore` adequado para .NET. |

### 3.4 Instalar pacotes com NuGet

Dependências em .NET são chamadas de **pacotes NuGet** (equivalente ao `pip` no Python e ao Maven no Java).

```bash
dotnet add package Microsoft.EntityFrameworkCore.Sqlite

# restaurar dependências em outra máquina
dotnet restore
```

As dependências ficam registradas no arquivo `.csproj`.

> **Dica:** as pastas `bin/` e `obj/` nunca devem ir para o GitHub. O comando `dotnet new gitignore` já cria o `.gitignore` correto.

---

## 4. Principais tecnologias

| Tecnologia | Perfil | Quando usar |
|---|---|---|
| **Minimal APIs** | Estilo enxuto, rotas definidas em poucas linhas. | Aprender os fundamentos, APIs pequenas, microsserviços. |
| **Controllers (Web API)** | Classes organizadas por recurso, estilo tradicional. | APIs médias e grandes, equipes, padrão corporativo. |
| **ASP.NET Core MVC** | Páginas HTML geradas no servidor, com Views (Razor). | Sites e sistemas web com telas renderizadas no servidor. |
| **Razor Pages** | Páginas HTML com lógica junto da página. | Sistemas simples com muito CRUD em telas. |
| **Blazor** | Interface web escrita em C# em vez de JavaScript. | Quando se quer usar C# também no front end. |

Sugestão de ordem de estudo: **Minimal API → Controllers → Entity Framework Core → Autenticação → Testes**.

---

## 5. Primeira API com Minimal API

### Criação

```bash
dotnet new web -n LojaApi
cd LojaApi
```

### Código (`Program.cs`)

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// "banco de dados" em memória, apenas para estudo
var produtos = new List<Produto>
{
    new(1, "Teclado", 120.0m),
    new(2, "Mouse", 60.0m),
};

app.MapGet("/produtos", () => produtos);

app.MapGet("/produtos/{id:int}", (int id) =>
{
    var produto = produtos.FirstOrDefault(p => p.Id == id);
    return produto is null
        ? Results.NotFound(new { erro = "Produto não encontrado" })
        : Results.Ok(produto);
});

app.MapPost("/produtos", (ProdutoEntrada entrada) =>
{
    var novo = new Produto(produtos.Count + 1, entrada.Nome, entrada.Preco);
    produtos.Add(novo);
    return Results.Created($"/produtos/{novo.Id}", novo);
});

app.Run();

record Produto(int Id, string Nome, decimal Preco);
record ProdutoEntrada(string Nome, decimal Preco);
```

### Executando

```bash
dotnet run
```

O terminal mostra a URL em que a aplicação está ouvindo (algo como `http://localhost:5000`). Acesse `/produtos` no navegador.

### Testando o `POST` com `curl`

```bash
curl -X POST http://localhost:5000/produtos \
  -H "Content-Type: application/json" \
  -d '{"nome": "Monitor", "preco": 900}'
```

### O que aprendemos

- `WebApplication.CreateBuilder` monta a aplicação e `app.Run()` a inicia.
- `MapGet`, `MapPost`, etc. ligam uma URL a uma função (*lambda*).
- O ASP.NET converte automaticamente o JSON do corpo em objetos C# (`ProdutoEntrada`) e o retorno em JSON.
- `Results.Ok`, `Results.NotFound` e `Results.Created` definem o **status code**.
- `record` é uma forma curta de declarar classes imutáveis para transportar dados.

> **Limitação:** aqui nada valida os dados recebidos. Se o preço for negativo ou o nome vier vazio, a API aceita. Vamos resolver isso na próxima seção com validações.

---

## 6. API com Controllers

Em projetos maiores, o padrão é organizar as rotas em **Controllers**, uma classe por recurso.

### Criação

```bash
dotnet new webapi -n LojaApi --use-controllers
```

### Modelo e DTOs com validação

```csharp
using System.ComponentModel.DataAnnotations;

public class Produto
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public decimal Preco { get; set; }
}

// DTO: objeto que define o que entra pela API
public class ProdutoEntrada
{
    [Required]
    [StringLength(100, MinimumLength = 2)]
    public string Nome { get; set; } = string.Empty;

    [Range(0.01, 1000000)]
    public decimal Preco { get; set; }
}
```

### Controller (`Controllers/ProdutosController.cs`)

```csharp
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
public class ProdutosController : ControllerBase
{
    private static readonly List<Produto> _produtos = new();
    private static int _proximoId = 1;

    [HttpGet]
    public ActionResult<IEnumerable<Produto>> Listar() => Ok(_produtos);

    [HttpGet("{id:int}")]
    public ActionResult<Produto> Buscar(int id)
    {
        var produto = _produtos.FirstOrDefault(p => p.Id == id);
        if (produto is null)
            return NotFound(new { erro = "Produto não encontrado" });
        return Ok(produto);
    }

    [HttpPost]
    public ActionResult<Produto> Criar(ProdutoEntrada entrada)
    {
        var produto = new Produto
        {
            Id = _proximoId++,
            Nome = entrada.Nome,
            Preco = entrada.Preco
        };
        _produtos.Add(produto);
        return CreatedAtAction(nameof(Buscar), new { id = produto.Id }, produto);
    }

    [HttpDelete("{id:int}")]
    public IActionResult Remover(int id)
    {
        var produto = _produtos.FirstOrDefault(p => p.Id == id);
        if (produto is null) return NotFound();
        _produtos.Remove(produto);
        return NoContent();
    }
}
```

### O que o `[ApiController]` faz por você

- **Valida** o corpo da requisição com base nas anotações (`[Required]`, `[Range]`...). Se algo estiver inválido, responde `400` automaticamente com a explicação.
- **Converte** tipos da rota (`int id`).
- **Gera** respostas de erro padronizadas.

### Documentação automática (Swagger / OpenAPI)

O modelo `webapi` já inclui documentação interativa da API. Execute o projeto e acesse o endereço de documentação indicado (geralmente `/swagger` ou `/openapi`), onde é possível testar cada rota pelo navegador.

### Parâmetros de consulta (query string)

```csharp
[HttpGet("busca")]
public IActionResult Buscar([FromQuery] string nome, [FromQuery] int limite = 10)
{
    // /api/produtos/busca?nome=teclado&limite=5
    return Ok(new { nome, limite });
}
```

---

## 7. Acesso a banco de dados com Entity Framework Core

Guardar dados em listas na memória serve apenas para estudo. Em um sistema real usamos um banco de dados (SQL Server, PostgreSQL, MySQL, SQLite...).

### 7.1 ORM

O **Entity Framework Core (EF Core)** é o ORM oficial do .NET. Ele permite manipular tabelas como se fossem classes C#, e consultar dados usando **LINQ** em vez de SQL.

| Biblioteca | Perfil |
|---|---|
| **Entity Framework Core** | ORM completo, padrão do mercado. |
| **Dapper** | Micro ORM, mais próximo do SQL, muito rápido. |
| **ADO.NET** | Acesso de baixo nível, base de tudo. |

### 7.2 Exemplo com EF Core + SQLite

```bash
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet tool install --global dotnet-ef
```

**`Models/Produto.cs`**

```csharp
public class Produto
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public decimal Preco { get; set; }
}
```

**`Data/LojaContext.cs`**

```csharp
using Microsoft.EntityFrameworkCore;

public class LojaContext : DbContext
{
    public LojaContext(DbContextOptions<LojaContext> options) : base(options) { }

    public DbSet<Produto> Produtos => Set<Produto>();
}
```

**`Program.cs` (registro do contexto)**

```csharp
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<LojaContext>(opt =>
    opt.UseSqlite(builder.Configuration.GetConnectionString("Loja")));

builder.Services.AddControllers();

var app = builder.Build();
app.MapControllers();
app.Run();
```

**`appsettings.json`**

```json
{
  "ConnectionStrings": {
    "Loja": "Data Source=loja.db"
  }
}
```

**Controller usando o banco**

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

[ApiController]
[Route("api/[controller]")]
public class ProdutosController : ControllerBase
{
    private readonly LojaContext _contexto;

    public ProdutosController(LojaContext contexto)
    {
        _contexto = contexto;
    }

    [HttpGet]
    public async Task<ActionResult<IEnumerable<Produto>>> Listar()
        => await _contexto.Produtos.AsNoTracking().ToListAsync();

    [HttpGet("{id:int}")]
    public async Task<ActionResult<Produto>> Buscar(int id)
    {
        var produto = await _contexto.Produtos.FindAsync(id);
        return produto is null ? NotFound() : Ok(produto);
    }

    [HttpPost]
    public async Task<ActionResult<Produto>> Criar(ProdutoEntrada entrada)
    {
        var produto = new Produto { Nome = entrada.Nome, Preco = entrada.Preco };
        _contexto.Produtos.Add(produto);
        await _contexto.SaveChangesAsync();
        return CreatedAtAction(nameof(Buscar), new { id = produto.Id }, produto);
    }
}
```

### 7.3 Injeção de dependência

Repare que o `LojaContext` aparece no **construtor** do controller. Quem fornece esse objeto é o próprio ASP.NET Core, que possui um **contêiner de injeção de dependência** embutido. É o mesmo princípio do `@Autowired` do Spring, mas já faz parte do framework desde a primeira linha.

Registre seus serviços assim:

```csharp
builder.Services.AddScoped<IProdutoServico, ProdutoServico>();
```

| Tempo de vida | Significado |
|---|---|
| `AddTransient` | Uma nova instância a cada uso. |
| `AddScoped` | Uma instância por requisição HTTP. |
| `AddSingleton` | Uma única instância para toda a aplicação. |

### 7.4 `async` e `await`

Operações de banco e de rede são lentas. Com `async/await`, a thread fica livre enquanto espera, permitindo atender muito mais requisições ao mesmo tempo. Por convenção, métodos assíncronos terminam com `Async` (`ToListAsync`, `SaveChangesAsync`).

### 7.5 Migrações

Quando o modelo muda (nova coluna, nova tabela), é preciso evoluir o banco sem perder dados. O EF Core versiona essas mudanças com **migrações**.

```bash
dotnet ef migrations add CriaTabelaProdutos
dotnet ef database update
```

### 7.6 Consultas com LINQ

```csharp
var baratos = await _contexto.Produtos
    .Where(p => p.Preco < 100)
    .OrderBy(p => p.Nome)
    .ToListAsync();
```

O EF Core traduz o LINQ para SQL automaticamente.

### 7.7 Trocando para PostgreSQL ou SQL Server

Basta trocar o pacote e o método de configuração:

```bash
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
# ou
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
```

```csharp
opt.UseNpgsql(connectionString);     // PostgreSQL
opt.UseSqlServer(connectionString);  // SQL Server
```

> **Atenção:** nunca deixe usuário e senha escritos no código nem no `appsettings.json` versionado. Veja a seção de configuração.

---

## 8. Estrutura de projeto

Conforme o projeto cresce, separe as responsabilidades em camadas:

```text
LojaApi/
├── Controllers/           # endpoints agrupados por recurso
│   └── ProdutosController.cs
├── Models/                # entidades que representam as tabelas
│   └── Produto.cs
├── Dtos/                  # objetos de entrada e saída da API
│   ├── ProdutoEntrada.cs
│   └── ProdutoSaida.cs
├── Services/              # regras de negócio
│   ├── IProdutoServico.cs
│   └── ProdutoServico.cs
├── Data/                  # acesso a dados
│   └── LojaContext.cs
├── Migrations/            # histórico de mudanças do banco
├── appsettings.json       # configurações
├── Program.cs             # ponto de entrada
└── LojaApi.csproj         # projeto e dependências
```

### Camadas

```text
Controllers (HTTP)  →  Services (regras de negócio)  →  Acesso a dados (EF Core)  →  Banco
```

- **Controllers:** só cuidam de HTTP (receber, responder, status code).
- **Services:** contêm as regras do negócio (ex.: "não pode vender produto sem estoque").
- **Acesso a dados:** conversa com o banco.

Essa divisão equivale a **Controller → Service → Repository** do Spring.

### Exemplo de serviço

```csharp
public interface IProdutoServico
{
    Task<IEnumerable<Produto>> ListarAsync();
    Task<Produto> CriarAsync(ProdutoEntrada entrada);
}

public class ProdutoServico : IProdutoServico
{
    private readonly LojaContext _contexto;

    public ProdutoServico(LojaContext contexto) => _contexto = contexto;

    public async Task<IEnumerable<Produto>> ListarAsync()
        => await _contexto.Produtos.AsNoTracking().ToListAsync();

    public async Task<Produto> CriarAsync(ProdutoEntrada entrada)
    {
        var produto = new Produto { Nome = entrada.Nome, Preco = entrada.Preco };
        _contexto.Produtos.Add(produto);
        await _contexto.SaveChangesAsync();
        return produto;
    }
}
```

### Configuração e segredos

O ASP.NET Core lê configurações de várias fontes, nesta ordem de prioridade: `appsettings.json` → `appsettings.{Ambiente}.json` → **variáveis de ambiente** → argumentos de linha de comando.

Para segredos durante o desenvolvimento, use o **User Secrets**, que guarda os valores fora do projeto:

```bash
dotnet user-secrets init
dotnet user-secrets set "Jwt:Chave" "uma-chave-longa-e-secreta-com-32-caracteres-ou-mais"
```

Em produção, use variáveis de ambiente (por exemplo `Jwt__Chave`) ou o gerenciador de segredos da plataforma.

Para ler a configuração:

```csharp
var chave = builder.Configuration["Jwt:Chave"];
```

---

## 9. Autenticação e segurança

### 9.1 Nunca guarde senhas em texto puro

Guarde apenas o **hash** da senha, usando um algoritmo próprio para isso. O ASP.NET Core já oferece o `PasswordHasher`.

```csharp
using Microsoft.AspNetCore.Identity;

var hasher = new PasswordHasher<Usuario>();
var usuario = new Usuario { Nome = "ana" };

usuario.SenhaHash = hasher.HashPassword(usuario, "minha_senha");

var resultado = hasher.VerifyHashedPassword(usuario, usuario.SenhaHash, "minha_senha");
bool ok = resultado == PasswordVerificationResult.Success;
```

Para sistemas completos (cadastro, recuperação de senha, papéis), existe o **ASP.NET Core Identity**.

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
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
```

**Configuração (`Program.cs`)**

```csharp
using System.Text;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;

var chave = builder.Configuration["Jwt:Chave"]!;

builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(opt =>
    {
        opt.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = false,
            ValidateAudience = false,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(chave))
        };
    });

builder.Services.AddAuthorization();

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();
```

**Geração do token**

```csharp
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;

public string CriarToken(string usuario, string chave)
{
    var credenciais = new SigningCredentials(
        new SymmetricSecurityKey(Encoding.UTF8.GetBytes(chave)),
        SecurityAlgorithms.HmacSha256);

    var token = new JwtSecurityToken(
        claims: new[] { new Claim(ClaimTypes.Name, usuario) },
        expires: DateTime.UtcNow.AddMinutes(30),
        signingCredentials: credenciais);

    return new JwtSecurityTokenHandler().WriteToken(token);
}
```

**Protegendo uma rota**

```csharp
using Microsoft.AspNetCore.Authorization;

[Authorize]
[HttpGet("perfil")]
public IActionResult Perfil()
{
    return Ok(new { usuario = User.Identity?.Name });
}
```

Para restringir por papel: `[Authorize(Roles = "Admin")]`.

### 9.3 Checklist básico de segurança

- Use **HTTPS** em produção (`app.UseHttpsRedirection()`).
- Valide **toda** entrada do usuário (DataAnnotations ou FluentValidation).
- Use EF Core ou consultas parametrizadas para evitar **SQL Injection**.
- Configure **CORS** apenas para as origens que precisam acessar sua API.
- Não exponha mensagens de erro internas ao cliente.
- Mantenha os pacotes atualizados (`dotnet list package --outdated`).
- Guarde segredos fora do código.

### 9.4 CORS

```csharp
builder.Services.AddCors(opt =>
{
    opt.AddPolicy("front", p => p
        .WithOrigins("http://localhost:3000")
        .AllowAnyHeader()
        .AllowAnyMethod());
});

var app = builder.Build();
app.UseCors("front");
```

---

## 10. Testes automatizados

Testes garantem que uma mudança nova não quebrou o que já funcionava. As ferramentas mais usadas são **xUnit** (framework de testes) e **Moq** (simulação de dependências).

### Criando o projeto de testes

```bash
dotnet new xunit -n LojaApi.Tests
cd LojaApi.Tests
dotnet add reference ../LojaApi/LojaApi.csproj
dotnet add package Microsoft.AspNetCore.Mvc.Testing
```

### Teste de unidade simples

```csharp
using Xunit;

public class CalculoTests
{
    [Fact]
    public void Desconto_de_10_por_cento_em_100_resulta_em_90()
    {
        var resultado = Calculadora.AplicarDesconto(100m, 10);
        Assert.Equal(90m, resultado);
    }

    [Theory]
    [InlineData(100, 0, 100)]
    [InlineData(200, 50, 100)]
    public void Desconto_varios_casos(decimal valor, int percentual, decimal esperado)
    {
        Assert.Equal(esperado, Calculadora.AplicarDesconto(valor, percentual));
    }
}
```

### Teste de integração da API

```csharp
using System.Net;
using System.Net.Http.Json;
using Microsoft.AspNetCore.Mvc.Testing;
using Xunit;

public class ProdutosApiTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _cliente;

    public ProdutosApiTests(WebApplicationFactory<Program> fabrica)
    {
        _cliente = fabrica.CreateClient();
    }

    [Fact]
    public async Task Listar_produtos_retorna_200()
    {
        var resposta = await _cliente.GetAsync("/api/produtos");
        Assert.Equal(HttpStatusCode.OK, resposta.StatusCode);
    }

    [Fact]
    public async Task Preco_negativo_e_rejeitado()
    {
        var resposta = await _cliente.PostAsJsonAsync("/api/produtos",
            new { nome = "Mouse", preco = -5 });
        Assert.Equal(HttpStatusCode.BadRequest, resposta.StatusCode);
    }
}
```

> Para que `WebApplicationFactory<Program>` funcione com Minimal API, adicione ao final do `Program.cs` a linha `public partial class Program { }`.

Para executar:

```bash
dotnet test
```

> **Boa prática:** use um banco de dados separado (por exemplo, SQLite em memória ou o provedor *InMemory* do EF Core) para os testes, para não sujar os dados reais.

---

## 11. ASP.NET Core MVC e Razor Pages em resumo

Além de APIs, o ASP.NET Core também gera **páginas HTML no servidor**.

### Criando um projeto MVC

```bash
dotnet new mvc -n LojaWeb
cd LojaWeb
dotnet run
```

### Padrão MVC

| Camada | Função | Exemplo |
|---|---|---|
| **Model** | Dados e regras. | `Produto.cs` |
| **View** | Interface HTML (arquivos `.cshtml`, sintaxe Razor). | `Views/Produtos/Index.cshtml` |
| **Controller** | Recebe a requisição, chama o model e escolhe a view. | `ProdutosController.cs` |

### Exemplo de View com Razor

```html
@model IEnumerable<Produto>

<h1>Produtos</h1>
<table class="table">
    @foreach (var p in Model)
    {
        <tr>
            <td>@p.Nome</td>
            <td>@p.Preco.ToString("C")</td>
        </tr>
    }
</table>
```

### Outras opções

- **Razor Pages:** cada página tem seu arquivo `.cshtml` e sua classe, indicado para telas simples.
- **Blazor:** permite escrever a interface em C# (no servidor ou no navegador via WebAssembly), sem depender de JavaScript.

---

## 12. Executando em produção

O comando `dotnet run` é para desenvolvimento. Para produção, **publique** a aplicação:

```bash
dotnet publish -c Release -o publicacao
```

Isso gera uma pasta pronta para ser executada:

```bash
dotnet publicacao/LojaApi.dll
```

O ASP.NET Core traz o servidor **Kestrel** embutido, que é rápido e multiplataforma.

| Cenário | Como hospedar |
|---|---|
| Linux | Kestrel atrás de **Nginx** (proxy reverso), gerenciado por `systemd`. |
| Windows | **IIS** como proxy reverso, ou serviço do Windows. |
| Contêiner | **Docker**, em qualquer provedor de nuvem. |
| Nuvem | Azure App Service, AWS, Google Cloud, entre outros. |

```text
Internet → Nginx / IIS (HTTPS) → Kestrel → Aplicação C# → Banco
```

### Ambientes

A variável `ASPNETCORE_ENVIRONMENT` define o ambiente (`Development`, `Staging`, `Production`) e permite ter configurações diferentes para cada um (`appsettings.Production.json`).

---

## 13. Docker

Docker empacota a aplicação com todas as suas dependências, garantindo que ela rode igual em qualquer máquina.

### `Dockerfile` (multi-stage)

```dockerfile
# Estágio 1: compilar
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY *.csproj .
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app

# Estágio 2: executar (imagem menor, sem o SDK)
FROM mcr.microsoft.com/dotnet/aspnet:9.0
WORKDIR /app
COPY --from=build /app .
EXPOSE 8080
ENTRYPOINT ["dotnet", "LojaApi.dll"]
```

> Ajuste o número da versão (`9.0`) e o nome do `.dll` conforme o seu projeto.

### `docker-compose.yml` (API + PostgreSQL)

```yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      ConnectionStrings__Loja: Host=banco;Database=loja;Username=usuario;Password=senha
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

> Repare que a variável `ConnectionStrings__Loja` (com dois sublinhados) sobrescreve a configuração `ConnectionStrings:Loja` do `appsettings.json`. Neste exemplo a senha está escrita no arquivo apenas por simplicidade. Em um projeto real, use o arquivo `.env` ou os mecanismos de segredos da plataforma.

---

## 14. C# x Python x Spring

Esta tabela ajuda a fazer a ponte entre os três módulos do repositório:

| Conceito | Spring (Java) | C# / ASP.NET Core | Python (FastAPI) |
|---|---|---|---|
| Framework web | Spring MVC / Spring Boot | ASP.NET Core | FastAPI, Flask, Django |
| Rotas | `@GetMapping`, `@PostMapping` | `[HttpGet]`, `[HttpPost]`, `MapGet` | `@app.get`, `@app.post` |
| Validação | Bean Validation (`@NotNull`) | DataAnnotations (`[Required]`) | Pydantic (`Field`) |
| Injeção de dependência | `@Autowired` | Construtor + `AddScoped` | `Depends` |
| ORM | Spring Data JPA / Hibernate | Entity Framework Core | SQLAlchemy / Django ORM |
| Migrações | Flyway / Liquibase | `dotnet ef migrations` | Alembic |
| Segurança | Spring Security | Identity + JwtBearer | OAuth2 + JWT |
| Documentação da API | Springdoc / Swagger | Swagger / OpenAPI embutido | Gerada automaticamente |
| Testes | JUnit 5 + Mockito | xUnit + Moq | pytest |
| Gerenciador de dependências | Maven / Gradle | NuGet (`dotnet add package`) | pip / Poetry / uv |
| Servidor | Tomcat embutido | Kestrel embutido | Uvicorn / Gunicorn |
| Tipagem | Estática | Estática | Dinâmica (com *type hints*) |
| Compilação | Bytecode (JVM) | IL (CLR / .NET) | Interpretada |
| Configuração | `application.properties` | `appsettings.json` | `.env` / variáveis |

**Resumo da comparação:** C# e Java são muito parecidos em estrutura e filosofia, e C# costuma exigir menos código "cerimonial" graças a recursos como *records*, *properties*, `async/await` e LINQ. Em relação ao Python, ganha em desempenho e segurança de tipos; perde em rapidez de prototipação e em integração direta com bibliotecas de IA.

---

## 15. Boas práticas

1. **Um projeto por solução bem organizado**, com pastas por responsabilidade.
2. **Use DTOs** para entrada e saída da API; não exponha diretamente as entidades do banco.
3. **Separe em camadas** (controllers, serviços, acesso a dados).
4. **Não coloque regra de negócio dentro do controller.**
5. **Programe para interfaces** (`IProdutoServico`) e use injeção de dependência.
6. **Use `async/await`** em todo acesso a banco e a rede.
7. **Habilite *nullable reference types*** para evitar `NullReferenceException`.
8. **Segredos fora do código** (User Secrets, variáveis de ambiente).
9. **Valide as entradas** e devolva status code corretos.
10. **Escreva testes** desde o início.
11. **Versione o banco** com migrações.
12. **Registre logs** com `ILogger` em vez de `Console.WriteLine`.
13. **Siga as convenções de nomenclatura do C#**: `PascalCase` para classes e métodos, `camelCase` para variáveis e parâmetros, interfaces começando com `I`.
14. **Trate erros de forma centralizada** (middleware de exceções).

### Exemplo de logging

```csharp
public class ProdutosController : ControllerBase
{
    private readonly ILogger<ProdutosController> _log;

    public ProdutosController(ILogger<ProdutosController> log)
    {
        _log = log;
    }

    [HttpGet]
    public IActionResult Listar()
    {
        _log.LogInformation("Listando produtos");
        return Ok();
    }
}
```

### Exemplo de tratamento global de erros

```csharp
app.UseExceptionHandler(erro => erro.Run(async contexto =>
{
    contexto.Response.StatusCode = 500;
    await contexto.Response.WriteAsJsonAsync(new { erro = "Erro interno do servidor" });
}));
```

---

## 16. Exercícios propostos

### Nível iniciante
1. Crie uma Minimal API com a rota `GET /ola/{nome}` que retorne `{ "mensagem": "Olá, <nome>!" }`.
2. Crie um CRUD de **tarefas** (id, título, concluída) em memória usando Controllers.
3. Teste todas as rotas pela documentação Swagger.

### Nível intermediário
4. Troque o armazenamento em memória por **SQLite** usando Entity Framework Core.
5. Adicione validações: título com no mínimo 3 caracteres.
6. Escreva testes com **xUnit** para as regras do serviço.
7. Adicione filtros por query string: `GET /api/tarefas?concluida=true`.
8. Crie DTOs separados para entrada e saída.

### Nível avançado
9. Implemente **cadastro e login** de usuários com senha em hash e **JWT**.
10. Proteja as rotas para que cada usuário veja apenas as próprias tarefas.
11. Migre para **PostgreSQL** com **Docker Compose** e migrações do EF Core.
12. Adicione paginação e ordenação na listagem (`?pagina=1&tamanho=10`).
13. Refaça o mesmo CRUD em **Spring Boot** ou **FastAPI** e compare: quantas linhas e quanto tempo cada um exigiu?

---

## 17. Referências

- Documentação do .NET: <https://learn.microsoft.com/pt-br/dotnet/>
- Documentação do C#: <https://learn.microsoft.com/pt-br/dotnet/csharp/>
- ASP.NET Core: <https://learn.microsoft.com/pt-br/aspnet/core/>
- Entity Framework Core: <https://learn.microsoft.com/pt-br/ef/core/>
- Minimal APIs: <https://learn.microsoft.com/pt-br/aspnet/core/fundamentals/minimal-apis>
- Autenticação e autorização: <https://learn.microsoft.com/pt-br/aspnet/core/security/>
- xUnit: <https://xunit.net/>
- Moq: <https://github.com/devlooped/moq>
- Dapper: <https://github.com/DapperLib/Dapper>
- NuGet (pacotes): <https://www.nuget.org/>
- Download do .NET SDK: <https://dotnet.microsoft.com/download>

---

> **Sugestão de organização no repositório:** coloque este arquivo em uma pasta `csharp/` ao lado das pastas `spring/` e `python/`, por exemplo `csharp/csharp_back_end.md`, e use um arquivo por assunto aprofundado (Minimal API, Controllers, Entity Framework Core, autenticação JWT, testes com xUnit, Docker) conforme o material for crescendo.
