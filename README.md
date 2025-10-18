# 📘 Projeto MVC - CRUD de Contatos

Este projeto é uma aplicação web desenvolvida com **ASP.NET Core MVC**, que realiza operações de **CRUD (Create, Read, Update, Delete)** para gerenciamento de uma lista de contatos. A aplicação utiliza **Entity Framework Core** para persistência de dados e banco de dados **SQL Server**.

---

## 🔧 Tecnologias Utilizadas

- ✅ ASP.NET Core MVC
- ✅ C#
- ✅ Entity Framework Core
- ✅ SQL Server
- ✅ Razor Pages
- ✅ .NET 6 ou superior

---

## ✨ Funcionalidades

- Cadastro de novos contatos
- Listagem de contatos cadastrados
- Edição e atualização de dados
- Exclusão de contatos
- Validação de formulários no frontend e backend
- Padrão arquitetural **MVC**

---

## 🗂️ Estrutura do Projeto

PROJETOMVC/
│
├── Controllers/ # Lógica de controle (ContatoController)
├── Models/ # Classes de domínio (Contato.cs)
├── Views/ # Páginas Razor (CRUD)
├── Data/ # Contexto EF Core (BancoContext)
├── wwwroot/ # Arquivos estáticos (CSS, JS, etc.)
├── appsettings.json # Configurações da aplicação e conexão
├── Program.cs # Ponto de entrada do app
└── README.md


---

## 🚀 Como Executar o Projeto

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/seu-usuario/ProjetoMVC.git


2. Acesse o diretório do projeto:
cd ProjetoMVC

3. Configure a string de conexão no appsettings.Development.json

"ConnectionStrings": {
  "DefaultConnection": "Server=SEU_SERVIDOR;Database=BancoMVC;Trusted_Connection=True;"
}

4. Crie o banco de dados com migrations:

dotnet ef database update

execute a aplicação Hot Reload:

dotnet watch run


🧠 Conceitos Aplicados

Programação orientada a objetos com C#

Separação de responsabilidades (MVC)

Injeção de dependência

Mapeamento objeto-relacional com EF Core

Validação de dados

CRUD completo com persistência em SQL Server

📌 Requisitos

.NET SDK 6.0+

SQL Server

Visual Studio Code

EF Core CLI instalado globalmente


Desenvolvido por Edielson Costa

Entre em contato: edielsoncosta.c@email.com