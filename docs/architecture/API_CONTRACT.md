# API Contract — HydroGestão

## 1. Supabase Client Queries & Mutations

### 1.1 Products (`useProducts.ts`)

| Operação | Método | Tabela | Filtros | Notas |
|----------|--------|--------|---------|-------|
| Listar | SELECT `*` | `products` | `ORDER BY created_at DESC LIMIT 2000` | RLS filtra por tenant |
| Criar | INSERT | `products` | `tenant_id` obrigatório | Verifica limite de plano antes |
| Atualizar | UPDATE | `products` | `WHERE id = editingId` | Não altera `tenant_id` |
| Excluir | DELETE | `products` | `WHERE id = id` | Verifica refs em `sale_items` e `purchase_items` |
| SKU duplicado | SELECT (count) | `products` | `eq tenant_id, eq sku, neq id` | Head-only query |

### 1.2 Customers (`useCustomers.ts`)

| Operação | Método | Tabela | Filtros |
|----------|--------|--------|---------|
| Listar | SELECT `*` | `customers` | `ORDER BY name LIMIT 2000` |
| Criar/Atualizar | INSERT/UPDATE | `customers` | Document uniqueness check per tenant |
| Excluir | DELETE | `customers` | Verifica refs em `sales` |

### 1.3 Suppliers (`useSuppliers.ts`)
Idêntico a Customers, mas verifica refs em `purchases`.

### 1.4 Sales (`useSales.ts`)

| Operação | Método | Tabela | Notas |
|----------|--------|--------|-------|
| Listar | SELECT `*, customers(name)` | `sales` | `ORDER BY created_at DESC LIMIT 100` |
| Criar venda | INSERT | `sales` | Status: `completed` |
| Criar itens | INSERT (batch) | `sale_items` | Array de itens |
| Ajustar estoque | RPC `adjust_product_stock` | — | Delta negativo, tipo `exit`, ref `sale` |
| Rollback estoque | RPC `adjust_product_stock` | — | Delta positivo, tipo `entry`, ref `sale_reversal` |
| Criar financeiro | INSERT | `financial_transactions` | Tipo `receivable`, status `paid` (exceto boleto) |
| Cancelar venda | UPDATE status | `sales` | Status: `cancelled` |
| Cancelar financeiro | UPDATE status | `financial_transactions` | `WHERE reference_id AND reference_type='sale'` |
| Itens da venda | SELECT `*, products(name, unit)` | `sale_items` | `WHERE sale_id` |

### 1.5 Purchases (`usePurchases.ts`)

| Operação | Método | Tabela | Notas |
|----------|--------|--------|-------|
| Listar | SELECT `*, suppliers(name)` | `purchases` | `ORDER BY created_at DESC LIMIT 200` |
| Criar compra | INSERT | `purchases` | Status: `received` |
| Criar itens | INSERT (batch) | `purchase_items` | — |
| Ajustar estoque | RPC `adjust_product_stock` | — | Delta positivo, tipo `entry`, ref `purchase` |
| Criar financeiro | INSERT | `financial_transactions` | Tipo `payable`, status `pending` |
| Cancelar | UPDATE | `purchases` + `financial_transactions` | Reverte estoque, cancela financeiro |

### 1.6 Stock (`useStock.ts`)

| Operação | Método | Notas |
|----------|--------|-------|
| Listar produtos ativos | SELECT `*` | `is_active = true ORDER BY name` |
| Listar movimentações | SELECT `*, products(name, unit)` | `ORDER BY created_at DESC LIMIT 100` |
| Criar movimentação | RPC `adjust_product_stock` | Tipo: `entry`, `exit`, `adjustment` |

### 1.7 Financial (`useFinancial.ts`)

| Operação | Método | Tabela | Notas |
|----------|--------|--------|-------|
| Listar | SELECT `*` | `financial_transactions` | `ORDER BY due_date DESC LIMIT 500` |
| Criar | INSERT | `financial_transactions` | Status: `pending` |
| Marcar pago | UPDATE `status, paid_date` | `financial_transactions` | Valida status anterior |
| Cancelar | UPDATE `status` | `financial_transactions` | Valida status anterior |

### 1.8 Production (`useProduction.ts`)

| Operação | Método | Tabela |
|----------|--------|--------|
| Listar culturas | SELECT `*` | `crops` |
| Criar cultura | INSERT | `crops` |
| Excluir cultura | DELETE | `crops` (verifica refs em `production_batches`) |
| Listar lotes | SELECT `*, crops(name, variety)` | `production_batches` |
| Criar lote | INSERT | `production_batches` (verifica batch_code duplicado) |
| Colher lote | UPDATE | `production_batches` (status → `harvested`) |

### 1.9 Readings (`useReadings.ts`)

| Operação | Método | Tabela |
|----------|--------|--------|
| Listar | SELECT `*, production_batches(batch_code, crops(name))` | `technical_readings` |
| Listar lotes ativos | SELECT (status=growing) | `production_batches` |
| Criar leitura | INSERT | `technical_readings` |
| Excluir leitura | DELETE | `technical_readings` |

### 1.10 Dashboard (`useDashboard.ts`)
Queries read-only em `sales`, `products`, `customers`, `production_batches`, `financial_transactions` com LIMIT 5000.

### 1.11 Reports (`useReports.ts`)
Queries paginadas (loop de 1000 rows) em `sales`, `sale_items`, `purchases`, `products`, `financial_transactions`.

### 1.12 Settings (`useSettings.ts`)

