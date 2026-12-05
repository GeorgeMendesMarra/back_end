# ☕ Java no Back-End — Sem Framework

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Back-End](https://img.shields.io/badge/Desenvolvimento-Back--End-blue)
![JDBC](https://img.shields.io/badge/JDBC-PostgreSQL%20%7C%20MySQL-4479A1?style=flat)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
![Sem Framework](https://img.shields.io/badge/Spring-n%C3%A3o%20utilizado-lightgrey)

---

# 📚 Conceito

Desenvolver um back end em **Java puro** (*plain Java*) significa construir a aplicação servidor usando apenas a **plataforma Java (JDK)** e, no máximo, algumas **bibliotecas** pontuais, sem recorrer a um framework como Spring, Quarkus ou Micronaut.

Na prática, você mesmo assume tarefas que o framework normalmente resolve:

| Tarefa | Com framework (Spring Boot) | Java puro |
| ------ | --------------------------- | --------- |
| Servidor HTTP | Tomcat embutido (automático) | `com.sun.net.httpserver.HttpServer` |
| Rotas | `@GetMapping`, `@PostMapping` | `if`/`switch` sobre método e caminho |
| JSON | Conversão automática | Biblioteca (Jackson/Gson) ou código manual |
| Banco de dados | Spring Data JPA | JDBC (`PreparedStatement`) |
| Injeção de dependências | Container do Spring | Construtor (injeção manual) |
| Configuração | `application.properties` | `System.getenv()` / `Properties` |
| Segurança | Spring Security | Código próprio / `javax.crypto` |

> **Biblioteca × Framework:** uma *biblioteca* é chamada pelo seu código (você está no controle). Um *framework* chama o seu código (ele controla o fluxo). Jackson e o driver JDBC são bibliotecas; Spring é um framework.

## Por que estudar Java sem framework?

- 🧠 Entender **o que acontece por baixo** do Spring;
- 🔍 Compreender HTTP, JDBC, transações e serialização de verdade;
- 🧱 Consolidar **POO**, camadas e injeção de dependências manual;
- 🚀 Criar aplicações **leves**, com inicialização rápida e poucas dependências;
- 🎓 Ter uma base sólida para depois aprender qualquer framework.

---

# 🔄 Como Funciona a Aplicação

```
┌──────────────────────────────┐
│          Cliente             │
│ Browser / App / API Client   │
└──────────────┬───────────────┘
               │  Requisição HTTP
               ▼
┌──────────────────────────────┐
│   Servidor HTTP (JDK)        │
│   com.sun.net.httpserver     │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│   Handler (Controller)       │
│   Rota, validação, resposta  │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│   Service                    │
│   Regras de negócio          │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│   Repository (JDBC)          │
│   SQL com PreparedStatement  │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       Banco de Dados         │
│   PostgreSQL / MySQL / H2    │
└──────────────────────────────┘
```

> Diferente do PHP tradicional, a aplicação Java **permanece em execução**: o servidor é iniciado uma vez e atende a todas as requisições a partir de um único processo (JVM), em múltiplas threads.

---

# ⚙️ Preparando o Ambiente

| Ferramenta | Finalidade |
| ---------- | ---------- |
| JDK 21+ (LTS) | Compilador e plataforma Java |
| Maven (ou Gradle) | Build e gerenciamento de dependências |
| PostgreSQL ou MySQL | Banco de dados |
| Git | Controle de versão |
| IDE (IntelliJ, Eclipse, VS Code) | Desenvolvimento |

```bash
java -version
javac -version
mvn -v
```

---

# 🧱 Fundamentos Essenciais

## Primeiro programa

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Olá, Back-End!");
    }
}
```

## Records — modelos de dados imutáveis

Desde o Java 16, `record` elimina o código repetitivo de getters, `equals`, `hashCode` e `toString`:

```java
import java.math.BigDecimal;

public record Produto(Long id, String nome, BigDecimal preco) { }
```

## Interfaces e injeção de dependências manual

Sem container, as dependências são entregues pelo **construtor**:

```java
public class ProdutoService {

    private final ProdutoRepository repository;

    public ProdutoService(ProdutoRepository repository) {   // injeção manual
        this.repository = repository;
    }
}
```

A "montagem" das peças acontece em um único lugar, o `main`:

```java
ProdutoRepository repository = new ProdutoRepository();
ProdutoService service = new ProdutoService(repository);
ProdutoHandler handler = new ProdutoHandler(service);
```

---

# 🗂️ Estrutura do Projeto

```
api-produtos/
│
├── src/
│   ├── main/
│   │   └── java/
│   │       └── br/edu/api/
│   │           ├── Main.java
│   │           ├── config/
│   │           │   └── Database.java
│   │           ├── model/
│   │           │   └── Produto.java
│   │           ├── repository/
│   │           │   └── ProdutoRepository.java
│   │           ├── service/
│   │           │   └── ProdutoService.java
│   │           └── http/
│   │               └── ProdutoHandler.java
│   └── test/
│       └── java/
│           └── br/edu/api/
│               └── ProdutoServiceTest.java
│
├── .gitignore
└── pom.xml
```

---

# 📦 Maven — Dependências Mínimas

Apenas **duas bibliotecas**: o driver JDBC e o Jackson (JSON). O servidor HTTP já vem no JDK.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>br.edu</groupId>
    <artifactId>api-produtos</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <properties>
        <maven.compiler.release>21</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <!-- Driver JDBC do PostgreSQL -->
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <version>42.7.3</version>
        </dependency>

        <!-- JSON (biblioteca, não framework) -->
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
            <version>2.17.2</version>
        </dependency>

        <!-- Testes -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.10.3</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

> As versões acima são exemplos; confira as mais recentes em [Maven Central](https://central.sonatype.com/).

---

# 🗄️ Banco de Dados com JDBC

O **JDBC** (*Java Database Connectivity*) é a API padrão do Java para acesso a bancos relacionais.

## Script da tabela

```sql
CREATE TABLE produtos (
    id    BIGSERIAL      PRIMARY KEY,
    nome  VARCHAR(100)   NOT NULL,
    preco NUMERIC(10, 2) NOT NULL CHECK (preco >= 0)
);
```

## Conexão

```java
package br.edu.api.config;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public final class Database {

    private static final String URL  = env("DB_URL",  "jdbc:postgresql://localhost:5432/loja");
    private static final String USER = env("DB_USER", "postgres");
    private static final String PASS = env("DB_PASS", "");

    private Database() { }

    public static Connection conectar() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASS);
    }

    private static String env(String chave, String padrao) {
        String valor = System.getenv(chave);
        return valor != null ? valor : padrao;
    }
}
```

> ⚠️ Abrir uma conexão por operação serve para estudo. Em produção, use um **pool de conexões** (por exemplo, **HikariCP**, que também é uma biblioteca, não um framework).

## Repositório — CRUD com `PreparedStatement`

```java
package br.edu.api.repository;

