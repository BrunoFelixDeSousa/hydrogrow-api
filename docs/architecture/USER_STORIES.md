# User Stories — HydroGestão

## 1. Autenticação & Onboarding

| ID | História |
|----|----------|
| AUTH-01 | Como visitante, quero criar uma conta informando nome, email, senha e nome da empresa, para que eu tenha acesso ao sistema com minha própria organização (tenant). |
| AUTH-02 | Como usuário cadastrado, quero fazer login com email e senha, para que eu acesse o painel da minha empresa. |
| AUTH-03 | Como usuário, quero solicitar a recuperação de senha via email, para que eu recupere o acesso à minha conta. |
| AUTH-04 | Como usuário com link de recuperação, quero redefinir minha senha informando uma nova senha (mín. 6 caracteres), para que eu volte a acessar o sistema. |
| AUTH-05 | Como novo usuário (primeiro acesso), quero ser direcionado ao fluxo de onboarding para completar os dados da empresa (CNPJ, telefone, endereço), para que minha organização fique configurada. |
| AUTH-06 | Como novo usuário, quero pular o onboarding e ir direto ao dashboard, para que eu explore o sistema sem preencher dados opcionais. |
| AUTH-07 | Como administrador, quero convidar novos usuários informando email, nome e papel (Admin/Operador/Financeiro), para que minha equipe acesse o sistema. |
| AUTH-08 | Como usuário convidado, quero fazer login com a senha temporária gerada, para que eu acesse o sistema da empresa que me convidou. |
| AUTH-09 | Como administrador, quero remover um usuário da minha empresa, para que ele perca o acesso ao sistema. |
| AUTH-10 | Como administrador, quero alterar o papel de um usuário (Admin/Operador/Financeiro), para que as permissões reflitam sua função real. |

## 2. Billing / Assinatura

| ID | História |
|----|----------|
| BILL-01 | Como usuário autenticado sem assinatura ativa, quero ser redirecionado à página de planos, para que eu assine antes de usar o sistema. |
| BILL-02 | Como usuário, quero escolher entre o plano Básico (R$ 99,99/mês) e Profissional (R$ 199,99/mês), para que eu tenha acesso aos recursos correspondentes. |
| BILL-03 | Como usuário, quero ser redirecionado ao checkout do Stripe em nova aba, para que eu conclua o pagamento de forma segura. |
| BILL-04 | Como usuário assinante, quero acessar o portal do cliente Stripe para gerenciar minha assinatura (cancelar, trocar método de pagamento), para que eu tenha autonomia sobre meu plano. |
| BILL-05 | Como usuário, quero que meu status de assinatura seja verificado automaticamente ao fazer login e periodicamente, para que o acesso reflita minha situação atual. |
| BILL-06 | Como usuário convidado de uma empresa com assinatura ativa, quero acessar o sistema mesmo sem ser o titular do Stripe, para que toda a equipe opere normalmente. |

## 3. Dashboard

| ID | História |
|----|----------|
| DASH-01 | Como usuário, quero ver um resumo com vendas do mês, receita, produtos ativos e clientes, para que eu tenha uma visão geral da operação. |
| DASH-02 | Como usuário, quero ver um gráfico de receita dos últimos 6 meses, para que eu acompanhe a tendência de vendas. |
| DASH-03 | Como usuário, quero ver alertas de produtos com estoque baixo (abaixo do mínimo), para que eu reponha antes de faltar. |
| DASH-04 | Como usuário, quero ver o resumo financeiro (saldo, contas a receber/pagar, vencidas), para que eu tenha controle do caixa. |
| DASH-05 | Como usuário, quero ver os lotes de produção em crescimento, para que eu acompanhe o progresso das culturas. |

## 4. Produtos

| ID | História |
|----|----------|
| PROD-01 | Como admin/operador, quero cadastrar produtos com nome, SKU, unidade, preço de custo, preço de venda e estoque mínimo, para que eles estejam disponíveis no sistema. |
| PROD-02 | Como admin/operador, quero editar os dados de um produto existente, para que as informações fiquem atualizadas. |
| PROD-03 | Como admin/operador, quero excluir um produto que não tenha vendas ou compras vinculadas, para que eu mantenha o cadastro limpo. |
| PROD-04 | Como admin/operador, quero ser impedido de criar produtos além do limite do plano (50 para Básico), para que a regra comercial seja respeitada. |
| PROD-05 | Como admin/operador, quero ser alertado quando o preço de venda for inferior ao custo, para que eu evite prejuízo. |
| PROD-06 | Como admin/operador, quero que o SKU seja único dentro da minha empresa, para que não haja duplicidade. |

