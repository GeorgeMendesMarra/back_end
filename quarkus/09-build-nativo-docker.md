# 09 — Build, Imagem Nativa e Docker

## 1. Conceito

Depois de desenvolver, é preciso **empacotar** a aplicação para rodar em um servidor ou na nuvem. O Quarkus oferece dois modos:

| Modo | Resultado | Inicialização | Memória | Tempo de build |
|------|-----------|---------------|---------|----------------|
| **JVM** | `.jar` executado pela JVM | rápida | moderada | segundos |
| **Nativo** | executável do sistema operacional (GraalVM/Mandrel) | muito rápida (milissegundos) | baixa | minutos |

## 2. Componentes principais

| Item | Função |
|------|--------|
| `target/quarkus-app/` | Pasta do pacote JVM (*fast-jar*) |
| `quarkus-run.jar` | Arquivo que inicia a aplicação |
| `-Dnative` | Ativa o build nativo |
| `src/main/docker/Dockerfile.jvm` | Imagem Docker para o modo JVM |
| `src/main/docker/Dockerfile.native` | Imagem Docker para o executável nativo |

## 3. Passo a passo

### 3.1 Pacote JVM

```bash
./mvnw package
java -jar target/quarkus-app/quarkus-run.jar
```

> Copie a **pasta inteira** `target/quarkus-app/` para o servidor, não só o `.jar`.

### 3.2 Executável nativo

Com GraalVM/Mandrel instalado:

```bash
./mvnw package -Dnative
./target/*-runner
```

Sem instalar GraalVM (usa um container para compilar):

```bash
./mvnw package -Dnative -Dquarkus.native.container-build=true
```

### 3.3 Imagem Docker (modo JVM)

```bash
./mvnw package
docker build -f src/main/docker/Dockerfile.jvm -t loja/produtos-jvm .
docker run -i --rm -p 8080:8080 loja/produtos-jvm
```

### 3.4 Imagem Docker (nativo)

```bash
./mvnw package -Dnative -Dquarkus.native.container-build=true
docker build -f src/main/docker/Dockerfile.native -t loja/produtos-nativo .
docker run -i --rm -p 8080:8080 loja/produtos-nativo
```

### 3.5 Subindo aplicação + banco com Docker Compose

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
    image: loja/produtos-jvm
    depends_on:
      - db
    environment:
      QUARKUS_DATASOURCE_JDBC_URL: jdbc:postgresql://db:5432/loja
      QUARKUS_DATASOURCE_USERNAME: loja
      QUARKUS_DATASOURCE_PASSWORD: loja123
    ports:
      - "8080:8080"
```

```bash
docker compose up
```

> As senhas acima são apenas para ambiente de estudo.

## 4. Atividade de análise

Compare os dois modos e anote:

1. Tempo de inicialização (aparece no log: *"started in X.XXXs"*)
2. Memória usada (`docker stats`)
3. Tempo de build
4. Tamanho da imagem (`docker images`)

Discuta: em que cenário o ganho do nativo compensa o build mais demorado?

## 5. Quando usar

- **JVM**: maioria dos casos, desenvolvimento, aplicações de longa duração
- **Nativo**: serverless (AWS Lambda, Azure Functions), muitas réplicas em Kubernetes, ambientes com pouca memória

## 6. Para praticar

1. Gere o pacote JVM do projeto `exemplo-crud-produtos` e rode-o fora da IDE.
2. Crie a imagem Docker JVM e acesse a API pelo navegador.
3. (Desafio) Gere a versão nativa e compare os números da atividade acima.
