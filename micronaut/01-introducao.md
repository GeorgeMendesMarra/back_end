# 01 — Introdução ao Micronaut

## 1. Conceito

### O que é um framework?

Uma **biblioteca** é um conjunto de código que *você chama* (ex.: `Math.max()`, `Collections.sort()`).
Um **framework** é uma estrutura que *chama o seu código*: você escreve classes seguindo certas regras (anotações, interfaces, convenções) e o framework cuida do resto, como receber requisições HTTP, criar objetos e acessar o banco.

Esse princípio é chamado de **Inversão de Controle (IoC)**.

### O que é o Micronaut?

O **Micronaut** é um framework Java *open source*, mantido pela Micronaut Foundation, criado para **microsserviços**, **serverless** e aplicações **cloud native**. Também suporta Kotlin e Groovy.

Ele foi criado por desenvolvedores que já haviam trabalhado com Spring e Grails, por isso muitas ideias parecem familiares para quem conhece Spring.

### Qual é o grande diferencial?

Frameworks tradicionais descobrem as anotações **em tempo de execução**, usando **reflexão** (ler classes, montar proxies, escanear pacotes enquanto a aplicação sobe).

O Micronaut faz esse trabalho **em tempo de compilação**, com **processadores de anotação** (*annotation processors*). Ao compilar, ele gera classes auxiliares com tudo que precisa saber sobre seus beans, rotas e entidades.

```
Spring tradicional:  compila → sobe → escaneia classes com reflexão → monta beans
Micronaut:           compila + gera metadados → sobe → só lê o que já foi gerado
```

Resultado:

- inicialização muito rápida e baixo consumo de memória;
- erros de injeção aparecem **ao compilar**, não ao executar;
- excelente compatibilidade com **imagens nativas** (GraalVM).

## 2. Componentes principais

| Componente | Para que serve |
|------------|----------------|
| **Micronaut Core / Inject** | Contêiner de injeção de dependência em tempo de compilação |
| **HTTP Server (Netty)** | Servidor HTTP embutido para APIs REST |
| **HTTP Client** | Cliente HTTP declarativo (só a interface, o código é gerado) |
| **Micronaut Serialization (Serde)** | Conversão JSON ⇄ Java sem reflexão |
| **Micronaut Data** | Repositórios com consultas geradas na compilação (JDBC, JPA, MongoDB…) |
| **Micronaut Validation** | Bean Validation (`@NotBlank`, `@Positive`…) |
| **Micronaut Test** | Testes com `@MicronautTest` |
| **Test Resources** | Sobe bancos e serviços em containers automaticamente em dev e teste |
| **Micronaut Launch** | Gerador de projetos em https://micronaut.io/launch |

## 3. Exemplo de código

O menor endpoint possível em Micronaut:

```java
package br.edu.exemplo;

import io.micronaut.http.annotation.Controller;
import io.micronaut.http.annotation.Get;

@Controller("/ola")             // URL base do recurso
public class OlaController {

    @Get                        // responde a GET /ola
    public String ola() {
        return "Olá, Micronaut!";
    }
}
```

Diferente do Quarkus, o projeto Micronaut tem uma classe `Application` com `main()`, que apenas inicia o framework:

```java
package br.edu.exemplo;

import io.micronaut.runtime.Micronaut;

public class Application {
    public static void main(String[] args) {
        Micronaut.run(Application.class, args);
    }
}
```

## 4. Micronaut × Quarkus × Spring Boot

| Aspecto | Micronaut | Quarkus | Spring Boot |
|---------|-----------|---------|-------------|
| Onde faz o trabalho pesado | Compilação (*annotation processors*) | Build (*build steps*) | Execução (reflexão), com AOT opcional |
| Injeção | `@Inject`, `@Singleton` | `@Inject`, `@ApplicationScoped` | `@Autowired`, `@Component` |
| REST | `@Controller`, `@Get` | `@Path`, `@GET` | `@RestController`, `@GetMapping` |
| Persistência | Micronaut Data | Hibernate + Panache | Spring Data |
| JSON | Micronaut Serde | Jackson | Jackson |
| Containers em dev | Test Resources | Dev Services | Testcontainers / Docker Compose |
| Imagem nativa | Suporte central | Suporte central | Spring AOT |

Os três são excelentes. Aprender um facilita muito aprender os outros.

## 5. Quando usar

- Microsserviços e APIs que precisam **subir rápido e gastar pouca memória**
- Funções **serverless** (AWS Lambda, Azure Functions, Google Cloud Functions), em que o tempo de inicialização conta
- Equipes que vêm do **Spring** e querem um modelo de programação parecido
- Projetos que querem **detectar erros de configuração na compilação**

## 6. Para praticar

1. Explique com suas palavras a diferença entre biblioteca e framework.
2. O que é reflexão em Java? Por que evitá-la ajuda a aplicação a iniciar mais rápido?
3. Qual a vantagem de um erro de injeção aparecer na compilação em vez de na execução?
