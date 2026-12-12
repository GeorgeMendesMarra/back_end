# 06 — Configuração, Ambientes e Test Resources

## 1. Conceito

Valores que **mudam conforme o ambiente** (URL do banco, senhas, porta, nível de log) não devem ficar fixos no código. O Micronaut lê configurações de `src/main/resources/application.properties` (ou `.yml`, `.toml`, `.groovy`) e permite sobrescrevê-las por variáveis de ambiente e propriedades de sistema.

## 2. Componentes principais

### Ordem de prioridade (resumida, da maior para a menor)

1. Argumentos de linha de comando: `-micronaut.server.port=9090`
2. Propriedades de sistema: `-Dmicronaut.server.port=9090`
3. Variáveis de ambiente: `MICRONAUT_SERVER_PORT=9090`
4. `application-{ambiente}.properties`
5. `application.properties`

> Conversão para variável de ambiente: letras maiúsculas e `.`/`-` viram `_`.
> `datasources.default.password` → `DATASOURCES_DEFAULT_PASSWORD`

### Ambientes

O Micronaut chama de **ambientes** o que outros frameworks chamam de perfis.

| Como ativar | Exemplo |
|-------------|---------|
| Variável de ambiente | `MICRONAUT_ENVIRONMENTS=prod` |
| Propriedade de sistema | `-Dmicronaut.environments=prod` |
| Automático em testes | o ambiente `test` é ativado sozinho |

Cada ambiente pode ter seu próprio arquivo, que **complementa e sobrescreve** o principal:

```
src/main/resources/
├── application.properties        ← vale sempre
├── application-dev.properties    ← só no ambiente "dev"
└── application-prod.properties   ← só no ambiente "prod"
```

```properties
# application-prod.properties
datasources.default.url=jdbc:postgresql://db:5432/loja
datasources.default.username=loja
datasources.default.password=${DB_SENHA}
datasources.default.dialect=POSTGRES
```

`${DB_SENHA}` lê o valor de uma variável de ambiente: **nunca coloque senhas reais no repositório**.

## 3. Exemplo de código — lendo configurações

### Valor simples com `@Value`

```java
package br.edu.exemplo;

import io.micronaut.context.annotation.Value;
import io.micronaut.http.annotation.Controller;
import io.micronaut.http.annotation.Get;

@Controller("/info")
public class InfoController {

    private final String nomeLoja;
    private final int freteGratisAcima;

    public InfoController(@Value("${loja.nome}") String nomeLoja,
                          @Value("${loja.frete-gratis-acima:200}") int freteGratisAcima) { // ":200" = padrão
        this.nomeLoja = nomeLoja;
        this.freteGratisAcima = freteGratisAcima;
    }

    @Get
    public String info() {
        return nomeLoja + " — frete grátis acima de R$ " + freteGratisAcima;
    }
}
```

### Grupo de configurações com `@ConfigurationProperties` (recomendado)

```properties
loja.nome=Loja Escola
loja.frete-gratis-acima=200
loja.contato.email=contato@loja.edu.br
```

```java
package br.edu.exemplo;

import io.micronaut.context.annotation.ConfigurationProperties;
import io.micronaut.core.bind.annotation.Bindable;
import jakarta.validation.constraints.NotBlank;

@ConfigurationProperties("loja")
public record LojaConfig(
        @NotBlank String nome,
        @Bindable(defaultValue = "200") int freteGratisAcima,
        Contato contato
) {
    @ConfigurationProperties("contato")
    public record Contato(String email) {}
}
```

```java
// Injeção como qualquer outro bean:
public InfoController(LojaConfig config) { ... }
// uso: config.nome(), config.contato().email()
```

## 4. Test Resources: banco sem instalar nada

Com a *feature* **test-resources**, se você usar um driver (ex.: PostgreSQL) e **não informar a URL** do banco, o Micronaut sobe automaticamente um container com o banco durante o desenvolvimento (`mn:run`) e os testes, usando Docker/Podman.

```properties
datasources.default.dialect=POSTGRES
datasources.default.db-type=postgres
# sem URL → Test Resources inicia um PostgreSQL em container
```

É o equivalente aos *Dev Services* do Quarkus. Também funciona para MySQL, MongoDB, Kafka, Redis e outros.

## 5. Quando usar

- `@Value`: um ou dois valores isolados
- `@ConfigurationProperties`: conjunto de configurações de um mesmo assunto (tipado e validado)
- Ambientes: diferenças entre dev, teste e produção
- Test Resources: aulas e desenvolvimento local sem instalar banco

## 6. Para praticar

1. Crie a configuração `loja.moeda` com valor padrão `BRL` e exiba-a em `/info`.
2. Rode com `-Dloja.nome="Outra Loja"` e observe a mudança.
3. Crie `application-dev.properties` com `micronaut.server.port=8081` e rode com `MICRONAUT_ENVIRONMENTS=dev`.
4. Remova `loja.nome` do arquivo e veja o erro de validação ao subir.
