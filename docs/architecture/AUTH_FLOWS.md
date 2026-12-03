# Auth Flows — HydroGestão

## 1. Fluxo de Cadastro (Signup)

```
Usuário (Landing/Auth) 
  → Preenche: email, senha, nome, nome da empresa
  → Frontend chama Edge Function `handle-signup`
  → Backend:
    1. Valida inputs (email regex, senha 6-128 chars, nomes 2-100 chars)
    2. `supabaseAdmin.auth.admin.createUser({ email, password, email_confirm: true })`
    3. INSERT em `tenants` (nome da empresa)
    4. INSERT em `profiles` (user_id, tenant_id, full_name)
    5. INSERT em `user_roles` (user_id, tenant_id, role='admin')
    6. Se falhar: cleanup (delete auth user + tenant)
  → Frontend: toast "Conta criada!" → muda para tab de login
  → Usuário faz login normal
  → AuthContext detecta `isNewTenant` (tenant sem document/phone)
  → Redirect para `/boas-vindas` (onboarding)
```

**Arquivo:** `src/pages/Auth.tsx` (handleSignup), `supabase/functions/handle-signup/index.ts`

## 2. Fluxo de Login

```
Usuário (Auth page)
  → Preenche: email, senha
  → `supabase.auth.signInWithPassword({ email, password })`
  → AuthContext.onAuthStateChange detecta sessão
  → Executa em paralelo:
    1. fetchProfile(userId) → busca profiles + user_roles + tenant status
    2. checkSubscription() → invoca `check-subscription` Edge Function
  → ProtectedRoute avalia:
    - Sem sessão → /entrar
    - Tenant inativo → tela "Conta Desativada"
    - Sem assinatura → /assinar (exceto /boas-vindas e /assinar)
    - OK → renderiza conteúdo
```

**Arquivo:** `src/pages/Auth.tsx` (handleLogin), `src/contexts/AuthContext.tsx`, `src/components/ProtectedRoute.tsx`

## 3. Fluxo de Recuperação de Senha

```
Usuário (Auth page)
  → Clica "Esqueci minha senha"
  → Informa email
  → `supabase.auth.resetPasswordForEmail(email, { redirectTo: origin/redefinir-senha })`
  → Supabase envia email com link
  → Usuário clica no link → abre `/redefinir-senha` com hash contendo `type=recovery`
  → Página detecta evento `PASSWORD_RECOVERY` ou `type=recovery` no hash
  → Usuário digita nova senha (min 6 chars) + confirmação
  → `supabase.auth.updateUser({ password })`
  → Redirect para `/entrar`
```

**Arquivo:** `src/pages/Auth.tsx` (handleForgotPassword), `src/pages/ResetPassword.tsx`

## 4. Fluxo de Convite de Usuário

```
Admin (Configurações)
  → Preenche: email, nome, papel (Admin/Operador/Financeiro)
  → Frontend invoca Edge Function `invite-user`
  → Backend:
    1. Verifica que o solicitante é admin (via user_roles)
    2. Verifica limite de usuários do plano (plans.user_limit)
    3. Gera senha temporária: `crypto.randomUUID().slice(0,12) + "A1!"`
    4. `supabaseAdmin.auth.admin.createUser({ email, password: tempPassword, email_confirm: true })`
    5. INSERT em `profiles` (tenant_id do solicitante)
    6. INSERT em `user_roles` (tenant_id do solicitante, role informado)
    7. Se falhar: cleanup (delete auth user)
  → Frontend exibe senha temporária para o admin compartilhar
  → Usuário convidado faz login com email + senha temporária
```

**Arquivo:** `src/hooks/useSettings.ts` (inviteUser), `supabase/functions/invite-user/index.ts`

## 5. Fluxo de Remoção de Usuário

```
Admin (Configurações)
  → Clica em remover usuário
  → Frontend invoca Edge Function `remove-user` com { userId }
  → Backend:
    1. Valida UUID format
    2. Verifica que o solicitante é admin
    3. Impede auto-remoção
    4. Verifica que o alvo pertence ao mesmo tenant
    5. Impede remoção do último admin
    6. Delete auth user (cascade)
    7. Delete user_roles e profiles (best-effort)
```

**Arquivo:** `src/hooks/useSettings.ts` (removeUser), `supabase/functions/remove-user/index.ts`

## 6. Fluxo do Super Admin (CMS)

```
Super Admin
  → Acessa /admin/login
  → Faz login normal (supabase.auth.signInWithPassword)
  → AdminLayout verifica:
    1. Chama admin-api?action=verify
    2. Se não for super admin → redirect para /admin/login
  → Acesso ao CMS completo
```

**Arquivo:** `src/pages/admin/AdminLogin.tsx`, `src/pages/admin/AdminLayout.tsx`, `supabase/functions/admin-api/index.ts`

**Nota:** O login do super admin usa o mesmo sistema de auth. A diferença é que o `AdminLayout` verifica se o `user_id` está na tabela `super_admins` via a Edge Function `admin-api?action=verify`.

## 7. Roles e Permissões — Matriz Completa

| Módulo | Rota | Admin | Operator | Financial |
|--------|------|-------|----------|-----------|
| Dashboard | `/dashboard` | ✅ | ✅ | ✅ |
| Produtos | `/dashboard/produtos` | ✅ | ✅ | ❌ |
| Clientes | `/dashboard/clientes` | ✅ | ✅ | ❌ |
| Fornecedores | `/dashboard/fornecedores` | ✅ | ✅ | ❌ |
| Estoque | `/dashboard/estoque` | ✅ | ✅ | ❌ |
| Vendas | `/dashboard/vendas` | ✅ | ✅ | ❌ |
| Compras | `/dashboard/compras` | ✅ | ✅ | ✅ |
| Financeiro | `/dashboard/financeiro` | ✅ | ❌ | ✅ |
| Produção | `/dashboard/producao` | ✅ | ✅ | ❌ |
| Leituras | `/dashboard/leituras` | ✅ | ✅ | ❌ |
| Relatórios | `/dashboard/relatorios` | ✅ | ❌ | ✅ |
| Perfil | `/dashboard/perfil` | ✅ | ✅ | ✅ |
| Configurações | `/dashboard/configuracoes` | ✅ | ❌ | ❌ |

## 8. Proteção de Rotas

### 8.1 ProtectedRoute (`src/components/ProtectedRoute.tsx`)
Wrapper global para rotas autenticadas:
1. **Loading:** Spinner enquanto session/subscription carregam
2. **Sem sessão:** Redirect → `/entrar`
3. **Tenant inativo:** Tela de bloqueio "Conta Desativada"
4. **Sem assinatura:** Redirect → `/assinar` (exceto `/boas-vindas` e `/assinar`)
5. **OK:** Renderiza children

### 8.2 RoleGuard (`src/components/RoleGuard.tsx`)
Wrapper por rota individual:
1. **Admin:** Sempre permitido
2. **Role não permitida:** Redirect → `/dashboard`
3. **Role permitida:** Renderiza children

### 8.3 Rotas Públicas
- `/` (Landing)
- `/entrar` (Auth)
- `/redefinir-senha` (Reset Password)
- `/termos` (Terms)
- `/privacidade` (Privacy)
- `/admin/login` (Admin Login)