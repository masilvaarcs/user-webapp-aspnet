# User WebApp - ASP.NET Core

Aplicação web com **Razor Pages** (.NET 8) que consome uma API REST para gerenciamento de usuários (CRUD).

## Funcionalidades

- Listagem de usuários
- Criação de novo usuário
- Edição de usuário existente
- Exclusão de usuário

## Stack

- ASP.NET Core 8.0 (Razor Pages)
- HttpClient para consumo de API
- Bootstrap

## Como executar

```bash
dotnet run
```

A aplicação consome a API `SimpleUserOrderAPI` (porta 5223 por padrão).

## Estrutura

```
├── Models/User.cs              # Modelo de dados
├── Services/ApiService.cs      # Cliente HTTP para API
├── Pages/                      # Razor Pages (Index, Create, Edit, Delete)
├── Program.cs                  # Configuração da aplicação
└── README.md
```

## Autor

**Marcos Silva** — [LinkedIn](https://www.linkedin.com/in/marcosprogramador/)

## 📸 Evidências

<p align="center">
  <img src="docs/evidencia-card.svg" alt="Evidência do projeto" width="840">
</p>

