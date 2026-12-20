# 🍔 DevBurguer
 
Aplicação de delivery de hambúrguer com cardápio online, carrinho, pagamento com cartão e painel administrativo.
 
> 🚧 Projeto desenvolvido com fins de estudo e portfólio.

## ✨ Funcionalidades
 
**Para clientes**
- Cadastro e login com autenticação por token (JWT)
- Visualização do cardápio por categoria, com carrossel de categorias e de ofertas
- Carrinho de compras com ajuste de quantidades e cálculo do total
- Checkout com taxa de entrega fixa de R$ 5,00
- Pagamento com cartão via Stripe
- Acompanhamento dos próprios pedidos
 
**Para administradores**
- Cadastro de novos produtos com foto, preço, categoria e marcação de oferta
- Edição e listagem de produtos
- Painel de pedidos com filtro por status e atualização do andamento do pedido
- Remoção de pedidos


## 🛠️ Tecnologias
 
**Back-end (`dev-burguer-api`)**
- Node.js com Express 5
- PostgreSQL com Sequelize (produtos, categorias e usuários)
- MongoDB com Mongoose (pedidos)
- JWT para autenticação e Bcrypt para criptografia de senhas
- Multer para upload de imagens
- Yup para validação dos dados recebidos
- Stripe para criação de intenções de pagamento
 
**Infraestrutura**
- Render para hospedagem da interface e da API


## 🗂️ Estrutura do repositório
 
```
DevBurguer/
├── dev-burguer-api/          # API (back-end)
│   ├── src/
│   │   ├── app/
│   │   │   ├── controllers/  # Regras de cada rota
│   │   │   ├── middlewares/  # Autenticação e permissão de admin
│   │   │   ├── models/       # Modelos Sequelize (PostgreSQL)
│   │   │   └── schemas/      # Modelo Mongoose (pedidos)
│   │   ├── config/           # Banco, autenticação, Stripe e upload
│   │   ├── database/         # Conexões e migrations
│   │   ├── routes.js         # Todas as rotas da API
│   │   └── server.js         # Inicia o servidor na porta 3001
│   └── uploads/              # Imagens de produtos e categorias
```


## 🧠 O que aprendi com este projeto
 
- Organizar um back-end em camadas (rotas, controllers, models, middlewares)
- Trabalhar com dois bancos de dados, PostgreSQL e MongoDB, no mesmo projeto
- Proteger rotas com JWT e separar permissões de cliente e de administrador
- Integrar pagamentos com Stripe, calculando o valor sempre no servidor
- Fazer upload de arquivos e validar dados nas duas pontas
- Publicar uma aplicação completa em produção no Render
 
 
## 👨‍💻 Dev
 
Feito por **João Henrique** — [GitHub](https://github.com/JoaoHenrr)
