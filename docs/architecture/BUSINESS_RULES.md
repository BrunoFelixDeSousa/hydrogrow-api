# Business Rules — HydroGestão

## 1. Multi-Tenancy & Isolamento de Dados

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| MT-01 | Todo dado operacional pertence a um tenant e só pode ser acessado por usuários desse tenant. | RLS com `tenant_id = get_user_tenant_id(auth.uid())` em todas as tabelas operacionais. |
| MT-02 | A função `get_user_tenant_id` busca o `tenant_id` do `profiles` do usuário autenticado. | `supabase/functions` e DB function `get_user_tenant_id`. |
| MT-03 | Tenants são criados exclusivamente via Edge Function `handle-signup` (RLS bloqueia INSERT direto). | Policy `Block client tenant creation` com `WITH CHECK (false)`. |
| MT-04 | Profiles são criados exclusivamente via Edge Functions (RLS bloqueia INSERT direto). | Policy `Block client profile creation` com `WITH CHECK (false)`. |

## 2. Autenticação

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| AUT-01 | Cadastro requer: email válido (≤255 chars), senha (6-128 chars), nome (2-100 chars), nome da empresa (2-100 chars). | `supabase/functions/handle-signup/index.ts` linhas 24-44. |
| AUT-02 | Email é auto-confirmado no cadastro (`email_confirm: true`). | `handle-signup/index.ts` linha 55. |
| AUT-03 | Cadastro é atômico: se falhar a criação de tenant/profile/role, o auth user é deletado (cleanup). | `handle-signup/index.ts` linhas 78-108. |
| AUT-04 | O criador da empresa recebe automaticamente o papel "admin". | `handle-signup/index.ts` linha 97. |
| AUT-05 | Convite gera senha temporária (`crypto.randomUUID().slice(0,12) + "A1!"`). | `invite-user/index.ts` linha 120. |
| AUT-06 | Senha mínima para redefinição: 6 caracteres, nova senha ≠ senha atual. | `src/pages/ResetPassword.tsx` linhas 43-46. |
| AUT-07 | Link de recuperação usa `type=recovery` no hash da URL. | `ResetPassword.tsx` linhas 29-31. |

## 3. RBAC (Controle de Acesso Baseado em Papéis)

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| RBAC-01 | Papéis disponíveis: `admin`, `operator`, `financial` (enum `app_role`). | DB enum `app_role`. |
| RBAC-02 | Admin tem acesso a todos os módulos. | `RoleGuard.tsx` linha 13: `if (role === "admin") return children`. |
| RBAC-03 | Operador acessa: Dashboard, Produtos, Clientes, Fornecedores, Estoque, Vendas, Compras, Produção, Leituras. | `App.tsx` linhas 79-87: `allowedRoles`. |
| RBAC-04 | Financeiro acessa: Dashboard, Compras, Financeiro, Relatórios. | `App.tsx` linhas 84-88. |
| RBAC-05 | Rotas não autorizadas redirecionam para `/dashboard`. | `RoleGuard.tsx` linha 16. |
| RBAC-06 | Apenas admin pode acessar Configurações. | `App.tsx` linha 90. |
| RBAC-07 | Apenas admin pode convidar/remover usuários e alterar papéis. | `invite-user` linha 80, `remove-user` linha 76, `useSettings.ts` — `isAdmin`. |
| RBAC-08 | Não é possível alterar o papel do último admin do tenant. | `useSettings.ts` linhas 93-112, `remove-user` linhas 98-117. |
| RBAC-09 | Não é possível remover a si mesmo. | `remove-user/index.ts` linhas 57-62. |
| RBAC-10 | Validação de papéis: apenas `admin`, `operator`, `financial` são aceitos. | `invite-user` linha 44, `useSettings.ts` linha 89. |

