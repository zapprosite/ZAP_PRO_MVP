## 🔑 Convenções globais
- **Login**: JWT 24 h vinculado ao número WhatsApp (`phone_hash`), refresh 30 d, RS256.
- **Modos**: Áudio / Texto intercambiáveis (`modo áudio`, `modo texto`).
- **Atalhos**: `X` caixa, `Y` lembrete, `Z` resposta lead.  
- **Formatação**: quebra 6-8 palavras por linha, negrito `*`, listas `-`.
- **Capa de latência**:  
  - `<2 s` resposta normal.  
  - `2–8 s` aviso + micro-ação (lembrete/caixa).  
  - `>8 s` fila Redis, entrega assíncrona, oferta de tarefa curta.
- **Fallback IA**: LiteLLM → OpenAI Fast/Ultra/Code → GPU 4090 via WireGuard.
- **Dashboard**: Next.js estático + Planka (kanban/post-it) via SSO.

---

## Fase 1 — Repositório & Governance
### Objetivo  
Criar repositório GitLab com PRD, PromptContrato, licenças, branches `main`, `dev`.
### Escopo  
- `docs/PRD_ZapPro.md` (este arquivo)  
- `docs/PROMPT_CONTRATO.md`  
- `.gitignore`, `LICENSE` MIT.  
- Proteção branch `main`; merge via MR + pipeline verde.
### Infra  
Nenhuma — repo only.
### Testes  
- **T-001**: push em `main` sem MR bloqueado.  
- **T-002**: pipeline falha se `ruff`, `black` não passam.

---

## Fase 2 — IaC & CI/CD Core
### Objetivo  
Pulumi stacks `dev`, `prod`; GitLab CI pipeline padrão.
### Escopo  
- Pulumi TS: VPS Contabo (4 vCPU/8 GB), DNS, TLS, bucket static, Aiven Postgres, Upstash Redis.  
- Shared GitLab Runner or self-hosted.  
- Stages: `lint → test → build → scan → pulumi up → smoke`.  
- Secrets: `OPENAI_API_KEY`, `JWT_SECRET`, `DB_URL`, `REDIS_URL`.
### Testes  
- **T-010**: `pulumi preview` sem diff em stack vazio.  
- **T-011**: smoke `curl /health` verde em gateway/core/litellm.

---

## Fase 3 — Core Services & Auth
### Objetivo  
Bot WhatsApp funcional, login JWT trial, on-boarding Áudio/Text, CPF/CNPJ.
### Escopo  
1. **gateway** FastAPI 8010 (webhook, JWT issue).  
2. **core** FastAPI 8020 (classify, notes, lembretes, capa latência).  
3. **LiteLLM** proxy 4000 (Fast/Ultra/Code + fallback local).  
4. **Redis** fila + status; **Postgres** users & logs.  
5. **Nginx** reverse TLS.  
6. Onboarding tutor com duas perguntas (modo, foco).  
### Testes  
- **T-100**: “Oi” → escolha modo ≤2 s.  
- **T-101**: “Texto” → escolha CPF/CNPJ.  
- **T-102**: “anota pagar luz sexta” confirmado.  
- **T-103**: latência simulada >8 s → recebe micro-ação oferta.

---

## Fase 4 — Dashboard Universal & Post-it
### Objetivo  
Painel Next.js estático com widgets + Planka kanban.
### Escopo  
- Widgets: **Resumo diário**, **Caixa simples**, **Leads recentes**.  
- Planka container via SSO JWT (`/board`).  
- Deep-link login `https://app.zappro.site/login#token=<JWT>`.
### Testes  
- **T-200**: acesso painel ≤1 s.  
- **T-201**: cria card Planka → refletir ID no chat.

---

