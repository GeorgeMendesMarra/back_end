# Spring — Ecossistema para Desenvolvimento Java

## 1. Introdução

O **Spring** é um dos principais ecossistemas utilizados no desenvolvimento de aplicações Java. Ele fornece um conjunto de projetos, ferramentas e recursos que facilitam a construção de aplicações modernas, desde aplicações Web e APIs REST até sistemas distribuídos, aplicações seguras, soluções em nuvem e sistemas orientados a dados.

Para quem está começando, é importante compreender que **Spring não é uma única tecnologia**.

O Spring é um **ecossistema formado por diversos projetos**, cada um destinado a resolver determinados problemas do desenvolvimento de software.

Neste material, o estudo será realizado de forma progressiva, partindo dos conceitos fundamentais e avançando para aplicações Web, persistência de dados, segurança e computação em nuvem.

A proposta é compreender primeiro **como as partes se relacionam** e, posteriormente, aprofundar a implementação de cada uma delas.

---

# 2. O que é o Spring?

O Spring é um ecossistema para desenvolvimento de aplicações Java baseado em conceitos como:

* Inversão de Controle (IoC);
* Injeção de Dependências (DI);
* desenvolvimento modular;
* separação de responsabilidades;
* configuração de aplicações;
* desenvolvimento Web;
* acesso a dados;
* segurança;
* integração entre sistemas;
* aplicações distribuídas.

Um dos principais objetivos do Spring é reduzir a complexidade necessária para desenvolver e manter aplicações Java.

Em vez de uma aplicação concentrar todas as suas responsabilidades em um único local, o Spring permite organizar a aplicação em componentes com responsabilidades específicas.

Uma aplicação pode, por exemplo, possuir componentes responsáveis por:

```text
Receber requisições
       ↓
Processar regras de negócio
       ↓
Acessar dados
       ↓
Aplicar regras de segurança
       ↓
Retornar respostas
```

Essa organização facilita a manutenção, os testes e a evolução do sistema.

---

# 3. Spring não é apenas Spring Framework

Uma das primeiras dificuldades encontradas por quem começa a estudar Spring é entender a quantidade de nomes existentes.

É comum encontrar termos como:

* Spring Framework;
* Spring Boot;
* Spring MVC;
* Spring Data;
* Spring Data JPA;
* Spring Security;
* Spring Cloud;
* Spring Batch;
* Spring Integration;
* Spring AI;
* Spring Modulith.

Esses nomes não representam simplesmente versões diferentes do mesmo software.

Eles fazem parte de um **ecossistema**.

Uma forma simples de visualizar isso é:

```text
                         SPRING
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
     Spring Boot       Spring MVC       Spring Data
        │                  │                  │
        │                  │                  ▼
        │                  │              Data JPA
        │                  │
        │                  ▼
        │                Web/API
        │
        ├──────────────► Security
        │
        └──────────────► Cloud
```

Cada projeto possui uma finalidade diferente, mas eles podem trabalhar juntos dentro de uma mesma aplicação.

---

# 4. Por que estudar Spring de forma progressiva?

Uma aplicação Spring pode envolver muitas tecnologias.

Se todas forem apresentadas simultaneamente, o iniciante pode encontrar dificuldades para compreender qual é a responsabilidade de cada componente.

Por isso, este material segue uma evolução conceitual:

```text
Spring
  ↓
Spring Boot
  ↓
Spring MVC
  ↓
Spring Data JPA
  ↓
Spring Security
  ↓
Spring Cloud
```

Essa sequência pode ser entendida como uma evolução natural de uma aplicação.

Primeiro aprendemos a **construir a aplicação**.

Depois aprendemos a **receber requisições e disponibilizar APIs**.

Em seguida aprendemos a **persistir informações**.

Depois aprendemos a **proteger a aplicação**.

Por fim, estudamos como lidar com **sistemas distribuídos e computação em nuvem**.

---

# 5. A evolução de uma aplicação Spring

Imagine inicialmente uma aplicação Java simples.

Ela precisa realizar alguma atividade de negócio.

Com Spring Boot, podemos estruturar essa aplicação.

Depois podemos disponibilizar seus recursos através de uma API.

Posteriormente podemos armazenar os dados em um banco de dados.

Depois podemos proteger os recursos.

Finalmente, se o sistema crescer, podemos utilizar conceitos de aplicações distribuídas.

A evolução pode ser representada assim:

