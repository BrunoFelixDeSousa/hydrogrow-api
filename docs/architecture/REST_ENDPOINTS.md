# REST Endpoints — Java/Quarkus Backend

> Gerado a partir do `API_CONTRACT.md`. Todos os endpoints assumem autenticação via JWT Bearer token (exceto onde indicado). Multi-tenancy é resolvida pelo `tenant_id` extraído do token do usuário autenticado.

---

## Convenções

- **Base URL:** `/api/v1`
- **Auth:** Header `Authorization: Bearer <JWT>` em todas as rotas (exceto públicas)
- **Tenant isolation:** O backend DEVE extrair `tenant_id` do JWT/contexto de segurança e filtrar todas as queries automaticamente
- **Paginação:** Query params `?page=0&size=20&sort=createdAt,desc`
- **Erros:** `{ "error": "mensagem", "code": "ERRO_CODE" }` com HTTP status adequado

---

## 1. Autenticação (`/api/v1/auth`)

| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| POST | `/auth/signup` | Público | Cadastro de nova empresa (cria user + tenant + profile + role) |
| POST | `/auth/login` | Público | Login com email/senha, retorna JWT |
| POST | `/auth/refresh` | Bearer | Refresh do token |
| POST | `/auth/forgot-password` | Público | Envia email de recuperação |
| POST | `/auth/reset-password` | Público (token via query) | Redefine senha com token |

### POST `/auth/signup`
```json
// Request
{
  "email": "string (max 255, formato email)",
  "password": "string (6-128 chars)",
  "fullName": "string (2-100 chars)",
  "companyName": "string (2-100 chars)"
}

// Response 201
{ "message": "Conta criada com sucesso!" }

// Response 400
{ "error": "Este email já está cadastrado." }
```

### POST `/auth/login`
```json
// Request
{ "email": "string", "password": "string" }

// Response 200
{
  "accessToken": "string",
  "refreshToken": "string",
  "user": {
    "id": "uuid",
    "email": "string",
    "fullName": "string",
    "tenantId": "uuid",
    "role": "admin | operator | financial"
  }
}
```

---

## 2. Perfil (`/api/v1/profile`)

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| GET | `/profile` | Todos | Retorna perfil do usuário autenticado |
| PUT | `/profile` | Todos | Atualiza nome do perfil |

### PUT `/profile`
```json
// Request
{ "fullName": "string" }

// Response 200
{ "id": "uuid", "fullName": "string", "avatarUrl": "string?" }
```

---

## 3. Tenant / Empresa (`/api/v1/tenant`)

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| GET | `/tenant` | Todos | Retorna dados do tenant do usuário |
| PUT | `/tenant` | Admin | Atualiza dados do tenant |

### PUT `/tenant`
```json
// Request
{
  "name": "string",
  "document": "string?",
  "email": "string?",
  "phone": "string?",
  "address": "string?",
  "city": "string?",
  "state": "string?",
  "zipCode": "string?"
}
```

---

## 4. Usuários do Tenant (`/api/v1/users`)

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| GET | `/users` | Admin | Lista usuários do tenant com roles |
| POST | `/users/invite` | Admin | Convida novo usuário |
| PUT | `/users/{userId}/role` | Admin | Altera role do usuário |
| DELETE | `/users/{userId}` | Admin | Remove usuário do tenant |

### POST `/users/invite`
```json
// Request
{ "email": "string", "fullName": "string", "role": "admin | operator | financial" }

// Response 201
{ "message": "Usuário convidado com sucesso", "tempPassword": "string" }
```

### PUT `/users/{userId}/role`
```json
// Request
{ "role": "admin | operator | financial" }
```

### DELETE `/users/{userId}`
- **Validações:** Não pode remover a si mesmo; não pode remover último admin do tenant; usuário deve pertencer ao mesmo tenant
- **Response 400:** `{ "error": "Não é possível remover o último administrador" }`

---

