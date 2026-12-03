# Data Model — HydroGestão

## 1. Enums

```sql
CREATE TYPE public.app_role AS ENUM ('admin', 'operator', 'financial');
```

## 2. Tabelas

### 2.1 tenants
Empresa/organização no sistema multi-tenant.

| Coluna | Tipo | Nullable | Default | Descrição |
|--------|------|----------|---------|-----------|
| id | uuid | NOT NULL | `gen_random_uuid()` | PK |
| name | text | NOT NULL | — | Nome da empresa |
| document | text | YES | NULL | CNPJ/CPF |
| email | text | YES | NULL | Email corporativo |
| phone | text | YES | NULL | Telefone |
| address | text | YES | NULL | Endereço |
| city | text | YES | NULL | Cidade |
| state | text | YES | NULL | Estado (UF) |
| zip_code | text | YES | NULL | CEP |
| plan | text | NOT NULL | `'basico'` | Slug do plano ativo |
| is_active | boolean | NOT NULL | `true` | Empresa ativa (controlada por super admin) |
| subscription_active | boolean | NOT NULL | `false` | Assinatura Stripe ativa |
| created_at | timestamptz | NOT NULL | `now()` | — |
| updated_at | timestamptz | NOT NULL | `now()` | — |

**RLS:**
- SELECT: Usuário vê apenas seu próprio tenant (`id = get_user_tenant_id(auth.uid())`).
- UPDATE: Apenas admins do tenant podem atualizar (`has_role(auth.uid(), 'admin')`).
- INSERT: Bloqueado (`WITH CHECK (false)`) — criação via Edge Function.
- DELETE: Bloqueado (sem policy).

---

### 2.2 profiles
Perfil de usuário vinculado ao tenant.

| Coluna | Tipo | Nullable | Default | Descrição |
|--------|------|----------|---------|-----------|
| id | uuid | NOT NULL | `gen_random_uuid()` | PK |
| user_id | uuid | NOT NULL | — | FK para `auth.users.id` (não declarada em schema, via lógica) |
| tenant_id | uuid | NOT NULL | — | FK → `tenants.id` |
| full_name | text | NOT NULL | — | Nome completo |
| avatar_url | text | YES | NULL | URL do avatar |
| created_at | timestamptz | NOT NULL | `now()` | — |
| updated_at | timestamptz | NOT NULL | `now()` | — |

**RLS:**
- SELECT: Usuários veem profiles do mesmo tenant.
- UPDATE: Usuário só atualiza seu próprio profile (`user_id = auth.uid()`), e não pode mudar o tenant_id.
- INSERT: Bloqueado (`WITH CHECK (false)`) — criação via Edge Function.
- DELETE: Bloqueado.

---

### 2.3 user_roles
Papéis de cada usuário por tenant.

| Coluna | Tipo | Nullable | Default | Descrição |
|--------|------|----------|---------|-----------|
| id | uuid | NOT NULL | `gen_random_uuid()` | PK |
| user_id | uuid | NOT NULL | — | FK para `auth.users.id` (lógica) |
| tenant_id | uuid | NOT NULL | — | FK → `tenants.id` |
| role | app_role | NOT NULL | `'operator'` | Papel do usuário |

**RLS:**
- SELECT: Usuários do mesmo tenant podem ver roles.
- ALL (admin): Admins do tenant gerenciam roles (`has_role(auth.uid(), 'admin')`).

---

### 2.4 plans
Configuração dos planos do SaaS.

| Coluna | Tipo | Nullable | Default | Descrição |
|--------|------|----------|---------|-----------|
| id | text | NOT NULL | — | PK (slug: `basico`, `profissional`) |
| label | text | NOT NULL | — | Nome de exibição |
| price | numeric | NOT NULL | `0` | Preço mensal (R$) |
| product_limit | integer | YES | NULL | Limite de produtos (NULL = ilimitado) |
| user_limit | integer | YES | NULL | Limite de usuários (NULL = ilimitado) |
| description | text | YES | NULL | Descrição |
| is_active | boolean | NOT NULL | `true` | Plano ativo |
| created_at | timestamptz | NOT NULL | `now()` | — |
| updated_at | timestamptz | NOT NULL | `now()` | — |

**RLS:**
- SELECT: Público (qualquer um pode ler planos ativos).
- INSERT/UPDATE/DELETE: Bloqueado (gerenciado via admin-api com service role key).

---

### 2.5 products

| Coluna | Tipo | Nullable | Default | Descrição |
|--------|------|----------|---------|-----------|
| id | uuid | NOT NULL | `gen_random_uuid()` | PK |
| tenant_id | uuid | NOT NULL | — | FK → `tenants.id` |
| category_id | uuid | YES | NULL | FK → `product_categories.id` |
| name | text | NOT NULL | — | Nome do produto |
| sku | text | YES | NULL | Código SKU (único por tenant) |
| unit | text | NOT NULL | `'un'` | Unidade de medida |
| batch | text | YES | NULL | Lote |
| cost_price | numeric | NOT NULL | `0` | Preço de custo |
| sale_price | numeric | NOT NULL | `0` | Preço de venda |
| min_stock | numeric | NOT NULL | `0` | Estoque mínimo para alerta |
| current_stock | numeric | NOT NULL | `0` | Estoque atual |
| expiry_date | date | YES | NULL | Data de validade |
| is_active | boolean | NOT NULL | `true` | Produto ativo |
| created_at | timestamptz | NOT NULL | `now()` | — |
| updated_at | timestamptz | NOT NULL | `now()` | — |