import br.edu.api.config.Database;
import br.edu.api.model.Produto;

import java.sql.*;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

public class ProdutoRepository {

    public List<Produto> listar() throws SQLException {
        String sql = "SELECT id, nome, preco FROM produtos ORDER BY id";

        try (Connection c = Database.conectar();
             PreparedStatement ps = c.prepareStatement(sql);
             ResultSet rs = ps.executeQuery()) {

            List<Produto> lista = new ArrayList<>();
            while (rs.next()) {
                lista.add(mapear(rs));
            }
            return lista;
        }
    }

    public Optional<Produto> buscarPorId(long id) throws SQLException {
        String sql = "SELECT id, nome, preco FROM produtos WHERE id = ?";

        try (Connection c = Database.conectar();
             PreparedStatement ps = c.prepareStatement(sql)) {

            ps.setLong(1, id);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next() ? Optional.of(mapear(rs)) : Optional.empty();
            }
        }
    }

    public Produto criar(Produto p) throws SQLException {
        String sql = "INSERT INTO produtos (nome, preco) VALUES (?, ?)";

        try (Connection c = Database.conectar();
             PreparedStatement ps = c.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {

            ps.setString(1, p.nome());
            ps.setBigDecimal(2, p.preco());
            ps.executeUpdate();

            try (ResultSet keys = ps.getGeneratedKeys()) {
                keys.next();
                return new Produto(keys.getLong(1), p.nome(), p.preco());
            }
        }
    }

    public boolean atualizar(long id, Produto p) throws SQLException {
        String sql = "UPDATE produtos SET nome = ?, preco = ? WHERE id = ?";

        try (Connection c = Database.conectar();
             PreparedStatement ps = c.prepareStatement(sql)) {

            ps.setString(1, p.nome());
            ps.setBigDecimal(2, p.preco());
            ps.setLong(3, id);
            return ps.executeUpdate() > 0;
        }
    }

    public boolean excluir(long id) throws SQLException {
        String sql = "DELETE FROM produtos WHERE id = ?";

        try (Connection c = Database.conectar();
             PreparedStatement ps = c.prepareStatement(sql)) {

            ps.setLong(1, id);
            return ps.executeUpdate() > 0;
        }
    }

    private Produto mapear(ResultSet rs) throws SQLException {
        return new Produto(
                rs.getLong("id"),
                rs.getString("nome"),
                rs.getBigDecimal("preco"));
    }
}
```

> 🔐 **Nunca concatene dados do usuário no SQL.** O uso de `PreparedStatement` com parâmetros `?` evita **SQL Injection**.

## Transações

```java
try (Connection c = Database.conectar()) {
    c.setAutoCommit(false);
    try {
        try (PreparedStatement debito = c.prepareStatement(
                "UPDATE contas SET saldo = saldo - ? WHERE id = ?")) {
            debito.setBigDecimal(1, valor);
            debito.setLong(2, origem);
            debito.executeUpdate();
        }
        try (PreparedStatement credito = c.prepareStatement(
                "UPDATE contas SET saldo = saldo + ? WHERE id = ?")) {
            credito.setBigDecimal(1, valor);
            credito.setLong(2, destino);
            credito.executeUpdate();
        }
        c.commit();
    } catch (SQLException e) {
        c.rollback();
        throw e;
    }
}
```

---

# 🧠 Camada de Serviço

O *service* concentra as regras de negócio e a validação, sem conhecer HTTP nem SQL:

```java
package br.edu.api.service;

