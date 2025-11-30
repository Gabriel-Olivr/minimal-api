# API de Gestão de Veículos

Projeto de API RESTful desenvolvido utilizando **ASP.NET Core Minimal APIs** com **.NET 9**. O sistema oferece um backend leve e performático para gerenciamento de frota de veículos e controle de acesso de administradores.

## Tecnologias Utilizadas

* **C# / .NET 9**: Framework principal.
* **Entity Framework Core**: ORM para comunicação com o banco de dados.
* **MySQL (via XAMPP)**: Banco de dados relacional.
* **Swagger (OpenAPI)**: Documentação e testes interativos da API.
* **Padrão Repository/Service**: Arquitetura para separação de responsabilidades.

##  Funcionalidades

### 👤 Administradores
* **Login**: Autenticação segura para administradores do sistema.

### 🚗 Veículos (CRUD Completo)
* **Cadastrar (POST)**: Adiciona novos veículos à base de dados.
* **Listar (GET)**: Listagem de veículos com **paginação** (10 itens por página) para otimização de performance.
* **Buscar por ID (GET)**: Consulta detalhada de um veículo específico.
* **Atualizar (PUT)**: Atualização de informações de veículos existentes.
* **Deletar (DELETE)**: Remoção de veículos do sistema.

## Configuração e Instalação

### Pré-requisitos
1.  **.NET SDK** (Versão 9.0 ou superior).
2.  **XAMPP** (Para o servidor MySQL).

### Passo a Passo

1.  **Iniciar o Banco de Dados**:
    * Abra o **XAMPP Control Panel**.
    * Inicie o serviço **MySQL** (Start).
    * *Nota: O projeto está configurado para conectar sem senha (padrão do XAMPP) na porta 3306.*

2.  **Configurar a Aplicação**:
    Verifique se o arquivo `appsettings.json` contém a string de conexão correta:
    ```json
    "ConnectionStrings": {
      "mysql": "Server=localhost;Port=3306;Database=minimal_api;Uid=root;Pwd=;"
    }
    ```

3.  **Criar o Banco de Dados (Migrations)**:
    Abra o terminal na pasta do projeto e execute:
    ```bash
    dotnet ef database update
    ```

4.  **Executar o Projeto**:
    ```bash
    dotnet watch run
    ```

5.  **Testar**:
    Acesse o Swagger para testar as requisições:
    `http://localhost:5203/swagger`

## 📚 Estrutura da API

A documentação completa dos endpoints pode ser visualizada através da interface do Swagger ao rodar a aplicação.

---
*Desenvolvido por Gabriel Oliveira.*

## Redes Sociais

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-000?style=for-the-badge&logo=linkedin&logoColor=30A3DC)](https://www.linkedin.com/in/gabriel-oliveira-773743346/) 
[![Github](https://img.shields.io/badge/GitHub-000?style=for-the-badge&logo=github&logoColor=30A3DC)](https://github.com/Gabriel-Olivr) 
[![DIO](https://img.shields.io/badge/-DIO-000?style=for-the-badge&logoColor=30A3DC)](https://web.dio.me/users/gabrielolivr_16?tab=achievements)