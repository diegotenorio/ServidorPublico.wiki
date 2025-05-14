# 🧱 Arquitetura do Projeto

A arquitetura segue o padrão **Clean Architecture** com separação de responsabilidades:

## 📁 Camadas

- **Domain**: Entidades e regras de negócio puras (ex: `Servidor.cs`)
- **Application**: Lógica de aplicação (Commands, Queries, Handlers, Validators)
- **Infrastructure**: DbContext e persistência (ex: `AppDbContext`)
- **API**: Endpoints HTTP, Middlewares, Program.cs
- **Tests**: Testes unitários de Handlers e Validadores

## 🔄 CQRS + MediatR

- **Commands**: Ações que modificam estado (`Create`, `Update`, `Inativar`)
- **Queries**: Ações de leitura (`GetServidoresQuery`)
- **Handlers**: Executam os comandos/queries

Exemplo de fluxo:

1. Controller → `CreateServidorCommand`
2. MediatR → `CreateServidorHandler`
3. Handler salva via `AppDbContext`
4. Resultado é retornado ao Controller