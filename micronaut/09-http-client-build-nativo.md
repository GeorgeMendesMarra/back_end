# 09 — Cliente HTTP Declarativo, Imagem Nativa e Docker

## Parte A — Cliente HTTP declarativo

### 1. Conceito

Em microsserviços, uma aplicação frequentemente **chama outra API**. No Micronaut basta escrever uma **interface** com as mesmas anotações de um controller. A implementação é **gerada na compilação**.

### 2. Componentes principais

| Item | Função |
|------|--------|
| *feature* `http-client` | Dependência `micronaut-http-client` |
| `@Client("url")` | Marca a interface como cliente HTTP |
| `@Get`, `@Post`… | Mesmas anotações dos controllers |
| `micronaut.http.services.<id>.url` | URL configurável por nome de serviço |

### 3. Exemplo: consultando CEP na API pública ViaCEP

```java
package br.edu.exemplo.cep;

import io.micronaut.serde.annotation.Serdeable;

@Serdeable
public record Endereco(String cep, String logradouro, String bairro,
                       String localidade, String uf) {}
```

```java
package br.edu.exemplo.cep;

import io.micronaut.http.annotation.Get;
import io.micronaut.http.annotation.PathVariable;
import io.micronaut.http.client.annotation.Client;

@Client(id = "viacep")   // URL definida no application.properties
public interface ViaCepClient {

    @Get("/ws/{cep}/json/")
    Endereco buscar(@PathVariable String cep);
}
```

```properties
micronaut.http.services.viacep.url=https://viacep.com.br
```

```java
package br.edu.exemplo.cep;

import io.micronaut.http.annotation.Controller;
import io.micronaut.http.annotation.Get;
import io.micronaut.http.annotation.PathVariable;
import io.micronaut.scheduling.TaskExecutors;
import io.micronaut.scheduling.annotation.ExecuteOn;

@Controller("/cep")
public class CepController {

    private final ViaCepClient viaCep;

    public CepController(ViaCepClient viaCep) {
        this.viaCep = viaCep;
    }

    @Get("/{cep}")
    @ExecuteOn(TaskExecutors.BLOCKING) // chamada bloqueante fora da thread de I/O
    public Endereco buscar(@PathVariable String cep) {
        return viaCep.buscar(cep);
    }
}
```

> 💡 **Por que `@ExecuteOn`?** O servidor Netty usa poucas threads de I/O. Uma chamada que espera a rede (ou o banco) não deve travar essas threads. Em JDKs recentes, o executor `BLOCKING` usa *virtual threads* quando disponíveis.

---

## Parte B — Empacotamento, imagem nativa e Docker

### 1. Conceito

| Modo | Resultado | Inicialização | Memória | Tempo de build |
|------|-----------|---------------|---------|----------------|
| **JVM** | `.jar` executável | rápida | moderada | segundos |
| **Nativo** | executável do sistema operacional (GraalVM) | muito rápida (milissegundos) | baixa | minutos |

Como o Micronaut já evita reflexão, a compilação nativa costuma exigir pouca ou nenhuma configuração extra.

### 2. Passo a passo

#### 2.1 JAR executável

```bash
./mvnw package
java -jar target/primeiro-micronaut-0.1.jar
```

O Micronaut gera um *fat jar* (todas as dependências dentro), então basta copiar um único arquivo.

#### 2.2 Executável nativo (GraalVM instalado)

```bash
./mvnw package -Dpackaging=native-image
./target/primeiro-micronaut
```

#### 2.3 Imagem Docker (JVM)

```bash
./mvnw package -Dpackaging=docker
docker run -p 8080:8080 primeiro-micronaut
```

#### 2.4 Imagem Docker nativa (sem instalar GraalVM)

```bash
./mvnw package -Dpackaging=docker-native
docker run -p 8080:8080 primeiro-micronaut
```

> O plugin Maven do Micronaut gera o `Dockerfile` automaticamente. Para personalizá-lo, rode `./mvnw mn:dockerfile` e edite o arquivo gerado.

#### 2.5 Aplicação + banco com Docker Compose

```yaml
# docker-compose.yml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: loja
      POSTGRES_USER: loja
      POSTGRES_PASSWORD: loja123
    ports:
      - "5432:5432"

  app:
    image: exemplo-crud-produtos
    depends_on:
      - db
    environment:
      MICRONAUT_ENVIRONMENTS: prod
      DATASOURCES_DEFAULT_URL: jdbc:postgresql://db:5432/loja
      DATASOURCES_DEFAULT_USERNAME: loja
      DATASOURCES_DEFAULT_PASSWORD: loja123
    ports:
      - "8080:8080"
```

> As senhas acima são apenas para ambiente de estudo.

### 3. Atividade de análise

Compare os modos JVM e nativo e anote:

1. Tempo de inicialização (*"Startup completed in X ms"*)
2. Memória usada (`docker stats`)
3. Tempo de build
4. Tamanho da imagem (`docker images`)

Depois compare com os números obtidos no módulo 09 da pasta `quarkus/`.

### 4. Quando usar

- **Cliente declarativo**: comunicação entre microsserviços e consumo de APIs externas
- **JAR (JVM)**: maioria dos casos e aplicações de longa duração
- **Nativo**: serverless, muitas réplicas em Kubernetes, ambientes com pouca memória

### 5. Para praticar

1. Implemente o `ViaCepClient` e consulte `GET /cep/01001000`.
2. Gere o JAR do projeto `exemplo-crud-produtos` e rode-o fora da IDE.
3. (Desafio) Gere a imagem Docker nativa e preencha a tabela da atividade de análise.