```text
                    APLICAÇÃO JAVA
                          │
                          ▼
                   SPRING BOOT
                          │
                          ▼
                    SPRING MVC
                          │
                          ▼
                     API REST
                          │
                          ▼
                  SPRING DATA JPA
                          │
                          ▼
                    BANCO DE DADOS
                          │
                          ▼
                  SPRING SECURITY
                          │
                          ▼
                     SPRING CLOUD
```

Cada etapa adiciona uma nova capacidade à aplicação.

---

# 6. Spring Boot

O **Spring Boot** facilita a criação, configuração e execução de aplicações Spring.

Uma das principais características do Spring Boot é reduzir a quantidade de configurações que o desenvolvedor precisa realizar manualmente.

Ele utiliza mecanismos como:

* configuração automática;
* gerenciamento de dependências;
* starters;
* servidor Web embutido;
* configuração baseada em convenções.

Por isso, o Spring Boot costuma ser a porta de entrada para o desenvolvimento moderno utilizando Spring.

A ideia principal pode ser resumida como:

```text
Spring Framework
       +
Configurações
       +
Dependências
       +
Infraestrutura
       ↓
Spring Boot
       ↓
Aplicação Spring
```

O objetivo não é substituir o Spring Framework.

O Spring Boot facilita a utilização do ecossistema Spring.

---

# 7. Spring MVC

Depois de compreender o funcionamento básico do Spring Boot, o próximo passo é entender como uma aplicação recebe requisições.

É nesse contexto que aparece o **Spring MVC**.

MVC significa:

**Model — View — Controller**

No desenvolvimento de APIs REST, o componente mais importante inicialmente será o **Controller**, responsável por receber as requisições HTTP e encaminhá-las para o processamento adequado.

Podemos visualizar:

```text
Cliente
   │
   │ HTTP Request
   ▼
Spring MVC
   │
   ▼
Controller
   │
   ▼
Processamento
   │
   ▼
HTTP Response
   │
   ▼
Cliente
```

Dessa forma, o Spring MVC fornece a infraestrutura necessária para que a aplicação trabalhe com requisições e respostas HTTP.

---

# 8. API REST

Uma aplicação Spring pode disponibilizar seus recursos por meio de uma **API REST**.

Uma API permite que outros sistemas, aplicações Web, aplicativos móveis ou outros clientes se comuniquem com a aplicação.

Por exemplo:

```text
Cliente
   │
   │ HTTP
   ▼
API REST
   │
   ├── consultar dados
   ├── cadastrar dados
   ├── alterar dados
   └── excluir dados
```

As operações normalmente estão associadas aos métodos HTTP:

```text
GET       → consultar
POST      → criar
PUT       → atualizar
PATCH     → atualizar parcialmente
DELETE    → excluir
```

Nesse momento, a aplicação começa a funcionar como um serviço que pode ser consumido por diferentes clientes.

---

# 9. Swagger e OpenAPI

Quando uma API começa a possuir vários endpoints, surge um novo problema:

> Como saber quais recursos a API disponibiliza?

Imagine uma API com dezenas de operações.

O desenvolvedor precisa conhecer:

* quais endpoints existem;
* quais métodos HTTP utilizar;
* quais parâmetros devem ser enviados;
* quais informações devem ser retornadas;
* quais códigos HTTP podem ocorrer;
* quais recursos exigem autenticação.

É nesse contexto que entram **OpenAPI e Swagger**.

---

# 10. O que é OpenAPI?

O **OpenAPI** é uma especificação utilizada para descrever APIs.

Podemos pensar no OpenAPI como um **contrato de descrição da API**.

Ele permite representar informações como:

```text
Endpoint
Método HTTP
Parâmetros
Dados de entrada
Dados de saída
Respostas
Autenticação
```

Por exemplo, conceitualmente:

```text
API
 │
 ├── GET /alunos
 ├── GET /alunos/{id}
 ├── POST /alunos
 ├── PUT /alunos/{id}
 └── DELETE /alunos/{id}
```

O OpenAPI pode descrever cada uma dessas operações.

---

# 11. E o que é Swagger?

Swagger é o nome associado a um conjunto de ferramentas utilizado no ecossistema de documentação e interação com APIs.

Um dos componentes mais conhecidos é o **Swagger UI**.

O Swagger UI apresenta a documentação da API em uma interface visual.

Em vez de consultar apenas arquivos ou documentos técnicos, o desenvolvedor pode visualizar os endpoints de maneira organizada.

Conceitualmente:

```text
Spring
  │
  ▼
API REST
  │
  ▼
OpenAPI
  │
  ▼
Swagger UI
  │
  ▼
Documentação visual
```

---

