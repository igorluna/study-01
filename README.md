```mermaid
flowchart LR

    S1["Semana 1<br/>Clean Code<br/>Code Review"]
    S2["Semana 2<br/>Arquitetura"]
    S3["Semana 3<br/>Design Patterns"]
    S4["Semana 4<br/>Testes"]
    S5["Semana 5<br/>EF Core + SQL"]
    S6["Semana 6<br/>APIs + Segurança<br/>Observabilidade"]
    S7["Semana 7<br/>CI/CD + Qualidade"]
    S8["Semana 8<br/>Liderança Técnica"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8

    classDef done fill:#90EE90,stroke:#333,stroke-width:2px;
    classDef current fill:#FFD966,stroke:#333,stroke-width:3px;
    classDef pending fill:#F5F5F5,stroke:#999,stroke-width:1px;

    class S1 current;
    class S2,S3,S4,S5,S6,S7,S8 pending;
```

# Plano de Estudos — Senior .NET Developer / Code Quality Lead

## Objetivo

Preparação focada para a vaga de **Senior .NET Developer / Code Quality Lead**, com ênfase em qualidade de código, liderança técnica, arquitetura, testes e boas práticas de engenharia.

---

# Semana 1 — Clean Code e Code Review

## Objetivos

- Identificar problemas de qualidade de código
- Aprimorar habilidades de revisão de código
- Reduzir complexidade e melhorar legibilidade

## Estudar

- Clean Code
- Code Smells
- Refactoring
- Naming Conventions
- Complexidade Ciclomática

## Exercícios

Escolha um projeto antigo e:

- Refatore nomes de classes, métodos e variáveis
- Extraia métodos longos
- Remova duplicação
- Reduza acoplamento

## Resultado Esperado

Ser capaz de conduzir code reviews com feedback objetivo e construtivo.

---

# Semana 2 — Arquitetura

## Objetivos

- Consolidar fundamentos arquiteturais
- Separar responsabilidades corretamente

## Estudar

- Clean Architecture
- Onion Architecture
- Vertical Slice Architecture
- CQRS
- Mediator Pattern

## Projeto

Criar uma API contendo:

- Customers
- Products
- Orders

Estrutura:

- Domain
- Application
- Infrastructure
- API

## Resultado Esperado

Entender claramente dependências, limites e responsabilidades das camadas.

---

# Semana 3 — Design Patterns

## Objetivos

Aprender quando utilizar padrões e quando evitá-los.

## Estudar

- Strategy
- Factory
- Decorator
- Repository
- Specification
- Adapter
- Facade

## Exercícios

Implementar pelo menos três padrões em um projeto de exemplo.

## Resultado Esperado

Saber justificar a escolha de um padrão baseado no problema.

---

# Semana 4 — Testes

## Objetivos

Melhorar testabilidade e cobertura.

## Estudar

- xUnit
- Moq
- FluentAssertions
- Integration Tests

## Aprender

Diferença entre:

- Unit Tests
- Integration Tests
- End-to-End Tests

## Projeto

Implementar:

- Testes unitários
- Testes de integração
- Cobertura mínima de 80%

## Resultado Esperado

Criar testes confiáveis e de fácil manutenção.

---

# Semana 5 — Entity Framework e SQL

## Objetivos

Melhorar performance e acesso a dados.

## Entity Framework

- Tracking vs NoTracking
- Includes
- Projection
- Transactions
- Performance

## SQL

- Índices
- Execution Plans
- Locks
- Deadlocks
- N+1 Queries

## Exercícios

Identificar gargalos e otimizar consultas.

## Resultado Esperado

Tomar decisões conscientes sobre acesso a dados.

---

# Semana 6 — APIs, Segurança e Observabilidade

## APIs

- Versionamento
- Swagger
- Rate Limiting

## Segurança

- JWT
- OAuth
- Claims
- Secrets Management

## Observabilidade

- Serilog
- Structured Logging
- OpenTelemetry
- Correlation IDs

## Resultado Esperado

Projetar APIs seguras e observáveis.

---

# Semana 7 — CI/CD e Qualidade

## Estudar

- GitHub Actions
- Azure DevOps
- SonarQube

## Aprender

- Quality Gates
- Coverage Gates
- Security Scans
- Pull Request Policies

## Exercício

Criar pipeline contendo:

1. Build
2. Testes
3. Coverage
4. Static Analysis

## Resultado Esperado

Automatizar validações de qualidade.

---

# Semana 8 — Liderança Técnica

## Objetivos

Preparação para atuar como Code Quality Lead.

## Produzir

### Coding Standards

- Convenções C#
- Convenções de APIs
- Convenções de testes
- Convenções de logging
- Convenções de tratamento de exceções

### Processos

- Pull Request Guidelines
- Definition of Done
- Branch Strategy
- Review Checklist

## Resultado Esperado

Ser capaz de elevar a qualidade técnica de todo o time.

---

# Recursos Recomendados

## Livros

- Clean Code — Robert C. Martin
- Clean Architecture — Robert C. Martin
- Refactoring — Martin Fowler
- Design Patterns (GoF)

## Referências

- Microsoft Learn .NET Architecture Center
- ASP.NET Core Best Practices
- xUnit Documentation
- FluentAssertions Documentation
- SonarQube Documentation

---

# Plano Intensivo de 30 Dias

Caso tenha apenas um mês:

1. Clean Architecture
2. Refactoring
3. xUnit + Moq + FluentAssertions
4. Code Review
5. SonarQube
6. GitHub Actions
7. Logging + OpenTelemetry
8. Entity Framework Performance

Esses tópicos cobrem a maior parte das competências exigidas para uma posição de Senior .NET Developer / Code Quality Lead.
