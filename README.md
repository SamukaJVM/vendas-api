# vendas-api

API backend de vendas construída com Spring Boot.

> Projeto de estudo sobre uma tecnologia legada: a versão 2.4.5 do Spring Boot é usada de propósito.
>
> **Status:** em fase inicial. O projeto tem a estrutura base e as dependências configuradas, mas ainda não possui entidades, repositórios nem endpoints de negócio.

## Tecnologias

| Tecnologia | Uso |
| --- | --- |
| Java 17 | Versão alvo de compilação |
| Spring Boot 2.4.5 | Framework da aplicação |
| Spring Web | API REST (Tomcat embutido) |
| Spring Data JPA | Persistência |
| H2 | Banco em memória, usado por padrão |
| PostgreSQL | Driver incluído, ainda sem conexão configurada |
| Spring Boot Actuator | Monitoramento |
| Spring Boot DevTools | Reinício automático em desenvolvimento |
| Maven Wrapper | Build, sem precisar instalar o Maven |

## Pré-requisitos

- JDK 17 ou superior
- Git

## Como executar

```bash
git clone https://github.com/SamukaJVM/vendas-api.git
cd vendas-api
./mvnw spring-boot:run
```

No Windows, use `mvnw.cmd spring-boot:run`.

A aplicação sobe em `http://localhost:8080`.

## Endpoints disponíveis

| Endereço | Descrição |
| --- | --- |
| `/actuator/health` | Situação da aplicação |
| `/actuator/info` | Informações da aplicação |
| `/h2-console` | Console web do H2 (habilitado pelo DevTools) |

O banco H2 é recriado a cada inicialização e os dados não são mantidos. A URL JDBC para o console muda a cada execução e aparece no log, na linha `H2 console available at`.

## Build

```bash
./mvnw clean package -DskipTests
java -jar target/vendas-api-0.0.1-SNAPSHOT.jar
```

## Testes

```bash
./mvnw test
```

## Usando PostgreSQL

Para trocar o H2 pelo PostgreSQL, adicione em `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/vendas
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
```

Crie o banco `vendas` e defina as variáveis de ambiente `DB_USERNAME` e `DB_PASSWORD` antes de iniciar a aplicação.

## Estrutura

```
src
├── main
│   ├── java/vendas/api/VendasApiApplication.java
│   └── resources/application.properties
└── test
    └── java/vendas/api/VendasApiApplicationTests.java
```
