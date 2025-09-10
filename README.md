# ServeRest - Automação de Testes de API

## 📌 Visão Geral

Este projeto contém testes automatizados da API [ServeRest](https://serverest.dev/#/), implementados em **Postman** e executados via **Newman**.
O objetivo é validar os endpoints de **usuários (CRUD)** e **login**.

---

## 📂 Estrutura

```
.
├── Collection-Postman-ServeRest.json          # Collection original (Postman)
├── ServeRest-Automacao.Newman_collection.json # Collection ajustada para Newman
├── ServeRest-Automacao.Newman_environment.json# Environment para Newman
├── reports/                                   # Relatórios de execução
├── package.json                               # Dependências do projeto
└── README.md                                  # Documentação
```

---

## ⚙️ Pré-requisitos

* Node.js 18+
* Dependências instaladas:

  ```bash
  npm install
  ```

---

## ▶️ Executando os Testes

Rodar a collection ajustada para Newman:

```bash
npm test
```

Ou diretamente com o Newman:

```bash
newman run ServeRest-Automacao.Newman_collection.json \
  --environment ServeRest-Automacao.Newman_environment.json \
  --reporters cli,html \
  --reporter-html-export reports/report.html
```

O relatório será salvo em `reports/report.html`.

---

## ✅ Casos de Teste

* Criar usuário
* Buscar lista de usuários
* Buscar usuário por ID
* Editar usuário
* Excluir usuário
* Login (válido e inválido)
* Validações de status code e mensagens da API

---

## 🔧 Melhorias Futuras

* Centralizar a criação de usuário em uma request de **setup**.
* Adicionar testes de erros (duplicidade, ID inexistente, rate limit, entre outros...).