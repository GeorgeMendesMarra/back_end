# 08 — Testes

## 1. Conceito

Testes automatizados garantem que a aplicação continua funcionando depois de cada alteração. O **Micronaut Test** integra JUnit (também suporta Spock e Kotest) e sobe a aplicação real, com servidor HTTP, para os testes.

Como o Micronaut inicia muito rápido, testes de integração completos rodam em poucos segundos.

## 2. Componentes principais

| Item | Função |
|------|--------|
| `micronaut-test-junit5` | Integração com JUnit (já vem no projeto gerado) |
| `@MicronautTest` | Sobe o contexto da aplicação no ambiente `test` |
| `@Client("/") HttpClient` | Cliente HTTP apontando para o servidor de teste |
| `client.toBlocking()` | Versão síncrona do cliente, mais simples para testes |
| `HttpClientResponseException` | Lançada quando a resposta é 4xx/5xx |
| `@MockBean` | Substitui um bean por um *mock* |

## 3. Exemplo de código

### Teste de endpoint

```java
package br.edu.exemplo.produto;

import io.micronaut.core.type.Argument;
import io.micronaut.http.HttpRequest;
import io.micronaut.http.HttpResponse;
import io.micronaut.http.HttpStatus;
import io.micronaut.http.client.HttpClient;
import io.micronaut.http.client.annotation.Client;
import io.micronaut.http.client.exceptions.HttpClientResponseException;
import io.micronaut.test.extensions.junit5.annotation.MicronautTest;
import jakarta.inject.Inject;
import org.junit.jupiter.api.Test;

import java.util.List;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.*;

@MicronautTest
class ProdutoControllerTest {

    @Inject
    @Client("/")
    HttpClient client;

    @Test
    void deveListarProdutos() {
        List<Produto> produtos = client.toBlocking()
                .retrieve(HttpRequest.GET("/produtos"), Argument.listOf(Produto.class));
        assertNotNull(produtos);
    }

    @Test
    void deveCriarProduto() {
        var corpo = Map.of("nome", "Lápis", "preco", 1.20, "estoque", 50);

        HttpResponse<Produto> resposta = client.toBlocking()
                .exchange(HttpRequest.POST("/produtos", corpo), Produto.class);

        assertEquals(HttpStatus.CREATED, resposta.getStatus());
        assertNotNull(resposta.body().id());
    }

    @Test
    void deveRejeitarProdutoSemNome() {
        var corpo = Map.of("nome", "", "preco", 1.20);

        var erro = assertThrows(HttpClientResponseException.class, () ->
                client.toBlocking().exchange(HttpRequest.POST("/produtos", corpo)));

        assertEquals(HttpStatus.BAD_REQUEST, erro.getStatus());
    }

    @Test
    void deveRetornar404ParaProdutoInexistente() {
        var erro = assertThrows(HttpClientResponseException.class, () ->
                client.toBlocking().exchange(HttpRequest.GET("/produtos/999999")));

        assertEquals(HttpStatus.NOT_FOUND, erro.getStatus());
    }
}
```

### Teste de service com *mock*

```java
package br.edu.exemplo.service;

import io.micronaut.test.annotation.MockBean;
import io.micronaut.test.extensions.junit5.annotation.MicronautTest;
import jakarta.inject.Inject;
import jakarta.inject.Named;
import org.junit.jupiter.api.Test;
import org.mockito.Mockito;

import static org.junit.jupiter.api.Assertions.assertTrue;

@MicronautTest
class CadastroServiceTest {

    @Inject
    CadastroService service;

    @Inject
    @Named("email")
    Notificador notificador; // recebe o mock abaixo

    @MockBean(NotificadorEmail.class)   // substitui a implementação real
    @Named("email")
    Notificador notificadorFalso() {
        return Mockito.mock(Notificador.class);
    }

    @Test
    void deveNotificarAoCadastrar() {
        String resultado = service.cadastrar("aluno@escola.edu.br");

        assertTrue(resultado.contains("aluno@escola.edu.br"));
        Mockito.verify(notificador).enviar("aluno@escola.edu.br", "Bem-vindo(a)!");
    }
}
```

> Para usar Mockito, adicione a *feature* `mockito` (dependência `org.mockito:mockito-core`, escopo `test`).

### Teste unitário puro (sem Micronaut)

Com injeção por construtor, dá para testar sem subir nada:

```java
@Test
void testeUnitario() {
    Notificador mock = Mockito.mock(Notificador.class);
    CadastroService service = new CadastroService(mock);
    service.cadastrar("a@b.com");
    Mockito.verify(mock).enviar("a@b.com", "Bem-vindo(a)!");
}
```

## 4. Executando

```bash
./mvnw test
./mvnw test -Dtest=ProdutoControllerTest
```

## 5. Quando usar

- **`@MicronautTest` + `HttpClient`**: testar a API "de fora", como um cliente faria
- **`@MockBean`**: isolar a classe testada de serviços externos
- **JUnit puro**: regras de negócio que não dependem do framework (mais rápido)

## 6. Para praticar

1. Escreva um teste para `PUT /produtos/{id}`.
2. Escreva um teste garantindo que preço negativo retorna 400.
3. Reescreva o `CadastroServiceTest` como teste unitário puro e compare o tempo de execução.