# 12. Swagger não é um módulo do Spring

Esta é uma distinção importante para quem está começando.

Swagger não deve ser entendido simplesmente como:

```text
Spring
 ├── Boot
 ├── MVC
 ├── JPA
 ├── Security
 └── Swagger
```

Uma representação conceitualmente mais correta é:

```text
Spring
 ├── Spring Boot
 ├── Spring MVC
 ├── Spring Data
 ├── Spring Security
 └── Spring Cloud

API
 └── OpenAPI / Swagger

Integração
 └── springdoc-openapi
```

O **springdoc-openapi** realiza a integração entre aplicações Spring e a documentação OpenAPI/Swagger.

Assim, uma aplicação Spring pode ter seus endpoints descritos e apresentados pelo Swagger UI.

---

# 13. Como Spring MVC e Swagger se relacionam?

Essa é uma das principais integrações deste material.

O Spring MVC disponibiliza os endpoints.

O OpenAPI descreve esses endpoints.

O Swagger UI apresenta essa descrição.

Podemos visualizar:

```text
                    SPRING MVC
                         │
                         ▼
                    Controller
                         │
                         ▼
                     Endpoint
                         │
                         ▼
                  springdoc-openapi
                         │
                         ▼
                      OpenAPI
                         │
                         ▼
                    Swagger UI
```

Portanto:

> **Spring MVC cria a API; OpenAPI descreve a API; Swagger UI apresenta e permite interagir com essa documentação.**

Essa relação será utilizada novamente nos estudos de segurança e persistência de dados.

---

# 14. Spring Data JPA

Depois de aprender a disponibilizar uma API, surge outra necessidade:

> Onde os dados serão armazenados?

Uma aplicação real normalmente precisa trabalhar com algum mecanismo de persistência.

É nesse contexto que entra o **Spring Data JPA**.

A arquitetura passa a ser:

```text
Cliente
   │
   ▼
Controller
   │
   ▼
Service
   │
   ▼
Repository
   │
   ▼
JPA / Hibernate
   │
   ▼
Banco de Dados
```

O Spring Data simplifica o desenvolvimento da camada responsável pelo acesso aos dados.

O JPA fornece uma especificação para persistência de objetos Java em bancos de dados relacionais, enquanto implementações como Hibernate realizam o trabalho correspondente.

---

# 15. API + Swagger + Data JPA

Agora temos três partes trabalhando juntas:

```text
                    Swagger UI
                         │
                         ▼
                      API REST
                         │
                         ▼
                    Controller
                         │
                         ▼
                      Service
                         │
                         ▼
                     Repository
                         │
                         ▼
                    Data JPA
                         │
                         ▼
                     Database
```

Observe que o Swagger não acessa diretamente o banco de dados.

Ele interage com a **API**.

A API, por sua vez, utiliza as camadas responsáveis pela lógica de negócio e pela persistência.

Essa distinção é fundamental para compreender a arquitetura de uma aplicação.

---

# 16. Spring Security

Depois que a aplicação consegue:

* receber requisições;
* disponibilizar APIs;
* processar regras de negócio;
* acessar banco de dados;

surge uma nova pergunta:

> Quem pode acessar cada recurso?

É nesse momento que entra o **Spring Security**.

Ele fornece mecanismos para autenticação e autorização.

A arquitetura passa a ser:

```text
Cliente
   │
   ▼
Spring Security
   │
   ▼
Controller
   │
   ▼
Service
   │
   ▼
Repository
   │
   ▼
Banco de Dados
```

A segurança passa a fazer parte do fluxo de acesso à aplicação.

---

# 17. Autenticação e autorização

É importante separar dois conceitos.

### Autenticação

Responde:

> **Quem é você?**

Exemplos:

```text
Usuário
Senha
Token
Certificado
```

### Autorização

Responde:

> **O que você pode fazer?**

Por exemplo:

```text
Administrador
    → cadastrar usuários

Professor
    → consultar alunos

Aluno
    → consultar seus próprios dados
```

Podemos representar:

```text
Usuário
   │
   ▼
Autenticação
   │
   ▼
Identidade
   │
   ▼
Autorização
   │
   ▼
Recurso da API
```

---

# 18. Swagger + Spring Security

Quando a aplicação passa a utilizar segurança, o Swagger continua sendo útil.

O fluxo passa a ser:

```text
                    Swagger UI
                         │
                         ▼
                  Autenticação
                         │
                         ▼
                    Token
                         │
                         ▼
                 Spring Security
                         │
                    autorizado?
                    /         \
                  não         sim
                  │            │
                  ▼            ▼
                acesso      Controller
                negado          │
                                ▼
                             Service
                                │
                                ▼
                           Data JPA
```

