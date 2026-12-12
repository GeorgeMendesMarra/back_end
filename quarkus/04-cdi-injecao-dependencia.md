# 04 — CDI e Injeção de Dependência

## 1. Conceito

Em POO, uma classe frequentemente **depende** de outra. Sem framework, ela mesma cria essa dependência:

```java
public class PedidoService {
    private EmailService email = new EmailService(); // acoplamento forte
}
```

Problemas: difícil trocar a implementação, difícil testar, cada classe cria suas próprias cópias.

Com **Injeção de Dependência (DI)**, quem cria e entrega os objetos é o **contêiner** do framework. No Quarkus esse contêiner se chama **ArC** e implementa o padrão **CDI (Contexts and Dependency Injection)** do Jakarta EE.

Os objetos gerenciados pelo contêiner são chamados de **beans**.

## 2. Componentes principais

### Escopos (por quanto tempo o bean vive)

| Anotação | Comportamento | Uso típico |
|----------|---------------|------------|
| `@ApplicationScoped` | Uma instância para toda a aplicação (criada sob demanda) | Services, repositórios — **o mais usado** |
| `@Singleton` | Uma instância, sem proxy | Semelhante ao anterior, casos específicos |
| `@RequestScoped` | Uma instância por requisição HTTP | Dados da requisição atual |
| `@Dependent` | Nova instância a cada injeção (padrão) | Objetos auxiliares |

### Outras anotações

| Anotação | Função |
|----------|--------|
| `@Inject` | Pede ao contêiner uma instância |
| `@Named` / qualificadores | Escolhe entre várias implementações |
| `@Produces` (CDI) | Método que fabrica um bean |
| `@PostConstruct` | Executa após o bean ser criado |

## 3. Exemplo de código

### Interface e implementação

```java
package br.edu.exemplo.service;

public interface Notificador {
    void enviar(String destino, String mensagem);
}
```

```java
package br.edu.exemplo.service;

import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class NotificadorConsole implements Notificador {

    @Override
    public void enviar(String destino, String mensagem) {
        System.out.printf("Para %s: %s%n", destino, mensagem);
    }
}
```

### Service que depende da interface

```java
package br.edu.exemplo.service;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class CadastroService {

    private final Notificador notificador;

    @Inject // injeção por construtor (recomendada: facilita testes)
    public CadastroService(Notificador notificador) {
        this.notificador = notificador;
    }

    public String cadastrar(String email) {
        notificador.enviar(email, "Bem-vindo(a)!");
        return "Cadastro realizado para " + email;
    }
}
```

### Recurso REST usando o service

```java
package br.edu.exemplo;

import br.edu.exemplo.service.CadastroService;
import jakarta.inject.Inject;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.QueryParam;

@Path("/cadastro")
public class CadastroResource {

    @Inject
    CadastroService service; // injeção por campo (comum no Quarkus)

    @POST
    public String cadastrar(@QueryParam("email") String email) {
        return service.cadastrar(email);
    }
}
```

> 💡 No Quarkus, campos injetados podem ser *package-private* (sem `private`). Isso evita reflexão e ajuda a gerar imagens nativas.

### Organização em camadas

```
Resource (HTTP)  →  Service (regras de negócio)  →  Repository (banco de dados)
```

Cada camada recebe a seguinte por injeção. Assim, o Resource não conhece detalhes do banco, e o Service não conhece detalhes do HTTP.

## 4. Quando usar

- Sempre que uma classe precisar de outra: **não use `new`** para services e repositórios
- Para trocar implementações (ex.: `NotificadorConsole` em dev, `NotificadorEmail` em produção)
- Para facilitar testes com *mocks* (`@InjectMock`, visto no módulo 08)

## 5. Para praticar

1. Crie `NotificadorEmail` que também implementa `Notificador`. O que acontece ao rodar? (dica: ambiguidade)
2. Resolva usando `@Named("email")` na implementação e no ponto de injeção.
3. Adicione um contador de cadastros em `CadastroService`. Ele deve ser `@ApplicationScoped` ou `@RequestScoped`? Por quê?