import br.edu.api.model.Produto;
import br.edu.api.repository.ProdutoRepository;

import java.math.BigDecimal;
import java.sql.SQLException;
import java.util.List;
import java.util.Optional;

public class ProdutoService {

    private final ProdutoRepository repository;

    public ProdutoService(ProdutoRepository repository) {
        this.repository = repository;
    }

    public List<Produto> listar() throws SQLException {
        return repository.listar();
    }

    public Optional<Produto> buscar(long id) throws SQLException {
        return repository.buscarPorId(id);
    }

    public Produto criar(Produto p) throws SQLException {
        validar(p);
        return repository.criar(p);
    }

    public boolean atualizar(long id, Produto p) throws SQLException {
        validar(p);
        return repository.atualizar(id, p);
    }

    public boolean excluir(long id) throws SQLException {
        return repository.excluir(id);
    }

    private void validar(Produto p) {
        if (p == null || p.nome() == null || p.nome().isBlank()) {
            throw new IllegalArgumentException("O nome é obrigatório");
        }
        if (p.nome().length() > 100) {
            throw new IllegalArgumentException("O nome deve ter no máximo 100 caracteres");
        }
        if (p.preco() == null || p.preco().compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("O preço deve ser maior ou igual a zero");
        }
    }
}
```

---

# 🌐 API REST com `HttpServer` do JDK

## Handler (equivalente ao Controller)

```java
package br.edu.api.http;

