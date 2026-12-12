# 03 — Controllers REST

## 1. Conceito

**REST** é um estilo de arquitetura em que a aplicação expõe **recursos** (ex.: `/produtos`) e o cliente usa **verbos HTTP** para manipulá-los:

| Verbo | Ação | Exemplo |
|-------|------|---------|
| `GET` | Ler | `GET /produtos/1` |
| `POST` | Criar | `POST /produtos` |
| `PUT` | Atualizar | `PUT /produtos/1` |
| `DELETE` | Remover | `DELETE /produtos/1` |

No Micronaut, endpoints ficam em classes anotadas com `@Controller`. As rotas são calculadas **na compilação**: se houver erro de rota ou parâmetro, você descobre ao compilar.

## 2. Componentes principais

| Anotação / Classe | Função |
|-------------------|--------|
| `@Controller("/caminho")` | Define a classe como controller e a URL base |
| `@Get`, `@Post`, `@Put`, `@Delete` | Verbo HTTP atendido |
| `@PathVariable` | Lê um valor da URL (`/produtos/{id}`) |
| `@QueryValue` | Lê parâmetro de consulta (`?nome=caneta`) |
| `@Body` | Lê o corpo da requisição (JSON) |
| `@Status` | Define o status HTTP de sucesso |
| `HttpResponse<T>` | Controle total de status, cabeçalhos e corpo |
| `@Serdeable` | Permite converter a classe para/de JSON |

### Sobre `@Serdeable`

O Micronaut Serialization **não usa reflexão**. Por isso, toda classe que entra ou sai como JSON precisa da anotação `@Serdeable`. Se esquecer, você recebe um erro do tipo *"No serializable introspection present for type"*.

## 3. Exemplo de código

### Modelo (Java *record*)

```java
package br.edu.exemplo;

import io.micronaut.serde.annotation.Serdeable;

@Serdeable
public record Tarefa(Long id, String titulo, boolean concluida) {}
```

### Controller (dados em memória)

```java
package br.edu.exemplo;

import io.micronaut.core.annotation.Nullable;
import io.micronaut.http.HttpResponse;
import io.micronaut.http.annotation.*;

import java.net.URI;
import java.util.*;
import java.util.concurrent.atomic.AtomicLong;

@Controller("/tarefas")
public class TarefaController {

    private final Map<Long, Tarefa> banco = new LinkedHashMap<>();
    private final AtomicLong sequencia = new AtomicLong();

    // GET /tarefas  ou  GET /tarefas?concluida=true
    @Get
    public Collection<Tarefa> listar(@QueryValue @Nullable Boolean concluida) {
        if (concluida == null) {
            return banco.values();
        }
        return banco.values().stream()
                .filter(t -> t.concluida() == concluida)
                .toList();
    }

    // GET /tarefas/1
    @Get("/{id}")
    public HttpResponse<Tarefa> buscar(@PathVariable Long id) {
        Tarefa tarefa = banco.get(id);
        return tarefa == null
                ? HttpResponse.notFound()        // 404
                : HttpResponse.ok(tarefa);       // 200
    }

    // POST /tarefas   corpo: {"titulo":"Estudar Micronaut","concluida":false}
    @Post
    public HttpResponse<Tarefa> criar(@Body Tarefa nova) {
        long id = sequencia.incrementAndGet();
        Tarefa salva = new Tarefa(id, nova.titulo(), nova.concluida());
        banco.put(id, salva);
        return HttpResponse.created(salva, URI.create("/tarefas/" + id)); // 201
    }

    // PUT /tarefas/1
    @Put("/{id}")
    public HttpResponse<Tarefa> atualizar(@PathVariable Long id, @Body Tarefa dados) {
        if (!banco.containsKey(id)) {
            return HttpResponse.notFound();
        }
        Tarefa atualizada = new Tarefa(id, dados.titulo(), dados.concluida());
        banco.put(id, atualizada);
        return HttpResponse.ok(atualizada);
    }

    // DELETE /tarefas/1
    @Delete("/{id}")
    public HttpResponse<Void> remover(@PathVariable Long id) {
        return banco.remove(id) != null
                ? HttpResponse.noContent()       // 204
                : HttpResponse.notFound();
    }
}
```

> 💡 Um controller é um **singleton**: existe uma única instância para todas as requisições. O `Map` em memória serve só para estudo. Ele perde os dados ao reiniciar e não é seguro para acessos simultâneos em produção. No módulo 05 trocamos por banco de dados.

> 💡 Se o método retornar `null`, o Micronaut responde **404** automaticamente.

### Testando com `curl`

```bash
curl -X POST localhost:8080/tarefas \
     -H "Content-Type: application/json" \
     -d '{"titulo":"Estudar Micronaut","concluida":false}'

curl localhost:8080/tarefas
curl localhost:8080/tarefas/1
curl -X PUT localhost:8080/tarefas/1 -H "Content-Type: application/json" \
     -d '{"titulo":"Estudar Micronaut","concluida":true}'
curl -X DELETE localhost:8080/tarefas/1
```

## 4. Documentação automática (OpenAPI + Swagger UI)

Gere um projeto no Launch com as *features* **openapi** e **swagger-ui** e compare o `pom.xml` com o seu. O Micronaut gera o arquivo OpenAPI **na compilação**, a partir dos seus controllers. Com a configuração do Launch, a interface fica em http://localhost:8080/swagger-ui.

## 5. Quando usar

- Expor dados e operações para front-ends (React, Angular, mobile)
- Comunicação entre microsserviços
- Integrações com sistemas de terceiros

## 6. Para praticar

1. Adicione `GET /tarefas/contagem` que retorna quantas tarefas existem.
2. Faça o `POST` retornar `400 Bad Request` (`HttpResponse.badRequest()`) se o título vier vazio.
3. Remova o `@Serdeable` de `Tarefa`, compile e leia a mensagem de erro.
