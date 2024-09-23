# SGC - Sistema de Gestão de Compras

<div align="center">

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![PHP](https://img.shields.io/badge/PHP-8.1+-777BB4?logo=php)
![React](https://img.shields.io/badge/React-18+-61DAFB?logo=react)
![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?logo=mysql)

Sistema integrado para gestão de processos de compras e acompanhamento de contratos

</div>

---

## 📋 Sumário

- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Arquitetura do Sistema](#-arquitetura-do-sistema)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação](#-instalação)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Estimativa de Esforço](#-estimativa-de-esforço)
- [Documentação da API](#-documentação-da-api)
- [Roadmap](#-roadmap)
- [Contribuindo](#-contribuindo)
- [Licença](#-licença)

---

## 🎯 Sobre o Projeto

O **SGC - Sistema de Gestão de Compras** é uma solução completa desenvolvida para automatizar e otimizar os processos de aquisição de bens e serviços, desde a solicitação de compra até o acompanhamento dos contratos vigentes.

### Objetivos

- Centralizar todas as solicitações e processos de compra
- Garantir conformidade com políticas de aquisição
- Facilitar o acompanhamento e renovação de contratos
- Gerar relatórios gerenciais e dashboards em tempo real
- Automatizar notificações de vencimentos e pendências
- Promover transparência e rastreabilidade nas compras

---

## ⚡ Funcionalidades

### Módulo de Solicitações de Compra

- ✅ Cadastro de solicitações com itens detalhados
- ✅ Workflow de aprovação multinível
- ✅ Anexação de documentos e especificações técnicas
- ✅ Histórico completo de alterações
- ✅ Notificações automáticas por e-mail

### Módulo de Cotações

- ✅ Gestão de fornecedores e produtos
- ✅ Registro de cotações múltiplas
- ✅ Comparativo automático de propostas
- ✅ Análise de melhor custo-benefício
- ✅ Geração de mapas comparativos

### Módulo de Pedidos de Compra

- ✅ Conversão automática de solicitações aprovadas
- ✅ Emissão de pedidos de compra
- ✅ Controle de entregas e recebimentos
- ✅ Gestão de notas fiscais
- ✅ Integração com estoque (futuro)

### Módulo de Contratos

- ✅ Cadastro completo de contratos
- ✅ Controle de vigência e renovações
- ✅ Gestão de aditivos contratuais
- ✅ Alertas de vencimento (30, 60, 90 dias)
- ✅ Repositório de documentos contratuais
- ✅ Controle de garantias e multas

### Módulo de Relatórios e Dashboards

- ✅ Dashboard executivo com KPIs
- ✅ Relatórios de compras por período
- ✅ Análise de fornecedores
- ✅ Contratos próximos ao vencimento
- ✅ Histórico de economia gerada
- ✅ Exportação em PDF e Excel

### Módulo Administrativo

- ✅ Gestão de usuários e permissões (RBAC)
- ✅ Configuração de centros de custo
- ✅ Cadastro de categorias de produtos/serviços
- ✅ Parametrização de workflows
- ✅ Auditoria de ações do sistema

---

## 🛠 Tecnologias Utilizadas

### Backend

```
Framework: CodeIgniter 4.4+
Linguagem: PHP 8.1+
Arquitetura: API RESTful
Autenticação: JWT (JSON Web Tokens)
Validação: CodeIgniter Validation
ORM: CodeIgniter Query Builder
```

### Frontend

```
Framework: React 18+
Linguagem: JavaScript/TypeScript
State Management: Context API / Redux
Roteamento: React Router v6
UI Components: Material-UI / Ant Design
Forms: React Hook Form
HTTP Client: Axios
Gráficos: Chart.js / Recharts
```

### Banco de Dados

```
SGBD: MySQL 8.0+
Migrations: CodeIgniter Migrations
Relacionamentos: InnoDB com Foreign Keys
Backup: Automatizado (cron)
```

### Infraestrutura

```
Servidor Web: Apache 2.4+ / Nginx
Versionamento: Git / GitHub
Ambiente: Docker (opcional)
CI/CD: GitHub Actions (planejado)
```

---

## 🏗 Arquitetura do Sistema

### Camadas da Aplicação

```
┌─────────────────────────────────────────────┐
│          FRONTEND (React SPA)               │
│  ┌─────────┐  ┌─────────┐  ┌──────────┐   │
│  │ Compras │  │Contratos│  │Relatórios│   │
│  └─────────┘  └─────────┘  └──────────┘   │
└─────────────────┬───────────────────────────┘
                  │ HTTP/HTTPS (JSON)
┌─────────────────▼───────────────────────────┐
│          BACKEND (CodeIgniter 4)            │
│  ┌──────────────────────────────────────┐  │
│  │      API REST Controllers             │  │
│  └──────────┬───────────────────────────┘  │
│  ┌──────────▼───────────────────────────┐  │
│  │      Business Logic (Models)          │  │
│  └──────────┬───────────────────────────┘  │
│  ┌──────────▼───────────────────────────┐  │
│  │      Data Access Layer (Entities)     │  │
│  └──────────────────────────────────────┘  │
└─────────────────┬───────────────────────────┘
                  │ PDO/MySQLi
┌─────────────────▼───────────────────────────┐
│          DATABASE (MySQL)                   │
│  ┌─────────┐  ┌──────────┐  ┌──────────┐  │
│  │Usuarios │  │Solicitacoes│ │Contratos│  │
│  │Fornecedores│ │ Pedidos  │ │ Produtos│  │
│  └─────────┘  └──────────┘  └──────────┘  │
└─────────────────────────────────────────────┘
```

### Padrões Utilizados

- **MVC** (Model-View-Controller) no backend
- **RESTful API** para comunicação
- **Repository Pattern** para acesso a dados
- **Service Layer** para lógica de negócio
- **Component-Based Architecture** no frontend
- **JWT** para autenticação stateless

---

## 📦 Pré-requisitos

### Backend

- PHP >= 8.1
- Composer >= 2.0
- Extensões PHP: intl, mbstring, json, mysqlnd, openssl
- MySQL >= 8.0

### Frontend

- Node.js >= 18.x
- NPM >= 9.x ou Yarn >= 1.22

### Servidor

- Apache 2.4+ com mod_rewrite habilitado
- OU Nginx 1.18+

---

## 🚀 Instalação

### 1. Clone o Repositório

```bash
git clone https://github.com/seu-usuario/sgc-sistema-gestao-compras.git
cd sgc-sistema-gestao-compras
```

### 2. Configuração do Backend

```bash
# Navegue até a pasta do backend
cd backend

# Instale as dependências
composer install

# Configure o ambiente
cp env .env

# Edite o arquivo .env com suas configurações
nano .env
```

**Configurações importantes no `.env`:**

```ini
# Database
database.default.hostname = localhost
database.default.database = sgc_db
database.default.username = seu_usuario
database.default.password = sua_senha
database.default.DBDriver = MySQLi

# JWT
JWT_SECRET_KEY = sua_chave_secreta_aqui
JWT_TIME_TO_LIVE = 3600

# Email
email.protocol = smtp
email.SMTPHost = smtp.gmail.com
email.SMTPUser = seu_email@gmail.com
email.SMTPPass = sua_senha
```

```bash
# Execute as migrations
php spark migrate

# Execute os seeders (dados iniciais)
php spark db:seed DatabaseSeeder

# Inicie o servidor de desenvolvimento
php spark serve
```

O backend estará rodando em `http://localhost:8080`

### 3. Configuração do Frontend

```bash
# Abra um novo terminal e navegue até a pasta frontend
cd frontend

# Instale as dependências
npm install

# Configure as variáveis de ambiente
cp .env.example .env.local

# Edite o arquivo .env.local
nano .env.local
```

**Configurações no `.env.local`:**

```ini
REACT_APP_API_URL=http://localhost:8080/api/v1
REACT_APP_API_TIMEOUT=30000
REACT_APP_APP_NAME=SGC - Sistema de Gestão de Compras
```

```bash
# Inicie o servidor de desenvolvimento
npm start
```

O frontend estará rodando em `http://localhost:3000`

### 4. Acesso Inicial

```
Usuário: admin@sgc.com.br
Senha: Admin@123
```

⚠️ **IMPORTANTE:** Altere a senha padrão no primeiro acesso!

---

## 📁 Estrutura do Projeto

```
sgc-sistema-gestao-compras/
│
├── backend/                    # API REST CodeIgniter
│   ├── app/
│   │   ├── Controllers/
│   │   │   ├── API/
│   │   │   │   ├── AuthController.php
│   │   │   │   ├── SolicitacoesController.php
│   │   │   │   ├── CotacoesController.php
│   │   │   │   ├── PedidosController.php
│   │   │   │   ├── ContratosController.php
│   │   │   │   └── RelatoriosController.php
│   │   ├── Models/
│   │   │   ├── SolicitacaoModel.php
│   │   │   ├── ContratoModel.php
│   │   │   ├── FornecedorModel.php
│   │   │   └── UsuarioModel.php
│   │   ├── Entities/
│   │   ├── Filters/
│   │   │   └── JWTAuthFilter.php
│   │   ├── Validation/
│   │   └── Database/
│   │       ├── Migrations/
│   │       └── Seeds/
│   ├── public/
│   ├── writable/
│   └── .env
│
├── frontend/                   # React Application
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── common/
│   │   │   ├── compras/
│   │   │   ├── contratos/
│   │   │   └── relatorios/
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Solicitacoes/
│   │   │   ├── Cotacoes/
│   │   │   ├── Pedidos/
│   │   │   └── Contratos/
│   │   ├── services/
│   │   │   ├── api.js
│   │   │   ├── authService.js
│   │   │   └── contratoService.js
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   ├── hooks/
│   │   ├── utils/
│   │   ├── routes/
│   │   ├── App.jsx
│   │   └── index.js
│   ├── package.json
│   └── .env.local
│
├── database/                   # Scripts SQL
│   ├── schema.sql
│   ├── data-seed.sql
│   └── backup/
│
├── docs/                       # Documentação
│   ├── api/
│   ├── user-manual/
│   └── diagrams/
│
├── docker/                     # Configurações Docker (opcional)
│   ├── docker-compose.yml
│   ├── Dockerfile.backend
│   └── Dockerfile.frontend
│
└── README.md
```

---

## 📊 Estimativa de Esforço

### Análise de Pontos de Função (APF)

#### Resumo da Contagem

| Tipo de Função                      | Quantidade | Complexidade | PF Total |
| ----------------------------------- | ---------- | ------------ | -------- |
| **Entrada Externa (EE)**            |
| Cadastros (CRUD)                    | 15         | Média        | 60       |
| Aprovações/Workflows                | 8          | Alta         | 48       |
| Uploads de Documentos               | 5          | Média        | 20       |
| **Saída Externa (SE)**              |
| Relatórios PDF                      | 12         | Alta         | 84       |
| Dashboards                          | 5          | Alta         | 35       |
| Exportações Excel                   | 8          | Média        | 32       |
| **Consulta Externa (CE)**           |
| Consultas Simples                   | 20         | Baixa        | 60       |
| Consultas Complexas                 | 10         | Alta         | 70       |
| **Arquivo Lógico Interno (ALI)**    |
| Tabelas Principais                  | 18         | Média        | 126      |
| Tabelas Auxiliares                  | 12         | Baixa        | 84       |
| **Arquivo Interface Externa (AIE)** |
| APIs Externas                       | 3          | Média        | 21       |

**Total de Pontos de Função: 640 PF**

#### Cálculo de Esforço

```
Produtividade: 10 PF/dia (média para equipe)
Esforço Total: 640 PF / 10 = 64 dias úteis

Considerando equipe de 3 desenvolvedores:
Tempo de Desenvolvimento: ~21 dias úteis (~1 mês)

Com buffer de 30% para testes e ajustes:
Prazo Total Estimado: ~28 dias úteis (~6 semanas)
```

#### Distribuição do Esforço

| Fase                     | Dias   | Percentual |
| ------------------------ | ------ | ---------- |
| Análise e Design         | 5      | 18%        |
| Desenvolvimento Backend  | 12     | 43%        |
| Desenvolvimento Frontend | 10     | 36%        |
| Testes e Ajustes         | 8      | 29%        |
| Deploy e Documentação    | 3      | 11%        |
| **Total**                | **28** | **100%**   |

---

## 📖 Documentação da API

### Base URL

```
http://localhost:8080/api/v1
```

### Autenticação

Todas as rotas protegidas requerem um token JWT no header:

```
Authorization: Bearer {seu_token_jwt}
```

### Principais Endpoints

#### Autenticação

```http
POST /auth/login
POST /auth/refresh
POST /auth/logout
```

#### Solicitações de Compra

```http
GET    /solicitacoes              # Listar todas
GET    /solicitacoes/{id}         # Buscar por ID
POST   /solicitacoes              # Criar nova
PUT    /solicitacoes/{id}         # Atualizar
DELETE /solicitacoes/{id}         # Deletar
POST   /solicitacoes/{id}/aprovar # Aprovar
POST   /solicitacoes/{id}/reprovar # Reprovar
```

#### Contratos

```http
GET    /contratos                 # Listar todos
GET    /contratos/{id}            # Buscar por ID
POST   /contratos                 # Criar novo
PUT    /contratos/{id}            # Atualizar
DELETE /contratos/{id}            # Deletar
GET    /contratos/vencendo        # Contratos próximos ao vencimento
POST   /contratos/{id}/aditivo    # Criar aditivo
```

#### Relatórios

```http
GET    /relatorios/dashboard      # Dados do dashboard
GET    /relatorios/compras        # Relatório de compras
GET    /relatorios/fornecedores   # Relatório de fornecedores
GET    /relatorios/contratos      # Relatório de contratos
```

📄 **Documentação completa:** Disponível em `/docs/api/swagger.json`

---

## 🗺 Roadmap

### Versão 1.0 (Atual) ✅

- [x] Sistema de autenticação e autorização
- [x] Gestão de solicitações de compra
- [x] Gestão de contratos
- [x] Relatórios básicos
- [x] Dashboard executivo

### Versão 1.1 (Próxima) 🔄

- [ ] Integração com sistema de estoque
- [ ] Assinatura digital de documentos
- [ ] Notificações push
- [ ] App mobile (React Native)
- [ ] Integração com ERP

### Versão 2.0 (Futuro) 📋

- [ ] Inteligência artificial para sugestão de fornecedores
- [ ] Blockchain para rastreabilidade
- [ ] Portal do fornecedor
- [ ] Licitações eletrônicas
- [ ] Análise preditiva de preços

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Por favor, siga estes passos:

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/NovaFuncionalidade`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/NovaFuncionalidade`)
5. Abra um Pull Request

### Padrões de Código

- **PHP:** PSR-12
- **JavaScript:** ESLint + Prettier
- **Commits:** Conventional Commits

---

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 👥 Equipe

- **Tech Lead:** Seu Nome
- **Backend Developer:** Nome do Dev
- **Frontend Developer:** Nome do Dev
- **UI/UX Designer:** Nome do Designer

---

## 📞 Suporte

Para reportar bugs ou solicitar novas funcionalidades, por favor abra uma [issue](https://github.com/seu-usuario/sgc-sistema-gestao-compras/issues).

Email: suporte@sgc.com.br

---

<div align="center">

**[⬆ Voltar ao topo](#sgc---sistema-de-gestão-de-compras)**

Desenvolvido com ❤️ para otimizar processos de compras

</div>