**RLS:** Tenant isolation (`tenant_id = get_user_tenant_id(auth.uid())`).

---

### 2.6 product_categories

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | `gen_random_uuid()` |
| tenant_id | uuid | NOT NULL | — |
| name | text | NOT NULL | — |
| description | text | YES | NULL |
| created_at | timestamptz | NOT NULL | `now()` |

**RLS:** Tenant isolation.

---

### 2.7 customers

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | `gen_random_uuid()` |
| tenant_id | uuid | NOT NULL | — |
| name | text | NOT NULL | — |
| document | text | YES | NULL |
| email | text | YES | NULL |
| phone | text | YES | NULL |
| address | text | YES | NULL |
| city | text | YES | NULL |
| state | text | YES | NULL |
| notes | text | YES | NULL |
| created_at / updated_at | timestamptz | NOT NULL | `now()` |

**RLS:** Tenant isolation.

---

### 2.8 suppliers
Estrutura idêntica a `customers`. **RLS:** Tenant isolation.

---

### 2.9 sales

| Coluna | Tipo | Nullable | Default | Descrição |
|--------|------|----------|---------|-----------|
| id | uuid | NOT NULL | `gen_random_uuid()` | PK |
| tenant_id | uuid | NOT NULL | — | FK → `tenants.id` |
| customer_id | uuid | YES | NULL | FK → `customers.id` |
| user_id | uuid | NOT NULL | — | Usuário que criou |
| total | numeric | NOT NULL | `0` | Valor total (com desconto aplicado) |
| discount | numeric | NOT NULL | `0` | Valor do desconto |
| payment_method | text | YES | NULL | Forma de pagamento |
| status | text | NOT NULL | `'open'` | Status: `open`, `completed`, `cancelled` |
| notes | text | YES | NULL | — |
| created_at / updated_at | timestamptz | NOT NULL | `now()` | — |

**RLS:** Tenant isolation.

---

### 2.10 sale_items

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | `gen_random_uuid()` |
| sale_id | uuid | NOT NULL | FK → `sales.id` |
| product_id | uuid | NOT NULL | FK → `products.id` |
| quantity | numeric | NOT NULL | — |
| unit_price | numeric | NOT NULL | — |
| total | numeric | NOT NULL | — |
| created_at | timestamptz | NOT NULL | `now()` |

**RLS:** Tenant isolation via join com `sales` (`sale_id IN (SELECT id FROM sales WHERE tenant_id = ...)`).

---

### 2.11 purchases

| Coluna | Tipo | Nullable | Default | Descrição |
|--------|------|----------|---------|-----------|
| id | uuid | NOT NULL | `gen_random_uuid()` | PK |
| tenant_id | uuid | NOT NULL | — | FK → `tenants.id` |
| supplier_id | uuid | YES | NULL | FK → `suppliers.id` |
| user_id | uuid | NOT NULL | — | Usuário que criou |
| invoice_number | text | YES | NULL | Número da nota fiscal |
| total | numeric | NOT NULL | `0` | Valor total |
| status | text | NOT NULL | `'pending'` | Status: `pending`, `received`, `cancelled` |
| notes | text | YES | NULL | — |
| created_at / updated_at | timestamptz | NOT NULL | `now()` | — |

**RLS:** Tenant isolation.

---

### 2.12 purchase_items
Estrutura idêntica a `sale_items`, com FK para `purchases.id`.
**RLS:** Tenant isolation via join com `purchases`.

---

### 2.13 financial_transactions

| Coluna | Tipo | Nullable | Default | Descrição |
|--------|------|----------|---------|-----------|
| id | uuid | NOT NULL | `gen_random_uuid()` | PK |
| tenant_id | uuid | NOT NULL | — | FK → `tenants.id` |
| type | text | NOT NULL | — | `receivable` ou `payable` |
| description | text | NOT NULL | — | — |
| amount | numeric | NOT NULL | — | Valor |
| due_date | date | NOT NULL | — | Data de vencimento |
| paid_date | date | YES | NULL | Data de pagamento |
| status | text | NOT NULL | `'pending'` | `pending`, `paid`, `cancelled` |
| reference_type | text | YES | NULL | `sale`, `purchase`, etc. |
| reference_id | uuid | YES | NULL | ID do registro de referência |
| created_at / updated_at | timestamptz | NOT NULL | `now()` | — |

**RLS:** Tenant isolation.

---

### 2.14 stock_movements

