# 07 — Validação e Tratamento de Erros

## 1. Conceito

Uma API não deve confiar nos dados que recebe. A **Bean Validation** (Jakarta Validation, implementada pelo Hibernate Validator) permite declarar regras com anotações diretamente nos campos.

Quando algo dá errado, a API deve responder com **status HTTP adequado** e uma **mensagem clara**, e não com um *stack trace*.

## 2. Componentes principais

```bash
./mvnw quarkus:add-extension -Dextensions="hibernate-validator"
```

| Anotação | Regra |
|----------|-------|
| `@NotNull` | Não pode ser nulo |
| `@NotBlank` | Texto não nulo e não vazio |
| `@Size(min, max)` | Tamanho de texto/coleção |
| `@Min` / `@Max` | Valor numérico mínimo/máximo |
| `@Positive` / `@PositiveOrZero` | Número positivo |
| `@Email` | Formato de e-mail |
| `@Valid` | Ativa a validação no parâmetro do endpoint |

| Recurso de erro | Função |
|-----------------|--------|
| `NotFoundException`, `BadRequestException`… | Exceções do JAX-RS que já viram 404, 400… |
| `@ServerExceptionMapper` | Converte qualquer exceção em uma resposta HTTP |

## 3. Exemplo de código

### DTO com regras

```java
package br.edu.exemplo.produto;

import jakarta.validation.constraints.*;
import java.math.BigDecimal;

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

> Usar um **DTO** (objeto de transferência) separa o que a API recebe da entidade do banco.

### Validando no endpoint

```java
@POST
@Transactional
public Response criar(@Valid ProdutoRequest req) {
    Produto p = new Produto();
    p.nome = req.nome();
    p.preco = req.preco();
    p.estoque = req.estoque() == null ? 0 : req.estoque();
    repository.persist(p);
    return Response.status(Response.Status.CREATED).entity(p).build();
}
```

Se os dados forem inválidos, o Quarkus responde automaticamente **400 Bad Request** com a lista de violações.

### Exceção de negócio + mapeamento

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

import jakarta.ws.rs.core.Response;
import org.jboss.resteasy.reactive.server.ServerExceptionMapper;

import java.time.LocalDateTime;

public class TratadorDeErros {

    public record Erro(int status, String mensagem, LocalDateTime momento) {}

    @ServerExceptionMapper
    public Response regraNegocio(RegraNegocioException e) {
        return Response.status(422) // Unprocessable Entity
                .entity(new Erro(422, e.getMessage(), LocalDateTime.now()))
                .build();
    }
}
```

Uso em um service:

```java
if (produto.estoque < quantidade) {
    throw new RegraNegocioException("Estoque insuficiente para " + produto.nome);
}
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
- Centralize a conversão de erros com `@ServerExceptionMapper`

## 6. Para praticar

1. Adicione `@Email` a um campo `emailFornecedor` e teste com valores inválidos.
2. Crie a regra: não é permitido remover produto com estoque maior que zero (retorne 422).
3. Crie um mapper para `IllegalArgumentException` que retorne 400 com mensagem amigável.