import br.edu.api.model.Produto;
import br.edu.api.service.ProdutoService;
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.sun.net.httpserver.HttpExchange;
import com.sun.net.httpserver.HttpHandler;

import java.io.IOException;
import java.io.OutputStream;
import java.util.Map;
import java.util.Optional;

public class ProdutoHandler implements HttpHandler {

    private final ProdutoService service;
    private final ObjectMapper json = new ObjectMapper();

    public ProdutoHandler(ProdutoService service) {
        this.service = service;
    }

    @Override
    public void handle(HttpExchange ex) throws IOException {
        try {
            String metodo = ex.getRequestMethod();
            String[] partes = ex.getRequestURI().getPath().split("/");   // ["", "produtos", "5"]
            Long id = partes.length > 2 ? Long.parseLong(partes[2]) : null;

            switch (metodo) {
                case "GET" -> {
                    if (id == null) {
                        enviar(ex, 200, service.listar());
                    } else {
                        Optional<Produto> produto = service.buscar(id);
                        if (produto.isPresent()) {
                            enviar(ex, 200, produto.get());
                        } else {
                            enviar(ex, 404, Map.of("erro", "Produto não encontrado"));
                        }
                    }
                }
                case "POST" -> {
                    Produto novo = json.readValue(ex.getRequestBody(), Produto.class);
                    enviar(ex, 201, service.criar(novo));
                }
                case "PUT" -> {
                    if (id == null) {
                        enviar(ex, 400, Map.of("erro", "Informe o id"));
                        return;
                    }
                    Produto dados = json.readValue(ex.getRequestBody(), Produto.class);
                    if (service.atualizar(id, dados)) {
                        enviar(ex, 200, new Produto(id, dados.nome(), dados.preco()));
                    } else {
                        enviar(ex, 404, Map.of("erro", "Produto não encontrado"));
                    }
                }
                case "DELETE" -> {
                    if (id == null) {
                        enviar(ex, 400, Map.of("erro", "Informe o id"));
                        return;
                    }
                    if (service.excluir(id)) {
                        ex.sendResponseHeaders(204, -1);
                    } else {
                        enviar(ex, 404, Map.of("erro", "Produto não encontrado"));
                    }
                }
                default -> enviar(ex, 405, Map.of("erro", "Método não permitido"));
            }

        } catch (NumberFormatException e) {
            enviar(ex, 400, Map.of("erro", "Id inválido"));
        } catch (JsonProcessingException e) {
            enviar(ex, 400, Map.of("erro", "JSON inválido"));
        } catch (IllegalArgumentException e) {
            enviar(ex, 422, Map.of("erro", e.getMessage()));
        } catch (Exception e) {
            e.printStackTrace();
            enviar(ex, 500, Map.of("erro", "Erro interno do servidor"));
        } finally {
            ex.close();
        }
    }

    private void enviar(HttpExchange ex, int status, Object corpo) throws IOException {
        byte[] bytes = json.writeValueAsBytes(corpo);
        ex.getResponseHeaders().set("Content-Type", "application/json; charset=utf-8");
        ex.sendResponseHeaders(status, bytes.length);
        try (OutputStream os = ex.getResponseBody()) {
            os.write(bytes);
        }
    }
}
```

## Ponto de entrada

```java
package br.edu.api;

import br.edu.api.http.ProdutoHandler;
import br.edu.api.repository.ProdutoRepository;
import br.edu.api.service.ProdutoService;
import com.sun.net.httpserver.HttpServer;

import java.io.IOException;
import java.net.InetSocketAddress;
import java.util.concurrent.Executors;

public class Main {