## 5. Produtos (`/api/v1/products`)

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| GET | `/products` | Todos | Lista produtos do tenant |
| GET | `/products/{id}` | Todos | Detalhe do produto |
| POST | `/products` | Admin, Operator | Cria produto (verifica limite do plano) |
| PUT | `/products/{id}` | Admin, Operator | Atualiza produto |
| DELETE | `/products/{id}` | Admin | Exclui produto (verifica refs em sale_items/purchase_items) |

### GET `/products`
Query params: `?active=true&sort=createdAt,desc&page=0&size=50`

### POST `/products`
```json
// Request
{
  "name": "string (obrigatório)",
  "sku": "string? (único por tenant)",
  "unit": "string (default: 'un')",
  "costPrice": "number (>= 0)",
  "salePrice": "number (>= 0)",
  "minStock": "number (>= 0)",
  "categoryId": "uuid?",
  "batch": "string?",
  "expiryDate": "date?"
}

// Response 409 (limite do plano atingido)
{ "error": "Limite de produtos do plano atingido" }

// Response 409 (SKU duplicado)
{ "error": "SKU já cadastrado" }
```

---

## 6. Categorias de Produto (`/api/v1/product-categories`)

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| GET | `/product-categories` | Todos | Lista categorias |
| POST | `/product-categories` | Admin, Operator | Cria categoria |
| DELETE | `/product-categories/{id}` | Admin | Exclui (verifica refs em products) |

---

## 7. Clientes (`/api/v1/customers`)

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| GET | `/customers` | Todos | Lista clientes (sort: name ASC) |
| GET | `/customers/{id}` | Todos | Detalhe |
| POST | `/customers` | Admin, Operator | Cria (document único por tenant) |
| PUT | `/customers/{id}` | Admin, Operator | Atualiza |
| DELETE | `/customers/{id}` | Admin | Exclui (verifica refs em sales) |

### POST `/customers`
```json
{
  "name": "string (obrigatório)",
  "document": "string?",
  "email": "string?",
  "phone": "string?",
  "address": "string?",
  "city": "string?",
  "state": "string?",
  "notes": "string?"
}
```

---

## 8. Fornecedores (`/api/v1/suppliers`)

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| GET | `/suppliers` | Todos | Lista fornecedores (sort: name ASC) |
| GET | `/suppliers/{id}` | Todos | Detalhe |
| POST | `/suppliers` | Admin, Operator | Cria (document único por tenant) |
| PUT | `/suppliers/{id}` | Admin, Operator | Atualiza |
| DELETE | `/suppliers/{id}` | Admin | Exclui (verifica refs em purchases) |

---

## 9. Vendas (`/api/v1/sales`)

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| GET | `/sales` | Todos | Lista vendas com nome do cliente |
| GET | `/sales/{id}` | Todos | Detalhe da venda |
| GET | `/sales/{id}/items` | Todos | Itens da venda com dados do produto |
| POST | `/sales` | Admin, Operator | Cria venda completa (transacional) |
| POST | `/sales/{id}/cancel` | Admin | Cancela venda (reverte estoque + cancela financeiro) |

### POST `/sales`
```json
// Request
{
  "customerId": "uuid?",
  "paymentMethod": "string? (dinheiro, pix, cartao_credito, cartao_debito, boleto)",
  "discount": "number (>= 0, default 0)",
  "notes": "string?",
  "items": [
    {
      "productId": "uuid",
      "quantity": "number (> 0)",
      "unitPrice": "number (>= 0)"
    }
  ]
}
```

**Lógica transacional (tudo ou nada):**
1. Insere `sales` com status `completed`
2. Insere `sale_items` (total = quantity × unitPrice)
3. Para cada item: `adjust_product_stock` (delta negativo, tipo `exit`, ref `sale`)
4. Calcula total geral (soma itens − discount)
5. Insere `financial_transactions` tipo `receivable`, status `paid` (exceto boleto → `pending`)

