# 07 — Validação e Tratamento de Erros

## 1. Conceito

Uma API não deve confiar nos dados que recebe. O módulo **Micronaut Validation** implementa a especificação **Jakarta Validation**: você declara regras com anotações e o Micronaut gera o código de validação **na compilação**.

Quando algo dá errado, a API deve responder com **status HTTP adequado** e uma **mensagem clara**, e não com um *stack trace*.

## 2. Componentes principais

*Feature*: `validation` (adiciona `micronaut-validation` e o processador `micronaut-validation-processor`).

| Anotação | Regra |
|----------|-------|
| `@NotNull` | Não pode ser nulo |
| `@NotBlank` | Texto não nulo e não vazio |
| `@Size(min, max)` | Tamanho de texto/coleção |
| `@Min` / `@Max` | Valor numérico mínimo/máximo |
| `@Positive` / `@PositiveOrZero` | Número positivo |
| `@Email` | Formato de e-mail |
| `@Valid` | Ativa a validação no parâmetro |

| Recurso de erro | Função |
|-----------------|--------|
| `HttpStatusException` | Exceção que já vira o status informado (404, 409…) |
| `ExceptionHandler<E, R>` | Bean que converte uma exceção em resposta HTTP |
| `@Error` | Método no controller que trata erros (local ou global) |

## 3. Exemplo de código

### DTO com regras

```java
package br.edu.exemplo.produto;

import io.micronaut.serde.annotation.Serdeable;
import jakarta.validation.constraints.*;

import java.math.BigDecimal;

@Serdeable
public record ProdutoRequest(
        @NotBlank(message = "O nome é obrigatório")
        @Size(max = 100, message = "O nome deve ter até 100 caracteres")
        String nome,

        @NotNull(message = "O preço é obrigatório")
        @Positive(message = "O preço deve ser maior que zero")
        BigDecimal preco,

        @PositiveOrZero(message = "O estoque não pode ser negativo")
        Integer estoque
) {}
```

> Usar um **DTO** separa o que a API recebe da entidade do banco.

### Validando no controller

```java
@Post
public HttpResponse<Produto> criar(@Body @Valid ProdutoRequest req) {
    Produto salvo = service.criar(req);
    return HttpResponse.created(salvo, URI.create("/produtos/" + salvo.id()));
}
```

Se os dados forem inválidos, o Micronaut responde **400 Bad Request** com a lista de violações, sem você escrever nenhum `if`.

### Exceção de negócio + `ExceptionHandler`

```java
package br.edu.exemplo.erro;

public class RegraNegocioException extends RuntimeException {
    public RegraNegocioException(String mensagem) {
        super(mensagem);
    }
}
```

```java
package br.edu.exemplo.erro;

import io.micronaut.serde.annotation.Serdeable;
import java.time.LocalDateTime;

@Serdeable
public record Erro(int status, String mensagem, LocalDateTime momento) {}
```

```java
package br.edu.exemplo.erro;

import io.micronaut.context.annotation.Requires;
import io.micronaut.http.HttpRequest;
import io.micronaut.http.HttpResponse;
import io.micronaut.http.HttpStatus;
import io.micronaut.http.annotation.Produces;
import io.micronaut.http.server.exceptions.ExceptionHandler;
import jakarta.inject.Singleton;

import java.time.LocalDateTime;

@Produces
@Singleton
@Requires(classes = {RegraNegocioException.class, ExceptionHandler.class})
public class RegraNegocioHandler
        implements ExceptionHandler<RegraNegocioException, HttpResponse<Erro>> {

    @Override
    public HttpResponse<Erro> handle(HttpRequest request, RegraNegocioException e) {
        Erro erro = new Erro(422, e.getMessage(), LocalDateTime.now());
        return HttpResponse.<Erro>status(HttpStatus.UNPROCESSABLE_ENTITY).body(erro);
    }
}
```

Uso em um service:

```java
if (produto.estoque() < quantidade) {
    throw new RegraNegocioException("Estoque insuficiente para " + produto.nome());
}
```

### Atalho: `HttpStatusException`

```java
throw new HttpStatusException(HttpStatus.NOT_FOUND, "Produto " + id + " não encontrado");
```

## 4. Status HTTP mais usados

| Código | Significado | Quando |
|--------|-------------|--------|
| 200 | OK | Leitura/atualização com sucesso |
| 201 | Created | Recurso criado |
| 204 | No Content | Sucesso sem corpo (ex.: DELETE) |
| 400 | Bad Request | Dados inválidos |
| 404 | Not Found | Recurso não existe |
| 422 | Unprocessable Entity | Regra de negócio violada |
| 500 | Internal Server Error | Erro inesperado no servidor |

## 5. Quando usar

- Valide **toda entrada** de endpoints `POST` e `PUT`
- Use exceções de negócio para regras do domínio (estoque, saldo, prazos)
- Centralize a conversão de erros com `ExceptionHandler`

## 6. Para praticar

1. Adicione `@Email` a um campo `emailFornecedor` e teste com valores inválidos.
2. Crie a regra: não é permitido remover produto com estoque maior que zero (retorne 422).
3. Crie um `ExceptionHandler` para `IllegalArgumentException` que retorne 400 com mensagem amigável.