    public static void main(String[] args) throws IOException {
        // Montagem manual das dependências
        var repository = new ProdutoRepository();
        var service    = new ProdutoService(repository);
        var handler    = new ProdutoHandler(service);

        HttpServer servidor = HttpServer.create(new InetSocketAddress(8080), 0);
        servidor.createContext("/produtos", handler);

        // Uma virtual thread por requisição (Java 21+)
        servidor.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
        servidor.start();

        System.out.println("Servidor em http://localhost:8080");
    }
}
```

## Executando e testando

```bash
mvn compile exec:java -Dexec.mainClass=br.edu.api.Main

# Listar
curl http://localhost:8080/produtos

# Criar
curl -X POST http://localhost:8080/produtos \
  -H "Content-Type: application/json" \
  -d '{"nome": "Teclado", "preco": 150.00}'

# Atualizar
curl -X PUT http://localhost:8080/produtos/1 \
  -H "Content-Type: application/json" \
  -d '{"nome": "Teclado Mecânico", "preco": 320.00}'

# Excluir
curl -X DELETE http://localhost:8080/produtos/1
```

> Para rodar a aplicação com `mvn exec:java` é preciso o plugin `exec-maven-plugin` (o Maven o baixa automaticamente ao usar o comando completo `org.codehaus.mojo:exec-maven-plugin:3.3.0:java`), ou você pode executar pela sua IDE. Para gerar um `.jar` executável com as dependências, utilize o **maven-shade-plugin** ou **maven-assembly-plugin**.

## Códigos HTTP utilizados

| Código | Significado | Uso |
| ------ | ----------- | --- |
| `200` | OK | Consulta e atualização |
| `201` | Created | Recurso criado |
| `204` | No Content | Exclusão |
| `400` | Bad Request | JSON ou id inválido |
| `404` | Not Found | Recurso inexistente |
| `405` | Method Not Allowed | Método não suportado |
| `422` | Unprocessable Entity | Falha de validação |
| `500` | Internal Server Error | Falha inesperada |

---

# 🔐 Segurança

## Armazenamento de senhas (PBKDF2 — somente com o JDK)

O JDK não traz BCrypt, mas oferece **PBKDF2**, aceito para armazenamento seguro de senhas:

```java
import javax.crypto.SecretKeyFactory;
import javax.crypto.spec.PBEKeySpec;
import java.security.GeneralSecurityException;
import java.security.MessageDigest;
import java.security.SecureRandom;
import java.util.Base64;

public final class Senhas {

    private static final int ITERACOES = 210_000;
    private static final int TAMANHO_CHAVE = 256;

    private Senhas() { }

    public static String gerarHash(char[] senha) throws GeneralSecurityException {
        byte[] salt = new byte[16];
        new SecureRandom().nextBytes(salt);
        byte[] hash = pbkdf2(senha, salt);
        return Base64.getEncoder().encodeToString(salt) + ":" +
               Base64.getEncoder().encodeToString(hash);
    }

    public static boolean verificar(char[] senha, String armazenado) throws GeneralSecurityException {
        String[] partes = armazenado.split(":");
        byte[] salt = Base64.getDecoder().decode(partes[0]);
        byte[] esperado = Base64.getDecoder().decode(partes[1]);
        return MessageDigest.isEqual(esperado, pbkdf2(senha, salt));   // comparação em tempo constante
    }

