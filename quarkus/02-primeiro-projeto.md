# 02 — Primeiro Projeto

## 1. Conceito

Um projeto Quarkus é um projeto **Maven** (ou Gradle) comum, com dependências de **extensões** Quarkus e um plugin que faz o build otimizado.

## 2. Criando o projeto

### Opção A — Site (mais fácil)

1. Acesse https://code.quarkus.io
2. *Group*: `br.edu.exemplo` — *Artifact*: `primeiro-quarkus`
3. Adicione a extensão **REST Jackson** (`quarkus-rest-jackson`)
4. Clique em **Generate your application** e descompacte o `.zip`

### Opção B — Quarkus CLI

```bash
quarkus create app br.edu.exemplo:primeiro-quarkus --extension=rest-jackson
cd primeiro-quarkus
```

### Opção C — Maven

```bash
mvn io.quarkus.platform:quarkus-maven-plugin:create \
    -DprojectGroupId=br.edu.exemplo \
    -DprojectArtifactId=primeiro-quarkus \
    -Dextensions="rest-jackson"
```

## 3. Estrutura de pastas

```
primeiro-quarkus/
├── mvnw / mvnw.cmd              ← Maven Wrapper (não precisa instalar Maven)
├── pom.xml                      ← dependências e plugins
└── src/
    ├── main/
    │   ├── docker/              ← Dockerfiles prontos (JVM e nativo)
    │   ├── java/br/edu/exemplo/
    │   │   └── GreetingResource.java
    │   └── resources/
    │       └── application.properties   ← configurações
    └── test/java/br/edu/exemplo/
        └── GreetingResourceTest.java
```

### Trecho importante do `pom.xml`

```xml
<dependencyManagement>
  <dependencies>
    <!-- BOM: garante versões compatíveis entre todas as extensões -->
    <dependency>
      <groupId>io.quarkus.platform</groupId>
      <artifactId>quarkus-bom</artifactId>
      <version>${quarkus.platform.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <!-- Extensão REST com suporte a JSON (Jackson) -->
  <dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-rest-jackson</artifactId>
  </dependency>
</dependencies>
```

> Repare que as extensões **não têm versão**: ela vem do BOM.

## 4. Executando em *Dev Mode*

```bash
./mvnw quarkus:dev        # Linux/macOS
mvnw.cmd quarkus:dev      # Windows
quarkus dev               # com a CLI
```

Acesse:

- http://localhost:8080/hello → endpoint gerado
- http://localhost:8080/q/dev-ui → **Dev UI** (painel do desenvolvedor)

### Experimente o *live reload*

Com a aplicação rodando, altere o texto retornado em `GreetingResource`, salve e recarregue o navegador. A mudança aparece **sem reiniciar** o servidor.

Atalhos no terminal do Dev Mode:

| Tecla | Ação |
|-------|------|
| `r` | Roda os testes |
| `d` | Abre a Dev UI |
| `s` | Força reinício |
| `h` | Ajuda |
| `q` | Encerra |

## 5. Adicionando extensões depois

```bash
./mvnw quarkus:add-extension -Dextensions="hibernate-orm-panache,jdbc-h2"
# ou
quarkus extension add hibernate-orm-panache jdbc-h2
```

Para listar as disponíveis: `quarkus extension list --installable`.

## 6. Quando usar cada forma de criação

- **code.quarkus.io**: em sala de aula e para explorar extensões visualmente.
- **CLI**: no dia a dia, para criar projetos e adicionar extensões rápido.
- **Maven**: em ambientes sem CLI instalada (ex.: servidores de CI).

## 7. Para praticar

1. Crie o projeto `primeiro-quarkus` e rode em Dev Mode.
2. Altere a porta para `8081` adicionando `quarkus.http.port=8081` no `application.properties`.
3. Abra a Dev UI e descubra quais extensões estão instaladas.
