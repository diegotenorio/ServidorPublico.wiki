# 🌐 Endpoints REST

## ➕ POST `/api/servidores`
Cadastra um servidor público.

### Payload:
```json
{
  "nome": "Maria Oliveira",
  "telefone": "61999999999",
  "email": "maria@orgao.gov.br",
  "orgaoId": 1,
  "lotacaoId": 2,
  "sala": "B-201"
}
```

---

## 🔄 PUT `/api/servidores/{id}`
Atualiza os dados de um servidor existente.

---

## 🔍 GET `/api/servidores`
Lista servidores com filtros opcionais:

- `nome`
- `orgaoId`
- `lotacaoId`

---

## ❌ DELETE `/api/servidores/{id}`
Inativa (exclusão lógica) um servidor.

---

Todos os endpoints seguem boas práticas REST com status adequados: `200`, `201`, `204`, `400`, `404`, `500`.