## 4. Billing / Stripe

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| BILL-01 | Sem assinatura ativa → redirect para `/assinar` (exceto onboarding e subscribe). | `ProtectedRoute.tsx` linhas 38-39. |
| BILL-02 | Plano Básico: `prod_U73fVDVBbJjZ9P` / `price_1T8pYEDkqVm3CG03YNWdY2yi` — R$ 99,99/mês. | `lib/stripePlans.ts` linhas 3-8. |
| BILL-03 | Plano Profissional: `prod_U73go3PTiENjMc` / `price_1T8pZHDkqVm3CG03e2YgyU9k` — R$ 199,99/mês. | `lib/stripePlans.ts` linhas 10-15. |
| BILL-04 | `priceId` deve ter formato `price_*`; validado no checkout. | `create-checkout/index.ts` linha 32. |
| BILL-05 | Checkout do Stripe abre em nova aba. | `useSubscription.ts` linha 59: `window.open(url, "_blank")`. |
| BILL-06 | Origens permitidas no checkout: `hydrogestao.com.br`, `localhost:*`, `*.lovable.app`. | `create-checkout/index.ts` linhas 46-55. |
| BILL-07 | Webhook do Stripe sincroniza `subscription_active` e `plan` no tenant. | `stripe-webhook/index.ts` linhas 79-91. |
| BILL-08 | Eventos de webhook tratados: `customer.subscription.created`, `updated`, `deleted`. | `stripe-webhook/index.ts` linhas 46-49. |
| BILL-09 | Assinatura inativa → tenant recebe `subscription_active=false`, plano volta para `basico`. | `stripe-webhook/index.ts` linha 87. |
| BILL-10 | Usuários convidados (sem customer Stripe) herdam o status de assinatura do tenant. | `check-subscription/index.ts` linhas 39-58. |
| BILL-11 | `check-subscription` é chamado no login, page load e via `checkSubscription()`. | `AuthContext.tsx` linhas 86-91, 103-109. |

## 5. Limites de Plano

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| LIM-01 | Limite de produtos vem da tabela `plans.product_limit` (NULL = ilimitado). | `usePlanLimits.ts` linha 29. |
| LIM-02 | Limite de usuários vem da tabela `plans.user_limit` (NULL = ilimitado). | `usePlanLimits.ts` linha 30. |
| LIM-03 | Verificação de limite de produtos no frontend antes de criar. | `useProducts.ts` linhas 34-37. |
| LIM-04 | Verificação de limite de produtos no backend via trigger `check_product_limit`. | DB function `check_product_limit`. |
| LIM-05 | Verificação de limite de usuários no `invite-user` antes de criar. | `invite-user/index.ts` linhas 90-117. |
| LIM-06 | Conta apenas produtos ativos (`is_active=true`) para o limite. | `usePlanLimits.ts` linha 45. |

## 6. Produtos

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| PRD-01 | Nome é obrigatório e não pode ser vazio. | `useProducts.ts` linha 39. |
| PRD-02 | Preço de custo e venda devem ser ≥ 0. | `useProducts.ts` linhas 43-44. |
| PRD-03 | Estoque mínimo deve ser ≥ 0. | `useProducts.ts` linha 45. |
| PRD-04 | SKU deve ser único dentro do tenant. | `useProducts.ts` linhas 57-70. |
| PRD-05 | Alerta visual se preço de venda < preço de custo. | `useProducts.ts` linhas 48-54. |
| PRD-06 | Não é possível excluir produto com vendas ou compras vinculadas. | `useProducts.ts` linhas 99-107. |
| PRD-07 | Unidade padrão: `un`. | DB default `'un'::text`. |

## 7. Clientes

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| CLI-01 | Nome é obrigatório. | `useCustomers.ts` linha 31. |
| CLI-02 | CPF/CNPJ deve ser único dentro do tenant. | `useCustomers.ts` linhas 34-47. |
| CLI-03 | Não é possível excluir cliente com vendas vinculadas. | `useCustomers.ts` linhas 73-80. |

## 8. Fornecedores

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| FOR-01 | Nome é obrigatório. | `useSuppliers.ts` linha 31. |
| FOR-02 | CPF/CNPJ deve ser único dentro do tenant. | `useSuppliers.ts` linhas 34-47. |
| FOR-03 | Não é possível excluir fornecedor com compras vinculadas. | `useSuppliers.ts` linhas 73-80. |

