# 06 — Configuração, Perfis e Dev Services

## 1. Conceito

Uma aplicação precisa de valores que **mudam conforme o ambiente**: URL do banco, senhas, porta, nível de log. Esses valores não devem ficar "fixos" no código.

O Quarkus centraliza tudo em `src/main/resources/application.properties` e permite **sobrescrever** por variáveis de ambiente, propriedades de sistema ou arquivo `.env`.

## 2. Componentes principais

### Ordem de prioridade (da maior para a menor)

1. Propriedades de sistema: `-Dquarkus.http.port=9090`
2. Variáveis de ambiente: `QUARKUS_HTTP_PORT=9090`
3. Arquivo `.env` na raiz do projeto
4. `application.properties`

> Conversão de nome para variável de ambiente: letras maiúsculas e `.`/`-` viram `_`.
> `quarkus.datasource.password` → `QUARKUS_DATASOURCE_PASSWORD`

### Perfis

| Perfil | Ativo quando |
|--------|--------------|
| `dev` | `quarkus dev` / `./mvnw quarkus:dev` |
| `test` | Executando testes |
| `prod` | Executando o `.jar` ou o nativo |

Use o prefixo `%perfil.` para valores específicos:

```properties
# vale para todos os perfis
loja.nome=Loja Escola

# só em desenvolvimento
%dev.quarkus.hibernate-orm.log.sql=true

# só em produção
%prod.quarkus.datasource.db-kind=postgresql
%prod.quarkus.datasource.jdbc.url=jdbc:postgresql://db:5432/loja
%prod.quarkus.datasource.username=loja
%prod.quarkus.datasource.password=${DB_SENHA}
```

`${DB_SENHA}` lê o valor de uma variável de ambiente — **nunca coloque senhas reais no repositório**.

## 3. Exemplo de código — lendo configurações

### Valor simples com `@ConfigProperty`

```java
package br.edu.exemplo;

import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.config.inject.ConfigProperty;

@Path("/info")
public class InfoResource {

    @ConfigProperty(name = "loja.nome")
    String nomeLoja;

    @ConfigProperty(name = "loja.frete-gratis-acima", defaultValue = "200")
    int freteGratisAcima;

    @GET
    public String info() {
        return nomeLoja + " — frete grátis acima de R$ " + freteGratisAcima;
    }
}
```

### Grupo de configurações com `@ConfigMapping` (recomendado para vários valores)

```properties
loja.nome=Loja Escola
loja.frete-gratis-acima=200
loja.contato.email=contato@loja.edu.br
```

```java
package br.edu.exemplo;

import io.smallrye.config.ConfigMapping;
import io.smallrye.config.WithDefault;

@ConfigMapping(prefix = "loja")
public interface LojaConfig {
    String nome();

    @WithDefault("200")
    int freteGratisAcima();

    Contato contato();

    interface Contato {
        String email();
    }
}
```

```java
@Inject
LojaConfig config;

// uso: config.nome(), config.contato().email()
```

## 4. Dev Services — banco sem instalar nada

Se você adicionar um driver (ex.: `quarkus-jdbc-postgresql`) e **não configurar a URL** do banco, o Quarkus, em modo `dev` e `test`, **sobe automaticamente um container** com o banco usando Docker/Podman.

```properties
quarkus.datasource.db-kind=postgresql
# nenhuma URL para dev/test → Dev Services entra em ação
%prod.quarkus.datasource.jdbc.url=jdbc:postgresql://db:5432/loja
```

Ao rodar `quarkus dev`, veja no log algo como *"Dev Services for default datasource (postgresql) started"*.

Dev Services também existem para Kafka, Redis, MongoDB, Keycloak, entre outros.

## 5. Quando usar

- `@ConfigProperty`: um ou dois valores isolados
- `@ConfigMapping`: conjunto de configurações de um mesmo assunto (tipado e validado no build)
- Perfis: diferenças entre dev, teste e produção
- Dev Services: aulas e desenvolvimento local sem precisar instalar banco

## 6. Para praticar

1. Crie a configuração `loja.moeda` com valor padrão `BRL` e exiba-a em `/info`.
2. Rode a aplicação com `-Dloja.nome="Outra Loja"` e observe a mudança.
3. Configure o projeto do módulo 05 para usar H2 em `dev` e PostgreSQL em `prod`.
