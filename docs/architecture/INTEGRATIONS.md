# Integrations — HydroGestão

## 1. Stripe

### 1.1 Configuração

| Item | Valor |
|------|-------|
| API Version | `2025-08-27.basil` |
| SDK | `stripe@18.5.0` (Deno ESM) |
| Secret Key | `STRIPE_SECRET_KEY` (secret no Supabase) |
| Webhook Secret | `STRIPE_WEBHOOK_SECRET` (secret no Supabase) |

### 1.2 Produtos e Preços

| Plano | Product ID | Price ID | Preço | Modo |
|-------|-----------|----------|-------|------|
| Básico | `prod_U73fVDVBbJjZ9P` | `price_1T8pYEDkqVm3CG03YNWdY2yi` | R$ 99,99/mês | `subscription` |
| Profissional | `prod_U73go3PTiENjMc` | `price_1T8pZHDkqVm3CG03e2YgyU9k` | R$ 199,99/mês | `subscription` |

### 1.3 Checkout Flow

```
Frontend
  → useSubscription.openCheckout(priceId)
  → supabase.functions.invoke("create-checkout", { body: { priceId } })
  → Edge Function:
    1. Autentica usuário via JWT
    2. Busca customer existente: stripe.customers.list({ email })
    3. Cria checkout session:
       - customer ou customer_email
       - line_items: [{ price: priceId, quantity: 1 }]
       - mode: "subscription"
       - success_url: origin/dashboard?subscription=success
       - cancel_url: origin/dashboard?subscription=canceled
    4. Retorna { url }
  → Frontend abre URL em nova aba (window.open)
```

**Arquivo:** `supabase/functions/create-checkout/index.ts`, `src/hooks/useSubscription.ts`

### 1.4 Verificação de Assinatura

```
Frontend (login, page load, manual check)
  → supabase.functions.invoke("check-subscription")
  → Edge Function:
    1. Autentica usuário
    2. Busca customer Stripe por email
    3. Se não tem customer:
       a. Busca profile → tenant
       b. Se tenant.subscription_active = true → retorna subscribed:true (invited user)
       c. Senão → subscribed:false
    4. Se tem customer:
       a. stripe.subscriptions.list({ customer, status: 'active' })
       b. Se ativa: sincroniza tenant (plan, subscription_active=true)
       c. Se inativa: marca tenant subscription_active=false
    5. Retorna { subscribed, product_id, price_id, subscription_end }
```

**Arquivo:** `supabase/functions/check-subscription/index.ts`

### 1.5 Portal do Cliente

```
Frontend
  → useSubscription.openPortal()
  → supabase.functions.invoke("customer-portal")
  → Edge Function:
    1. Autentica usuário
    2. Busca customer Stripe
    3. stripe.billingPortal.sessions.create({ customer, return_url: origin/dashboard })
    4. Retorna { url }
  → Frontend abre URL em nova aba
```

**Arquivo:** `supabase/functions/customer-portal/index.ts`

### 1.6 Webhook Events

**Endpoint:** `supabase/functions/stripe-webhook/index.ts`

| Evento | Ação |
|--------|------|
| `customer.subscription.created` | Busca user por email → atualiza tenant: `subscription_active=true`, `plan=<mapeado>` |
| `customer.subscription.updated` | Mesmo processamento — atualiza plano se product_id mudou |
| `customer.subscription.deleted` | Busca user por email → atualiza tenant: `subscription_active=false`, `plan='basico'` |

**Mapeamento de produtos:**
```typescript
const planMap = {
  "prod_U73fVDVBbJjZ9P": "basico",
  "prod_U73go3PTiENjMc": "profissional",
};
```

**Verificação:** `stripe.webhooks.constructEventAsync(body, signature, webhookSecret)`

