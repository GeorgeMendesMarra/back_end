# ⚡ Quarkus — Material para Iniciantes

Material didático sobre **Quarkus**, framework Java moderno para construção de APIs REST e microsserviços, pensado para quem está dando os **primeiros passos em frameworks Java**.

> Pré-requisito: conhecer Java e Programação Orientada a Objetos (classes, interfaces, anotações, coleções).

---

## 📚 Módulos

| # | Arquivo | Assunto |
|---|---------|---------|
| 01 | [01-introducao.md](01-introducao.md) | O que é um framework, o que é o Quarkus e por que usá-lo |
| 02 | [02-primeiro-projeto.md](02-primeiro-projeto.md) | Criando o projeto, estrutura de pastas e *Dev Mode* |
| 03 | [03-rest-endpoints.md](03-rest-endpoints.md) | Criando endpoints REST com Quarkus REST (JAX-RS) |
| 04 | [04-cdi-injecao-dependencia.md](04-cdi-injecao-dependencia.md) | CDI: beans, escopos e injeção de dependência |
| 05 | [05-panache-persistencia.md](05-panache-persistencia.md) | Persistência com Hibernate ORM + Panache |
| 06 | [06-configuracao-perfis.md](06-configuracao-perfis.md) | `application.properties`, perfis e *Dev Services* |
| 07 | [07-validacao-erros.md](07-validacao-erros.md) | Bean Validation e tratamento de erros |
| 08 | [08-testes.md](08-testes.md) | Testes com `@QuarkusTest` e REST Assured |
| 09 | [09-build-nativo-docker.md](09-build-nativo-docker.md) | Empacotamento, imagem nativa e Docker |
| — | [exercicios.md](exercicios.md) | Lista de exercícios progressivos |
| — | [exemplo-crud-produtos/](exemplo-crud-produtos/) | Projeto completo: API CRUD de produtos |

Cada módulo segue a mesma estrutura:

1. **Conceito** — o que é e qual problema resolve
2. **Componentes principais** — anotações, classes e extensões envolvidas
3. **Exemplo de código** — código mínimo e comentado
4. **Quando usar** — situações práticas
5. **Para praticar** — pequenos desafios

---

## 🧭 Trilha sugerida

```
Conceito → Teoria → Código → Execução → Experimentação → Análise → Aplicação em projeto
```

1. Leia os módulos **01 a 03** e suba sua primeira API.
2. Estude **04 e 05** para entender como o Quarkus organiza objetos e acessa o banco.
3. Use **06 a 08** para deixar a aplicação configurável, validada e testada.
4. Finalize com o **09** e com o projeto `exemplo-crud-produtos`.

---

## 🛠️ Ambiente necessário

- **JDK 17 ou 21** (recomendado: 21)
- **Maven 3.9+** (ou use o `./mvnw` gerado no projeto)
- **IDE**: IntelliJ IDEA, VS Code (com *Extension Pack for Java* e *Quarkus*) ou Eclipse
- **Docker** ou **Podman** (opcional, usado pelos *Dev Services* e no módulo 09)
- **Quarkus CLI** (opcional): https://quarkus.io/guides/cli-tooling

---

## 🔗 Referências oficiais

- Site: https://quarkus.io
- Guias: https://quarkus.io/guides/
- Gerador de projetos: https://code.quarkus.io
- Versões e LTS: https://quarkus.io/releases
