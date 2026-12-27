# 🛒 E-Commerce Store

Aplicação de comércio eletrônico Full Stack desenvolvida com React, Node.js e MongoDB. O projeto possui uma loja virtual com autenticação de usuários, gerenciamento de produtos, carrinho de compras, cupons de desconto e processamento de pagamentos.

Além da experiência de compra, a aplicação conta com um painel administrativo para gerenciamento da loja e acompanhamento de métricas de vendas e faturamento.

## ✨ Funcionalidades

### 🛍️ Loja virtual

- Página inicial com categorias e produtos em destaque.
- Navegação por categorias de produtos.
- Visualização e listagem de produtos.
- Recomendações de produtos.
- Carrinho de compras com adição, remoção e atualização de quantidades.
- Resumo do pedido e aplicação de cupons de desconto.
- Sistema de cupons de presente.

### 🔐 Autenticação

- Cadastro de usuários.
- Login e logout.
- Autenticação utilizando JWT.
- Access Token e Refresh Token.
- Gerenciamento de sessões por cookies.
- Proteção de rotas e controle de acesso por função de usuário.

### 💳 Pagamentos

- Integração com Stripe Checkout.
- Aplicação de descontos no checkout.
- Confirmação de pagamentos.
- Registro de pedidos após a confirmação da compra.
- Páginas de sucesso e cancelamento de compra.

### 📊 Painel administrativo

O painel administrativo possui três áreas principais:

- **Create Product:** cadastro de novos produtos.
- **Products:** listagem, gerenciamento e exclusão de produtos, além do controle de produtos em destaque.
- **Analytics:** visualização de métricas da loja, incluindo total de usuários, produtos, vendas e faturamento, com gráficos de vendas e receita diária.

## 🖥️ Páginas da aplicação

| Página | Rota | Descrição |
|---|---|---|
| Home | `/` | Página inicial, categorias e produtos em destaque. |
| Login | `/login` | Autenticação de usuários. |
| Sign Up | `/signup` | Cadastro de usuários. |
| Category | `/category/:category` | Produtos filtrados por categoria. |
| Cart | `/cart` | Carrinho, resumo do pedido e cupons. |
| Admin Dashboard | `/secret-dashboard` | Gerenciamento da loja e analytics. |
| Purchase Success | `/purchase-success` | Confirmação e processamento da compra. |
| Purchase Cancel | `/purchase-cancel` | Retorno de uma compra cancelada. |

## 🛠️ Tecnologias utilizadas

### Frontend

- **React.js:** construção da interface.
- **JavaScript:** lógica e funcionalidades da aplicação.
- **Vite:** ferramenta de desenvolvimento e build.
- **Tailwind CSS:** estilização da interface.
- **Zustand:** gerenciamento de estado global.
- **React Router DOM:** navegação entre páginas.
- **Framer Motion:** animações e transições.
- **Recharts:** gráficos e visualização de dados.
- **Axios:** comunicação com a API.
- **Lucide React:** ícones.

### Backend

- **Node.js:** ambiente de execução JavaScript.
- **Express.js:** construção da API REST.
- **MongoDB:** banco de dados NoSQL.
- **Mongoose:** modelagem e interação com o banco de dados.
- **Redis / Upstash:** armazenamento em cache e gerenciamento de Refresh Tokens.
- **JWT:** autenticação e autorização.
- **Bcrypt.js:** criptografia de senhas.
- **Cookie Parser:** gerenciamento de cookies.

### Serviços e integrações

- **Stripe:** processamento de pagamentos.
- **Cloudinary:** armazenamento e gerenciamento de imagens.
- **Upstash:** serviço Redis utilizado pela aplicação.

## 📁 Estrutura do projeto

```text
e-commerce-store/
│
├── backend/
│   ├── controllers/
│   │   ├── analytics.controller.js
│   │   ├── auth.controller.js
│   │   ├── cart.controller.js
│   │   ├── coupon.controller.js
│   │   ├── payment.controller.js
│   │   └── product.controller.js
│   │
│   ├── lib/
│   │   ├── cloudinary.js
│   │   ├── db.js
│   │   ├── redis.js
│   │   └── stripe.js
│   │
│   ├── middleware/
│   │   └── auth.middleware.js
│   │
│   ├── models/
│   │   ├── coupon.model.js
│   │   ├── order.model.js
│   │   ├── product.model.js
│   │   └── user.model.js
│   │
│   ├── routes/
│   │   ├── analytics.route.js
│   │   ├── auth.route.js
│   │   ├── cart.route.js
│   │   ├── coupon.route.js
│   │   ├── payment.route.js
│   │   └── product.route.js
│   │
│   └── server.js
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── AnalyticsTab.jsx
│   │   │   ├── CartItem.jsx
│   │   │   ├── CategoryItem.jsx
│   │   │   ├── CreateProductForm.jsx
│   │   │   ├── FeaturedProducts.jsx
│   │   │   ├── GiftCouponCard.jsx
│   │   │   ├── Navbar.jsx
│   │   │   ├── OrderSummary.jsx
│   │   │   ├── PeopleAlsoBought.jsx
│   │   │   ├── ProductCard.jsx
│   │   │   └── ProductsList.jsx
│   │   │
│   │   ├── lib/
│   │   │   └── axios.js
│   │   │
│   │   ├── pages/
│   │   │   ├── AdminPage.jsx
│   │   │   ├── CartPage.jsx
│   │   │   ├── CategoryPage.jsx
│   │   │   ├── HomePage.jsx
│   │   │   ├── LoginPage.jsx
│   │   │   ├── PurchaseCancelPage.jsx
│   │   │   ├── PurchaseSuccessPage.jsx
│   │   │   └── SignUpPage.jsx
│   │   │
│   │   ├── stores/
│   │   │   ├── useCartStore.js
│   │   │   ├── useProductStore.js
│   │   │   └── useUserStore.js
│   │   │
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   │
│   └── package.json
│
├── package.json
└── .gitignore
```