| Operação | Método | Tabela |
|----------|--------|--------|
| Ler tenant | SELECT `*` | `tenants` |
| Salvar tenant | UPDATE (whitelist) | `tenants` |
| Salvar perfil | UPDATE `full_name` | `profiles` |
| Listar usuários | SELECT + join | `profiles` + `user_roles` |
| Alterar papel | UPDATE `role` | `user_roles` |
| Convidar | invoke `invite-user` | — |
| Remover | invoke `remove-user` | — |

---

## 2. Edge Functions

### 2.1 `handle-signup`
- **Método:** POST
- **Auth:** Nenhuma (público)
- **Body:** `{ email, password, fullName, companyName }`
- **Ações:** Cria auth user → cria tenant → cria profile + user_role (admin)
- **Rollback:** Deleta auth user e tenant se falhar
- **Response:** `{ message }` ou `{ error }`

### 2.2 `invite-user`
- **Método:** POST
- **Auth:** Bearer token (requer role=admin)
- **Body:** `{ email, fullName, role }`
- **Ações:** Verifica limite de usuários → cria auth user com senha temporária → cria profile + user_role
- **Rollback:** Deleta auth user se falhar
- **Response:** `{ message, tempPassword }` ou `{ error }`

### 2.3 `remove-user`
- **Método:** POST
- **Auth:** Bearer token (requer role=admin)
- **Body:** `{ userId }`
- **Validações:** UUID format, não pode remover a si mesmo, verifica mesmo tenant, verifica último admin
- **Ações:** Deleta auth user → deleta user_roles → deleta profiles
- **Response:** `{ message }` ou `{ error }`

### 2.4 `create-checkout`
- **Método:** POST
- **Auth:** Bearer token
- **Body:** `{ priceId }`
- **Validações:** priceId formato `price_*`, origin allowed
- **Ações:** Busca/cria customer Stripe → cria checkout session (mode: subscription)
- **Response:** `{ url }` ou `{ error }`

### 2.5 `check-subscription`
- **Método:** POST
- **Auth:** Bearer token
- **Ações:** Busca customer Stripe por email → verifica assinatura ativa → sincroniza tenant (plan, subscription_active)
- **Fallback:** Usuários sem customer Stripe herdam status do tenant
- **Response:** `{ subscribed, product_id, price_id, subscription_end }` ou `{ error }`

### 2.6 `customer-portal`
- **Método:** POST
- **Auth:** Bearer token
- **Ações:** Busca customer Stripe → cria portal session
- **Response:** `{ url }` ou `{ error }`

### 2.7 `stripe-webhook`
- **Método:** POST
- **Auth:** Stripe signature verification
- **Eventos:** `customer.subscription.created`, `updated`, `deleted`
- **Ações:** Busca user por email do customer → atualiza tenant (`subscription_active`, `plan`)
- **Mapeamento:** `prod_U73fVDVBbJjZ9P` → `basico`, `prod_U73go3PTiENjMc` → `profissional`
- **Assinatura inativa:** `subscription_active=false`, `plan='basico'`

### 2.8 `admin-api`
- **Método:** GET/POST (action via query param)
- **Auth:** Bearer token + verificação `super_admins`
- **Actions:**

| Action | Método | Descrição |
|--------|--------|-----------|
| `verify` | GET | Confirma status de super admin |
| `dashboard` | GET | KPIs: tenants, users, plan distribution, growth |
| `tenants` | GET | Lista todos os tenants com contagem de usuários |
| `toggle-tenant` | POST | Ativa/desativa tenant |
| `update-tenant-plan` | POST | Altera plano do tenant |
| `plans` | GET | Lista todos os planos |
| `update-plan` | POST | Edita plano (preço, limites, label) |
| `users` | GET | Lista todos os usuários com tenant e role |
| `update-user-role` | POST | Altera role de qualquer usuário |
| `delete-user` | POST | Exclui usuário (auth + dados) |
| `financial-summary` | GET | MRR/ARR, Stripe data, despesas, lucro |
| `expenses` | GET | Lista despesas do SaaS |
| `add-expense` | POST | Adiciona despesa |
| `update-expense` | POST | Atualiza despesa |
| `delete-expense` | POST | Remove despesa |

---

## 3. Chamadas Stripe (via SDK)

| Operação | SDK Method | Onde |
|----------|-----------|------|
| Buscar customer por email | `stripe.customers.list({ email, limit: 1 })` | checkout, check-subscription, portal, webhook |
| Criar checkout session | `stripe.checkout.sessions.create(...)` | create-checkout |
| Listar assinaturas ativas | `stripe.subscriptions.list({ customer, status: 'active' })` | check-subscription |
| Criar portal session | `stripe.billingPortal.sessions.create(...)` | customer-portal |
| Retrieve customer | `stripe.customers.retrieve(customerId)` | stripe-webhook |
| Verificar assinatura webhook | `stripe.webhooks.constructEventAsync(...)` | stripe-webhook |
| Listar balance transactions | `stripe.balanceTransactions.list(...)` | admin-api (financial-summary) |

---

## 4. Database Functions (RPC)

| Função | Parâmetros | Retorno | Uso |
|--------|-----------|---------|-----|
| `adjust_product_stock` | `_product_id, _delta, _tenant_id, _user_id, _type, _notes, _reference_type, _reference_id` | `numeric` (novo estoque) | Vendas, compras, movimentações manuais |
| `get_user_tenant_id` | `_user_id` | `uuid` | RLS policies |
| `has_role` | `_user_id, _role` | `boolean` | RLS policies |
| `is_super_admin` | `_user_id` | `boolean` | RLS policies, admin-api |