## 9. Vendas

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| VND-01 | Pelo menos 1 item obrigatório. | `useSales.ts` linha 57. |
| VND-02 | Quantidade > 0 e preço unitário ≥ 0 para cada item. | `useSales.ts` linhas 59-61. |
| VND-03 | Não permite produto duplicado na mesma venda. | `useSales.ts` linhas 65-68. |
| VND-04 | Total recalculado no backend (subtotal - desconto); validado contra o total informado (tolerância 0.01). | `useSales.ts` linhas 71-76. |
| VND-05 | Desconto ≥ 0 e ≤ subtotal. | `useSales.ts` linhas 62, 77. |
| VND-06 | Total deve ser > 0. | `useSales.ts` linha 73. |
| VND-07 | Venda criada com status `completed`. | `useSales.ts` linha 89. |
| VND-08 | Estoque é decrementado atomicamente via `adjust_product_stock` com rollback em caso de falha. | `useSales.ts` linhas 106-140. |
| VND-09 | Lançamento financeiro tipo `receivable` é gerado automaticamente. | `useSales.ts` linhas 142-152. |
| VND-10 | Se forma de pagamento ≠ `boleto`, lançamento já nasce como `paid`. | `useSales.ts` linhas 148-149. |
| VND-11 | Cancelamento reverte estoque (best-effort) e cancela lançamento financeiro. | `useSales.ts` linhas 166-228. |
| VND-12 | Não permite cancelamento duplo (verifica status antes). | `useSales.ts` linhas 171-177. |

## 10. Compras

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| CMP-01 | Pelo menos 1 item obrigatório. | `usePurchases.ts` linha 57. |
| CMP-02 | Quantidade > 0 e preço unitário ≥ 0 para cada item. | `usePurchases.ts` linhas 59-61. |
| CMP-03 | Não permite produto duplicado na mesma compra. | `usePurchases.ts` linhas 63-66. |
| CMP-04 | Total recalculado e validado (tolerância 0.01). | `usePurchases.ts` linhas 69-73. |
| CMP-05 | Compra criada com status `received`. | `usePurchases.ts` linha 84. |
| CMP-06 | Estoque é incrementado atomicamente via `adjust_product_stock` com rollback em caso de falha. | `usePurchases.ts` linhas 100-135. |
| CMP-07 | Lançamento financeiro tipo `payable` (status `pending`) é gerado automaticamente. | `usePurchases.ts` linhas 138-147. |
| CMP-08 | Cancelamento reverte estoque e cancela lançamento financeiro. | `usePurchases.ts` linhas 161-223. |
| CMP-09 | Não permite cancelamento duplo. | `usePurchases.ts` linhas 166-172. |

## 11. Estoque

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| STK-01 | Quantidade de movimentação > 0. | `useStock.ts` linha 42. |
| STK-02 | Saída não pode exceder o estoque atual. | `useStock.ts` linhas 53-55. |
| STK-03 | Ajuste define o valor absoluto (delta = novo - atual). | `useStock.ts` linhas 57-58. |
| STK-04 | Função `adjust_product_stock` é atômica: atualiza `current_stock` e cria `stock_movement` em transação. | DB function `adjust_product_stock`. |
| STK-05 | Estoque negativo é bloqueado pela função (RAISE EXCEPTION). | DB function `adjust_product_stock` — `IF _new_stock < 0 THEN RAISE`. |

## 12. Financeiro

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| FIN-01 | Descrição obrigatória. | `useFinancial.ts` linha 42. |
| FIN-02 | Valor deve ser > 0. | `useFinancial.ts` linha 43. |
| FIN-03 | Data de vencimento obrigatória. | `useFinancial.ts` linha 44. |
| FIN-04 | Lançamentos pendentes com `due_date < hoje` são automaticamente marcados como `overdue` no frontend. | `useFinancial.ts` linhas 30-33. |
| FIN-05 | Só pode marcar como pago lançamentos `pending` ou `overdue`. | `useFinancial.ts` linhas 71-78. |
| FIN-06 | Não pode pagar lançamento cancelado. | `useFinancial.ts` linha 78. |
| FIN-07 | Não pode cancelar lançamento já pago. | `useFinancial.ts` linha 105. |
| FIN-08 | Data de pagamento deve ter formato `yyyy-MM-dd`. | `useFinancial.ts` linha 68. |
| FIN-09 | Status possíveis: `pending`, `paid`, `overdue` (virtual), `cancelled`. | Tipo `TransactionStatus` em `useFinancial.ts`. |