## 5. Clientes

| ID | História |
|----|----------|
| CLI-01 | Como admin/operador, quero cadastrar clientes com nome, email, telefone e CPF/CNPJ, para que eu os associe a vendas. |
| CLI-02 | Como admin/operador, quero editar os dados de um cliente, para que as informações fiquem atualizadas. |
| CLI-03 | Como admin/operador, quero excluir um cliente sem vendas vinculadas, para que eu mantenha o cadastro limpo. |
| CLI-04 | Como admin/operador, quero que o CPF/CNPJ do cliente seja único na minha empresa, para que não haja duplicidade. |

## 6. Fornecedores

| ID | História |
|----|----------|
| FORN-01 | Como admin/operador, quero cadastrar fornecedores com nome, email, telefone e CPF/CNPJ, para que eu os associe a compras. |
| FORN-02 | Como admin/operador, quero editar os dados de um fornecedor, para que as informações fiquem atualizadas. |
| FORN-03 | Como admin/operador, quero excluir um fornecedor sem compras vinculadas, para que eu mantenha o cadastro limpo. |
| FORN-04 | Como admin/operador, quero que o CPF/CNPJ do fornecedor seja único na minha empresa, para que não haja duplicidade. |

## 7. Estoque

| ID | História |
|----|----------|
| EST-01 | Como admin/operador, quero registrar entradas manuais de estoque, para que eu ajuste quantidades recebidas fora de compras. |
| EST-02 | Como admin/operador, quero registrar saídas manuais de estoque, para que eu registre perdas ou devoluções. |
| EST-03 | Como admin/operador, quero fazer ajustes de inventário (definir o estoque absoluto), para que eu corrija divergências. |
| EST-04 | Como admin/operador, quero visualizar o histórico de movimentações de estoque, para que eu audite as alterações. |

## 8. Vendas

| ID | História |
|----|----------|
| VEND-01 | Como admin/operador, quero registrar uma venda com itens, cliente, forma de pagamento e desconto, para que o sistema atualize estoque e financeiro automaticamente. |
| VEND-02 | Como admin/operador, quero cancelar uma venda, para que o estoque seja revertido e o lançamento financeiro seja cancelado. |
| VEND-03 | Como admin/operador, quero visualizar os itens de uma venda específica, para que eu confira os detalhes. |

## 9. Compras

| ID | História |
|----|----------|
| COMP-01 | Como admin/operador/financeiro, quero registrar uma compra com itens, fornecedor e nota fiscal, para que o sistema atualize estoque e financeiro automaticamente. |
| COMP-02 | Como admin/operador/financeiro, quero cancelar uma compra, para que o estoque seja revertido e o lançamento financeiro seja cancelado. |
| COMP-03 | Como admin/operador/financeiro, quero visualizar os itens de uma compra específica, para que eu confira os detalhes. |

## 10. Financeiro

| ID | História |
|----|----------|
| FIN-01 | Como admin/financeiro, quero criar lançamentos manuais (contas a pagar/receber), para que eu registre despesas e receitas não vinculadas a vendas/compras. |
| FIN-02 | Como admin/financeiro, quero marcar um lançamento como pago informando a data de pagamento, para que o fluxo de caixa seja atualizado. |
| FIN-03 | Como admin/financeiro, quero cancelar um lançamento pendente, para que ele não afete os relatórios. |
| FIN-04 | Como admin/financeiro, quero ver KPIs financeiros (contas a receber, a pagar, saldo, vencidas), para que eu tenha visão da saúde financeira. |
| FIN-05 | Como admin/financeiro, quero ver o gráfico de fluxo de caixa dos últimos 6 meses, para que eu identifique tendências. |

## 11. Produção (Hidroponia)