Assim, o Swagger pode ser utilizado durante o desenvolvimento para testar endpoints que possuem mecanismos de autenticação e autorização.

É importante compreender:

> **Swagger não realiza a segurança da aplicação.**

Quem controla o acesso é o **Spring Security**.

O Swagger apenas fornece uma interface para documentar e interagir com a API.

---

# 19. JWT

Uma das tecnologias que pode ser estudada junto ao Spring Security é o **JWT — JSON Web Token**.

Uma representação simplificada do processo é:

```text
Usuário
   │
   ▼
Login
   │
   ▼
Autenticação
   │
   ▼
JWT
   │
   ▼
Requisições futuras
   │
   ▼
Spring Security
   │
   ▼
API
```

O JWT permite transportar informações relacionadas à identidade e autorização em um token assinado.

No estudo do Spring Security, o JWT deve ser apresentado depois que o aluno compreender autenticação e autorização.

---

# 20. Spring Cloud

Até aqui, podemos imaginar uma aplicação:

```text
             Uma aplicação
                  │
       ┌──────────┼──────────┐
       ▼          ▼          ▼
      API       Dados     Segurança
```

Entretanto, sistemas maiores podem ser divididos em vários serviços.

Por exemplo:

```text
                 Sistema
                    │
       ┌────────────┼────────────┐
       ▼            ▼            ▼
  Serviço      Serviço       Serviço
  Usuários     Produtos      Pedidos
```

Agora aparecem novos problemas:

* comunicação entre serviços;
* configuração distribuída;
* descoberta de serviços;
* roteamento;
* tolerância a falhas;
* gerenciamento de aplicações distribuídas.

É nesse cenário que o **Spring Cloud** passa a fazer sentido.

---

# 21. Spring Cloud e microsserviços

Uma arquitetura distribuída pode ser representada assim:

```text
                       Cliente
                          │
                          ▼
                     API Gateway
                          │
             ┌────────────┼────────────┐
             ▼            ▼            ▼
        Usuários       Produtos       Pedidos
             │            │            │
             └────────────┼────────────┘
                          ▼
                     Infraestrutura
```

O Spring Cloud disponibiliza projetos destinados a problemas comuns encontrados em sistemas distribuídos.

Portanto, o aluno não deve começar o estudo de Spring Cloud antes de compreender uma aplicação Spring tradicional.

A sequência é importante:

```text
Aplicação monolítica
        ↓
API REST
        ↓
Banco de dados
        ↓
Segurança
        ↓
Problemas de escala/distribuição
        ↓
Microsserviços
        ↓
Spring Cloud
```

---

# 22. A arquitetura completa estudada neste material

Ao concluir os módulos principais, o aluno deverá ser capaz de visualizar uma aplicação aproximadamente assim:

```text
                           CLIENTE
                              │
                              ▼
                         HTTP / HTTPS
                              │
                              ▼
                       SPRING SECURITY
                              │
                              ▼
                         SPRING MVC
                              │
                              ▼
                         CONTROLLER
                              │
                              ▼
                           SERVICE
                              │
                              ▼
                       SPRING DATA JPA
                              │
                              ▼
                           DATABASE
```

E paralelamente:

```text
                         API REST
                            │
                            ▼
                     OpenAPI / Swagger
                            │
                            ▼
                       Swagger UI
```

Em uma arquitetura distribuída:

```text
                         CLIENTE
                            │
                            ▼
                       API GATEWAY
                            │
             ┌──────────────┼──────────────┐
             ▼              ▼              ▼
         Serviço A      Serviço B      Serviço C
             │              │              │
             └──────────────┼──────────────┘
                            ▼
                       Spring Cloud
```

---

# 23. Módulos deste repositório

Este diretório está organizado inicialmente em cinco áreas principais.

## Spring Boot

Estudo da criação, configuração e execução de aplicações Spring.

```text
spring/boot/
```

## Spring MVC

Estudo do desenvolvimento Web, HTTP, Controllers e APIs.

```text
spring/mvc/
```

## Spring Data JPA

Estudo da persistência de dados utilizando JPA e o ecossistema Spring Data.

```text
spring/data_jpa/
```

## Spring Security

Estudo de autenticação, autorização, proteção de APIs e mecanismos de segurança.

```text
spring/security/
```

## Spring Cloud

Estudo de aplicações distribuídas, microsserviços e recursos relacionados à computação em nuvem.

