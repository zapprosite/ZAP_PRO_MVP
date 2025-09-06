## 1 · Objetivo
Assegurar confiabilidade operacional (SLO, alertas, fallback GPU) e implantar mecanismo de aquisição e retenção de usuários com medição clara de CAC e LTV.

---

## 2 · Escopo

### 2.1 Observabilidade Técnica
- **Métricas**: Prometheus (latência p95, tokens/min, custos estimados IA).  
- **Logs**: Loki stack, consulta via Grafana.  
- **Dashboards**: painel “Core Latência”, painel “Pagamentos Diário”.  
- **Alertas**:  
  - WhatsApp DevOps (gateway latência > 1,5 s 3 min).  
  - Telegram Canal Ops (erro 5xx > 2 % 5 min).  
- **SLO inicial**: 99.5 % uptime rolling 30 dias.

### 2.2 Fallback GPU Mesh
- Segunda GPU local (ou VPS GPU) conectada via WireGuard (`10.50.0.3`).  
- LiteLLM rota em round-robin; se 4090 primária falhar, tráfego 100 % nuvem ou GPU secundária.  
- Health-check cada 30 s; Failover < 2 s.

### 2.3 Growth & Marketing
- **Landing page**: `https://zappro.site`, hospedada em Vercel, páginas: Home, Planos, Blog.  
- **Criativos**:  
  - Instagram Reels (15 s): “ZapPro organiza tua vida e empresa num único WhatsApp”.  
  - Carousel Post 5 cards: dor → solução.  
  - Stories CTA “Teste grátis 24h”.  
- **UTM tagging**: `?utm_source=ig&utm_medium=paid&utm_campaign=jan_launch`.  
- **CAC tracking**: Mixpanel → evento `signup`, atributo `utm_*`; Dash ROI.  
- **Email follow-up**: 3-steps (D+1 boas-vindas, D+3 uso dicas, D+7 upgrade CTA).  
- **Churn survey**: bot pergunta motivo cancelamento; respostas taggeadas Mixpanel.

### 2.4 KPIs
- CAC meta inicial ≤ R$30.  
- Conversão trial → pago ≥ 15 %.  
- Churn mensal ≤ 5 %.  

---

## 3 · Fluxo de Alertas
1. Prometheus regra detecta p95 latência > 1,5 s por 3 min.  
2. Alertmanager dispara mensagem WhatsApp DevOps.  
3. Se erro continua 10 min, cria issue GitLab automática com log link.  
4. Failover GPU secundária se health primária down 3 checks.

---

## 4 · Testes caixa-preta (T-F10-)

| ID | Cenário | Resultado |
|----|---------|-----------|
| T-F10-01 | Simular latência gateway | Alerta WhatsApp em 3 min |
| T-F10-02 | Desligar GPU primária | LiteLLM rota à secundária/nuvem < 2 s |
| T-F10-03 | UTM link signup | Mixpanel evento `signup` registra utm_source=ig |
| T-F10-04 | CAC dashboard | Exibe valor ≤ test dataset |
| T-F10-05 | Landing page down | StatusPage alerta em 2 min |

---

## 5 · Pulumi / Deploy (descrição)
- Helm charts Prometheus, Grafana, Loki on VPS.  
- Cloudflare Worker route `status.zappro.site` to StatusPage.  
- WireGuard peer config for GPU node 2.  
- Env `PROM_ALERT_WEBHOOK_WHATSAPP`.

---

## 6 · Checklist de Entrega

- [ ] Prometheus, Grafana, Loki online com dashboards.  
- [ ] Alertmanager integração WhatsApp & Telegram.  
- [ ] GPU mesh failover testado.  
- [ ] Landing page Vercel live, UTMs ativos.  
- [ ] Mixpanel tracking CAC e churn.  
- [ ] Testes T-F10-xx verdes.  
- [ ] Pipeline CI verde.