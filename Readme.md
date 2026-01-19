# 📊 Projeto Finanças — Full Stack (Frontend + Backend)

Este projeto foi desenvolvido com o objetivo de **consolidar conhecimentos práticos em desenvolvimento Full Stack**, simulando um cenário real de produção, desde autenticação segura até consumo de dados via views no banco de dados.

Mais do que um CRUD, o foco esteve em **resolver problemas reais** enfrentados de como simplesmente visualizar gastos com cartões bancários.

---

## 🚀 Visão Geral

A aplicação permite:

* Autenticação de usuários via **JWT**
* Consumo de dados financeiros a partir de **views no Supabase**
* Navegação por diferentes relatórios financeiros
* Frontend e backend totalmente desacoplados
* Deploy em ambiente real (Render)

---

## 🧱 Arquitetura

```text
[ Frontend (HTML + JS) ]
          |
          |  JWT + Fetch API
          v
[ Backend (Node.js + Express) ]
          |
          v
[ Supabase (PostgreSQL + Views) ]
```

### 🔹 Backend

* Node.js
* Express
* JWT para autenticação
* CORS configurado corretamente para ambiente de produção
* Supabase como backend-as-a-service (PostgreSQL)

### 🔹 Frontend

* HTML
* JavaScript puro (Fetch API)
* Renderização dinâmica de tabelas
* Gerenciamento de sessão via `localStorage`

---

## 📂 Views Utilizadas no Banco

As informações exibidas no sistema vêm das seguintes **views no Supabase**:

* `vw_gastos_por_banco`
* `vw_transacoes_recorrentes`
* `view_transacoes_fornecedores`
* `view_transacoes_duplicadas`

Cada view possui uma rota dedicada no backend, protegida por autenticação JWT.

---

## 🔐 Autenticação

* Login via endpoint `/auth/login`
* Token JWT armazenado no `localStorage`
* Todas as rotas de dados exigem `Authorization: Bearer <token>`

---

## 🌐 Acesso à Aplicação (Deploy)

### 🔗 Frontend

👉 **URL:**
[https://api-financas-frontend.onrender.com](https://api-financas-frontend.onrender.com)

### 🔗 Backend (API)

👉 **URL base:**
[https://api-financas-backend.onrender.com](https://api-financas-backend.onrender.com)

---

## 🧪 Dados de Teste (Login)

Utilize os dados abaixo para testar a aplicação:

```
Usuário: teste
Senha: teste
LinkedIn: https://www.linkedin.com/in/seu-perfil
```

> ⚠️ Os dados são apenas para fins de demonstração.

---

## 📊 Funcionalidades Disponíveis

Após o login, o usuário pode acessar:

* ✔️ Gastos por Banco
* ✔️ Transações Recorrentes
* ✔️ Transações por Fornecedor
* ✔️ Transações Duplicadas

Os dados são carregados dinamicamente conforme a opção selecionada no menu.

---

## 🧠 Principais Aprendizados

Durante o desenvolvimento, foram trabalhados pontos que **normalmente só aparecem em projetos reais**, como:

* Configuração correta de CORS
* Tratamento de erros 401, 404 e preflight requests
* Separação clara de responsabilidades (frontend x backend)
* Proteção de rotas com middleware
* Deploy e troubleshooting em produção

---

## 📌 Próximos Passos (Evoluções)

* Melhorar o design visual da aplicação
* Paginação e filtros nas tabelas
* Criação de dashboard com gráficos
* Controle de perfis de usuário
* Logs e monitoramento

---

## 👤 Autor

**Mateus Zilio de Almeida**

* 💼 Profissional de Tecnologia da Informação
* 📊 Interesse em dados, automação e soluções digitais
* 🌐 LinkedIn:
  👉 [https://www.linkedin.com/in/mateus-zilio-de-almeida-2a9a928b/](https://www.linkedin.com/in/mateus-zilio-de-almeida-2a9a928b/)

---

## 📜 Observação Final

Este projeto foi desenvolvido com foco em **aprendizado prático e interesse de conhecimento**, resolução de problemas reais e evolução contínua como desenvolvedor.

Feedbacks e sugestões são sempre bem-vindos.
