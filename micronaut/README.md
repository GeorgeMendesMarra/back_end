# 🚀 Micronaut — Material para Iniciantes

Material didático sobre **Micronaut**, framework Java moderno para APIs REST, microsserviços e aplicações *serverless*, pensado para quem está dando os **primeiros passos em frameworks Java**.

> Pré-requisito: conhecer Java e Programação Orientada a Objetos (classes, interfaces, anotações, *records*, coleções).

---

## 📚 Módulos

| # | Arquivo | Assunto |
|---|---------|---------|
| 01 | [01-introducao.md](01-introducao.md) | O que é um framework, o que é o Micronaut e por que usá-lo |
| 02 | [02-primeiro-projeto.md](02-primeiro-projeto.md) | Criando o projeto, estrutura de pastas e execução |
| 03 | [03-controllers-rest.md](03-controllers-rest.md) | Criando endpoints REST com `@Controller` |
| 04 | [04-injecao-dependencia.md](04-injecao-dependencia.md) | Beans, escopos e injeção de dependência em tempo de compilação |
| 05 | [05-micronaut-data.md](05-micronaut-data.md) | Persistência com Micronaut Data JDBC |
| 06 | [06-configuracao-ambientes.md](06-configuracao-ambientes.md) | `application.properties`, ambientes e Test Resources |
| 07 | [07-validacao-erros.md](07-validacao-erros.md) | Bean Validation e tratamento de erros |
| 08 | [08-testes.md](08-testes.md) | Testes com `@MicronautTest` e `HttpClient` |
| 09 | [09-http-client-build-nativo.md](09-http-client-build-nativo.md) | Cliente HTTP declarativo, imagem nativa e Docker |
| — | [exercicios.md](exercicios.md) | Lista de exercícios progressivos |
| — | [exemplo-crud-produtos/](exemplo-crud-produtos/) | Projeto completo: API CRUD de produtos |

Cada módulo segue a mesma estrutura:

1. **Conceito**: o que é e qual problema resolve
2. **Componentes principais**: anotações, classes e módulos envolvidos
3. **Exemplo de código**: código mínimo e comentado
4. **Quando usar**: situações práticas
5. **Para praticar**: pequenos desafios

---

## 🧭 Trilha sugerida

```
Conceito → Teoria → Código → Execução → Experimentação → Análise → Aplicação em projeto
```

1. Leia os módulos **01 a 03** e suba sua primeira API.
2. Estude **04 e 05** para entender como o Micronaut cria objetos e acessa o banco.
3. Use **06 a 08** para deixar a aplicação configurável, validada e testada.
4. Finalize com o **09** e com o projeto `exemplo-crud-produtos`.

> 💡 Quem já estudou a pasta `quarkus/` deste repositório vai notar que os dois módulos têm a mesma sequência e o mesmo projeto de exemplo. Compare as soluções lado a lado.

---

## 🛠️ Ambiente necessário

- **JDK 25** (o Micronaut 5 usa Java 25 como linha de base; para Micronaut 4, JDK 17 ou 21)
- **Maven 3.9+** (ou o `./mvnw` gerado no projeto); o Micronaut também suporta Gradle
- **IDE**: IntelliJ IDEA (com *annotation processing* habilitado), VS Code (com *Extension Pack for Java* e *Micronaut Tools*) ou Eclipse
- **Docker** ou **Podman** (opcional, usado pelo Test Resources e no módulo 09)
- **Micronaut CLI** (`mn`, opcional): https://micronaut.io/download/

---

## 🔗 Referências oficiais

- Site: https://micronaut.io
- Guias passo a passo: https://guides.micronaut.io
- Documentação: https://docs.micronaut.io
- Gerador de projetos: https://micronaut.io/launch
