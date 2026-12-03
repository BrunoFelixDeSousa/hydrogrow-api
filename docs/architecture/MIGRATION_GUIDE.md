# HydroGestão — Guia Técnico de Reimplementação
## Java 25 + Quarkus 4 + Next.js 16 + PostgreSQL

> Documento de migração completo do SaaS HydroGestão (atualmente React + Vite + Supabase) para uma arquitetura cloud-native baseada em **Java 25 / Quarkus 3 / Next.js 16 / PostgreSQL / Docker / Kubernetes**, com **JWT/OIDC**, seguindo **Clean Architecture + DDD + Hexagonal**.
>
> Este documento complementa e consolida os documentos já existentes em `/docs` (USER_STORIES, BUSINESS_RULES, DATA_MODEL, API_CONTRACT, AUTH_FLOWS, INTEGRATIONS, REST_ENDPOINTS).

---

## 1. Visão Geral do Sistema

### 1.1 Problema resolvido
Pequenos e médios produtores de **hidroponia** no Brasil não possuem ERPs verticais acessíveis. Planilhas dispersas dificultam (a) rastrear o **CMV por ciclo de produção**, (b) controlar **estoque/insumos**, (c) emitir **vendas e financeiro**, e (d) acompanhar **leituras técnicas (pH/EC/temperatura)** das bandejas/bancadas.

### 1.2 Objetivo do produto
ERP **SaaS multi-tenant** especializado em hidroponia, com gestão integrada de **Produtos, Clientes, Fornecedores, Compras, Vendas, Estoque, Financeiro, Produção (lotes/CMV) e Leituras técnicas**, monetizado por **assinatura Stripe** (Básico/Profissional) e operado por um **CMS Administrativo global** (super-admin).

### 1.3 Público-alvo
- Produtores hidropônicos pequenos e médios (1 a 20 colaboradores)
- Gestores que precisam de **CMV real por ciclo**
- Operadores de campo (registro de plantio, leituras, colheita)
- Financeiro (contas a pagar/receber)
- Equipe Lovable/SaaS (super-admins) — gestão dos tenants

### 1.4 Fluxos principais
1. **Onboarding**: signup → criação de tenant → assinatura Stripe → uso.
2. **Cadastros base**: produtos, clientes, fornecedores, categorias.
3. **Compra**: registra compra → atualiza estoque (entrada) → gera conta a pagar.
4. **Venda**: registra venda → baixa estoque → gera conta a receber.
5. **Produção**: cria cultura (vinculada a um produto) → cria lote (LOT-YYYYMM-NNN) com custos → registra leituras → registra colheita (com perdas germinação/colheita) → **entrada automática no estoque** + cálculo de **CMV**.
6. **Financeiro**: marca contas como pagas/recebidas; gera relatórios.
7. **Admin SaaS**: super-admin gerencia tenants, planos, usuários, despesas operacionais.

### 1.5 Fluxos secundários
- Recuperação de senha
- Convite de usuário (respeitando `user_limit` do plano)
- Cancelamento de venda (reverte estoque + financeiro)
- Cancelamento de assinatura (Stripe customer portal)
- Troca de plano
- Exportação CSV de relatórios
- Tema claro/escuro

### 1.6 Regras de negócio identificadas (resumo executivo)
- **Multi-tenant** com isolamento por `tenant_id` (RLS no Postgres atual; será JPA + filtros + interceptor no Quarkus).
- **Roles**: `admin`, `operator`, `financeiro` (armazenados em `user_roles`, **nunca** na tabela de profile).
- **Super-admin** global em `super_admins`.
- **Limite de produtos** e **usuários** definido em `plans` (Básico: 50 prod / 2 usuários; Profissional: ilimitado).
- **Estoque** sempre atualizado de forma **atômica** (função `adjust_product_stock`) com `stock_movement` correspondente.
- **CMV** = (custo_sementes + custo_insumos + custo_mão-obra + custo_outros) / quantidade_colhida.
- **Perda germinação** ≠ **perda colheita** (categorias separadas para análise).
- **Colheita** insere automaticamente no estoque do produto vinculado à cultura; se falhar, status do lote volta para `growing`.
- **Lote**: código gerado automaticamente `LOT-YYYYMM-NNN`.
- **Assinatura** é por **tenant** (membros herdam o status).
- **Tenant inativo** ou **sem assinatura ativa** ⇒ acesso bloqueado às áreas pagas.

---

## 2. Arquitetura Geral

```mermaid
flowchart LR
    subgraph Client
      U[Usuário/Browser]
    end
    subgraph Frontend["Next.js 16 (App Router)"]
      FE[SSR/CSR + React Query + Zod]
    end
    subgraph Edge
      GW[Kubernetes Ingress / API Gateway]
    end
    subgraph Backend["Quarkus 3 (Java 25)"]
      API[REST Resources]
      APP[Application / Use Cases]
      DOM[Domain Model]
      INFRA[Adapters: JPA, Stripe, Email, JWT]
    end
    subgraph Data
      PG[(PostgreSQL 16)]
      REDIS[(Redis - cache/sessions)]
    end
    subgraph External
      STRIPE[Stripe API + Webhooks]
      OIDC[Keycloak / OIDC Provider]
      MAIL[SMTP / Resend]
      OBS[Prometheus + Grafana + Loki]
    end

    U --> FE --> GW --> API
    API --> APP --> DOM
    APP --> INFRA
    INFRA --> PG
    INFRA --> REDIS
    INFRA --> STRIPE
    INFRA --> MAIL
    GW --> OIDC
    FE --> OIDC
    STRIPE -- webhook --> API
    API --> OBS
```

**Componentes**:
- **Next.js 16**: UI, SSR para landing/SEO, CSR para áreas autenticadas.
- **Quarkus 3 (Java 25)**: API REST, validação, regras, integrações.
- **PostgreSQL 16**: persistência transacional.
- **Redis**: cache de queries pesadas (dashboard, planos) e idempotência de webhooks.
- **Keycloak (ou Auth0)**: OIDC + emissão JWT (substitui Supabase Auth).
- **Stripe**: assinaturas e portal do cliente.
- **SMTP/Resend**: emails transacionais.
- **Prometheus + Grafana + Loki + OpenTelemetry**: observabilidade.
- **Kubernetes**: orquestração; HPA por CPU/RPS.

---

## 3. Mapeamento Completo das Funcionalidades

> Cada item segue o template: Objetivo · Fluxo · Regras · Permissões · Validações · Exceções · Casos de borda.

### 3.1 Autenticação (signup, login, recuperação)
- **Objetivo**: permitir acesso seguro multi-tenant.
- **Fluxo**: usuário envia email+senha+nome+empresa → backend cria `user` (OIDC) + `tenant` + `profile` + `user_role(admin)` em transação → emite JWT.
- **Regras**: email único; senha 6–128; nome e empresa 2–100; novo usuário vira `admin` do novo tenant.
- **Permissões**: pública.
- **Validações**: regex email, length, sanitização.
- **Exceções**: email duplicado ⇒ 409; campos inválidos ⇒ 400; falha pós-criação ⇒ **rollback** (deletar user + tenant).
- **Borda**: signup com mesmo email após delete; tenant criado mas profile falhou (rollback).

### 3.2 Convite de usuário
- Admin convida email → backend valida `user_limit` do plano → cria usuário + role.
- Limite atingido ⇒ 402 com mensagem.

