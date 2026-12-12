# 03 — Endpoints REST

## 1. Conceito

**REST** é um estilo de arquitetura em que a aplicação expõe **recursos** (ex.: `/produtos`) e o cliente usa **verbos HTTP** para manipulá-los:

| Verbo | Ação | Exemplo |
|-------|------|---------|
| `GET` | Ler | `GET /produtos/1` |
| `POST` | Criar | `POST /produtos` |
| `PUT` | Atualizar | `PUT /produtos/1` |
| `DELETE` | Remover | `DELETE /produtos/1` |

No Quarkus, endpoints são criados com a extensão **Quarkus REST** (`quarkus-rest`), que implementa o padrão **Jakarta REST (JAX-RS)**. Com `quarkus-rest-jackson`, objetos Java são convertidos para JSON automaticamente.

## 2. Componentes principais

| Anotação / Classe | Função |
|-------------------|--------|
| `@Path` | Define a URL do recurso ou do método |
| `@GET`, `@POST`, `@PUT`, `@DELETE` | Verbo HTTP atendido |
| `@PathParam` | Lê um valor da URL (`/produtos/{id}`) |
| `@QueryParam` | Lê parâmetro de consulta (`?nome=caneta`) |
| `@Produces` / `@Consumes` | Formato da resposta / da requisição (padrão: JSON) |
| `Response` | Permite controlar status HTTP, cabeçalhos e corpo |

## 3. Exemplo de código

### Modelo (Java *record*)

```java
package br.edu.exemplo;

public record Tarefa(Long id, String titulo, boolean concluida) {}
```

### Recurso REST (dados em memória)

```java
package br.edu.exemplo;

import jakarta.ws.rs.*;
import jakarta.ws.rs.core.Response;

import java.net.URI;
import java.util.*;
import java.util.concurrent.atomic.AtomicLong;

@Path("/tarefas")
public class TarefaResource {

    private static final Map<Long, Tarefa> BANCO = new LinkedHashMap<>();
    private static final AtomicLong SEQUENCIA = new AtomicLong();

    // GET /tarefas  ou  GET /tarefas?concluida=true
    @GET
    public Collection<Tarefa> listar(@QueryParam("concluida") Boolean concluida) {
        if (concluida == null) {
            return BANCO.values();
        }
        return BANCO.values().stream()
                .filter(t -> t.concluida() == concluida)
                .toList();
    }

    // GET /tarefas/1
    @GET
    @Path("/{id}")
    public Response buscar(@PathParam("id") Long id) {
        Tarefa tarefa = BANCO.get(id);
        if (tarefa == null) {
            return Response.status(Response.Status.NOT_FOUND).build(); // 404
        }
        return Response.ok(tarefa).build();                            // 200
    }

    // POST /tarefas   corpo: {"titulo":"Estudar CDI","concluida":false}
    @POST
    public Response criar(Tarefa nova) {
        long id = SEQUENCIA.incrementAndGet();
        Tarefa salva = new Tarefa(id, nova.titulo(), nova.concluida());
        BANCO.put(id, salva);
        return Response.created(URI.create("/tarefas/" + id))          // 201
                       .entity(salva)
                       .build();
    }

    // PUT /tarefas/1
    @PUT
    @Path("/{id}")
    public Response atualizar(@PathParam("id") Long id, Tarefa dados) {
        if (!BANCO.containsKey(id)) {
            return Response.status(Response.Status.NOT_FOUND).build();
        }
        Tarefa atualizada = new Tarefa(id, dados.titulo(), dados.concluida());
        BANCO.put(id, atualizada);
        return Response.ok(atualizada).build();
    }

    // DELETE /tarefas/1
    @DELETE
    @Path("/{id}")
    public Response remover(@PathParam("id") Long id) {
        return BANCO.remove(id) != null
                ? Response.noContent().build()                         // 204
                : Response.status(Response.Status.NOT_FOUND).build();
    }
}
```

> ⚠️ O `Map` em memória é só para estudo: os dados somem ao reiniciar e não é seguro para vários acessos simultâneos em produção. No módulo 05 trocamos por banco de dados.

### Testando com `curl`

```bash
curl -X POST localhost:8080/tarefas \
     -H "Content-Type: application/json" \
     -d '{"titulo":"Estudar Quarkus","concluida":false}'

curl localhost:8080/tarefas
curl localhost:8080/tarefas/1
curl -X PUT localhost:8080/tarefas/1 -H "Content-Type: application/json" \
     -d '{"titulo":"Estudar Quarkus","concluida":true}'
curl -X DELETE localhost:8080/tarefas/1
```

Também é possível usar Postman, Insomnia, ou o **Swagger UI** (veja abaixo).

## 4. Documentação automática (OpenAPI + Swagger UI)

```bash
./mvnw quarkus:add-extension -Dextensions="smallrye-openapi"
```

Em Dev Mode, acesse http://localhost:8080/q/swagger-ui para ver e testar todos os endpoints no navegador.

## 5. Quando usar

- Expor dados e operações para front-ends (React, Angular, mobile)
- Comunicação entre microsserviços
- Integrações com sistemas de terceiros

## 6. Para praticar

1. Adicione `GET /tarefas/contagem` que retorna quantas tarefas existem.
2. Faça o `POST` retornar `400 Bad Request` se o título vier vazio.
3. Instale o `smallrye-openapi` e teste tudo pelo Swagger UI.