| Coluna | Tipo | Nullable | Default | Descrição |
|--------|------|----------|---------|-----------|
| id | uuid | NOT NULL | `gen_random_uuid()` | PK |
| tenant_id | uuid | NOT NULL | — | FK → `tenants.id` |
| product_id | uuid | NOT NULL | FK → `products.id` | — |
| type | text | NOT NULL | — | `entry`, `exit`, `adjustment` |
| quantity | numeric | NOT NULL | — | Delta (positivo ou negativo) |
| reference_type | text | YES | NULL | `sale`, `purchase`, `sale_reversal`, `purchase_reversal` |
| reference_id | uuid | YES | NULL | — |
| user_id | uuid | NOT NULL | — | Usuário que executou |
| notes | text | YES | NULL | — |
| created_at | timestamptz | NOT NULL | `now()` | — |

**RLS:** Tenant isolation.

---

### 2.15 crops

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | `gen_random_uuid()` |
| tenant_id | uuid | NOT NULL | — |
| name | text | NOT NULL | — |
| variety | text | YES | NULL |
| cycle_days | integer | YES | NULL |
| estimated_yield | numeric | YES | NULL |
| yield_unit | text | YES | `'kg'` |
| notes | text | YES | NULL |
| created_at | timestamptz | NOT NULL | `now()` |

**RLS:** Tenant isolation.

---

### 2.16 production_batches

| Coluna | Tipo | Nullable | Default | Descrição |
|--------|------|----------|---------|-----------|
| id | uuid | NOT NULL | `gen_random_uuid()` | PK |
| tenant_id | uuid | NOT NULL | — | FK → `tenants.id` |
| crop_id | uuid | NOT NULL | FK → `crops.id` | — |
| batch_code | text | NOT NULL | — | Código único do lote |
| start_date | date | NOT NULL | — | — |
| expected_harvest | date | YES | NULL | — |
| actual_harvest | date | YES | NULL | — |
| quantity_planted | numeric | YES | NULL | — |
| quantity_harvested | numeric | YES | NULL | — |
| loss_quantity | numeric | YES | `0` | — |
| status | text | NOT NULL | `'growing'` | `growing`, `harvested`, `cancelled` |
| notes | text | YES | NULL | — |
| created_at / updated_at | timestamptz | NOT NULL | `now()` | — |

**RLS:** Tenant isolation.

---

### 2.17 technical_readings

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | `gen_random_uuid()` |
| tenant_id | uuid | NOT NULL | — |
| batch_id | uuid | YES | FK → `production_batches.id` |
| ph | numeric | YES | NULL |
| ec | numeric | YES | NULL |
| temperature | numeric | YES | NULL |
| recorded_by | uuid | YES | NULL |
| notes | text | YES | NULL |
| recorded_at | timestamptz | NOT NULL | `now()` |

**RLS:** Tenant isolation.

---

### 2.18 super_admins

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | `gen_random_uuid()` |
| user_id | uuid | NOT NULL | — |
| created_at | timestamptz | NOT NULL | `now()` |

**RLS:** SELECT apenas para super admins (`is_super_admin(auth.uid())`). INSERT/UPDATE/DELETE bloqueados.

---

### 2.19 saas_expenses

| Coluna | Tipo | Nullable | Default | Descrição |
|--------|------|----------|---------|-----------|
| id | uuid | NOT NULL | `gen_random_uuid()` | PK |
| description | text | NOT NULL | — | — |
| amount | numeric | NOT NULL | `0` | Valor |
| category | text | NOT NULL | `'other'` | `hosting`, `tools`, `marketing`, `salary`, `other` |
| expense_date | date | NOT NULL | `CURRENT_DATE` | — |
| recurring | boolean | NOT NULL | `false` | Se é despesa recorrente mensal |
| notes | text | YES | NULL | — |
| created_at / updated_at | timestamptz | NOT NULL | `now()` | — |

**RLS:** Apenas super admins (`is_super_admin(auth.uid())`).

## 3. Funções de Banco

| Função | Tipo | Descrição |
|--------|------|-----------|
| `get_user_tenant_id(uuid)` → uuid | STABLE, SECURITY DEFINER | Retorna o `tenant_id` do perfil do usuário. |
| `has_role(uuid, app_role)` → boolean | STABLE, SECURITY DEFINER | Verifica se o usuário tem o papel especificado no tenant. |
| `is_super_admin(uuid)` → boolean | STABLE, SECURITY DEFINER | Verifica se o usuário está na tabela `super_admins`. |
| `adjust_product_stock(...)` → numeric | SECURITY DEFINER | Atualiza estoque atomicamente e registra movimento. Bloqueia estoque negativo. |
| `check_product_limit()` → trigger | SECURITY DEFINER | Trigger que bloqueia INSERT de produtos acima do limite do plano. |
| `update_updated_at_column()` → trigger | — | Atualiza `updated_at` automaticamente. |

## 4. Diagrama de Relacionamentos (Simplificado)

```
tenants ─┬─── profiles ──── user_roles
         ├─── products ──── product_categories
         │      ├──── sale_items ──── sales ──── customers
         │      ├──── purchase_items ──── purchases ──── suppliers
         │      └──── stock_movements
         ├─── financial_transactions
         ├─── crops ──── production_batches ──── technical_readings
         └─── (plan → plans.id)

super_admins (standalone)
saas_expenses (standalone, admin-only)
```