| ID | História |
|----|----------|
| PROD-H-01 | Como admin/operador, quero cadastrar culturas vinculadas a um produto já existente (nome, variedade, ciclo, rendimento estimado), para que eu não precise recadastrar o item e mantenha rastreabilidade. |
| PROD-H-02 | Como admin/operador, quero excluir uma cultura sem lotes vinculados, para que eu mantenha o cadastro limpo. |
| PROD-H-03 | Como admin/operador, quero criar lotes com código gerado automaticamente (`LOT-YYYYMM-NNN`), quantidade plantada e custos (mudas, insumos, mão de obra, outros), para que eu acompanhe o custo de cada ciclo. |
| PROD-H-04 | Como admin/operador, quero registrar a colheita informando quantidade colhida, perda na germinação e perda na colheita, para que eu encerre o ciclo e conheça as perdas por fase. |
| PROD-H-05 | Como admin/operador, quero que a colheita dê entrada automática no estoque do produto vinculado (com rollback do lote se a entrada falhar), para que o estoque reflita a produção. |
| PROD-H-06 | Como admin/financeiro, quero ver o CMV por cultura com o histórico de todos os ciclos (custo total ÷ quantidade colhida, perda média %), para que eu analise a rentabilidade. |
| PROD-H-07 | Como admin/operador, quero cancelar um lote em cultivo, para que ele não entre no cálculo de CMV. |

## 12. Leituras Técnicas

| ID | História |
|----|----------|
| LEIT-01 | Como admin/operador, quero registrar leituras de pH, EC e temperatura vinculadas a um lote, para que eu monitore as condições da cultura. |
| LEIT-02 | Como admin/operador, quero excluir uma leitura técnica, para que eu corrija registros incorretos. |

## 13. Relatórios

| ID | História |
|----|----------|
| REL-01 | Como admin/financeiro, quero ver o DRE simplificado (receita bruta, descontos, CMV, lucro), para que eu avalie a rentabilidade. |
| REL-02 | Como admin/financeiro, quero ver o gráfico de receita vs. custo por mês, para que eu compare a evolução. |
| REL-03 | Como admin/financeiro, quero ver os top 10 produtos por receita, para que eu foque nos mais rentáveis. |
| REL-04 | Como admin/financeiro, quero ver a curva ABC de produtos, para que eu classifique por importância. |
| REL-05 | Como admin/financeiro, quero ver alertas de produtos com estoque baixo, para que eu tome ação. |

## 14. Configurações

| ID | História |
|----|----------|
| CONF-01 | Como admin, quero editar os dados da minha empresa (nome, CNPJ, telefone, endereço), para que as informações fiquem atualizadas. |
| CONF-02 | Como qualquer usuário, quero editar meu nome de perfil, para que ele reflita minha identidade. |
| CONF-03 | Como admin, quero visualizar a lista de usuários da minha empresa com seus papéis, para que eu gerencie a equipe. |

## 15. Admin CMS (Super Admin)

| ID | História |
|----|----------|
| ADM-01 | Como super admin, quero fazer login separado para acessar o painel administrativo, para que eu gerencie o SaaS. |
| ADM-02 | Como super admin, quero ver KPIs de crescimento (total de tenants, ativos, usuários, distribuição por plano), para que eu monitore o SaaS. |
| ADM-03 | Como super admin, quero ativar/desativar tenants, para que eu controle o acesso de empresas. |
| ADM-04 | Como super admin, quero alterar o plano de qualquer tenant, para que eu ajuste manualmente quando necessário. |
| ADM-05 | Como super admin, quero visualizar todos os usuários do sistema com seus papéis e empresas, para que eu tenha visão global. |
| ADM-06 | Como super admin, quero alterar o papel de qualquer usuário, para que eu corrija permissões. |
| ADM-07 | Como super admin, quero excluir qualquer usuário (exceto o último admin de um tenant), para que eu gerencie o acesso. |
| ADM-08 | Como super admin, quero editar os planos (preço, limites de produtos/usuários, descrição), para que eu ajuste a oferta comercial. |
| ADM-09 | Como super admin, quero ver o MRR/ARR bruto e líquido (com dados reais do Stripe), para que eu monitore a receita. |
| ADM-10 | Como super admin, quero cadastrar e gerenciar despesas operacionais do SaaS (hospedagem, ferramentas, marketing, salários), para que eu calcule o lucro líquido. |
| ADM-11 | Como super admin, quero ver gráficos mensais de receita vs. despesas, para que eu acompanhe a saúde financeira do negócio. |