    private static byte[] pbkdf2(char[] senha, byte[] salt) throws GeneralSecurityException {
        PBEKeySpec spec = new PBEKeySpec(senha, salt, ITERACOES, TAMANHO_CHAVE);
        return SecretKeyFactory.getInstance("PBKDF2WithHmacSHA256")
                               .generateSecret(spec).getEncoded();
    }
}
```

## Checklist de segurança

| Ameaça | Proteção em Java puro |
| ------ | --------------------- |
| **SQL Injection** | `PreparedStatement` com parâmetros |
| **Senhas expostas** | PBKDF2 com *salt* aleatório (ou Argon2/BCrypt via biblioteca) |
| **Dados inválidos** | Validação na camada de serviço |
| **Vazamento de detalhes** | Não devolver *stack trace* ao cliente; registrar em log |
| **Credenciais no código** | Variáveis de ambiente (`System.getenv`) |
| **Tráfego em texto aberto** | HTTPS via proxy reverso (Nginx) ou `HttpsServer` |
| **CORS** | Cabeçalho `Access-Control-Allow-Origin` configurado explicitamente |
| **Autenticação** | Tokens (JWT) com biblioteca de criptografia confiável; evitar implementar do zero |

> ⚠️ **Segurança é o ponto em que o framework mais faz falta.** Autenticação, controle de acesso, CSRF e proteção contra ataques comuns exigem muito cuidado quando implementados manualmente. Em projetos reais, prefira bibliotecas consolidadas.

## `.gitignore` recomendado

```
target/
.idea/
.vscode/
*.iml
.env
*.log
```

---

# 🧵 Concorrência

O `HttpServer` atende requisições em **várias threads**. Por isso:

- Evite **estado mutável compartilhado** (atributos não `final` em handlers e services);
- Não compartilhe uma `Connection` entre requisições (ela não é *thread-safe* para uso concorrente);
- Prefira objetos **imutáveis** (`record`);
- Use `ConcurrentHashMap`, `AtomicLong` e `synchronized` somente quando necessário;
- Com **virtual threads** (Java 21+), o modelo "uma thread por requisição" tem custo muito menor, o que simplifica o código bloqueante (JDBC).

---

# 🧪 Testes

```java
package br.edu.api;

import br.edu.api.model.Produto;
import br.edu.api.repository.ProdutoRepository;
import br.edu.api.service.ProdutoService;
import org.junit.jupiter.api.Test;

import java.math.BigDecimal;

import static org.junit.jupiter.api.Assertions.assertThrows;

class ProdutoServiceTest {

    private final ProdutoService service = new ProdutoService(new ProdutoRepository());

    @Test
    void naoDeveCriarProdutoSemNome() {
        Produto invalido = new Produto(null, " ", new BigDecimal("10.00"));

        assertThrows(IllegalArgumentException.class, () -> service.criar(invalido));
    }