### POST `/sales/{id}/cancel`
**Lógica transacional:**
1. Atualiza `sales.status` → `cancelled`
2. Para cada item: `adjust_product_stock` (delta positivo, tipo `entry`, ref `sale_reversal`)
3. Atualiza `financial_transactions` → `cancelled` WHERE `reference_id = saleId AND reference_type = 'sale'`

---

## 10. Compras (`/api/v1/purchases`)

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| GET | `/purchases` | Todos | Lista compras com nome do fornecedor |
| GET | `/purchases/{id}` | Todos | Detalhe |
| GET | `/purchases/{id}/items` | Todos | Itens da compra |
| POST | `/purchases` | Admin, Operator | Cria compra completa (transacional) |
| POST | `/purchases/{id}/cancel` | Admin | Cancela compra |

### POST `/purchases`
```json
{
  "supplierId": "uuid?",
  "invoiceNumber": "string?",
  "notes": "string?",
  "items": [
    {
      "productId": "uuid",
      "quantity": "number (> 0)",
      "unitPrice": "number (>= 0)"
    }
  ]
}
```

**Lógica transacional:**
1. Insere `purchases` com status `received`
2. Insere `purchase_items`
3. Para cada item: `adjust_product_stock` (delta positivo, tipo `entry`, ref `purchase`)
4. Insere `financial_transactions` tipo `payable`, status `pending`

---

## 11. Estoque (`/api/v1/stock`)

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| GET | `/stock/products` | Todos | Lista produtos ativos com estoque atual |
| GET | `/stock/movements` | Todos | Lista movimentações recentes |
| POST | `/stock/movements` | Admin, Operator | Movimentação manual de estoque |

### POST `/stock/movements`
```json
{
  "productId": "uuid",
  "quantity": "number (> 0)",
  "type": "entry | exit | adjustment",
  "notes": "string?"
}
```
Chama internamente `adjust_product_stock`. Para `exit`, delta é negativo. Para `entry`/`adjustment`, delta é positivo.

---

## 12. Financeiro (`/api/v1/financial`)

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| GET | `/financial` | Admin, Financial | Lista transações financeiras |
| POST | `/financial` | Admin, Financial | Cria transação manual |
| POST | `/financial/{id}/pay` | Admin, Financial | Marca como pago |
| POST | `/financial/{id}/cancel` | Admin, Financial | Cancela transação |

### POST `/financial`
```json
{
  "type": "receivable | payable",
  "description": "string",
  "amount": "number (> 0)",
  "dueDate": "date",
  "referenceType": "string?",
  "referenceId": "uuid?"
}
```

### POST `/financial/{id}/pay`
```json
{ "paidDate": "date (default: hoje)" }
```
- **Validação:** Status atual deve ser `pending`
- Atualiza `status` → `paid`, `paid_date` → data informada

### POST `/financial/{id}/cancel`
- **Validação:** Status atual deve ser `pending`
- Atualiza `status` → `cancelled`

---

## 13. Produção (`/api/v1/production`)

### 13.1 Culturas

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| GET | `/production/crops` | Todos | Lista culturas |
| POST | `/production/crops` | Admin, Operator | Cria cultura |
| DELETE | `/production/crops/{id}` | Admin | Exclui (verifica refs em production_batches) |

### POST `/production/crops`
```json
{
  "name": "string",
  "productId": "uuid (produto existente do tenant — rastreabilidade com estoque)",
  "variety": "string?",
  "cycleDays": "integer?",
  "estimatedYield": "number?",
  "yieldUnit": "string? (default: 'kg')",
  "notes": "string?"
}
```