**Fluxo de lookup do user:**
1. `subscription.customer` → customer ID
2. `stripe.customers.retrieve(customerId)` → email
3. `supabaseClient.auth.admin.listUsers({ filter: 'email.eq.EMAIL' })` → user
4. `profiles.select('tenant_id').eq('user_id', user.id)` → tenant_id
5. `tenants.update(...)` com plan e subscription_active

### 1.7 Balance Transactions (Admin Financial)

O `admin-api` action `financial-summary` busca `stripe.balanceTransactions.list({ type: 'charge', created: { gte: 6 meses } })` para calcular:
- Receita bruta real do Stripe
- Taxas do Stripe (fees)
- Receita líquida
- Dados mensais para gráficos

**Arquivo:** `supabase/functions/admin-api/index.ts` linhas 370-431

---

## 2. Supabase Auth

### 2.1 Métodos Utilizados

| Método | Uso | Arquivo |
|--------|-----|---------|
| `signInWithPassword` | Login | `Auth.tsx` |
| `resetPasswordForEmail` | Solicitar recuperação | `Auth.tsx` |
| `updateUser({ password })` | Redefinir senha | `ResetPassword.tsx` |
| `signOut` | Logout | `AuthContext.tsx` |
| `getSession` | Verificar sessão ativa | `AuthContext.tsx` |
| `onAuthStateChange` | Listener de mudanças de auth | `AuthContext.tsx` |
| `getUser(token)` | Validar token em Edge Functions | Todas as Edge Functions |
| `admin.createUser` | Criar usuário (signup/invite) | `handle-signup`, `invite-user` |
| `admin.deleteUser` | Remover usuário | `remove-user`, `admin-api` |
| `admin.listUsers` | Buscar usuário por email | `stripe-webhook` |

### 2.2 Configuração
- Auto-confirmação de email habilitada no signup (`email_confirm: true` via admin API)
- Sem provedores sociais (apenas email/password)
- Senha mínima: 6 caracteres

---

## 3. Email

O sistema **não envia emails customizados**. Os únicos emails enviados são:
- **Recuperação de senha:** Gerenciado automaticamente pelo Supabase Auth via `resetPasswordForEmail`
- Templates de email padrão do Supabase (não customizados no código)

**Nota:** O convite de usuário NÃO envia email — a senha temporária é exibida ao admin na interface para compartilhar manualmente.

---

## 4. APIs Externas

Além do Stripe e Supabase Auth, **nenhuma outra API externa** é utilizada. Todo processamento é feito via:
- Supabase Database (PostgreSQL) para persistência
- Supabase Edge Functions (Deno) para lógica serverless
- Stripe SDK para pagamentos

---

## 5. Inconsistências Identificadas

| # | Descrição | Localização |
|---|-----------|-------------|
| 1 | O mapeamento `planMap` (product_id → plan slug) está **duplicado** em 3 arquivos: `check-subscription/index.ts` (linhas 96-99), `stripe-webhook/index.ts` (linhas 9-12) e `lib/stripePlans.ts` (linhas 3-16). Deveria ser centralizado. |
| 2 | A Landing page (`Landing.tsx`) exibe preços hardcoded (`R$ 99,99`, `R$ 199,99`) em vez de buscar da tabela `plans`. Se os preços forem alterados via admin, a landing ficará desatualizada. |
| 3 | O `subscribe page` lista features dos planos hardcoded (ex: "Até 50 produtos"). Se os limites forem alterados via admin, a descrição ficará inconsistente. |
| 4 | `check-subscription` usa `SUPABASE_SERVICE_ROLE_KEY` mas `create-checkout` usa `SUPABASE_ANON_KEY`. Ambos autenticam via token, mas o nível de privilégio é diferente. |
| 5 | O status `overdue` das transações financeiras é calculado apenas no frontend (`useFinancial.ts`), não existe no banco. Queries diretas ao banco não refletem esse status. |
| 6 | A tabela `sales` tem status default `'open'` mas o código sempre cria vendas com status `'completed'`. O status `'open'` nunca é usado. |