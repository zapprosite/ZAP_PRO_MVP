## 1 · Missão
Transformar o ZapPro em plataforma autônoma:  
alerta antes da falha, rollout sem risco, segredos rotacionados, IA monitorada, UX medida em tempo real.

---

## 2 · Novos Serviços Estratégicos

| Ordem | Serviço | Função no ecossistema | Resultado esperado |
|-------|---------|-----------------------|--------------------|
| 1 | **Datadog** | APM + métricas + logs em painel único | Reduz MTTR para <5 min |
| 2 | **LaunchDarkly** | Feature flags canário / gradativo | Rollout 0-100 % sem downtime |
| 3 | **Sentry** | Rastreamento de exceções front-end e back | Erros críticos detectados no 1º minuto |
| 4 | **Vault Cloud** | Cofre de segredos e rotação automática | Zero credenciais hard-coded |
| 5 | **Pinecone** | Vetor DB gerenciado p/ embeddings | Busca semântica <150 ms |
| 6 | **Weights & Biases** | Telemetria de experimentos IA | Versões comparáveis, custo vs qualidade |
| 7 | **PostHog Cloud** | Replay de sessão e funil de UX | CAC otimizado, churn insight diário |

---

## 3 · Fases de Implementação

### Fase A — Observabilidade Total
1. Conectar Datadog ao cluster Docker.  
2. Enviar métricas LiteLLM (tokens, modelo).  
3. Definir alertas p95, custo IA diário.

### Fase B — Flags Controladas
1. Integrar LaunchDarkly SDK no Core.  
2. Migrar rollout de novos modelos para flag `MODEL_CANARY`.  
3. Documento de playbook: “ativar 5 % → monitorar 30 min → escalar”.

### Fase C — Segurança de Segredos
1. Provisionar Vault Cloud.  
2. Pulumi módulo `vault` injeta chaves via Env Injector.  
3. Cron job rotaciona `JWT_SECRET` mensalmente.

### Fase D — IA Monitorável
1. Registrar runs no W&B: modelo, VRAM, custo.  
2. Dashboard “cost-vs-quality” decide upgrade/downgrade modelo.

### Fase E — UX Data Driven
1. PostHog script no painel.  
2. Mapear journey: link trial → uso SaaS → upgrade.  
3. A/B de onboarding com LaunchDarkly flag `ONBOARD_VARIANT_B`.

### Fase F — Vetor Search Escalável
1. Migrar embeddings de Redis para Pinecone.  
2. Rota `/search` passa a consultar Pinecone; Datadog mede latência.

---

## 4 · KPIs Pós-Escalar

| Métrica | Meta 6 meses |
|---------|--------------|
| MTTR | <5 min |
| Disponibilidade (SLO) | 99.7 % |
| Erro front (Sentry) | <0.2 % sessões |
| Rotação segredos | 100 % automatizada |
| Latência busca semântica | <150 ms p95 |
| CAC | ≤R$30 |
| Conversão trial→pago | ≥20 % |
| Churn mensal | ≤4 % |

---

## 5 · Orçamento Estimado

| Serviço | Tier | Custo mensal (R$) |
|---------|------|-------------------|
| Datadog | Pro 100 hosts | 900 |
| LaunchDarkly | Growth 25k MAU | 500 |
| Sentry | Business 50k events | 350 |
| Vault Cloud | Team | 300 |
| Pinecone | Starter (single pod) | 400 |
| W&B | Growth | 250 |
| PostHog Cloud | Scale 1M eventos | 300 |
| **Total** |  | **≈3 000** |

---

## 6 · Procedimento em Alarme Crítico

1. Alerta Datadog → WhatsApp DevOps.  
2. Verifique Sentry: bug vs overload.  
3. Se overload → LaunchDarkly desliga flag pesada.  
4. Se bug → hotfix branch, MR, pipeline verde, Pulumi deploy.  
5. Post-mortem registrado no Vault secrets (documento privado).

---

## 7 · Ciclo Mensal

1. Semana 1: revisar dashboards Datadog, W&B.  
2. Semana 2: A/B LaunchDarkly, medir PostHog.  
3. Semana 3: rotacionar segredos Vault.  
4. Semana 4: planejar ação de crescimento baseada em KPI.

---

### Conclusão
Essas camadas extras são sensores no sistema HVAC digital:  
Datadog é termômetro, LaunchDarkly é registro de ar, Sentry é lâmpada de advertência, Vault é o cofre, Pinecone é o armário de manuais, W&B é diário de bordo, PostHog é câmera de fluxo.  
Com eles o ZapPro opera sozinho, ajusta fino e escala sem susto.