## ⚙️ Como executar o projeto

### Pré-requisitos

- Node.js
- npm
- MongoDB
- Conta no Upstash Redis
- Conta no Cloudinary
- Conta no Stripe

### 1. Clone o repositório

```bash
git clone https://github.com/KingTayko/ecommerce.git
```

### 2. Acesse a pasta do projeto

```bash
cd ecommerce
```

### 3. Instale as dependências

Na raiz do projeto:

```bash
npm install
```

Instale também as dependências do frontend:

```bash
npm install --prefix frontend
```

### 4. Configure as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto:

```env
PORT=5000

MONGO_URI=sua_string_de_conexao_mongodb

UPSTASH_REDIS_URL=sua_url_redis

ACCESS_TOKEN_SECRET=sua_chave_de_acesso
REFRESH_TOKEN_SECRET=sua_chave_de_atualizacao

CLOUDINARY_CLOUD_NAME=seu_cloud_name
CLOUDINARY_API_KEY=sua_api_key
CLOUDINARY_API_SECRET=sua_api_secret

STRIPE_SECRET_KEY=sua_chave_secreta_stripe

CLIENT_URL=http://localhost:5173

NODE_ENV=development
```

Substitua os valores de exemplo pelas credenciais dos respectivos serviços.

**Importante:** nunca compartilhe seu arquivo `.env` ou publique credenciais e chaves secretas no GitHub.

### 5. Execute o backend

Na raiz do projeto:

```bash
npm run dev
```

O backend estará disponível em:

```text
http://localhost:5000
```

### 6. Execute o frontend

Em outro terminal:

```bash
cd frontend
npm run dev
```

O frontend estará disponível em:

```text
http://localhost:5173
```

## 🔌 Principais rotas da API

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/api/auth/signup` | Cadastro de usuário |
| POST | `/api/auth/login` | Login |
| POST | `/api/auth/logout` | Logout |
| GET | `/api/auth/profile` | Perfil do usuário |
| GET | `/api/products/featured` | Produtos em destaque |
| GET | `/api/products/category/:category` | Produtos por categoria |
| GET | `/api/products/recommendations` | Recomendações |
| GET | `/api/products` | Listagem administrativa |
| POST | `/api/products` | Cadastro de produto |
| PATCH | `/api/products/:id` | Alternar destaque do produto |
| DELETE | `/api/products/:id` | Excluir produto |
| GET | `/api/cart` | Consultar carrinho |
| POST | `/api/cart` | Adicionar produto |
| PUT | `/api/cart/:id` | Atualizar quantidade |
| DELETE | `/api/cart` | Remover produto(s) |
| GET | `/api/coupons` | Consultar cupom do usuário |
| POST | `/api/coupons/validate` | Validar cupom |
| POST | `/api/payments/create-checkout-session` | Criar sessão de pagamento |
| POST | `/api/payments/checkout-success` | Confirmar checkout |
| GET | `/api/analytics` | Consultar métricas administrativas |

Algumas rotas exigem autenticação e permissões de administrador.

## 📚 Aprendizados e conceitos aplicados

O desenvolvimento deste projeto permitiu trabalhar com diferentes conceitos e práticas de desenvolvimento Full Stack:

- Arquitetura MVC e separação de responsabilidades no backend.
- Desenvolvimento e integração de APIs REST.
- Gerenciamento de estado global com Zustand.
- Modelagem de dados com MongoDB e Mongoose.
- Autenticação com Access Token e Refresh Token.
- Proteção de rotas e controle de permissões.
- Integração com APIs e serviços externos.
- Cache de dados utilizando Redis.
- Processamento de pagamentos com Stripe.
- Upload e gerenciamento de imagens com Cloudinary.
- Construção de dashboards e gráficos com Recharts.

## 👨‍💻 Desenvolvedor

**Thiago Pereira de Jesus Souza**

GitHub: [@KingTayko](https://github.com/KingTayko)

Repositório: [E-Commerce Store](https://github.com/KingTayko/ecommerce)

---

Desenvolvido como projeto de estudo e prática de desenvolvimento Full Stack.
