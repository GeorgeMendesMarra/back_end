# 05 — Persistência com Hibernate ORM + Panache

## 1. Conceito

**ORM (Object-Relational Mapping)** mapeia classes Java para tabelas do banco. O Quarkus usa o **Hibernate ORM** (implementação da **JPA**), o mesmo visto na pasta `hibernate/` deste repositório.

O **Panache** é uma camada do Quarkus que reduz o código repetitivo do Hibernate: métodos como `listAll()`, `findById()`, `persist()` e `delete()` já vêm prontos.

Ele oferece dois estilos:

| Estilo | Como funciona | Parecido com |
|--------|---------------|--------------|
| **Active Record** | A entidade estende `PanacheEntity` e tem os métodos (`Produto.listAll()`) | Ruby on Rails |
| **Repository** | Uma classe separada implementa `PanacheRepository<Produto>` | Spring Data |

## 2. Componentes principais

| Item | Função |
|------|--------|
| `quarkus-hibernate-orm-panache` | Extensão do Panache |
| `quarkus-jdbc-h2` / `-postgresql` / `-mysql` | Driver do banco |
| `@Entity` | Marca a classe como tabela |
| `PanacheEntity` | Já fornece o campo `id` (`Long`, gerado) |
| `PanacheRepository<T>` | Interface para o estilo Repository |
| `@Transactional` | Obrigatório em operações que **alteram** dados |

### Dependências

```bash
./mvnw quarkus:add-extension -Dextensions="hibernate-orm-panache,jdbc-h2"
```

### `application.properties` (H2 em memória)

```properties
quarkus.datasource.db-kind=h2
quarkus.datasource.jdbc.url=jdbc:h2:mem:loja;DB_CLOSE_DELAY=-1
quarkus.hibernate-orm.schema-management.strategy=drop-and-create
quarkus.hibernate-orm.log.sql=true
```

> Em versões mais antigas do Quarkus 3.x, a propriedade de schema se chamava `quarkus.hibernate-orm.database.generation=drop-and-create`. Se o seu projeto avisar que a propriedade é desconhecida, use essa.

## 3. Exemplo de código — Estilo Repository

### Entidade

```java
package br.edu.exemplo.produto;

import io.quarkus.hibernate.orm.panache.PanacheEntity;
import jakarta.persistence.Column;
import jakarta.persistence.Entity;

import java.math.BigDecimal;

@Entity
public class Produto extends PanacheEntity {   // já possui "public Long id"

    @Column(nullable = false, length = 100)
    public String nome;

    public BigDecimal preco;

    public Integer estoque;
}
```

> 💡 No Panache é comum usar **campos públicos**. O Quarkus gera getters/setters automaticamente no build. Se preferir, campos privados com getters/setters também funcionam.

### Repositório

```java
package br.edu.exemplo.produto;

import io.quarkus.hibernate.orm.panache.PanacheRepository;
import jakarta.enterprise.context.ApplicationScoped;

import java.util.List;

@ApplicationScoped
public class ProdutoRepository implements PanacheRepository<Produto> {

    // Consulta personalizada: o Panache entende "nome like ?1"
    public List<Produto> buscarPorNome(String trecho) {
        return list("lower(nome) like ?1", "%" + trecho.toLowerCase() + "%");
    }

    public List<Produto> semEstoque() {
        return list("estoque", 0);
    }
}
```

### Recurso REST

```java
package br.edu.exemplo.produto;

import jakarta.inject.Inject;
import jakarta.transaction.Transactional;
import jakarta.ws.rs.*;
import jakarta.ws.rs.core.Response;

import java.net.URI;
import java.util.List;

@Path("/produtos")
public class ProdutoResource {

    @Inject
    ProdutoRepository repository;

    @GET
    public List<Produto> listar(@QueryParam("nome") String nome) {
        return nome == null ? repository.listAll() : repository.buscarPorNome(nome);
    }

    @GET
    @Path("/{id}")
    public Produto buscar(@PathParam("id") Long id) {
        return repository.findByIdOptional(id)
                .orElseThrow(NotFoundException::new);   // 404 automático
    }

    @POST
    @Transactional
    public Response criar(Produto produto) {
        repository.persist(produto);
        return Response.created(URI.create("/produtos/" + produto.id))
                       .entity(produto).build();
    }

    @PUT
    @Path("/{id}")
    @Transactional
    public Produto atualizar(@PathParam("id") Long id, Produto dados) {
        Produto produto = repository.findByIdOptional(id)
                .orElseThrow(NotFoundException::new);
        produto.nome = dados.nome;      // entidade gerenciada:
        produto.preco = dados.preco;    // alterações são salvas
        produto.estoque = dados.estoque;// ao fim da transação
        return produto;
    }

    @DELETE
    @Path("/{id}")
    @Transactional
    public void remover(@PathParam("id") Long id) {
        if (!repository.deleteById(id)) {
            throw new NotFoundException();
        }
    }
}
```

### Dados iniciais — `src/main/resources/import.sql`

```sql
INSERT INTO Produto(id, nome, preco, estoque) VALUES (nextval('Produto_SEQ'), 'Caneta', 2.50, 100);
INSERT INTO Produto(id, nome, preco, estoque) VALUES (nextval('Produto_SEQ'), 'Caderno', 18.90, 0);
```

## 4. Estilo Active Record (comparação)

```java
@Entity
public class Produto extends PanacheEntity {
    public String nome;

    public static List<Produto> buscarPorNome(String trecho) {
        return list("lower(nome) like ?1", "%" + trecho.toLowerCase() + "%");
    }
}

// uso:
Produto.listAll();
Produto.findById(1L);
produto.persist();
```

## 5. Principais métodos do Panache

| Método | O que faz |
|--------|-----------|
| `listAll()` | Todos os registros |
| `findById(id)` / `findByIdOptional(id)` | Busca por chave |
| `list("campo", valor)` | Lista filtrando |
| `find("query", params).firstResult()` | Primeiro resultado |
| `count()` / `count("campo", valor)` | Contagem |
| `persist(entidade)` | Insere |
| `deleteById(id)` | Remove, retorna `boolean` |
| `find(...).page(Page.of(0, 10))` | Paginação |

## 6. Quando usar

- **Active Record**: projetos pequenos, protótipos, sala de aula
- **Repository**: projetos maiores, quando se quer separar regras de acesso a dados e facilitar *mocks*
- **Hibernate puro (`EntityManager`)**: consultas muito complexas ou equipes já habituadas à JPA

## 7. Para praticar

1. Adicione o campo `categoria` em `Produto` e um endpoint `GET /produtos?categoria=...`.
2. Crie `GET /produtos/sem-estoque` usando `semEstoque()`.
3. Implemente paginação: `GET /produtos?pagina=0&tamanho=5`.
4. Troque o H2 por PostgreSQL (veja *Dev Services* no módulo 06).
