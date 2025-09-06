## 1 · Objetivo  
Entregar backend funcional que atenda o WhatsApp, classifique intenções, crie notas / lembretes, gere orçamento rápido texto, responda lead, aplique capa de latência e suporte login JWT trial.

---

## 2 · Escopo  

| Nº | Item | Detalhe |
|----|------|---------|
| 2.1 | **gateway** (FastAPI, porta 8010) | Recebe webhook WhatsApp, valida assinatura, emite JWT de 24 h (`plan=trial`), encaminha à **core**. |
| 2.2 | **core** (FastAPI, porta 8020) | Classificação IA, ações: `remember`, `remind`, `quote_quick`, `lead_reply`. Guarda notas/lembretes em Redis, logs em Postgres. |
| 2.3 | **LiteLLM proxy** | Model list: `primary=gpt-5-fast`, `ultra=gpt-5-ultra`, `code=gpt-5-code`, `reasoning=o3-mini`. Roteia, timeout 8 s, fallback GPU via WireGuard. |
| 2.4 | **Onboarding tutor** | Passo 1: escolher modo Áudio/Text. Passo 2: foco CPF ou CNPJ. Pergunta “Quer atalhos X,Y,Z?”. |
| 2.5 | **Capa de latência** | Avalia tempo estimado; se >2 s envia “estou preparando” + micro-ação contextual (CPF ou CNPJ). |
| 2.6 | **Atalhos** | `X` lança caixa (valor+/−) · `Y` cria lembrete · `Z` gera resposta lead. |
| 2.7 | **Orçamento rápido** | Entrada: texto “orçamento item valor descrição” → retorno formatado 9 × 16. |
| 2.8 | **Resposta lead** | Cola conversa → gera resposta curta com CTA. |
| 2.9 | **Endpoints saúde** | `GET /health` gateway/core/litellm. |
| 2.10 | **Persistência** | Redis keys: `<user>:notes`, `<user>:reminders`, `<user>:lead_logs`. Postgres tabela `users` (`id`, `phone_hash`, `plan`, `trial_exp`). |

---

## 3 · Interações WhatsApp  

### 3.1 Onboarding  
Usuário: Oi
Bot: Olá! Prefere ouvir meus áudios ou só texto?
[Á] Áudio [T] Texto
Usuário: T
Bot: Legal! Quer começar com vida pessoal (CPF) ou empresa (CNPJ)?
[1] CPF [2] CNPJ

shell
￼Copiar código

### 3.2 Anotação  
Usuário: anota comprar fralda amanhã
Bot: Anotei: comprar fralda amanhã.

shell
￼Copiar código

### 3.3 Orçamento rápido  
Usuário: orçamento inst ar-cond split 1200
Bot (9×16):
ORÇAMENTO RÁPIDO
Serviço: Instalação split
Valor: R$ 1.200,00
Observação: Material incluso
Se quiser formalizar em PDF, é só pedir!

yaml
￼Copiar código

---

## 4 · API Models (core)  

| Rota | Método | JSON entrada | JSON saída |
|------|--------|--------------|------------|
| `/classify` | POST | `{"user":"id","text":"..."}` | `{"action":"remember|remind|quote_quick|lead_reply","reply":"..."}` |
| `/remember` | POST | `{"user":"id","text":"..."}` | `{"ok":true}` |
| `/lead_reply` | POST | `{"user":"id","lead_text":"..."}` | `{"reply":"texto"}` |
| `/quote` | POST | `{"user":"id","service":"...","price":1200,"note":"..."}` | `{"quote":"string 9×16"}` |

---

## 5 · Testes caixa-preta (prefixo T-F3-)  

| ID | Cenário | Esperado |
|----|---------|----------|
| T-F3-01 | “Oi” → modo escolha | Bot responde ≤2 s. |
| T-F3-02 | “Texto” + CPF | Bot confirma modo e foco. |
| T-F3-03 | “anota pagar luz sexta” | Bot confirmação. |
| T-F3-04 | “Y pagar água quinta” | Cria lembrete via atalho. |
| T-F3-05 | Latência simulada >8 s | Bot envia micro-ação contextual. |
| T-F3-06 | Orçamento rápido input | Retorno 9 × 16 correto. |
| T-F3-07 | Lead texto → resposta | Gera copy ≤5 s. |

---

## 6 · Pulumi / Deploy  

- Update `infra/pulumi/index.ts` to add **Docker Compose** stack file on VPS: `gateway`, `core`, `litellm`, `nginx`.  
- Configure Cloudflare DNS `api.zappro.com` → VPS IP.  
- TLS cert via certbot post-provision.  
- Output Pulumi: `gateway_url`, `core_url`, `litellm_url`.

---

## 7 · GitLab CI ajustes  

| Stage | Extra |
|-------|-------|
| build | Build images `gateway`, `core`, `litellm`. |
| scan  | Trivy severity HIGH fail. |
| smoke | `curl https://api.zappro.com/health` & `curl https://api.zappro.com/api/core/health`. |

---

## 8 · Checklist de entrega Fase 3  

- [ ] Serviços `gateway`/`core`/`litellm` rodando em VPS.  
- [ ] Onboarding Áudio/Text & CPF/CNPJ responde T-F3-01…07.  
- [ ] Atalhos X Y Z funcionam.  
- [ ] Orçamento rápido formatado 9×16.  
- [ ] Capa latência ativa (>8 s).  
- [ ] Smoke `/health` verde.  
- [ ] Pipeline CI verde em branch `dev` e `main`.

---

## 9 · Métricas de sucesso  

- Tempo médio 1ª resposta < 2 s.  
- ≥80 % usuários completam onboarding.  
- ≥3 interações médias no dia 1. 