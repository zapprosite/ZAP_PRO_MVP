## 1 · Objetivo
Garantir confidencialidade, integridade e disponibilidade dos dados, atendendo LGPD e boas práticas DevSecOps.

---

## 2 · Classificação de Dados

| Categoria | Exemplos | Proteção mínima |
|-----------|----------|-----------------|
| Pessoal Sensível | Nome, telefone, CPF, agenda família | Criptografia em trânsito e repouso |
| Empresarial | CNPJ, caixa, recibos PDF | Criptografia + acesso RBAC |
| Público | Landing page, blog | Cache CDN, sem restrição |

---

## 3 · Gerenciamento de Segredos

- Todos segredos residem no **Vault Cloud** (Team tier).  
- Rotação automática:  
  - `JWT_SECRET` mensal.  
  - `DB_PASSWORD` trimestral.  
  - API keys externas conforme SLA do provedor.  
- GitLab CI extrai segredos via Vault Env Injector; jamais commit em repo.

---

## 4 · Autenticação e Autorização

| Item | Requisito |
|------|-----------|
| Painel | JWT RS256, exp 5 min, refresh cookie 30 d |
| WhatsApp | Webhook assinatura HMAC verificada |
| Admin | MFA (TOTP) obrigatório |

RBAC tabelado: user, admin, devops; granular por plano (CPF, CNPJ, verticals).

---

## 5 · Criptografia

| Contexto | Método |
|----------|--------|
| Trânsito | TLS 1.3 Cloudflare certs |
| Repouso DB | AES-256 at rest (Aiven) |
| Bucket PDF | Signed URLs, private ACL |

---

## 6 · Scanners e Análise

| Pipeline Stage | Ferramenta | Frequência |
|---------------|-----------|-----------|
| Dependência | Dependabot + Snyk | diário |
| SAST | GitLab Ultimate scanner | cada MR |
| DAST | OWASP ZAP container | semanal |
| Container | Trivy | cada build |
| IaC | Checkov | cada MR Pulumi |

Vulnerabilidade com severidade HIGH bloqueia merge.

---

## 7 · Política LGPD

1. Coleta mínima: só número hash do telefone, sem conteúdo de conversa salvo.  
2. Consentimento: explicitado no primeiro uso.  
3. Direito de exclusão: comando `delete_me` remove dados pessoais ≤15 dias.  
4. Encarregado de dados: dpo@zappro.site.

---

## 8 · Monitoramento e Alertas

- Prometheus regra `errors_total{severity="critical"} >0` por 5 min dispara alerta DPO.  
- Audit log: acesso admin gravado em Loki; retenção 1 ano.

---

## 9 · Backup & DR

| Recurso | Frequência | Retenção | Local |
|---------|------------|----------|-------|
| Postgres | diário | 30 dias | R2 bucket |
| Bucket PDF | versão | 15 dias | Backblaze region alt |
| Config Vault | hora | 7 dias | encrypted GCS |

RTO 2 h, RPO 15 min (DB).

---

## 10 · Revisão e Treinamento

- Política revisada a cada 6 meses.  
- Treinamento interno anual sobre phishing, LGPD, boas práticas Git.  
- Simulação de incidente de segurança semestral.