# ✅ Testes Automatizados

O projeto possui cobertura de testes unitários nos Handlers de Commands, garantindo confiabilidade e comportamento consistente.

## 🔬 Ferramentas utilizadas

- `xUnit`
- `FluentAssertions`
- `FluentValidation.TestHelper`
- `Microsoft.EntityFrameworkCore.InMemory`

## 🧪 Testes Implementados

- ✅ Criação de servidor (`CreateServidorHandler`)
- ✅ Atualização de servidor (`UpdateServidorHandler`)
- ✅ Inativação de servidor (`InativarServidorHandler`)
- ✅ Validações com campos obrigatórios
- ✅ Verificação de persistência e comportamento

## ▶️ Como rodar localmente

```bash
dotnet test ServidorPublico.Tests
```

## 🚀 Testes em CI/CD (GitHub Actions)

Os testes rodam automaticamente a cada push ou pull request na branch `main`.

A configuração está no arquivo:
```
.github/workflows/test.yml
```

Você pode ver o status em: [Aba "Actions" do repositório](https://github.com/SEU_REPOSITORIO/actions)