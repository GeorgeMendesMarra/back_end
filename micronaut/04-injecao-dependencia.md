# 04 — Injeção de Dependência

## 1. Conceito

Em POO, uma classe frequentemente **depende** de outra. Sem framework, ela mesma cria essa dependência:

```java
public class PedidoService {
    private EmailService email = new EmailService(); // acoplamento forte
}
```

Com **Injeção de Dependência (DI)**, quem cria e entrega os objetos é o **contêiner** do framework. Os objetos gerenciados por ele são chamados de **beans**.

O Micronaut segue o padrão **JSR-330** (`jakarta.inject`), o mesmo usado no CDI. A diferença é que **toda a ligação entre beans é calculada na compilação**:

- se uma dependência não existir, o erro aparece cedo (no build ou ao subir, com mensagem clara);
- não há reflexão nem escaneamento de pacotes em tempo de execução.

## 2. Componentes principais

### Escopos

| Anotação | Comportamento | Uso típico |
|----------|---------------|------------|
| `@Singleton` | Uma instância para toda a aplicação | Services, controllers, repositórios: **o mais usado** |
| `@Prototype` | Nova instância a cada injeção (padrão quando só há `@Bean`) | Objetos auxiliares com estado |
| `@RequestScope` | Uma instância por requisição HTTP | Dados da requisição atual |
| `@Context` | Singleton criado **já na inicialização** | Algo que precisa estar pronto antes de tudo |

### Outras anotações

| Anotação | Função |
|----------|--------|
| `@Inject` | Pede ao contêiner uma instância (opcional no construtor único) |
| `@Named("nome")` | Escolhe entre várias implementações |
| `@Primary` | Implementação usada quando nenhuma é especificada |
| `@Requires` | Cria o bean apenas sob uma condição (ambiente, propriedade, classe…) |
| `@Factory` + `@Bean` | Fábrica de beans para classes que você não pode anotar |
| `@PostConstruct` | Executa após o bean ser criado |

## 3. Exemplo de código

### Interface e duas implementações

```java
package br.edu.exemplo.service;

public interface Notificador {
    void enviar(String destino, String mensagem);
}
```

```java
package br.edu.exemplo.service;

import io.micronaut.context.annotation.Primary;
import jakarta.inject.Singleton;

@Primary   // usada por padrão
@Singleton
public class NotificadorConsole implements Notificador {

    @Override
    public void enviar(String destino, String mensagem) {
        System.out.printf("Para %s: %s%n", destino, mensagem);
    }
}
```

```java
package br.edu.exemplo.service;

import jakarta.inject.Named;
import jakarta.inject.Singleton;

@Named("email")
@Singleton
public class NotificadorEmail implements Notificador {

    @Override
    public void enviar(String destino, String mensagem) {
        System.out.printf("[E-MAIL] %s ← %s%n", destino, mensagem);
    }
}
```

### Service que depende da interface (injeção por construtor)

```java
package br.edu.exemplo.service;

import jakarta.inject.Named;
import jakarta.inject.Singleton;

@Singleton
public class CadastroService {

    private final Notificador notificador;

    // Construtor único: o @Inject é opcional
    public CadastroService(@Named("email") Notificador notificador) {
        this.notificador = notificador;
    }

    public String cadastrar(String email) {
        notificador.enviar(email, "Bem-vindo(a)!");
        return "Cadastro realizado para " + email;
    }
}
```

### Controller usando o service

```java
package br.edu.exemplo;

import br.edu.exemplo.service.CadastroService;
import io.micronaut.http.annotation.Controller;
import io.micronaut.http.annotation.Post;
import io.micronaut.http.annotation.QueryValue;

@Controller("/cadastro")
public class CadastroController {

    private final CadastroService service;

    public CadastroController(CadastroService service) {
        this.service = service;
    }

    @Post
    public String cadastrar(@QueryValue String email) {
        return service.cadastrar(email);
    }
}
```

> 💡 **Prefira injeção por construtor com campos `final`.** Fica explícito do que a classe depende e é fácil testar sem o framework (`new CadastroService(mock)`).

### Bean condicional com `@Requires`

```java
@Singleton
@Requires(env = "dev")              // só existe no ambiente "dev"
public class NotificadorFalso implements Notificador { ... }

@Singleton
@Requires(property = "notificacao.sms.habilitada", value = "true")
public class NotificadorSms implements Notificador { ... }
```

### Organização em camadas

```
Controller (HTTP)  →  Service (regras de negócio)  →  Repository (banco de dados)
```

## 4. Quando usar

- Sempre que uma classe precisar de outra: **não use `new`** para services e repositórios
- `@Named`/`@Primary` para escolher entre implementações
- `@Requires` para ligar/desligar beans por ambiente ou configuração
- `@Factory` para transformar classes de bibliotecas externas em beans

## 5. Para praticar

1. Remova o `@Primary` de `NotificadorConsole` e injete `Notificador` sem `@Named`. Leia o erro (*multiple possible bean candidates*).
2. Crie `NotificadorFalso` com `@Requires(env = "test")` e veja quando ele é usado.
3. Crie uma `@Factory` que produza um `java.time.Clock` como bean e injete-o em um service.