### 13.2 Lotes de Produção

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| GET | `/production/batches` | Todos | Lista lotes com dados da cultura e produto |
| GET | `/production/batches/next-code` | Admin, Operator | Retorna próximo código `LOT-YYYYMM-NNN` |
| POST | `/production/batches` | Admin, Operator | Cria lote (batch_code único por tenant) |
| PUT | `/production/batches/{id}` | Admin, Operator | Atualiza lote (somente status `growing`) |
| POST | `/production/batches/{id}/harvest` | Admin, Operator | Colhe e dá entrada no estoque |
| POST | `/production/batches/{id}/cancel` | Admin, Operator | Cancela lote em cultivo |
| GET | `/production/cmv` | Admin, Financeiro | CMV por cultura (ciclos colhidos) |

### POST `/production/batches`
```json
{
  "cropId": "uuid",
  "batchCode": "string? (gerado automaticamente se omitido)",
  "startDate": "date",
  "expectedHarvest": "date?",
  "quantityPlanted": "number > 0",
  "costSeedlings": "number >= 0",
  "costInputs": "number >= 0",
  "costLabor": "number >= 0",
  "costOther": "number >= 0",
  "notes": "string?"
}
```

### POST `/production/batches/{id}/harvest`
```json
{
  "quantityHarvested": "number > 0",
  "germinationLoss": "number >= 0",
  "lossQuantity": "number >= 0 (perda na colheita)",
  "actualHarvest": "date >= startDate (default: hoje)",
  "notes": "string?"
}
```
Regras (transação única):
1. `germinationLoss + lossQuantity + quantityHarvested <= quantityPlanted`.
2. `status` → `harvested`.
3. `adjust_product_stock(productId da cultura, +quantityHarvested, type='entry', reference_type='production_batch', reference_id=batchId)`.
4. Se a entrada no estoque falhar, o lote volta a `growing`.
5. `cmvPerUnit = (costSeedlings + costInputs + costLabor + costOther) / quantityHarvested`.

---

## 14. Leituras Técnicas (`/api/v1/readings`)

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| GET | `/readings` | Todos | Lista leituras com batch_code e crop name |
| POST | `/readings` | Todos | Registra leitura técnica |
| DELETE | `/readings/{id}` | Admin, Operator | Exclui leitura |

### POST `/readings`
```json
{
  "batchId": "uuid?",
  "ph": "number?",
  "ec": "number?",
  "temperature": "number?",
  "notes": "string?"
}
```

---

## 15. Dashboard (`/api/v1/dashboard`)

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| GET | `/dashboard/summary` | Todos | KPIs do tenant (faturamento, contagens, etc.) |

### GET `/dashboard/summary`
```json
// Response 200
{
  "totalRevenue": "number",
  "totalExpenses": "number",
  "totalProducts": "number",
  "totalCustomers": "number",
  "activeBatches": "number",
  "lowStockProducts": "number",
  "pendingReceivables": "number",
  "pendingPayables": "number",
  "recentSales": [{ "id": "uuid", "total": "number", "createdAt": "datetime" }],
  "monthlySales": [{ "month": "string", "total": "number" }]
}
```

---

## 16. Relatórios (`/api/v1/reports`)

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| GET | `/reports/sales` | Admin, Financial | Relatório de vendas por período |
| GET | `/reports/purchases` | Admin, Financial | Relatório de compras por período |
| GET | `/reports/financial` | Admin, Financial | Relatório financeiro por período |
| GET | `/reports/stock` | Admin, Financial | Relatório de estoque atual |
| GET | `/reports/production` | Admin, Financial | Relatório de produção |

Query params: `?startDate=2024-01-01&endDate=2024-12-31&format=json|csv`

---

## 17. Planos (`/api/v1/plans`)

| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| GET | `/plans` | Público | Lista planos ativos |

---

## 18. Billing / Stripe (`/api/v1/billing`)

| Método | Endpoint | Roles | Descrição |
|--------|----------|-------|-----------|
| POST | `/billing/checkout` | Admin | Cria sessão de checkout Stripe |
| GET | `/billing/subscription` | Todos | Verifica status da assinatura |
| POST | `/billing/portal` | Admin | Cria sessão do portal de billing |

