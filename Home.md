# 🏛️ Visão Geral do Projeto - Servidor Público API

Este projeto é uma API RESTful desenvolvida com .NET 8 para gerenciamento de servidores públicos, aplicando arquitetura limpa com CQRS, MediatR, FluentValidation, testes automatizados e suporte a Swagger + Docker.

## 🎯 Objetivo
Prover uma estrutura robusta e escalável para CRUD de servidores públicos, com separação clara de responsabilidades e qualidade garantida via testes automatizados.

## 🔧 Tecnologias Utilizadas

- **.NET 8 + Web API**
- **Entity Framework Core** com banco InMemory
- **CQRS + MediatR**
- **FluentValidation**
- **xUnit + FluentAssertions + TestHelper**
- **Swagger (UI em `/swagger`)**
- **Tratamento global de exceções**
- **GitHub Actions (CI automatizado com testes unitários)**
- **Docker (opcional)**