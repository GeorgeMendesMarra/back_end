# 08 — Testes

## 1. Conceito

Testes automatizados garantem que a aplicação continua funcionando depois de cada alteração. O Quarkus integra **JUnit 5** e **REST Assured** e sobe a aplicação real para os testes com `@QuarkusTest`.

Em Dev Mode, pressione `r` para rodar os testes ou ative o **Continuous Testing**: os testes rodam sozinhos a cada alteração salva.

## 2. Componentes principais

| Item | Função |
|------|--------|
| `quarkus-junit5` | Integração com JUnit 5 (já vem no projeto gerado) |
| `rest-assured` | Faz requisições HTTP e verifica respostas |
| `@QuarkusTest` | Sobe a aplicação no perfil `test` |
| `@TestHTTPEndpoint` | Define a URL base a partir de um Resource |
| `quarkus-junit5-mockito` + `@InjectMock` | Substitui um bean por um *mock* |
| `@TestTransaction` | Desfaz as alterações no banco ao fim de cada teste |

## 3. Exemplo de código

### Teste de endpoint (caixa-preta)

```java
package br.edu.exemplo.produto;

import io.quarkus.test.junit.QuarkusTest;
import org.junit.jupiter.api.Test;

import static io.restassured.RestAssured.given;
import static org.hamcrest.Matchers.*;

@QuarkusTest
class ProdutoResourceTest {

    @Test
    void deveListarProdutos() {
        given()
          .when().get("/produtos")
          .then()
             .statusCode(200)
             .body("size()", greaterThanOrEqualTo(0));
    }

    @Test
    void deveCriarProduto() {
        given()
          .contentType("application/json")
          .body("""
                {"nome":"Lápis","preco":1.20,"estoque":50}
                """)
        .when().post("/produtos")
        .then()
          .statusCode(201)
          .body("id", notNullValue())
          .body("nome", is("Lápis"));
    }

    @Test
    void deveRejeitarProdutoSemNome() {
        given()
          .contentType("application/json")
          .body("""
                {"nome":"","preco":1.20}
                """)
        .when().post("/produtos")
        .then()
          .statusCode(400);
    }

    @Test
    void deveRetornar404ParaProdutoInexistente() {
        given().when().get("/produtos/999999").then().statusCode(404);
    }
}
```

### Teste de service com *mock*

```java
package br.edu.exemplo.service;

import io.quarkus.test.InjectMock;
import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;
import org.junit.jupiter.api.Test;
import org.mockito.Mockito;

import static org.junit.jupiter.api.Assertions.assertTrue;

@QuarkusTest
class CadastroServiceTest {

    @Inject
    CadastroService service;

    @InjectMock
    Notificador notificador; // substitui a implementação real

    @Test
    void deveNotificarAoCadastrar() {
        String resultado = service.cadastrar("aluno@escola.edu.br");

        assertTrue(resultado.contains("aluno@escola.edu.br"));
        Mockito.verify(notificador)
               .enviar("aluno@escola.edu.br", "Bem-vindo(a)!");
    }
}
```

> Para `@InjectMock`, adicione a extensão `quarkus-junit5-mockito` (escopo `test`).

## 4. Executando

```bash
./mvnw test                 # todos os testes
./mvnw test -Dtest=ProdutoResourceTest
```

## 5. Quando usar

- **`@QuarkusTest` + REST Assured**: testar a API "de fora", como um cliente faria
- **`@InjectMock`**: isolar a classe testada de serviços externos (e-mail, pagamentos)
- **JUnit puro (sem `@QuarkusTest`)**: regras simples que não dependem do framework — mais rápido

## 6. Para praticar

1. Escreva um teste para `PUT /produtos/{id}`.
2. Escreva um teste para garantir que preço negativo retorna 400.
3. Ative o Continuous Testing em Dev Mode e quebre um teste de propósito para ver o aviso.
