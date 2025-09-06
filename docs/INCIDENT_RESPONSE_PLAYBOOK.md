## 1 · Objetivo
Padronizar resposta a incidentes, reduzir MTTR, garantir comunicação clara com equipe e clientes.

---

## 2 · Critérios de Gravidade

| Nível | Impacto | Exemplo | Meta MTTR |
|-------|---------|---------|-----------|
| SEV-0 | Serviço crítico parado p/ todos | API down 10 min | 30 min |
| SEV-1 | Degradação severa p/ 30 %+ usuários | Latência >3 s, PDF falha geral | 1 h |
| SEV-2 | Falha parcial ou módulo isolado | Recibo PDF não gera | 4 h |
| SEV-3 | Bug sem impacto imediato | Ortografia UI, log ruído | Próximo sprint |

---

## 3 · Equipe de Resposta

| Função | Primário | Backup |
|--------|----------|--------|
| Comandante Incidente | DevOps Lead | CTO |
| Eng. Backend | Core Senior | Mid Backend |
| Eng. Frontend | Front Senior | Mid Front |
| Comunicação Cliente | Suporte L1 | Marketing Lead |

---

## 4 · Fluxo de Resposta

1. **Detecção**  
   - Alerta Datadog / Sentry / Prometheus.  
2. **Declaração**  
   - Comandante cria canal Slack `#inc-YYYYMMDD-n`.  
   - Atribui gravidade.  
3. **Mitigação**  
   - CLI ação rápida: escalar, rollback, flag OFF.  
4. **Comunicação**  
   - Atualizar Status.zappro.site ao declarar SEV-1+.  
   - Cliente crítico notificado por WhatsApp.  
5. **Correção definitiva**  
   - Branch hotfix, MR, pipeline, Pulumi deploy.  
6. **Encerramento**  
   - Postar “Resolved” no status page.  
   - Canal Slack fechado.  
7. **Post-mortem**  
   - Template `incidents/INC-YYYYMMDD-n.md`: causa raiz, linha do tempo, ações preventivas.  
   - Review na retrospectiva semanal.

---

## 5 · Comunicação Externa

| Tópico | Meio | Freq. |
|--------|------|-------|
| SEV-0 | Status page, WhatsApp, Email | 15 min |
| SEV-1 | Status page | 30 min |
| SEV-2 | Changelog painel | pós-correção |
| SEV-3 | Roadmap público | mensal |

---

## 6 · Ferramentas de Suporte
- Datadog Incident Modals.  
- GitLab Issues tag `incident`.  
- Slack Workflow “/incident create”.  
- StatusPageIO conectado ao Prometheus.

---

## 7 · Revisão
Documento revisado trimestralmente pelo DevOps Lead e CTO.