### 3.3 Produtos (CRUD)
- Campos: name, sku, unit, cost_price, sale_price, min_stock, current_stock, batch, expiry_date, is_active, category_id.
- **Limite por plano** (trigger atual; será regra na Application Layer).
- Validações: name obrigatório; preços ≥ 0; min_stock ≥ 0.
- Borda: tentar criar quando atingiu limite; SKU duplicado dentro do tenant (opcional).

### 3.4 Categorias de Produto (CRUD)
- Simples; isolado por tenant.

### 3.5 Clientes / Fornecedores (CRUD)
- Campos comuns: name, document(CPF/CNPJ), email, phone, address, city, state, notes.
- Validações de documento opcional, email formatado.

### 3.6 Compras
- Header (`purchases`) + itens (`purchase_items`).
- Ao confirmar: para cada item ⇒ `adjustStock(+qty, type='entry', reference_type='purchase')`; cria `financial_transaction(type='payable')`.
- Borda: cancelar compra confirmada ⇒ reverter estoque + remover/cancelar conta a pagar.

### 3.7 Vendas
- Header (`sales`) + itens (`sale_items`); `discount`, `payment_method`, `status`.
- Ao confirmar: baixa estoque (não pode ficar negativo); cria `financial_transaction(type='receivable')`.
- Cancelar venda: reverter estoque e financeiro (já implementado).

### 3.8 Estoque
- Listagem de produtos com estoque, alertas de `current_stock < min_stock`.
- Movimentações manuais (ajuste, perda) — sempre via `adjust_product_stock`.
- Histórico `stock_movements` com origem (sale, purchase, production_batch, manual).

### 3.9 Financeiro
- Listagem de `financial_transactions` (a pagar / a receber), filtros por status/data.
- Marcar como pago → `paid_date = today`, `status='paid'`.

### 3.10 Produção (hidroponia)
- **Culturas (`crops`)**: vinculadas a um **produto** existente (rastreabilidade). Campos: name, variety, cycle_days, estimated_yield, product_id.
- **Lotes (`production_batches`)**:
  - `batch_code` auto `LOT-YYYYMM-NNN` (sequencial mensal por tenant).
  - Custos: `cost_seedlings`, `cost_inputs`, `cost_labor`, `cost_other`.
  - Quantidades: `quantity_planted`, `germination_loss`, `quantity_harvested`, `loss_quantity` (perda na colheita).
  - Status: `growing` → `harvested` | `cancelled`.
- **Colheita**:
  - Define `actual_harvest`, `quantity_harvested`, `loss_quantity`.
  - Chama RPC `adjust_product_stock(+quantity_harvested, type='entry', reference_type='production_batch')` no produto vinculado à cultura.
  - Se falhar ⇒ status volta para `growing` (rollback).
- **CMV** (cálculo na Application Layer):
  - `total_cost = cost_seedlings+cost_inputs+cost_labor+cost_other`
  - `cmv_per_unit = total_cost / quantity_harvested`
  - Agregação por cultura e global.
- **Leituras técnicas (`technical_readings`)**: pH, EC, temperatura por lote, com `recorded_by` e `recorded_at`.

### 3.11 Relatórios
- Vendas por período, compras por período, top produtos, fluxo de caixa, CMV por ciclo. Exportação CSV.

### 3.12 Dashboard (operacional)
- KPIs: total vendas mês, contas a receber, estoque baixo, lotes em cultivo, CMV médio.

### 3.13 Assinaturas
- `POST /billing/checkout` (cria sessão Stripe).
- `GET /billing/status` (consulta status — usa cache 60s).
- `POST /billing/portal` (Customer Portal).
- `POST /webhooks/stripe` (atualiza `tenant.subscription_active` e `tenant.plan`).
- Mapa plano: `prod_U73fVDVBbJjZ9P → basico`, `prod_U73go3PTiENjMc → profissional`.

### 3.14 CMS Administrativo (super-admin)
- Dashboard global (MRR, churn, tenants ativos).
- CRUD de tenants (ativar/desativar, alterar plano).
- CRUD de planos (label, price, product_limit, user_limit).
- Listar/excluir usuários de qualquer tenant.
- Gestão de despesas SaaS (`saas_expenses`).

### 3.15 Tema escuro
- Toggle no header; persistência em `localStorage`; classe `dark` no `<html>`.

---

## 4. Mapeamento das Telas

| Tela | URL | Objetivo | Permissão |
|---|---|---|---|
| Landing | `/` | Marketing/conversão | público |
| Login | `/auth` | Autenticação | público |
| Onboarding | `/boas-vindas` | Completar dados do tenant | autenticado, tenant novo |
| Subscribe | `/assinatura` | Escolher plano | autenticado |
| Dashboard | `/dashboard` | KPIs do tenant | autenticado + sub ativa |
| Produtos | `/produtos` | CRUD | admin/operator |
| Clientes | `/clientes` | CRUD | admin/operator |
| Fornecedores | `/fornecedores` | CRUD | admin/operator |
| Estoque | `/estoque` | Movimentos/alertas | admin/operator |
| Vendas | `/vendas` | CRUD vendas | admin/operator |
| Compras | `/compras` | CRUD compras | admin/operator/financeiro |
| Financeiro | `/financeiro` | Contas | admin/financeiro |
| Produção | `/producao` | Culturas, lotes, CMV, leituras | admin/operator |
| Leituras | `/leituras` | Histórico técnico | admin/operator |
| Relatórios | `/relatorios` | Reports/CSV | admin/financeiro |
| Perfil | `/perfil` | Dados pessoais | autenticado |
| Configurações | `/configuracoes` | Tenant + usuários + plano | admin |
| Admin Login | `/admin/login` | Login super-admin | super-admin |
| Admin Dashboard | `/admin` | KPIs SaaS | super-admin |
| Admin Tenants | `/admin/tenants` | CRUD tenants | super-admin |
| Admin Plans | `/admin/plans` | CRUD planos | super-admin |
| Admin Users | `/admin/users` | Gestão cross-tenant | super-admin |
| Admin Financial | `/admin/financial` | Despesas SaaS | super-admin |

**Exemplo: Cadastro de Cliente**
- Campos: name*, email, phone, document, address, city, state, notes.
- Validações: name obrigatório (2–120); email regex se informado; document opcional.
- Botões: Salvar, Cancelar.
- Estados: idle, submitting, success (toast), error (toast + highlight).
- Mensagens: "Cliente cadastrado", "Email inválido", "Limite atingido".

**Exemplo: Lote de Produção**
- Campos: cultura* (select com produto vinculado), batch_code (auto), start_date*, expected_harvest, quantity_planted*, cost_seedlings, cost_inputs, cost_labor, cost_other, notes.
- Botões: Salvar, Cancelar, Registrar Colheita.
- Estados: growing | harvested | cancelled.

---

## 5. Estrutura Completa do Frontend (atual e futura)

### 5.1 Atual (React + Vite)
```
src
├── App.tsx, main.tsx, index.css
├── contexts/ (AuthContext)
├── components/ (DashboardLayout, ProtectedRoute, RoleGuard, ThemeToggle, ui/, admin/, customers/, products/, suppliers/)
├── hooks/ (useProducts, useCustomers, useSales, usePurchases, useFinancial, useStock, useProduction, useReadings, useReports, useDashboard, useSubscription, usePlanLimits, useSettings, useAdmin*)
├── pages/ (Auth, Dashboard, Products, Customers, Suppliers, Stock, Sales, Purchases, Financial, Production, Readings, Reports, Profile, SettingsPage, Subscribe, Landing, Onboarding, admin/*)
├── integrations/supabase/ (client, types)
├── lib/ (adminApi, csv, errorMessages, stripePlans, utils)
└── types/
```