## 13. Produção

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| PRH-01 | Nome da cultura obrigatório. | `useProduction.ts` linha 40. |
| PRH-02 | Dias de ciclo devem ser positivos (se informados). | `useProduction.ts` linhas 41-42. |
| PRH-03 | Rendimento estimado ≥ 0 (se informado). | `useProduction.ts` linhas 43-44. |
| PRH-04 | Cultura com lotes vinculados não pode ser excluída. | `useProduction.ts` linhas 68-74. |
| PRH-05 | Código de lote é obrigatório e único dentro do tenant. | `useProduction.ts` linhas 92, 99-103. |
| PRH-06 | Data de início obrigatória. | `useProduction.ts` linha 93. |
| PRH-07 | Data de colheita esperada não pode ser anterior à data de início. | `useProduction.ts` linha 96. |
| PRH-08 | Quantidade plantada deve ser positiva. | `useProduction.ts` linha 95. |
| PRH-09 | Lote já colhido ou cancelado não pode ser colhido novamente. | `useProduction.ts` linhas 134-135. |
| PRH-10 | Data da colheita não pode ser anterior à data de início do lote. | `useProduction.ts` linha 138. |
| PRH-11 | Status possíveis do lote: `growing` (padrão), `harvested`, `cancelled`. | DB default `'growing'::text`. |

## 14. Leituras Técnicas

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| LT-01 | Pelo menos uma medição (pH, EC ou temperatura) é obrigatória. | `useReadings.ts` linhas 48-49. |
| LT-02 | pH deve estar entre 0 e 14. | `useReadings.ts` linha 51. |
| LT-03 | EC deve ser ≥ 0. | `useReadings.ts` linha 52. |
| LT-04 | Temperatura deve estar entre -50 e 80°C. | `useReadings.ts` linha 53. |

## 15. Tenant Desativado

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| TD-01 | Tenant com `is_active=false` bloqueia acesso ao sistema (mostra tela de "Conta Desativada"). | `ProtectedRoute.tsx` linhas 18-32. |
| TD-02 | Apenas super admin pode ativar/desativar tenants. | `admin-api` action `toggle-tenant`. |

## 16. Admin CMS (Super Admin)

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| SA-01 | Acesso ao CMS requer registro na tabela `super_admins`. | `admin-api/index.ts` linhas 67-78. |
| SA-02 | Validação via função `is_super_admin` (SECURITY DEFINER). | DB function `is_super_admin`. |
| SA-03 | Super admin não pode excluir a si mesmo. | `admin-api/index.ts` linhas 289-291. |
| SA-04 | Não pode excluir o último admin de um tenant (via CMS). | `admin-api/index.ts` linhas 302-316. |
| SA-05 | Plano editado deve existir na tabela `plans`. | `admin-api/index.ts` linhas 169-175. |
| SA-06 | Categorias de despesa válidas: `hosting`, `tools`, `marketing`, `salary`, `other`. | `admin-api/index.ts` linha 522. |
| SA-07 | Despesas recorrentes são contabilizadas em todos os meses (a partir da data de criação). | `admin-api/index.ts` linhas 463-471. |
| SA-08 | MRR bruto = soma dos preços dos planos dos tenants ativos com assinatura ativa. | `admin-api/index.ts` linhas 353-363. |
| SA-09 | MRR líquido = MRR bruto - (MRR bruto × taxa de fee do Stripe do mês corrente). | `admin-api/index.ts` linhas 485-486. |

## 17. Segurança

| Regra | Descrição | Implementação |
|-------|-----------|---------------|
| SEC-01 | Mensagens de erro são sanitizadas (apenas mensagens conhecidas são retornadas). | `admin-api` `sanitizeErrorMessage`, `create-checkout`, `check-subscription`, `customer-portal`. |
| SEC-02 | UUIDs são validados com regex antes de uso em queries. | `admin-api` `requireUUID`, `remove-user` linhas 32-38. |
| SEC-03 | Campos de tenant editáveis são filtrados (whitelist: name, document, email, phone, address, city, state, zip_code). | `useSettings.ts` linhas 30-34, `Onboarding.tsx` linha 39. |
| SEC-04 | Não é possível manipular `plan`, `subscription_active` ou `is_active` via client-side. | `useSettings.ts` — whitelist de campos seguros. |
| SEC-05 | Edge Functions usam `SUPABASE_SERVICE_ROLE_KEY` apenas para operações administrativas (bypass RLS). | Todas as Edge Functions admin. |