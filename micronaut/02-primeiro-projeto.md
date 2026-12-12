# 02 — Primeiro Projeto

## 1. Conceito

Um projeto Micronaut é um projeto **Maven** ou **Gradle** comum. O ponto principal é que o compilador roda os **processadores de anotação** do Micronaut, que geram o código de infraestrutura.

## 2. Criando o projeto

### Opção A — Micronaut Launch (mais fácil)

1. Acesse https://micronaut.io/launch
2. *Application Type*: **Micronaut Application**
3. *Java Version*: **25** · *Build Tool*: **Maven** · *Language*: **Java** · *Test Framework*: **JUnit**
4. *Base Package*: `br.edu.exemplo` · *Name*: `primeiro-micronaut`
5. Em **Features**, adicione `serialization-jackson` (normalmente já vem marcado)
6. Clique em **Generate Project** e descompacte o `.zip`

### Opção B — Micronaut CLI

```bash
mn create-app br.edu.exemplo.primeiro-micronaut \
   --build=maven --lang=java --jdk=25 --features=serialization-jackson
cd primeiro-micronaut
```

## 3. Estrutura de pastas

```
primeiro-micronaut/
├── mvnw / mvnw.cmd                 ← Maven Wrapper
├── pom.xml                         ← dependências e processadores de anotação
├── micronaut-cli.yml               ← metadados usados pela CLI
└── src/
    ├── main/
    │   ├── java/br/edu/exemplo/
    │   │   └── Application.java     ← classe com main()
    │   └── resources/
    │       ├── application.properties  ← configurações
    │       └── logback.xml             ← configuração de log
    └── test/java/br/edu/exemplo/
        └── PrimeiroMicronautTest.java
```

### Trechos importantes do `pom.xml`

```xml
<!-- O "pai" define versões compatíveis de todos os módulos Micronaut -->
<parent>
  <groupId>io.micronaut.platform</groupId>
  <artifactId>micronaut-parent</artifactId>
  <version>5.2.10</version>
</parent>

<properties>
  <exec.mainClass>br.edu.exemplo.Application</exec.mainClass>
  <micronaut.runtime>netty</micronaut.runtime>
</properties>
```

```xml
<!-- No maven-compiler-plugin: os processadores que geram código na compilação -->
<annotationProcessorPaths>
  <path>
    <groupId>io.micronaut</groupId>
    <artifactId>micronaut-inject-java</artifactId>
    <version>${micronaut.core.version}</version>
  </path>
  <path>
    <groupId>io.micronaut.serde</groupId>
    <artifactId>micronaut-serde-processor</artifactId>
    <version>${micronaut.serialization.version}</version>
  </path>
</annotationProcessorPaths>
```

> ⚠️ **Erro comum:** se você adicionar um módulo (ex.: Micronaut Data) e esquecer o processador correspondente, nada é gerado e a aplicação falha ao subir. Prefira adicionar *features* pelo Launch ou pela CLI, que já configuram tudo.

## 4. Executando

```bash
./mvnw mn:run           # Linux/macOS
mvnw.cmd mn:run         # Windows
```

No log aparece algo como: `Startup completed in 300ms. Server Running: http://localhost:8080`.

### Recarregamento automático

O plugin Maven do Micronaut observa os arquivos-fonte: ao salvar uma alteração, ele recompila e reinicia a aplicação sozinho. Como a inicialização é rápida, o ciclo fica curto.

### Na IDE

No IntelliJ IDEA, ative **Settings → Build → Compiler → Annotation Processors → Enable annotation processing**. Sem isso, a IDE compila sem gerar o código do Micronaut.

## 5. Adicionando funcionalidades depois

O jeito mais seguro é gerar um projeto no Launch com a *feature* desejada e clicar em **Diff** (ou comparar os `pom.xml`) para ver exatamente quais dependências e processadores copiar.

## 6. Quando usar cada forma de criação

- **Micronaut Launch**: em sala de aula, para explorar *features* visualmente e comparar configurações
- **CLI (`mn`)**: no dia a dia, para criar projetos rapidamente pelo terminal

## 7. Para praticar

1. Crie o projeto `primeiro-micronaut` e execute com `./mvnw mn:run`.
2. Crie o `OlaController` do módulo 01 e acesse http://localhost:8080/ola.
3. Altere a porta para `8081` com `micronaut.server.port=8081` no `application.properties`.
4. Anote o tempo de inicialização mostrado no log.