### 5.2 Futura (Next.js 16 — App Router)
```
frontend
├── app/
│   ├── (marketing)/
│   │   ├── page.tsx               # Landing (SSR/ISR, SEO)
│   │   ├── privacidade/page.tsx
│   │   └── termos/page.tsx
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   ├── signup/page.tsx
│   │   └── recuperar-senha/page.tsx
│   ├── (app)/
│   │   ├── layout.tsx             # DashboardLayout + AuthGuard
│   │   ├── dashboard/page.tsx
│   │   ├── produtos/page.tsx
│   │   ├── clientes/page.tsx
│   │   ├── fornecedores/page.tsx
│   │   ├── estoque/page.tsx
│   │   ├── vendas/page.tsx
│   │   ├── compras/page.tsx
│   │   ├── financeiro/page.tsx
│   │   ├── producao/page.tsx
│   │   ├── leituras/page.tsx
│   │   ├── relatorios/page.tsx
│   │   ├── perfil/page.tsx
│   │   ├── configuracoes/page.tsx
│   │   └── assinatura/page.tsx
│   ├── admin/
│   │   ├── layout.tsx             # SuperAdminGuard
│   │   ├── login/page.tsx
│   │   ├── page.tsx               # Dashboard SaaS
│   │   ├── tenants/page.tsx
│   │   ├── plans/page.tsx
│   │   ├── users/page.tsx
│   │   └── financial/page.tsx
│   ├── api/                       # Route handlers (BFF) - opcional
│   └── layout.tsx, globals.css
├── components/
│   ├── ui/                        # shadcn/ui
│   ├── layout/                    # Header, Sidebar, ThemeToggle
│   └── domain/                    # ProductTable, SaleForm, BatchCard ...
├── features/                      # Feature-first (módulos)
│   ├── auth/
│   ├── products/
│   ├── customers/
│   ├── sales/
│   ├── production/
│   └── billing/
│       ├── api.ts
│       ├── hooks.ts
│       ├── components/
│       └── schemas.ts             # Zod
├── hooks/                         # Cross-feature
├── services/                      # axios/fetch wrappers
│   ├── http.ts                    # interceptor JWT/refresh
│   └── apiClient.ts
├── stores/                        # Zustand (UI state)
├── lib/                           # csv, formatters, dates
├── types/                         # Tipos compartilhados / OpenAPI gerado
├── middleware.ts                  # Auth/Refresh + redirect
└── next.config.mjs, tsconfig.json
```

**Bibliotecas**: Next 16, React 19, TanStack React Query 5, Zod, react-hook-form, shadcn/ui (Radix), Tailwind 4, axios, NextAuth.js (OIDC), recharts.

---

## 6. Estrutura Completa do Backend (Quarkus 3 / Java 25)

```
backend/
├── pom.xml
├── src/main/java/br/com/hydrogestao/
│   ├── HydroGestaoApplication.java       # @QuarkusMain (opcional)
│   ├── shared/                            # Kernel compartilhado
│   │   ├── tenant/TenantContext.java
│   │   ├── tenant/TenantFilter.java       # ContainerRequestFilter
│   │   ├── security/JwtAuthProvider.java
│   │   ├── exception/ApiExceptionMapper.java
│   │   ├── exception/BusinessException.java
│   │   ├── pagination/Page.java
│   │   └── audit/AuditableEntity.java
│   │
│   ├── identity/                          # Bounded Context: Identidade & Acesso
│   │   ├── domain/
│   │   │   ├── model/Tenant.java
│   │   │   ├── model/UserAccount.java
│   │   │   ├── model/UserRole.java (enum: ADMIN, OPERATOR, FINANCEIRO)
│   │   │   ├── model/Profile.java
│   │   │   ├── model/SuperAdmin.java
│   │   │   └── repository/UserRepository.java (port)
│   │   ├── application/
│   │   │   ├── usecase/SignupUseCase.java
│   │   │   ├── usecase/InviteUserUseCase.java
│   │   │   ├── usecase/RemoveUserUseCase.java
│   │   │   └── dto/...
│   │   ├── infrastructure/
│   │   │   ├── persistence/UserJpaEntity.java
│   │   │   ├── persistence/UserRepositoryImpl.java (adapter)
│   │   │   └── oidc/KeycloakClient.java
│   │   └── presentation/
│   │       ├── AuthResource.java
│   │       └── UserResource.java
│   │
│   ├── catalog/                           # Produtos, categorias
│   ├── partners/                          # Clientes & Fornecedores
│   ├── inventory/                         # Estoque & movimentos
│   ├── sales/                             # Vendas
│   ├── purchases/                         # Compras
│   ├── finance/                           # Contas a pagar/receber
│   ├── production/                        # Culturas, lotes, leituras, CMV
│   │   ├── domain/
│   │   │   ├── model/Crop.java
│   │   │   ├── model/ProductionBatch.java
│   │   │   ├── model/BatchStatus.java
│   │   │   ├── model/TechnicalReading.java
│   │   │   ├── service/BatchCodeGenerator.java (domain service)
│   │   │   ├── service/CmvCalculator.java
│   │   │   └── repository/BatchRepository.java
│   │   ├── application/
│   │   │   ├── usecase/CreateBatchUseCase.java
│   │   │   ├── usecase/HarvestBatchUseCase.java  # transacional + integra inventory
│   │   │   └── usecase/ComputeCmvReportUseCase.java
│   │   ├── infrastructure/persistence/...
│   │   └── presentation/ProductionResource.java
│   ├── billing/                           # Stripe
│   │   ├── application/usecase/CreateCheckoutUseCase.java
│   │   ├── application/usecase/HandleStripeWebhookUseCase.java
│   │   ├── infrastructure/StripeClient.java
│   │   └── presentation/BillingResource.java
│   ├── reporting/                         # Relatórios e dashboards
│   └── admin/                             # CMS super-admin
│
├── src/main/resources/
│   ├── application.properties
│   ├── application-prod.properties
│   ├── db/migration/                      # Flyway V1__*.sql
│   └── META-INF/
└── src/test/java/...
```

**Dependências Quarkus**: `quarkus-resteasy-reactive-jackson`, `quarkus-hibernate-orm-panache`, `quarkus-jdbc-postgresql`, `quarkus-flyway`, `quarkus-smallrye-jwt`, `quarkus-oidc`, `quarkus-hibernate-validator`, `quarkus-cache` (Caffeine), `quarkus-redis-client`, `quarkus-scheduler`, `quarkus-smallrye-openapi`, `quarkus-micrometer-registry-prometheus`, `quarkus-opentelemetry`, `quarkus-mailer`, `quarkus-rest-client-reactive` (Stripe). Java 25 preview features off, target 25.

---

## 7. Modelo de Domínio

### 7.1 Tenant
- **Resp.**: representa uma empresa cliente.
- **Attrs**: id, name, document, email, phone, address, city, state, zipCode, plan, isActive, subscriptionActive.
- **Rel.**: 1:N com Profile, UserRole, Product, Customer, Supplier, Sale, Purchase, FinancialTransaction, Crop, ProductionBatch.
- **Regras**: somente backend cria; plano default = `basico`.

### 7.2 UserAccount / Profile / UserRole
- UserAccount em OIDC (Keycloak).
- Profile: user_id, tenant_id, fullName, avatarUrl. Único por user.
- UserRole: user_id, tenant_id, role(enum). Unique(user,tenant,role).
- Regra: role NUNCA em profile (segurança).

### 7.3 SuperAdmin
- user_id; checagem via `isSuperAdmin(uuid)`.

### 7.4 Plan
- id(text), label, price, productLimit, userLimit, description, isActive.