### POST `/billing/checkout`
```json
// Request
{ "priceId": "string (formato: price_*)" }
// Response 200
{ "url": "string (Stripe checkout URL)" }
```

### GET `/billing/subscription`
```json
// Response 200
{
  "subscribed": "boolean",
  "productId": "string?",
  "priceId": "string?",
  "planLabel": "string?",
  "subscriptionEnd": "datetime?"
}
```

---

## 19. Stripe Webhook (`/api/v1/webhooks/stripe`)

| Método | Endpoint | Auth | Descrição |
|--------|----------|------|-----------|
| POST | `/webhooks/stripe` | Stripe Signature | Recebe eventos do Stripe |

**Eventos tratados:**
- `customer.subscription.created` → Ativa tenant, define plano
- `customer.subscription.updated` → Atualiza plano/status
- `customer.subscription.deleted` → Desativa assinatura, reverte para plano básico

**Mapeamento de produtos:**
| Stripe Product ID | Plano DB |
|-------------------|----------|
| `prod_U73fVDVBbJjZ9P` | `basico` |
| `prod_U73go3PTiENjMc` | `profissional` |

---

## 20. Admin / Super Admin (`/api/v1/admin`)

> Todas as rotas exigem role `super_admin` (verificado na tabela `super_admins`)

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/admin/verify` | Verifica se é super admin |
| GET | `/admin/dashboard` | KPIs globais (tenants, users, MRR) |
| GET | `/admin/tenants` | Lista todos os tenants com contagem de users |
| POST | `/admin/tenants/{id}/toggle` | Ativa/desativa tenant |
| PUT | `/admin/tenants/{id}/plan` | Altera plano do tenant |
| GET | `/admin/users` | Lista todos os usuários do sistema |
| PUT | `/admin/users/{id}/role` | Altera role de qualquer usuário |
| DELETE | `/admin/users/{id}` | Exclui usuário (auth + dados) |
| GET | `/admin/plans` | Lista todos os planos |
| PUT | `/admin/plans/{id}` | Edita plano |
| GET | `/admin/financial` | Resumo financeiro (MRR, ARR, despesas) |
| GET | `/admin/expenses` | Lista despesas do SaaS |
| POST | `/admin/expenses` | Adiciona despesa |
| PUT | `/admin/expenses/{id}` | Atualiza despesa |
| DELETE | `/admin/expenses/{id}` | Remove despesa |

### PUT `/admin/tenants/{id}/plan`
```json
{ "plan": "basico | profissional" }
```

### POST `/admin/expenses`
```json
{
  "description": "string",
  "amount": "number",
  "category": "infrastructure | marketing | personnel | tools | other",
  "expenseDate": "date",
  "recurring": "boolean",
  "notes": "string?"
}
```

---

## 21. Database Functions (para implementar como SQL/stored procedures)

| Função | Descrição | Chamada por |
|--------|-----------|-------------|
| `adjust_product_stock(productId, delta, tenantId, userId, type, notes, refType, refId)` | Ajusta estoque e registra movimentação atomicamente | Vendas, Compras, Movimentações manuais |
| `get_user_tenant_id(userId)` | Retorna tenant_id do usuário | Middleware de tenant isolation |
| `has_role(userId, role)` | Verifica se usuário tem role específica | Middleware de autorização |
| `is_super_admin(userId)` | Verifica se é super admin | Middleware admin |

---

## Resumo de Contagem

| Recurso | Endpoints |
|---------|-----------|
| Auth | 5 |
| Profile | 2 |
| Tenant | 2 |
| Users | 4 |
| Products | 5 |
| Categories | 3 |
| Customers | 5 |
| Suppliers | 5 |
| Sales | 5 |
| Purchases | 5 |
| Stock | 3 |
| Financial | 4 |
| Production | 7 |
| Readings | 3 |
| Dashboard | 1 |
| Reports | 5 |
| Plans | 1 |
| Billing | 3 |
| Webhook | 1 |
| Admin | 15 |
| **Total** | **~84 endpoints** |