## Fase 5 — SaaS Básicos (Recibo · Orçamento Rápido · Caixa)
### Objetivo  
Primeiro pacote CNPJ + utilitário de vendas.
### Escopo  
- **Recibos PDF** formal (logo ZapPro).  
- **Orçamento rápido** texto 9×16 com CTA “formalizar depois”.  
- Caixa CRUD via atalho `X`, export CSV mensal.  
### Testes  
- **T-300**: gerar recibo 1 MB.  
- **T-301**: orçamento texto pronto, sem PDF.  
- **T-302**: saldo caixa bate entradas/saídas.

---

## Fase 6 — Saúde & Nutri Express (Níveis 1-4)
### Objetivo  
Treino+nutrição adaptativos com gamificação.
### Escopo  
- Nível 1 alongar/caminhar; Nível 2 treino ABC + desafio 30 d sem açúcar; Nível 3 ABCD + déficit calórico; Nível 4 modalidade livre (luta/corrida/etc) com macros.  
- Medalhas no dashboard, lembretes diários.  
### Testes  
- **T-400**: completar 7 dias → medalha no painel.  
- **T-401**: pedido “cardápio 3 dias” gera lista alimentos brasileiros.

---

## Fase 7 — Vertical Técnico Refrigeração
### Objetivo  
Checklist inverter, manuais, orçamento PDF com logo.
### Escopo  
- Comando “falha U4 LG” → passo-a-passo.  
- Checklist PMOC PDF.  
### Testes  
- **T-500**: falha retorna sequência correta.  
- **T-501**: PDF 1 MB gerado em <15 s via GPU local.

---

## Fase 8 — Funções Pessoais Avançadas
### Objetivo  
Despensa Zap (estoque), Agenda Família, Check-up Relâmpago, Galpão Virtual.
### Escopo  
- Atalhos “gou”/“gin” estoque.  
- Agenda bloqueia horário família.  
- Galpão: foto + descrição → vincula cliente.  
### Testes  
- **T-600**: “gou feijão” reduz estoque, alerta baixo.  
- **T-602**: upload foto vincula ao lead.

---

## Fase 9 — Pagamentos & Planos
### Objetivo  
Cobrança recorrente, upgrade/downgrade, trial→pago.
### Escopo  
- Integração **Stripe** (cartão) + **Mercado Pago** (Pix).  
- Planos: **Básico CPF R$19,90**, **Profissional CNPJ R$39,90**, **Combo R$49,90**, verticais +R$10.  
- Webhook de pagamento → altera `plan` no DB, novo JWT.
### Testes  
- **T-700**: Pix pago → plano muda ≤5 s.  
- **T-701**: cartão recusado → aviso ao usuário.

---

## Fase 10 — Observabilidade · Escala · Marketing
### Objetivo  
Garantir SLO, GPU mesh, campanha Jab-Jab-Hook.
### Escopo  
- Prometheus, Grafana, Loki; alert WhatsApp.  
- WireGuard cluster se segunda GPU chegar.  
- Landing Vercel, Instagram Ads UTMs, CAC monitorado Mixpanel.  
- Criativos marketing: reels, carrossel, anúncio texto.
### Testes  
- **T-800**: GPU local desligada → fallback nuvem em <2 s.  
- **T-801**: alerta latência >1 s chega no canal Telegram Ops.

---

## 🧪 Matriz de Testes Consolidada
| Fase | ID inicial | Cobertura mínima |
|------|------------|------------------|
| 3    | T-100      | 6 casos          |
| 4    | T-200      | +2               |
| 5    | T-300      | +3               |
| 6    | T-400      | +2               |
| 7    | T-500      | +2               |
| 8    | T-600      | +3               |
| 9    | T-700      | +2               |
| 10   | T-800      | +2               |

---

## 🚀 Roadmap de Deploy GitLab
1. `branch dev`, MR per fase.  
2. Pipeline verde → merge `main`.  
3. Pulumi `dev` auto; `prod` manual (tag).  
4. Canary weight 10 % → observe métricas → promote 100 %.  
5. Rollback = tag anterior.