### 7.5 ProductCategory / Product
- Product: name, sku, unit, costPrice, salePrice, minStock, currentStock, batch, expiryDate, isActive.
- Regras: enforce `productLimit` por tenant; `currentStock` ≥ 0 garantido por método de domínio.

### 7.6 Customer / Supplier
- Análogos; documentos opcionais; tenant-scoped.

### 7.7 Sale / SaleItem
- Sale: customerId, userId, total, discount, paymentMethod, status(open/confirmed/cancelled), notes.
- SaleItem: productId, quantity, unitPrice, total.
- Invariantes: total = Σ(items.total) − discount; cancelar reverte estoque + financeiro.

### 7.8 Purchase / PurchaseItem
- Análogo a Sale; gera conta a pagar.

### 7.9 StockMovement
- type: entry | exit | adjustment.
- referenceType: sale | purchase | production_batch | manual.
- userId.

### 7.10 FinancialTransaction
- type: payable | receivable.
- status: pending | paid | overdue.
- referenceType: sale | purchase | manual.

### 7.11 Crop
- name, variety, cycleDays, estimatedYield, yieldUnit, productId(FK Product).
- Regra: vincula obrigatoriamente um produto do catálogo.

### 7.12 ProductionBatch
- crop, batchCode(LOT-YYYYMM-NNN), startDate, expectedHarvest, actualHarvest, quantityPlanted, germinationLoss, quantityHarvested, lossQuantity, status, costSeedlings, costInputs, costLabor, costOther.
- Invariantes:
  - germinationLoss ≤ quantityPlanted.
  - quantityHarvested + lossQuantity + germinationLoss ≤ quantityPlanted.
  - Transição válida de status: growing → harvested | cancelled.
- Método: `harvest(qty, loss)` retorna evento `BatchHarvested`.

### 7.13 TechnicalReading
- batchId, ph, ec, temperature, recordedBy, recordedAt, notes.

### 7.14 SaasExpense
- description, amount, category, expenseDate, recurring, notes.

---

## 8. Diagrama de Classes

```mermaid
classDiagram
    class Tenant {
      UUID id
      String name
      String plan
      boolean isActive
      boolean subscriptionActive
    }
    class Profile { UUID id; UUID userId; UUID tenantId; String fullName }
    class UserRole { UUID id; UUID userId; UUID tenantId; Role role }
    class Plan { String id; String label; BigDecimal price; Integer productLimit; Integer userLimit }
    class Product { UUID id; UUID tenantId; String name; String sku; BigDecimal costPrice; BigDecimal salePrice; BigDecimal currentStock; BigDecimal minStock }
    class Customer { UUID id; String name; String document }
    class Supplier { UUID id; String name; String document }
    class Sale { UUID id; UUID customerId; BigDecimal total; BigDecimal discount; String status }
    class SaleItem { UUID id; UUID productId; BigDecimal quantity; BigDecimal unitPrice }
    class Purchase { UUID id; UUID supplierId; BigDecimal total; String status }
    class PurchaseItem { UUID id; UUID productId; BigDecimal quantity; BigDecimal unitPrice }
    class StockMovement { UUID id; UUID productId; String type; BigDecimal quantity; String referenceType; UUID referenceId }
    class FinancialTransaction { UUID id; String type; BigDecimal amount; LocalDate dueDate; LocalDate paidDate; String status }
    class Crop { UUID id; String name; UUID productId; Integer cycleDays }
    class ProductionBatch {
      UUID id
      UUID cropId
      String batchCode
      LocalDate startDate
      BigDecimal quantityPlanted
      BigDecimal quantityHarvested
      BigDecimal germinationLoss
      BigDecimal lossQuantity
      BigDecimal costSeedlings
      BigDecimal costInputs
      BigDecimal costLabor
      BigDecimal costOther
      String status
      +harvest(qty, loss)
      +totalCost()
      +cmvPerUnit()
    }
    class TechnicalReading { UUID id; UUID batchId; BigDecimal ph; BigDecimal ec; BigDecimal temperature }

    Tenant "1" --> "*" Profile
    Tenant "1" --> "*" UserRole
    Tenant "1" --> "*" Product
    Tenant "1" --> "*" Customer
    Tenant "1" --> "*" Sale
    Sale "1" --> "*" SaleItem
    SaleItem "*" --> "1" Product
    Purchase "1" --> "*" PurchaseItem
    PurchaseItem "*" --> "1" Product
    Product "1" --> "*" StockMovement
    Crop "*" --> "1" Product
    Crop "1" --> "*" ProductionBatch
    ProductionBatch "1" --> "*" TechnicalReading
    Plan "1" --> "*" Tenant
```

---

## 9. Banco de Dados

> Tipos `numeric(12,2)` mantidos para valores monetários e quantidades. UUIDs com `gen_random_uuid()` (extensão `pgcrypto`).

### 9.1 Migrations (Flyway)

`V1__core.sql`:
```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE TABLE tenants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  document TEXT,
  email TEXT,
  phone TEXT,
  address TEXT, city TEXT, state TEXT, zip_code TEXT,
  plan TEXT NOT NULL DEFAULT 'basico',
  is_active BOOLEAN NOT NULL DEFAULT true,
  subscription_active BOOLEAN NOT NULL DEFAULT false,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE plans (
  id TEXT PRIMARY KEY,
  label TEXT NOT NULL,
  price NUMERIC NOT NULL DEFAULT 0,
  product_limit INTEGER,
  user_limit INTEGER,
  description TEXT,
  is_active BOOLEAN NOT NULL DEFAULT true,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TYPE app_role AS ENUM ('admin','operator','financeiro');

CREATE TABLE profiles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL UNIQUE,
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  full_name TEXT NOT NULL,
  avatar_url TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_roles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL,
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  role app_role NOT NULL DEFAULT 'operator',
  UNIQUE (user_id, tenant_id, role)
);

CREATE TABLE super_admins (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL UNIQUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

`V2__catalog_partners.sql`:
```sql
CREATE TABLE product_categories (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  description TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_product_categories_tenant ON product_categories(tenant_id);

CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  category_id UUID REFERENCES product_categories(id),
  name TEXT NOT NULL,
  sku TEXT,
  unit TEXT NOT NULL DEFAULT 'un',
  cost_price NUMERIC(12,2) NOT NULL DEFAULT 0,
  sale_price NUMERIC(12,2) NOT NULL DEFAULT 0,
  min_stock NUMERIC(12,2) NOT NULL DEFAULT 0,
  current_stock NUMERIC(12,2) NOT NULL DEFAULT 0,
  batch TEXT, expiry_date DATE,
  is_active BOOLEAN NOT NULL DEFAULT true,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  CHECK (current_stock >= 0)
);
CREATE INDEX idx_products_tenant ON products(tenant_id);
CREATE UNIQUE INDEX uq_products_tenant_sku ON products(tenant_id, sku) WHERE sku IS NOT NULL;

CREATE TABLE customers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  name TEXT NOT NULL, document TEXT, email TEXT, phone TEXT,
  address TEXT, city TEXT, state TEXT, notes TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_customers_tenant ON customers(tenant_id);

CREATE TABLE suppliers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  name TEXT NOT NULL, document TEXT, email TEXT, phone TEXT,
  address TEXT, city TEXT, state TEXT, notes TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_suppliers_tenant ON suppliers(tenant_id);
