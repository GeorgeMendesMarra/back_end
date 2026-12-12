# 05 — Persistência com Micronaut Data

## 1. Conceito

O **Micronaut Data** cria a implementação de repositórios a partir de **interfaces**. Você declara métodos como `findByNome(...)` e ele gera o SQL **na compilação**.

Se o nome do método estiver errado (ex.: `findByNomee`), o erro aparece **ao compilar**, não quando o usuário chama o endpoint.

Ele tem duas variantes principais:

| Variante | Como funciona | Quando usar |
|----------|---------------|-------------|
| **Micronaut Data JDBC** | Gera SQL direto, sem ORM | Simples, rápido, ótimo para aprender e para microsserviços |
| **Micronaut Data JPA** | Usa Hibernate (JPA), como na pasta `hibernate/` | Quando se quer recursos de ORM completos (lazy loading, cache, cascata) |

Neste material usamos **Micronaut Data JDBC**.

## 2. Componentes principais

| Item | Função |
|------|--------|
| *features* `data-jdbc`, `jdbc-hikari`, `h2` | Módulo de dados, pool de conexões e driver |
| `micronaut-data-processor` | Processador que gera as consultas (**obrigatório** no `pom.xml`) |
| `@MappedEntity` | Marca a classe/record como tabela |
| `@Id` + `@GeneratedValue` | Chave primária gerada pelo banco |
| `@JdbcRepository(dialect = ...)` | Marca a interface como repositório JDBC |
| `CrudRepository<T, ID>` | Já traz `findAll`, `findById`, `save`, `update`, `deleteById`, `count`… |
| `@Transactional` | Agrupa várias operações em uma transação |

### `application.properties` (H2 em memória)

```properties
datasources.default.url=jdbc:h2:mem:loja;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE
datasources.default.driver-class-name=org.h2.Driver
datasources.default.username=sa
datasources.default.password=
datasources.default.dialect=H2
# Cria as tabelas a partir das entidades ao iniciar (apenas para estudo)
datasources.default.schema-generate=CREATE_DROP
```

> Em projetos reais, use **Flyway** ou **Liquibase** para versionar o banco em vez de `schema-generate`.

## 3. Exemplo de código

### Entidade como *record*

```java
package br.edu.exemplo.produto;

import io.micronaut.core.annotation.Nullable;
import io.micronaut.data.annotation.GeneratedValue;
import io.micronaut.data.annotation.Id;
import io.micronaut.data.annotation.MappedEntity;
import io.micronaut.serde.annotation.Serdeable;

import java.math.BigDecimal;

@Serdeable         // pode ser convertido para JSON
@MappedEntity      // vira a tabela "produto"
public record Produto(
        @Id @GeneratedValue @Nullable Long id,   // nulo antes de salvar
        String nome,
        BigDecimal preco,
        Integer estoque
) {}
```

> 💡 *Records* são imutáveis: para "alterar" um produto, criamos um novo record com os novos valores e chamamos `update`. Também é possível usar uma classe comum com getters e setters.

### Repositório: só a interface

```java
package br.edu.exemplo.produto;

import io.micronaut.data.jdbc.annotation.JdbcRepository;
import io.micronaut.data.model.query.builder.sql.Dialect;
import io.micronaut.data.repository.CrudRepository;

import java.util.List;

@JdbcRepository(dialect = Dialect.H2)
public interface ProdutoRepository extends CrudRepository<Produto, Long> {

    // SELECT ... WHERE LOWER(nome) LIKE LOWER(?)
    List<Produto> findByNomeIlike(String padrao);

    // SELECT ... WHERE estoque = ?
    List<Produto> findByEstoque(Integer estoque);

    // SELECT ... WHERE preco < ? ORDER BY preco
    List<Produto> findByPrecoLessThanOrderByPreco(java.math.BigDecimal limite);
}
```

### Consultas derivadas do nome do método

| Método | SQL aproximado |
|--------|----------------|
| `findByNome(String)` | `WHERE nome = ?` |
| `findByNomeIlike(String)` | `WHERE LOWER(nome) LIKE LOWER(?)` |
| `findByPrecoGreaterThan(BigDecimal)` | `WHERE preco > ?` |
| `findByEstoqueBetween(int, int)` | `WHERE estoque BETWEEN ? AND ?` |
| `countByEstoque(Integer)` | `SELECT COUNT(*) ... WHERE estoque = ?` |
| `existsByNome(String)` | `SELECT EXISTS ...` |
| `deleteByEstoque(Integer)` | `DELETE ... WHERE estoque = ?` |

Para SQL próprio, use `@Query`:

```java
@Query("SELECT * FROM produto WHERE estoque < :minimo")
List<Produto> estoqueBaixo(int minimo);
```

### Controller usando o repositório

```java
package br.edu.exemplo.produto;

import io.micronaut.core.annotation.Nullable;
import io.micronaut.http.HttpResponse;
import io.micronaut.http.annotation.*;

import java.net.URI;
import java.util.List;

@Controller("/produtos")
public class ProdutoController {

    private final ProdutoRepository repository;

    public ProdutoController(ProdutoRepository repository) {
        this.repository = repository;
    }

    @Get
    public List<Produto> listar(@QueryValue @Nullable String nome) {
        return nome == null
                ? repository.findAll()
                : repository.findByNomeIlike("%" + nome + "%");
    }

    @Get("/{id}")
    public Produto buscar(@PathVariable Long id) {
        return repository.findById(id).orElse(null); // null → 404 automático
    }

    @Post
    public HttpResponse<Produto> criar(@Body Produto produto) {
        Produto salvo = repository.save(produto);
        return HttpResponse.created(salvo, URI.create("/produtos/" + salvo.id()));
    }

    @Put("/{id}")
    public Produto atualizar(@PathVariable Long id, @Body Produto dados) {
        return repository.update(new Produto(id, dados.nome(), dados.preco(), dados.estoque()));
    }

    @Delete("/{id}")
    public HttpResponse<Void> remover(@PathVariable Long id) {
        repository.deleteById(id);
        return HttpResponse.noContent();
    }
}
```

### Dados iniciais ao subir a aplicação

O Micronaut não tem um `import.sql` automático. Uma forma simples é ouvir o evento de inicialização:

```java
package br.edu.exemplo.produto;

import io.micronaut.context.event.StartupEvent;
import io.micronaut.runtime.event.annotation.EventListener;
import jakarta.inject.Singleton;

import java.math.BigDecimal;

@Singleton
public class DadosIniciais {

    private final ProdutoRepository repository;

    public DadosIniciais(ProdutoRepository repository) {
        this.repository = repository;
    }

    @EventListener
    void aoIniciar(StartupEvent evento) {
        if (repository.count() == 0) {
            repository.save(new Produto(null, "Caneta", new BigDecimal("2.50"), 100));
            repository.save(new Produto(null, "Caderno", new BigDecimal("18.90"), 0));
        }
    }
}
```

## 4. Quando usar

- **Data JDBC**: microsserviços, consultas simples, quando se quer saber exatamente qual SQL roda
- **Data JPA**: modelos com muitos relacionamentos e equipes que já dominam Hibernate
- **`@Query`**: consultas que não cabem no nome do método

## 5. Para praticar

1. Adicione o campo `categoria` em `Produto` e `findByCategoria(String)`.
2. Crie `GET /produtos/sem-estoque` usando `findByEstoque(0)`.
3. Escreva de propósito `findByNomee` no repositório e compile. Leia o erro.
4. Implemente paginação estendendo `PageableRepository` e recebendo `Pageable` no controller.
