# 🔒 FastAPI JWT Authentication API

API RESTful desenvolvida em **Python** com **FastAPI** focada em segurança, implementando registro de usuários, criptografia forte de senhas com **Bcrypt**, autenticação baseada em **JWT (JSON Web Tokens)** e proteção de rotas sensíveis.

---

## 🎯 Problema Resolvido

Aplicações web modernas exigem que partes do sistema fiquem restritas apenas a usuários autenticados. Esta API resolve esse requisito de forma segura e padronizada:
1. **Hash de Senhas:** As senhas nunca são salvas em texto plano; o `Passlib` com `Bcrypt` gera hashes irreversíveis e seguros.
2. **Tokens de Acesso (JWT):** Após o login bem-sucedido, a API emite um token digital assinado criptografadamente com tempo de expiração.
3. **Rotas Protegidas:** Endpoints sensíveis utilizam o protocolo OAuth2 Bearer para validar o token enviado no cabeçalho da requisição antes de liberar o acesso aos dados do usuário.

---

## 🛠️ Tecnologias Utilizadas

* **Python 3.10+**
* **FastAPI** — Framework web moderno e performático
* **SQLAlchemy** — ORM para mapeamento relacional
* **SQLite** — Banco de dados leve para persistência
* **Pydantic & Pydantic-Email** — Validação rigorosa de contratos e e-mails
* **Passlib [Bcrypt]** — Criptografia segura de senhas
* **Python-Jose (PyJWT)** — Geração, assinatura e decodificação de JSON Web Tokens
* **Uvicorn** — Servidor ASGI

---

## 📂 Estrutura do Projeto

```text
fastapi-jwt-auth/
├── database.py         # Configuração do banco SQLite e sessão
├── models.py           # Modelo ORM da tabela de usuários
├── schemas.py          # Contratos Pydantic (UserCreate, Token, UserResponse)
├── auth.py             # Lógica de hash, verificação, geração de JWT e dependência get_current_user
├── main.py             # Endpoints /register, /login e /users/me
├── requirements.txt    # Dependências do projeto
└── README.md           # Documentação técnica
🚀 Como Executar LocalmenteClone o repositório:Bashgit clone [https://github.com/dlorodrigues/fastapi-jwt-auth.git](https://github.com/dlorodrigues/fastapi-jwt-auth.git)
cd fastapi-jwt-auth
Crie e ative o ambiente virtual:Bashpython -m venv venv
# No Windows (Git Bash):
source venv/Scripts/activate
Instale as dependências:Bashpip install -r requirements.txt
Inicie o servidor:Bashuvicorn main:app --reload
Acesse a documentação interativa (Swagger UI):Abra no navegador: http://127.0.0.1:8000/docs📌 Endpoints PrincipaisMétodoRotaDescriçãoPOST/registerCadastra um novo usuário com validação de e-mail e hash seguro da senha.POST/loginAutentica o usuário e retorna o access_token JWT.GET/users/meRota Protegida: Retorna os dados do usuário autenticado (exige Token Bearer).👨‍💻 AutorDouglas LuizDesenvolvedor Backend | Python • FastAPI • Segurança • APIs REST