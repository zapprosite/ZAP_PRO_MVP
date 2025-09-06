## 1 · Objetivo
Entregar um painel visual responsivo (Next.js export estático) servindo:
1. **Resumo Diário** – tarefas concluídas, pendentes, lembretes.  
2. **Caixa Simples** – entradas, saídas, saldo.  
3. **Leads Recentes** – últimas conversas com sugestões de resposta.  
4. **Quadro Post-it** – kanban (Planka via SSO).  

---

## 2 · Escopo
- **Frontend**: Next.js em `/apps/frontend`, exportado como estático e hospedado no bucket `static.zappro.com`.  
- **Login**: deep-link https://app.zappro.site/login#token=<JWT>` (5 min de vida); cookie refresh 30 dias.  
- **Widgets**:  
  - Resumo Diário (puxa `/core/summary`).  
  - Caixa (puxa `/core/cash`).  
  - Leads (puxa `/core/leads`).  
- **Post-it Kanban**: Planka container interno, SSO via JWT claim; acesso `/board`.  
- **Design tokens**: Azul #0E76FD, Verde #17B978, fonte Inter; mobile-first.  
- **Acessibilidade**: contraste AA, aria labels.  
- **Tracking**: Mixpanel eventos `dashboard_view`, `board_card_create`.  

---

## 3 · Fluxo de Uso
1. Bot envia link diário às 07h.  
2. Usuário clica, painel abre logado.  
3. Visualiza widgets, arrasta post-it ou adiciona nova nota.  
4. Mudanças refletem no chat (“✅ Tarefa concluída”).  

---

## 4 · Integrações Backend
- Endpoints novas: `/summary`, `/cash`, `/leads` no serviço **core**.  
- Redis e Postgres já existentes abastecem os widgets.  
- Planka lê JWT público para autenticar e criar/quebrar post-its vinculados ao usuário.

---

## 5 · Testes caixa-preta (prefixo T-F4-)
| ID | Cenário | Resultado |
|----|---------|-----------|
| T-F4-01 | Abrir link JWT válido | Painel carrega ≤ 1 s |
| T-F4-02 | Token expirado | Redireciona para tela upgrade/trial |
| T-F4-03 | Criar card no board | Chat confirma conclusão |
| T-F4-04 | Layout 360 px | Widgets empilhados, legíveis |
| T-F4-05 | `/summary` sem dados | Painel exibe “Nenhum item hoje” |

---

## 6 · Pulumi / Deploy (descrição)
- Acrescentar bucket público `static.zappro.site` e rota Cloudflare `app.zappro.site`.
- Adicionar serviço Planka no `ops/docker-compose` da VPS, rede interna.  
- Pipeline: etapa build frontend → sync bucket → smoke `curl -I https://app.zappro.site` 200

---

## 7 · Checklist de Entrega
- [ ] Frontend build exportado no bucket.  
- [ ] Deep-link JWT funcional.  
- [ ] Widgets carregam dados reais.  
- [ ] Planka SSO íntegro.  
- [ ] Todos testes T-F4-xx verdes.  
- [ ] Pipeline CI mantém verde.