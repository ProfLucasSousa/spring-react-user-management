# Sistema de Cadastro de Usuários

Aplicação web full-stack para gerenciamento de cadastro de usuários, desenvolvida com Java Spring Boot no backend e React no frontend.

## 📋 Sobre o Projeto

Este projeto demonstra a implementação de uma aplicação web completa com as seguintes funcionalidades:

- Cadastro de novos usuários
- Listagem de usuários cadastrados
- Validação de dados
- Integração entre frontend e backend via API REST

## 🚀 Tecnologias Utilizadas

### Backend

- **Java 17**
- **Spring Boot 3.4.0**
- **Spring Data JPA** - Persistência de dados
- **Spring Validation** - Validação de dados
- **MySQL** - Banco de dados relacional
- **Lombok** - Redução de código boilerplate
- **Maven** - Gerenciamento de dependências

### Frontend

- **React 18.3.1**
- **Vite 6.0.1** - Build tool e dev server
- **Axios 1.7.9** - Cliente HTTP
- **React Router DOM 7.0.2** - Roteamento
- **Bootstrap 5.3.3** - Framework CSS
- **Lucide React** - Ícones

## 📁 Estrutura do Projeto

```bash
.
├── cadastro-back/          # Backend Spring Boot
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/fiap/cadastro/
│   │   │   │   ├── controller/    # Controllers REST
│   │   │   │   ├── model/         # Entidades JPA
│   │   │   │   ├── repository/    # Repositórios
│   │   │   │   └── service/       # Lógica de negócio
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   └── test/
│   └── pom.xml
│
└── cadastro-front/         # Frontend React
    ├── src/
    │   ├── components/     # Componentes React
    │   ├── services/       # Serviços API
    │   └── styles/         # Estilos CSS
    ├── package.json
    └── vite.config.js
```

## 🔧 Pré-requisitos

- **Java JDK 17** ou superior
- **Maven 3.6+**
- **Node.js 16+** e npm
- **MySQL 8.0+**

## 💾 Configuração do Banco de Dados

1. Crie o banco de dados MySQL:

```sql
CREATE DATABASE cadastros;
```

2. Configure as credenciais no arquivo `cadastro-back/src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/cadastros
spring.datasource.username=root
spring.datasource.password=SUA_SENHA_AQUI
```

## 🎯 Como Executar

### Backend

1. Navegue até o diretório do backend:

```bash
cd cadastro-back
```

2. Execute o projeto com Maven:

```bash
./mvnw spring-boot:run
```

Ou no Windows:

```bash
mvnw.cmd spring-boot:run
```

O servidor backend estará disponível em `http://localhost:8080`

### Frontend

1. Em outro terminal, navegue até o diretório do frontend:

```bash
cd cadastro-front
```

2. Instale as dependências:

```bash
npm install
```

3. Execute o servidor de desenvolvimento:

```bash
npm run dev
```

A aplicação frontend estará disponível em `http://localhost:5173`

## 📡 API Endpoints

### Usuários

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/usuarios` | Lista todos os usuários |
| POST | `/api/usuarios` | Cria um novo usuário |

### Exemplo de Requisição POST

```json
{
  "nome": "João Silva",
  "email": "joao@email.com",
  "senha": "senha123"
}
```

## 🎨 Funcionalidades

### Cadastro de Usuários

- Formulário de cadastro com validação
- Campos: nome, email e senha
- Validação de email único
- Feedback visual de erros

### Listagem de Usuários

- Exibição de todos os usuários cadastrados
- Interface responsiva com Bootstrap
- Ícones intuitivos com Lucide React

## ⚙️ Configurações Adicionais

### Porta do Servidor Backend

O backend roda na porta `8080` por padrão. Para alterar, modifique em `application.properties`:

```properties
server.port=NOVA_PORTA
```

### CORS

O backend está configurado para aceitar requisições do frontend em `http://localhost:5173`. Para alterar, modifique a anotação `@CrossOrigin` no `UsuarioController.java`.

## 🛠️ Scripts Disponíveis

### Backend

```bash
./mvnw clean install    # Compila o projeto
./mvnw test            # Executa os testes
./mvnw spring-boot:run # Inicia a aplicação
```

### Frontend

```bash
npm run dev      # Modo desenvolvimento
npm run build    # Build para produção
npm run preview  # Preview do build
npm run lint     # Verifica o código
```

## 📝 Modelo de Dados

### Usuário

```java
{
  "id": Long,
  "nome": String (obrigatório),
  "email": String (obrigatório, único, formato email),
  "senha": String (obrigatório)
}
```

## 🔐 Validações

- **Nome**: Campo obrigatório
- **Email**: Campo obrigatório, deve ser único e ter formato válido
- **Senha**: Campo obrigatório

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto é um projeto de demonstração para fins educacionais.

## 👥 Autor

Desenvolvido como projeto de aprendizado Full-Stack com Java, React e MySQL.

---

⭐ Se este projeto foi útil para você, considere dar uma estrela!
