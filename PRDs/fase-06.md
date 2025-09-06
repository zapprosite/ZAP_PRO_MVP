## 1 · Objetivo
Introduzir módulo completo de bem-estar que motive usuários a melhorar saúde física e alimentação, em quatro níveis progressivos, adaptado ao estilo de vida brasileiro (academia, caminhada, luta, praia).

---

## 2 · Escopo

| Nível | Treino | Nutrição | Gamificação |
|-------|--------|----------|-------------|
| **N1** | Alongamento 5 min + caminhada leve | Trocas simples (refri → água, pão branco → integral) | Medalha “Primeiro Passo” |
| **N2** | Treino ABC corpo livre 3×/sem | Desafio 30 dias sem açúcar; lista de compras fitness | Medalha “30 dias sem açúcar” |
| **N3** | Treino ABCD academia ou elástico | Déficit calórico leve; cardápio 3 dias com arroz, feijão, frango, ovo | Medalha “Constância” |
| **N4** | Modalidade escolhida (musculação, corrida, luta, cross) | Controle macros; sugestão de suplementação leve | Medalha “Performance” |

### Funcionalidades
- **Check-ins diários** via WhatsApp: “Treino feito? [S/N]”.  
- **Lembretes automáticos** configuráveis: horário de água, treino, alongamento.  
- **Cardápio adaptativo**: bot pergunta preferências, gera plano 3 dias em português simples.  
- **Dashboard Saúde** em painel: barras de progresso, medalhas, calorias.  
- **Links YouTube** de educadores físicos brasileiros adequados ao nível atual.  
- **Comando curto**: `T` para receber treino do dia, `D` para dica de dieta.

### Planos
- Incluído em **Plano CPF Básico** (N1).  
- Níveis 2-4 requerem **Plano Combo** ou superior.

---

## 3 · Fluxo de Uso
1. Usuário digita `T` 7h: recebe treino N1 alongamento + caminhada.  
2. À noite, bot pergunta “Treino concluído? [S/N]”.  
3. Após 7 dias concluídos, bot oferece “Evoluir para N2?”.  
4. Ao aceitar, recebe desafio 30 dias sem açúcar + lista compras.  
5. Dashboard mostra medalha “Primeiro Passo” e progresso semanal.

---

## 4 · Integrações Backend
- Novo tabela `health_progress` (user_id, level, streak, calories, medals).  
- Endpoints `/health/next_treino`, `/health/checkin`, `/health/cardapio`.  
- Scheduler cron job envia treino diário 07h local.  
- Mixpanel eventos `health_checkin`, `health_level_up`.

---

## 5 · Testes caixa-preta (T-F6-)

| ID | Cenário | Resultado |
|----|---------|-----------|
| T-F6-01 | Usuário `T` no N1 | Recebe treino N1, formato 9 × 16 |
| T-F6-02 | Responde “S” check-in 7 dias | Proposta evoluir para N2 |
| T-F6-03 | Aceita N2 | Medalha “Primeiro Passo” no painel |
| T-F6-04 | Comando `D` no N2 | Recebe cardápio 3 dias com alimentos brasileiros |
| T-F6-05 | Usuário plano básico tenta N3 | Bot solicita upgrade |

---

## 6 · Pulumi / Deploy (descrição)
- Adicionar job cron Kubernetes CronJob ou Dockerized `scheduler-health`.  
- Env var `TIMEZONE=America/Sao_Paulo`.  
- Add Redis key expiry for streak reset (24 h).  
- No bucket novo; dados texto-only.

---

## 7 · Checklist de Entrega

- [ ] Endpoints health implementados.  
- [ ] Scheduler envia treino diário.  
- [ ] Medalhas exibidas no painel.  
- [ ] Check-ins alteram streak e nível.  
- [ ] Testes T-F6-xx verdes.  
- [ ] CI pipeline verde.