```

`V3__sales_purchases_inventory_finance.sql`:
```sql
CREATE TABLE sales (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  customer_id UUID REFERENCES customers(id),
  user_id UUID NOT NULL,
  total NUMERIC(12,2) NOT NULL DEFAULT 0,
  discount NUMERIC(12,2) NOT NULL DEFAULT 0,
  payment_method TEXT,
  status TEXT NOT NULL DEFAULT 'open' CHECK (status IN ('open','confirmed','cancelled')),
  notes TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_sales_tenant_created ON sales(tenant_id, created_at DESC);

CREATE TABLE sale_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  sale_id UUID NOT NULL REFERENCES sales(id) ON DELETE CASCADE,
  product_id UUID NOT NULL REFERENCES products(id),
  quantity NUMERIC(12,2) NOT NULL CHECK (quantity > 0),
  unit_price NUMERIC(12,2) NOT NULL CHECK (unit_price >= 0),
  total NUMERIC(12,2) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE purchases (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  supplier_id UUID REFERENCES suppliers(id),
  user_id UUID NOT NULL,
  invoice_number TEXT,
  total NUMERIC(12,2) NOT NULL DEFAULT 0,
  status TEXT NOT NULL DEFAULT 'open' CHECK (status IN ('open','confirmed','cancelled')),
  notes TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE purchase_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  purchase_id UUID NOT NULL REFERENCES purchases(id) ON DELETE CASCADE,
  product_id UUID NOT NULL REFERENCES products(id),
  quantity NUMERIC(12,2) NOT NULL CHECK (quantity > 0),
  unit_price NUMERIC(12,2) NOT NULL,
  total NUMERIC(12,2) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE stock_movements (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  product_id UUID NOT NULL REFERENCES products(id),
  type TEXT NOT NULL CHECK (type IN ('entry','exit','adjustment')),
  quantity NUMERIC(12,2) NOT NULL,
  reference_type TEXT,
  reference_id UUID,
  notes TEXT,
  user_id UUID,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_stock_movements_product_created ON stock_movements(product_id, created_at DESC);

CREATE TABLE financial_transactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  type TEXT NOT NULL CHECK (type IN ('payable','receivable')),
  description TEXT NOT NULL,
  amount NUMERIC(12,2) NOT NULL,
  due_date DATE NOT NULL,
  paid_date DATE,
  status TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending','paid','overdue','cancelled')),
  reference_type TEXT,
  reference_id UUID,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_fin_tenant_status_due ON financial_transactions(tenant_id, status, due_date);
```

`V4__production.sql`:
```sql
CREATE TABLE crops (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  variety TEXT,
  cycle_days INTEGER,
  estimated_yield NUMERIC(12,2),
  yield_unit TEXT DEFAULT 'kg',
  notes TEXT,
  product_id UUID REFERENCES products(id) ON DELETE SET NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE production_batches (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  crop_id UUID NOT NULL REFERENCES crops(id),
  batch_code TEXT NOT NULL,
  start_date DATE NOT NULL,
  expected_harvest DATE,
  actual_harvest DATE,
  quantity_planted NUMERIC(12,2),
  quantity_harvested NUMERIC(12,2),
  germination_loss NUMERIC DEFAULT 0,
  loss_quantity NUMERIC(12,2) DEFAULT 0,
  cost_seedlings NUMERIC NOT NULL DEFAULT 0,
  cost_inputs NUMERIC NOT NULL DEFAULT 0,
  cost_labor NUMERIC NOT NULL DEFAULT 0,
  cost_other NUMERIC NOT NULL DEFAULT 0,
  status TEXT NOT NULL DEFAULT 'growing' CHECK (status IN ('growing','harvested','cancelled')),
  notes TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, batch_code)
);

CREATE TABLE technical_readings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  batch_id UUID REFERENCES production_batches(id) ON DELETE CASCADE,
  ph NUMERIC, ec NUMERIC, temperature NUMERIC,
  notes TEXT, recorded_by UUID,
  recorded_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_readings_batch_recorded ON technical_readings(batch_id, recorded_at DESC);
```

`V5__saas_admin.sql`:
```sql
CREATE TABLE saas_expenses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  description TEXT NOT NULL,
  amount NUMERIC NOT NULL,
  category TEXT,
  expense_date DATE NOT NULL,
  recurring BOOLEAN NOT NULL DEFAULT false,
  notes TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

> **RLS no Supabase atual** será substituído por **enforcement em código** (Hibernate filter + `TenantContext`) + checks em SQL via views, mantendo a coluna `tenant_id` em todas as tabelas.

---

## 10. APIs REST (resumo — ver `docs/REST_ENDPOINTS.md` para a lista exaustiva)

Convenções: `Authorization: Bearer <JWT>`; `Content-Type: application/json`; paginação `?page=1&size=20`; respostas em envelope `{ data, meta }`. Erros padronizados:
```json
{ "error": "VALIDATION_ERROR", "message": "Campo X obrigatório", "fields": { "name": "obrigatório" } }
```

### 10.1 Auth
- `POST /api/v1/auth/signup` — cria tenant+user.
- `POST /api/v1/auth/login` — proxy OIDC (ou direto via Keycloak).
- `POST /api/v1/auth/refresh`
- `POST /api/v1/auth/forgot-password`
- `POST /api/v1/auth/reset-password`

### 10.2 Produtos
- `GET /api/v1/products?search=&page=&size=`
- `POST /api/v1/products` — body `{name, sku?, unit, costPrice, salePrice, minStock, categoryId?}`
- `PUT /api/v1/products/{id}`
- `DELETE /api/v1/products/{id}` (soft delete via `is_active=false`)

### 10.3 Clientes / Fornecedores
- CRUD análogo em `/customers` e `/suppliers`.

### 10.4 Vendas
- `POST /api/v1/sales` — `{ customerId, items:[{productId, quantity, unitPrice}], discount, paymentMethod }`
- `POST /api/v1/sales/{id}/cancel`

### 10.5 Compras
- `POST /api/v1/purchases` análogo.

### 10.6 Estoque
- `GET /api/v1/stock/movements?productId=&from=&to=`
- `POST /api/v1/stock/adjust` — `{ productId, delta, type, notes }`

### 10.7 Financeiro
- `GET /api/v1/finance/transactions?type=&status=&from=&to=`
- `POST /api/v1/finance/transactions/{id}/pay`

### 10.8 Produção
- `GET/POST/PUT/DELETE /api/v1/crops`
- `GET /api/v1/production/batches`
- `POST /api/v1/production/batches` — `{ cropId, startDate, expectedHarvest, quantityPlanted, costSeedlings, costInputs, costLabor, costOther }`
  - Response inclui `batchCode` (gerado).
- `POST /api/v1/production/batches/{id}/harvest` — `{ actualHarvest, quantityHarvested, lossQuantity, germinationLoss }`
- `POST /api/v1/production/batches/{id}/cancel`
- `GET /api/v1/production/readings?batchId=`
- `POST /api/v1/production/readings`
- `GET /api/v1/production/cmv?from=&to=&cropId=`

### 10.9 Billing
- `POST /api/v1/billing/checkout`
- `GET /api/v1/billing/status`
- `POST /api/v1/billing/portal`
- `POST /api/v1/webhooks/stripe` (público, valida assinatura)

### 10.10 Admin
- `GET /api/v1/admin/dashboard`
- `GET/POST/PUT /api/v1/admin/tenants`
- `GET/POST/PUT/DELETE /api/v1/admin/plans`
- `GET/PUT/DELETE /api/v1/admin/users`
- `GET/POST/PUT/DELETE /api/v1/admin/saas-expenses`

**Exemplo: criar venda**
```http
POST /api/v1/sales
Authorization: Bearer eyJ...
{
  "customerId": "c0...",
  "items": [{"productId": "p1", "quantity": 2, "unitPrice": 12.50}],
  "discount": 0,
  "paymentMethod": "pix"
}
```
Response 201:
```json
{ "id":"u1", "total":25.00, "status":"confirmed", "createdAt":"2026-06-09T12:00:00Z" }
```
Erros: 400 (validação), 401 (sem JWT), 403 (role), 409 (estoque insuficiente), 422 (regra negócio).

---

## 11. Autenticação e Autorização

### 11.1 Provider
- **Keycloak** (ou Auth0) emitindo JWT assinado RS256. Claims:
  - `sub`, `email`, `tenant_id`, `roles[]`, `super_admin`.
- Quarkus usa `quarkus-oidc` para validar; `JsonWebToken` injetável.

### 11.2 Fluxo de login
```mermaid
sequenceDiagram
  participant U as User
  participant FE as Next.js
  participant IDP as Keycloak
  participant BE as Quarkus API

  U->>FE: email+senha
  FE->>IDP: /token (password grant ou auth code+PKCE)
  IDP-->>FE: access_token + refresh_token
  FE->>BE: GET /me  (Bearer)
  BE->>IDP: introspect (cacheado)
  IDP-->>BE: ok
  BE-->>FE: { user, tenant, roles }
```

### 11.3 Refresh token
- FE armazena em cookie httpOnly via `NextAuth` ou rota BFF `/api/auth/refresh`.

### 11.4 Autorização
- **Bearer** obrigatório em todas as rotas exceto `/auth/*`, `/health/*`, `/webhooks/stripe`.
- **`@RolesAllowed({"admin","operator","financeiro"})`** nos resources.
- **Tenant filter**: `ContainerRequestFilter` extrai `tenant_id` do JWT e popula `TenantContext` (RequestScoped). Repositórios aplicam `WHERE tenant_id = :ctx` (Hibernate `@Filter`).
- **Super-admin**: claim `super_admin=true` bypassa filter para rotas `/admin/*`.

### 11.5 Guards
- Frontend usa `middleware.ts` para checar sessão + redirecionar `/auth`.
- `RoleGuard` wrapper para rotas restritas.

---

## 12. Integrações Externas

### 12.1 Stripe
- **Objetivo**: assinaturas mensais.
- **Endpoints usados**: `checkout.sessions.create`, `customers.list`, `subscriptions.list`, `billingPortal.sessions.create`, `webhooks`.
- **Webhooks tratados**: `customer.subscription.created|updated|deleted` → atualiza `tenant.subscription_active` e `tenant.plan` via `productId` map.
- **Falhas**: timeout (retry com idempotency-key), assinatura inválida (401), produto desconhecido (log + default `basico`).

### 12.2 Email (SMTP / Resend)
- **Gatilhos**: recuperação de senha, convite de usuário, alerta de estoque baixo (futuro), confirmação de assinatura.
- **Templates**: Quarkus Qute (`/templates/email/*.html`).

### 12.3 OIDC (Keycloak)
- Realm `hydrogestao`; client `frontend` (public + PKCE) e `backend` (confidential).
- Mapeadores customizados para `tenant_id`, `roles`, `super_admin`.

### 12.4 (Opcional) WhatsApp / SMS / Storage
- Não em uso atualmente; sugeridos para roadmap (alertas de colheita).

---

## 13. Eventos e Processamentos Assíncronos

### 13.1 Eventos de domínio (CDI Events)
- `SaleConfirmed`, `SaleCancelled`, `PurchaseConfirmed`, `BatchHarvested`, `BatchCancelled`, `SubscriptionChanged`, `UserInvited`.

### 13.2 Filas
- **Inicial**: in-process (CDI async). **Evolução**: Kafka/RabbitMQ para webhooks Stripe e relatórios pesados.

### 13.3 Schedulers (Quarkus Scheduler)
- Diário 03:00: marcar `financial_transactions` vencidas (`status=overdue`).
- Hora cheia: invalidar cache de subscription mais antigo que 1h.
- Semanal: relatório SaaS para super-admin (MRR, churn).

### 13.4 Webhooks
- `POST /api/v1/webhooks/stripe`: validação `Stripe-Signature`, idempotência por `event.id` (Redis SETNX TTL 24h).

---

## 14. Requisitos Não Funcionais

| Requisito | Estratégia |
|---|---|
| **Performance** | Quarkus native (GraalVM) opcional; React Query cache; índices por (tenant_id, created_at). |
| **Segurança** | JWT RS256; HTTPS only; CSP; Helmet headers; OWASP Top 10; secrets via Vault/K8s Secrets; senha BCrypt (gerida pelo Keycloak); HIBP check. |
| **Escalabilidade** | Stateless; HPA por CPU/QPS; PgBouncer; read replicas para relatórios. |
| **Observabilidade** | OpenTelemetry → Tempo; Micrometer → Prometheus; logs estruturados JSON → Loki; dashboards Grafana. |
| **Auditoria** | Tabela `audit_log` com user_id, tenant_id, entity, action, before/after JSONB (interceptor JPA). |
| **Rate Limiting** | Bucket4j no API Gateway: 100 req/min por IP, 1000/min por tenant. |
| **Cache** | Caffeine local para planos; Redis para subscription status (TTL 60s). |
| **Backups** | PG WAL contínuo + snapshot diário 30 dias. |
| **LGPD** | Soft delete + endpoint `DELETE /me` para anonimização. |

---

## 15. Arquitetura Alvo Java 25 + Quarkus 3 (Clean + DDD + Hexagonal)

Camadas por bounded context (ex.: `production`):

| Camada | Responsabilidade | Depende de |
|---|---|---|
| **domain** | Entidades, VOs, agregados, regras puras, ports (interfaces). | Nada (POJO Java 25 — records, sealed types). |
| **application** | Use cases, orquestração, transações, eventos, DTOs. | domain |
| **adapters (presentation/infra)** | REST resources, persistence (Panache), clients externos, eventos. | application + domain (apenas ports) |
| **infrastructure** | Configuração Quarkus, security, observabilidade, mailing, scheduler. | todas |

**Princípios**:
- **SOLID** estrito; `Sealed` interfaces para estados (`BatchStatus`).
- **Object Calisthenics**: indentação ≤ 1 por método; sem primitivos para identidade (use `record Money(BigDecimal value)`); coleções first-class.
- **Hexagonal**: `BatchRepository` (port) ↔ `BatchPanacheRepository` (adapter); `StockPort` consumido pelo `HarvestBatchUseCase`.
- **DDD**: `ProductionBatch` é aggregate root; `TechnicalReading` é entidade dentro do agregado de batch (mas persistida em tabela própria por volume).

---

## 16. Arquitetura Alvo Next.js (App Router)

Ver árvore na seção 5.2. Responsabilidades:
- **app/**: roteamento, layouts, server components (SEO, dashboards SSR).
- **features/**: módulos verticais (api+hooks+components+schemas+stores locais).
- **components/ui/**: design system (shadcn).
- **components/domain/**: blocos de UI reutilizáveis.
- **services/http.ts**: axios com interceptor JWT/refresh, retry com backoff.
- **stores/**: Zustand para UI state (sidebar, tema).
- **lib/**: helpers (csv, datas, formatadores).
- **types/**: tipos gerados via `openapi-typescript` consumindo `/q/openapi`.
- **middleware.ts**: redireciona `/auth` quando sem sessão; força HTTPS.

---

## 17. Roadmap de Migração

### Fase 1 — Levantamento (1 semana)
- Validar `docs/` existentes; congelar escopo MVP; mapear features faltantes.
- **Risco**: regras implícitas em código React. **Mitigação**: testes de caracterização no sistema atual.

### Fase 2 — Banco (1 semana)
- Provisionar Postgres 16 (RDS/Cloud SQL).
- Aplicar migrations Flyway V1–V5.
- Script ETL Supabase → Postgres alvo (psql `\copy` + transform de RLS).
- **Risco**: divergência de tipos. **Mitigação**: testes de integridade pós-load.

### Fase 3 — Backend (4–6 semanas)
- Bootstrap Quarkus com módulos por bounded context.
- Implementar identity → catalog → partners → inventory → sales → purchases → finance → production → billing → admin.
- Cobertura ≥ 80% (JUnit 5 + RestAssured + Testcontainers Postgres).
- **Risco**: paridade Stripe webhook. **Mitigação**: replay de eventos em staging.

### Fase 4 — Frontend (4 semanas)
- Bootstrap Next.js 16 + shadcn + Tailwind.
- Replicar telas; consumir OpenAPI gerado.
- Tema dark; i18n pt-BR.
- **Risco**: regressão UX. **Mitigação**: Playwright e2e.

### Fase 5 — Integrações (1 semana)
- Stripe (produtos/preços iguais), Keycloak realm, SMTP, OpenTelemetry.

### Fase 6 — Testes (2 semanas)
- Unitários, integração, contrato (Pact), e2e, carga (k6), segurança (ZAP).

### Fase 7 — Deploy (1 semana)
- Helm charts; ArgoCD; canary 10%→100%; DNS cutover; rollback plan documentado.

**Riscos globais**: data loss (mitig: dual-write 48h), downtime (mitig: blue-green), divergência funcional (mitig: feature flags).

---

## 18. Geração de Código (esqueletos canônicos)

### 18.1 Entidade JPA + Panache (Produto)
```java
package br.com.hydrogestao.catalog.infrastructure.persistence;

import io.quarkus.hibernate.orm.panache.PanacheEntityBase;
import jakarta.persistence.*;
import org.hibernate.annotations.*;
import java.math.BigDecimal;
import java.time.OffsetDateTime;
import java.util.UUID;

@Entity @Table(name = "products")
@FilterDef(name = "tenantFilter", parameters = @ParamDef(name = "tenantId", type = UUID.class))
@Filter(name = "tenantFilter", condition = "tenant_id = :tenantId")
public class ProductJpa extends PanacheEntityBase {
  @Id @GeneratedValue public UUID id;
  @Column(name="tenant_id", nullable=false) public UUID tenantId;
  @Column(nullable=false) public String name;
  public String sku;
  @Column(nullable=false) public String unit = "un";
  @Column(name="cost_price", precision=12, scale=2, nullable=false) public BigDecimal costPrice = BigDecimal.ZERO;
  @Column(name="sale_price", precision=12, scale=2, nullable=false) public BigDecimal salePrice = BigDecimal.ZERO;
  @Column(name="min_stock", precision=12, scale=2, nullable=false) public BigDecimal minStock = BigDecimal.ZERO;
  @Column(name="current_stock", precision=12, scale=2, nullable=false) public BigDecimal currentStock = BigDecimal.ZERO;
  @Column(name="is_active", nullable=false) public boolean active = true;
  @Column(name="created_at", nullable=false, updatable=false) public OffsetDateTime createdAt = OffsetDateTime.now();
  @Column(name="updated_at", nullable=false) public OffsetDateTime updatedAt = OffsetDateTime.now();
  @PreUpdate void touch(){ updatedAt = OffsetDateTime.now(); }
}
```

### 18.2 Agregado ProductionBatch (domain puro)
```java
package br.com.hydrogestao.production.domain.model;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.UUID;

public final class ProductionBatch {
  private final UUID id;
  private final UUID tenantId;
  private final UUID cropId;
  private final String batchCode;
  private final LocalDate startDate;
  private LocalDate actualHarvest;
  private BigDecimal quantityPlanted;
  private BigDecimal quantityHarvested = BigDecimal.ZERO;
  private BigDecimal germinationLoss = BigDecimal.ZERO;
  private BigDecimal harvestLoss = BigDecimal.ZERO;
  private BatchStatus status = BatchStatus.GROWING;
  private final BatchCosts costs;

  public ProductionBatch(UUID id, UUID tenantId, UUID cropId, String batchCode,
                         LocalDate startDate, BigDecimal quantityPlanted, BatchCosts costs) {
    if (quantityPlanted == null || quantityPlanted.signum() <= 0)
      throw new IllegalArgumentException("Quantidade plantada inválida");
    this.id = id; this.tenantId = tenantId; this.cropId = cropId;
    this.batchCode = batchCode; this.startDate = startDate;
    this.quantityPlanted = quantityPlanted; this.costs = costs;
  }

  public BatchHarvested harvest(BigDecimal harvested, BigDecimal harvestLoss, BigDecimal germinationLoss, LocalDate date) {
    if (status != BatchStatus.GROWING) throw new IllegalStateException("Lote não está em cultivo");
    var total = harvested.add(harvestLoss).add(germinationLoss);
    if (total.compareTo(quantityPlanted) > 0) throw new IllegalStateException("Soma excede plantado");
    this.quantityHarvested = harvested;
    this.harvestLoss = harvestLoss;
    this.germinationLoss = germinationLoss;
    this.actualHarvest = date;
    this.status = BatchStatus.HARVESTED;
    return new BatchHarvested(id, tenantId, cropId, harvested);
  }

  public BigDecimal totalCost(){ return costs.total(); }
  public BigDecimal cmvPerUnit(){
    return quantityHarvested.signum() > 0 ? totalCost().divide(quantityHarvested, 4, java.math.RoundingMode.HALF_UP) : BigDecimal.ZERO;
  }
  /* getters omitidos */
}

public enum BatchStatus { GROWING, HARVESTED, CANCELLED }
public record BatchCosts(BigDecimal seedlings, BigDecimal inputs, BigDecimal labor, BigDecimal other) {
  public BigDecimal total(){ return seedlings.add(inputs).add(labor).add(other); }
}
public record BatchHarvested(UUID batchId, UUID tenantId, UUID cropId, BigDecimal quantity) {}
```

### 18.3 Use case `HarvestBatchUseCase`
```java
package br.com.hydrogestao.production.application.usecase;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.transaction.Transactional;
import jakarta.enterprise.event.Event;

@ApplicationScoped
public class HarvestBatchUseCase {
  @Inject BatchRepository batches;
  @Inject CropRepository crops;
  @Inject StockPort stock;
  @Inject Event<BatchHarvested> events;

  @Transactional
  public ProductionBatch execute(HarvestCommand cmd) {
    var batch = batches.findByIdRequired(cmd.batchId());
    var crop = crops.findByIdRequired(batch.cropId());
    var evt = batch.harvest(cmd.harvested(), cmd.harvestLoss(), cmd.germinationLoss(), cmd.date());
    batches.save(batch);
    if (crop.productId() != null) {
      stock.adjust(new StockAdjust(crop.productId(), evt.quantity(),
          "entry", "production_batch", batch.id(), "Colheita lote " + batch.batchCode()));
    }
    events.fire(evt);
    return batch;
  }
}
```

### 18.4 REST resource (Quarkus RESTEasy Reactive)
```java
@Path("/api/v1/production/batches")
@Authenticated
@Produces(MediaType.APPLICATION_JSON) @Consumes(MediaType.APPLICATION_JSON)
public class ProductionBatchResource {
  @Inject CreateBatchUseCase create;
  @Inject HarvestBatchUseCase harvest;
  @Inject ListBatchesQuery list;

  @POST @RolesAllowed({"admin","operator"})
  public Response create(@Valid CreateBatchRequest req){
    var batch = create.execute(req.toCommand());
    return Response.created(URI.create("/api/v1/production/batches/" + batch.id())).entity(BatchResponse.of(batch)).build();
  }

  @POST @Path("/{id}/harvest") @RolesAllowed({"admin","operator"})
  public BatchResponse harvest(@PathParam("id") UUID id, @Valid HarvestRequest req){
    return BatchResponse.of(harvest.execute(req.toCommand(id)));
  }

  @GET
  public List<BatchResponse> list(@QueryParam("status") String status){
    return list.execute(status).stream().map(BatchResponse::of).toList();
  }
}
```

### 18.5 DTO + Validação
```java
public record CreateBatchRequest(
    @NotNull UUID cropId,
    @NotNull LocalDate startDate,
    LocalDate expectedHarvest,
    @NotNull @DecimalMin("0.01") BigDecimal quantityPlanted,
    @NotNull @DecimalMin("0") BigDecimal costSeedlings,
    @NotNull @DecimalMin("0") BigDecimal costInputs,
    @NotNull @DecimalMin("0") BigDecimal costLabor,
    @NotNull @DecimalMin("0") BigDecimal costOther
) { public CreateBatchCommand toCommand(){ return new CreateBatchCommand(cropId, startDate, expectedHarvest, quantityPlanted, new BatchCosts(costSeedlings, costInputs, costLabor, costOther)); } }
```

### 18.6 Repositório (port + adapter Panache)
```java
public interface BatchRepository {
  ProductionBatch findByIdRequired(UUID id);
  void save(ProductionBatch batch);
  long countInMonth(UUID tenantId, YearMonth ym);
}

@ApplicationScoped
public class BatchRepositoryImpl implements BatchRepository, PanacheRepositoryBase<BatchJpa, UUID> {
  @Inject TenantContext tctx;
  @Inject BatchMapper mapper;

  @Override public ProductionBatch findByIdRequired(UUID id){
    var jpa = find("id = ?1 and tenantId = ?2", id, tctx.tenantId()).firstResultOptional()
        .orElseThrow(() -> new NotFoundException("Lote não encontrado"));
    return mapper.toDomain(jpa);
  }
  @Override public void save(ProductionBatch b){ getEntityManager().merge(mapper.toJpa(b)); }
  @Override public long countInMonth(UUID tenantId, YearMonth ym){
    var start = ym.atDay(1); var end = ym.atEndOfMonth();
    return count("tenantId = ?1 and startDate between ?2 and ?3", tenantId, start, end);
  }
}
```

### 18.7 Tipo TypeScript (frontend)
```ts
// features/production/types.ts
export type BatchStatus = "growing" | "harvested" | "cancelled";

export interface ProductionBatch {
  id: string;
  tenantId: string;
  cropId: string;
  batchCode: string;
  startDate: string;
  expectedHarvest: string | null;
  actualHarvest: string | null;
  quantityPlanted: string;
  quantityHarvested: string | null;
  germinationLoss: string;
  lossQuantity: string;
  costSeedlings: string; costInputs: string; costLabor: string; costOther: string;
  status: BatchStatus;
  notes: string | null;
}

// features/production/schemas.ts
import { z } from "zod";
export const harvestSchema = z.object({
  actualHarvest: z.string(),
  quantityHarvested: z.coerce.number().nonnegative(),
  lossQuantity: z.coerce.number().nonnegative(),
  germinationLoss: z.coerce.number().nonnegative(),
});
```

### 18.8 Serviço/Hook (frontend)
```ts
// features/production/api.ts
import { api } from "@/services/http";
export const ProductionApi = {
  list: () => api.get<ProductionBatch[]>("/production/batches").then(r => r.data),
  create: (body: CreateBatchDto) => api.post<ProductionBatch>("/production/batches", body).then(r => r.data),
  harvest: (id: string, body: HarvestDto) => api.post<ProductionBatch>(`/production/batches/${id}/harvest`, body).then(r => r.data),
};

// features/production/hooks.ts
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
export function useBatches(){ return useQuery({queryKey:["batches"], queryFn: ProductionApi.list}); }
export function useHarvestBatch(){
  const qc = useQueryClient();
  return useMutation({
    mutationFn: ({id, body}: {id:string; body: HarvestDto}) => ProductionApi.harvest(id, body),
    onSuccess: () => { qc.invalidateQueries({queryKey:["batches"]}); qc.invalidateQueries({queryKey:["stock"]}); }
  });
}
```

### 18.9 Geração de batch code (domain service)
```java
@ApplicationScoped
public class BatchCodeGenerator {
  @Inject BatchRepository repo;
  public String next(UUID tenantId){
    var ym = YearMonth.now();
    var count = repo.countInMonth(tenantId, ym) + 1;
    return "LOT-%d%02d-%03d".formatted(ym.getYear(), ym.getMonthValue(), count);
  }
}
```

### 18.10 Webhook Stripe (handler)
```java
@Path("/api/v1/webhooks/stripe") @Produces(MediaType.APPLICATION_JSON)
public class StripeWebhookResource {
  @Inject HandleStripeWebhookUseCase handler;
  @POST
  public Response receive(@HeaderParam("Stripe-Signature") String sig, String body){
    handler.execute(body, sig);
    return Response.ok(Map.of("received", true)).build();
  }
}
```

---

### Apêndice A — Mapa de hooks atuais → use cases backend
| Hook React | Use case Quarkus |
|---|---|
| `useProducts` | `ListProducts`, `CreateProduct`, `UpdateProduct`, `DeleteProduct` |
| `useSales` | `CreateSale`, `CancelSale`, `ListSales` |
| `usePurchases` | `CreatePurchase`, `ListPurchases` |
| `useStock` | `ListStockMovements`, `AdjustStock` |
| `useFinancial` | `ListTransactions`, `PayTransaction` |
| `useProduction` | `CreateBatch`, `HarvestBatch`, `CancelBatch`, `ComputeCmv` |
| `useReadings` | `RecordReading`, `ListReadings` |
| `useSubscription` | `CheckSubscription`, `CreateCheckout`, `OpenPortal` |
| `useAdmin*` | rotas `/admin/*` |

### Apêndice B — Variáveis de ambiente alvo
```
DATABASE_URL=jdbc:postgresql://...:5432/hydro
QUARKUS_OIDC_AUTH_SERVER_URL=https://idp.example.com/realms/hydrogestao
QUARKUS_OIDC_CLIENT_ID=backend
QUARKUS_OIDC_CREDENTIALS_SECRET=***
STRIPE_SECRET_KEY=sk_live_***
STRIPE_WEBHOOK_SECRET=whsec_***
SMTP_HOST=...; SMTP_PORT=587; SMTP_USER=...; SMTP_PASS=***
REDIS_URL=redis://...
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
```

### Apêndice C — Checklist de paridade funcional
- [ ] Signup cria tenant+role admin
- [ ] Limite de produtos/usuários por plano
- [ ] Venda baixa estoque + cria recebível
- [ ] Cancelar venda reverte estoque + recebível
- [ ] Compra entra estoque + cria pagável
- [ ] Lote gera código auto LOT-YYYYMM-NNN
- [ ] Colheita entra no estoque do produto vinculado
- [ ] Rollback de status se falhar entrada no estoque
- [ ] CMV agregado por cultura e global
- [ ] Stripe webhook atualiza tenant
- [ ] Super-admin CMS isolado
- [ ] Tema dark persistente