    @Test
    void naoDeveCriarProdutoComPrecoNegativo() {
        Produto invalido = new Produto(null, "Mouse", new BigDecimal("-1"));

        assertThrows(IllegalArgumentException.class, () -> service.criar(invalido));
    }
}
```

```bash
mvn test
```

> Como a validação ocorre **antes** de acessar o banco, estes testes não precisam de conexão. Para testar o repositório de forma isolada, use um banco em memória (**H2**) ou **Testcontainers**.

---

# 🌍 E os Servlets?

Antes de existirem frameworks, o Java web era feito com **Servlets** (especificação *Jakarta Servlet*), executados em um **contêiner** como o Tomcat ou o Jetty.

```java
@WebServlet("/ola")
public class OlaServlet extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        resp.setContentType("text/plain; charset=utf-8");
        resp.getWriter().write("Olá, Servlet!");
    }
}
```

| Abordagem | Servidor | Empacotamento | Característica |
| --------- | -------- | ------------- | -------------- |
| **`HttpServer` (JDK)** | Embutido no JDK | `.jar` | Mais simples; ótimo para estudo e serviços pequenos |
| **Servlets + Tomcat/Jetty** | Contêiner externo ou embutido | `.war` ou `.jar` | Base de praticamente todo o ecossistema web Java |
| **Spring Boot** | Tomcat embutido automático | `.jar` | Produtividade e ecossistema completo |

> Spring MVC, JSF e outros frameworks web Java são construídos **sobre a API de Servlets**. Estudá-la ajuda a entender o que acontece nos módulos `spring/` deste repositório.

---

# ⚖️ Java Puro × Spring Boot × PHP

| Aspecto | Java puro | Spring Boot | PHP |
| ------- | --------- | ----------- | --- |
| **Modelo de execução** | Aplicação sempre ativa (JVM) | Aplicação sempre ativa (JVM) | Um ciclo por requisição |
| **Tipagem** | Estática e forte | Estática e forte | Dinâmica (tipos opcionais) |
| **Servidor HTTP** | `HttpServer` / Jetty / Tomcat | Tomcat embutido | Apache / Nginx + PHP-FPM |
| **Rotas** | Manuais | Anotações | Manuais ou framework |
| **Persistência** | JDBC | Spring Data JPA | PDO / Eloquent |
| **Injeção de dependências** | Manual | Automática | Manual ou framework |
| **Segurança** | Implementação própria | Spring Security | Nativa + framework |
| **Quantidade de código** | Maior | Menor | Média |
| **Controle e transparência** | Total | Parcial (muita "mágica") | Total |
| **Produtividade** | Menor | Maior | Alta |
| **Indicado para** | Estudo, serviços pequenos | Sistemas corporativos | Web em geral |

---

# ✅ Boas Práticas

- Separe **handler → service → repository** (responsabilidade única);
- Use **`record`** para modelos e DTOs imutáveis;
- Sempre utilize **`try-with-resources`** para fechar conexões, *statements* e *result sets*;
- Use **`PreparedStatement`** em 100% das consultas;
- Use **`BigDecimal`** para valores monetários, nunca `double`;
- Mantenha configurações e segredos em **variáveis de ambiente**;
- Não exponha mensagens internas de exceção ao cliente;
- Registre eventos com **`System.Logger`** ou uma biblioteca de log (SLF4J + Logback);
- Retorne **códigos HTTP** coerentes e JSON padronizado de erro;
- Escreva **testes** (JUnit 5) para as regras de negócio;
- Use um **pool de conexões** (HikariCP) fora do ambiente de estudo.

---

# 🎯 Quando Usar Java Sem Framework

✅ **Indicado para:**

- Estudo e disciplinas de Programação Web / Back-End;
- Microsserviços pequenos e ferramentas internas;
- Serviços com poucas rotas e poucas dependências;
- Situações com exigência de baixo consumo de memória e inicialização rápida;
- Entender profundamente HTTP, JDBC e arquitetura em camadas.

⚠️ **Prefira um framework quando:**

- O sistema tiver muitas rotas, regras de segurança e integrações;
- Houver equipe grande e necessidade de padronização;
- Forem necessários autenticação robusta, migrações, mensageria e observabilidade prontas;
- O prazo exigir alta produtividade.

---

# 🗺️ Roteiro de Estudos

```
Java
 │
 ├── Sintaxe e Programação Orientada a Objetos
 │
 ├── Collections, Streams, Records e Optional
 │
 ├── Tratamento de exceções e I/O
 │
 ├── JDBC e SQL
 │
 ├── HTTP e APIs REST (HttpServer / Servlets)
 │
 ├── JSON (Jackson / Gson)
 │
 ├── Concorrência e Virtual Threads
 │
 ├── Testes (JUnit 5)
 │
 └── Frameworks ➜ Spring Boot, Spring MVC, Spring Data JPA ✅
```

---

# 📖 Referências

- [Documentação oficial do Java (Oracle)](https://docs.oracle.com/en/java/javase/)
- [OpenJDK](https://openjdk.org/)
- [Pacote `com.sun.net.httpserver`](https://docs.oracle.com/en/java/javase/21/docs/api/jdk.httpserver/com/sun/net/httpserver/package-summary.html)
- [Tutorial JDBC (Oracle)](https://docs.oracle.com/javase/tutorial/jdbc/)
- [Apache Maven](https://maven.apache.org/)
- [Jackson](https://github.com/FasterXML/jackson)
- [HikariCP](https://github.com/brettwooldridge/HikariCP)
- [JUnit 5](https://junit.org/junit5/)
- [OWASP — Top 10](https://owasp.org/www-project-top-ten/)

---

## ☕ Java • 🏗️ Back-End • 🗄️ JDBC • 🌐 APIs REST • 🧱 Sem Framework
