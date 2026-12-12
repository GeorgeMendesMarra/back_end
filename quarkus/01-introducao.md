# 01 — Introdução ao Quarkus

## 1. Conceito

### O que é um framework?

Uma **biblioteca** é um conjunto de código que *você chama* (ex.: `Math.max()`, `Collections.sort()`).
Um **framework** é uma estrutura que *chama o seu código*: você escreve classes seguindo certas regras (anotações, interfaces, convenções) e o framework cuida do resto — receber requisições HTTP, criar objetos, abrir conexões com o banco etc.

Esse princípio é chamado de **Inversão de Controle (IoC)**: quem controla o fluxo do programa é o framework, não o `main()`.

```
Sem framework:  main() → cria objetos → abre socket → lê HTTP → chama sua lógica
Com framework:  Quarkus → recebe HTTP → cria/injeta objetos → chama SEU método
```

### O que é o Quarkus?

O **Quarkus** é um framework Java *open source*, mantido pela Red Hat e pela comunidade, criado para aplicações **cloud native** (containers, Kubernetes, microsserviços e serverless).

Seu slogan é *"Supersonic Subatomic Java"*: inicialização muito rápida e baixo consumo de memória.

### Por que ele é rápido?

Frameworks tradicionais fazem muito trabalho **na hora em que a aplicação sobe** (ler anotações, montar proxies, escanear classes). O Quarkus move a maior parte desse trabalho para o **momento do build** (*build-time processing*). Resultado:

- a aplicação inicia em fração de segundo;
- usa menos memória;
- pode ser compilada para **executável nativo** com GraalVM/Mandrel.

## 2. Componentes principais

| Componente | Para que serve |
|------------|----------------|
| **Extensões** | "Plugins" que adicionam recursos (REST, Hibernate, PostgreSQL, segurança…) |
| **Quarkus REST** | Criação de APIs REST (baseado no padrão Jakarta REST / JAX-RS) |
| **ArC (CDI)** | Contêiner de injeção de dependência |
| **Hibernate ORM + Panache** | Persistência simplificada em banco relacional |
| **SmallRye Config** | Configuração via `application.properties`, variáveis de ambiente etc. |
| **Dev Mode** | *Live reload*: altera o código e vê o resultado sem reiniciar |
| **Dev Services** | Sobe bancos e serviços automaticamente em containers durante o desenvolvimento |
| **Dev UI** | Painel web em `http://localhost:8080/q/dev-ui` |

O Quarkus é construído sobre **padrões Java** (Jakarta EE e MicroProfile). Quem já viu EJB ou JPA vai reconhecer muitas anotações.

## 3. Exemplo de código

O menor endpoint possível em Quarkus:

```java
package br.edu.exemplo;

import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/ola")               // URL do recurso
public class OlaResource {

    @GET                    // responde a requisições HTTP GET
    public String ola() {
        return "Olá, Quarkus!";
    }
}
```

Não existe `main()`, não existe configuração de servidor: o Quarkus encontra a classe, cria o objeto e expõe `GET /ola`.

## 4. Quarkus × Spring Boot (comparação rápida)

| Aspecto | Quarkus | Spring Boot |
|---------|---------|-------------|
| Base | Padrões Jakarta EE / MicroProfile | Ecossistema Spring |
| Processamento | Principalmente em *build-time* | Principalmente em *runtime* |
| Imagem nativa | Suporte central desde o início | Suporte via Spring Native/AOT |
| Live reload | Nativo (`quarkus dev`) | Via DevTools |
| Injeção | `@Inject` (CDI) | `@Autowired` / construtor |
| REST | `@Path`, `@GET` | `@RestController`, `@GetMapping` |

Os dois são excelentes; aprender um facilita muito aprender o outro.

## 5. Quando usar

- Microsserviços e APIs REST que rodam em **containers/Kubernetes**
- Ambientes em que **tempo de inicialização e memória** custam dinheiro (cloud, serverless)
- Equipes que preferem **padrões Jakarta EE** em vez de APIs proprietárias
- Projetos novos que querem produtividade com *live reload*

## 6. Para praticar

1. Explique com suas palavras a diferença entre biblioteca e framework.
2. O que significa "Inversão de Controle"? Dê um exemplo do dia a dia.
3. Por que mover processamento para o build deixa a aplicação mais leve?
