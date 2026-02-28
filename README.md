# Login Auth API (Estudo)

Este projeto é uma **API de autenticação com Spring Boot e JWT**.  
O código **não foi desenvolvido do zero**, mas sim **copiado e adaptado para fins de estudo**.  
O objetivo é aprender como funciona o fluxo de autenticação com **Register, Login e endpoints protegidos**.

---

## 🚀 Funcionalidades

- **Register** (`POST /auth/register`)  
  Cria um novo usuário e retorna um token JWT.

- **Login** (`POST /auth/login`)  
  Autentica um usuário existente e retorna um token JWT.

- **Auth Info** (`GET /auth/info`)  
  Endpoint protegido que retorna informações do usuário autenticado.  
  Necessário enviar o token no header:
  Authorization: Bearer <token>


---

## 🛠️ Tecnologias utilizadas

- Java 17  
- Spring Boot  
- Spring Security  
- JWT (JSON Web Token)  
- Lombok  
- Maven  

---

## 📖 Como usar

1. Clone o repositório:
 ```bash
 git clone <url-do-repo>
```

2. Instale as dependências:
mvn install

3. Rode a aplicação:
mvn spring-boot:run


4. Teste os endpoints no Insomnia/Postman.


## ⚠️ Aviso
Este projeto é apenas para fins de aprendizado.
O código foi copiado de materiais de estudo e adaptado para prática.
Não deve ser usado em produção sem melhorias de segurança e boas práticas.


