## 1 · Objetivo
Implementar cobrança recorrente e upgrades de plano, aceitando cartão (Stripe) e Pix (Mercado Pago), com atualização automática de permissões no ZapPro.

---

## 2 · Escopo

### 2.1 Integrações de Pagamento
- **Stripe**  
  - Produto ZapPro criado com três preços mensais:  
    - `plan_cpf_basic` R$19,90  
    - `plan_cnpj_prof` R$39,90  
    - `plan_combo` R$49,90  
  - Add-on vertical HVAC-R: `plan_hvac` R$10,00
- **Mercado Pago**  
  - Checkout Pix e cartão nacional.  
  - Webhook assinado entrega `payment_id`, `status`, `external_reference`.

### 2.2 Fluxo de Upgrade
1. Usuário envia `/upgrade` no WhatsApp ou clica no painel.  
2. Bot gera link seguro de checkout (Stripe ou Mercado Pago Pix).  
3. Após pagamento `approved`, webhook chama `/core/payment/confirm`.  
4. Core atualiza `users.plan`, emite novo JWT com claim `pln=<novo>`.  
5. Bot confirma: “Plano ativado, recursos liberados”.  

### 2.3 Downgrade/Cancelamento
- Link “Gerenciar assinatura” abre portal Stripe ou instrução Pix.  
- Webhook `canceled` → plano volta para CPF Básico; módulos verticais desativados após ciclo vigente.

### 2.4 Trial → Pago
- Na expiração (`trial_exp`), mensagens lembram com 3 dias, 1 dia, expiração.  
- Se não pagar, funcionalidades de planos pagos bloqueiam; Dashboard mostra banner “Ativar plano”.

### 2.5 Segurança & LGPD
- Tokens Stripe/Mercado Pago armazenados apenas em GitLab CI secrets.  
- Nenhum cartão salvo nos servidores ZapPro.  
- Logs de pagamento mantidos 5 anos (LGPD).

---

## 3 · Backend Integrações

| Serviço | Descrição |
|---------|-----------|
| **gateway** | Endpoints `/payment/stripe_session` e `/payment/mp_reference`. |
| **core** | `/payment/confirm` valida webhook assinatura, atualiza plano, registra `payments` table. |
| **Postgres** | Tabela `payments` (id, user_id, provider, amount, status, created_at). |

---

## 4 · Testes caixa-preta (T-F9-)

| ID | Cenário | Resultado |
|----|---------|-----------|
| T-F9-01 | Checkout Stripe cartão aprovado | Plano atualiza, bot confirma |
| T-F9-02 | Checkout Pix aprovado | Plano atualiza ≤10 s após webhook |
| T-F9-03 | Pagamento recusado | Bot avisa “falhou, tente novamente” |
| T-F9-04 | Cancelamento assinatura | Recursos pagos bloqueados após ciclo |
| T-F9-05 | Trial expira sem pagamento | Planos pagos bloqueados, banner exibe |

---

## 5 · Pulumi / Deploy (descrição)
- Adicionar variables `STRIPE_API_KEY`, `MP_ACCESS_TOKEN` em Pulumi config.  
- Cloudflare rule `webhook.zappro.site` routes to gateway `/payment/confirm`.  
- Enable TLS mutual authentication for webhook endpoint.

---

## 6 · Checklist de Entrega

- [ ] Links checkout Stripe e Pix gerados e redirecionam.  
- [ ] Webhooks autenticados e planos atualizados.  
- [ ] Payments registrados em Postgres.  
- [ ] Trial reminders (3 d, 1 d, expiração) enviados.  
- [ ] Testes T-F9-xx verdes.  
- [ ] Pipeline CI verde.