```text
spring/cloud/
```

---

# 24. Ordem recomendada de estudo

Para quem nunca estudou Spring, recomenda-se seguir esta ordem:

```text
01 → Spring e seus conceitos fundamentais

02 → Spring Boot

03 → Spring MVC

04 → APIs REST

05 → OpenAPI / Swagger

06 → Spring Data JPA

07 → Spring Security

08 → JWT

09 → Spring Cloud
```

Essa sequência não significa que todos os projetos Spring precisem ser utilizados simultaneamente.

A finalidade é construir gradualmente o conhecimento necessário para compreender aplicações cada vez mais complexas.

---

# 25. Uma visão simples para quem está começando

Se você está vendo Spring pela primeira vez, tente memorizar inicialmente apenas esta ideia:

```text
Spring Boot
     ↓
cria e configura a aplicação

Spring MVC
     ↓
recebe requisições HTTP

Controller
     ↓
recebe a requisição

Service
     ↓
executa a regra de negócio

Spring Data JPA
     ↓
acessa os dados

Spring Security
     ↓
protege os recursos

Swagger/OpenAPI
     ↓
documenta e permite testar a API

Spring Cloud
     ↓
auxilia na construção de sistemas distribuídos
```

Não é necessário compreender tudo de uma vez.

O objetivo deste material é justamente permitir que cada conceito seja aprendido no momento em que ele se torna necessário.

---

# 26. O princípio fundamental

O mais importante ao estudar Spring não é decorar anotações ou configurações.

É compreender **responsabilidades**.

Uma aplicação bem estruturada procura responder:

```text
Quem recebe a requisição?
        ↓
Controller

Quem executa a regra de negócio?
        ↓
Service

Quem acessa os dados?
        ↓
Repository

Quem protege o acesso?
        ↓
Security

Quem documenta a API?
        ↓
OpenAPI / Swagger

Quem ajuda a estruturar sistemas distribuídos?
        ↓
Spring Cloud
```

Quando essas responsabilidades estão claras, os códigos e as configurações passam a fazer muito mais sentido.

---

# 27. Objetivo deste repositório

Este diretório tem como objetivo apresentar o ecossistema Spring de maneira **progressiva, didática e integrada**, partindo dos conceitos fundamentais e avançando gradualmente para aplicações mais complexas.

A proposta é que o estudante não apenas aprenda a utilizar determinadas ferramentas, mas compreenda:

* por que cada tecnologia existe;
* qual problema ela resolve;
* como ela se relaciona com as demais;
* em qual momento deve ser utilizada;
* quais responsabilidades pertencem a cada camada;
* como uma aplicação Spring evolui ao longo do seu desenvolvimento.

O estudo parte de uma aplicação simples e evolui progressivamente até conceitos relacionados a APIs, persistência, segurança e sistemas distribuídos.

---

## 28. Mapa conceitual

```text
                         ECOSSISTEMA SPRING
                                  │
                                  ▼
                           SPRING BOOT
                                  │
                                  ▼
                           SPRING MVC
                                  │
                                  ▼
                              API REST
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
                    ▼                           ▼
              OpenAPI / Swagger          Spring Security
                    │                           │
                    ▼                           ▼
               Swagger UI                    JWT
                    │                           │
                    └─────────────┬─────────────┘
                                  │
                                  ▼
                           SPRING DATA JPA
                                  │
                                  ▼
                             DATABASE
                                  │
                                  ▼
                           SPRING CLOUD
                                  │
                                  ▼
                       SISTEMAS DISTRIBUÍDOS
```

---

## Referências

* Spring — [https://spring.io/](https://spring.io/)
* Spring Boot — [https://spring.io/projects/spring-boot](https://spring.io/projects/spring-boot)
* Spring Framework — [https://spring.io/projects/spring-framework](https://spring.io/projects/spring-framework)
* Spring MVC — [https://docs.spring.io/spring-framework/reference/web/webmvc.html](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
* Spring Data — [https://spring.io/projects/spring-data](https://spring.io/projects/spring-data)
* Spring Security — [https://spring.io/projects/spring-security](https://spring.io/projects/spring-security)
* Spring Cloud — [https://spring.io/projects/spring-cloud](https://spring.io/projects/spring-cloud)
* OpenAPI — [https://www.openapis.org/](https://www.openapis.org/)
* Swagger — [https://swagger.io/](https://swagger.io/)
* Springdoc OpenAPI — [https://springdoc.org/](https://springdoc.org/)

ofundariam cada assunto.

