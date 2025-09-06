## 1 · Visão Geral
ZapPro é um assistente universal via WhatsApp, com backend Python FastAPI, frontend Next.js estático e infraestrutura declarada em Pulumi.  
Tudo reside no repositório GitLab **zap-pro** e segue os 10 PRDs já aprovados.

---

## 2 · Pré-requisitos
- **Ubuntu 22+** ou WSL2.  
- Docker Desktop ou podman.  
- Node 18 LTS.  
- Python 3.11, Poetry.  
- Pulumi CLI, `pulumi login`.  
- GitLab personal access token (scope `api`).  
- Chave SSH adicionada ao GitLab.

---

## 3 · Setup Local em 10 min  
1. Clone: `git clone git@gitlab.com:<namespace>/zap-pro.git`.  
2. Entrar: `cd zap-pro && git checkout dev`.  
3. Instalar pre-commit: `pip install pre-commit && pre-commit install`.  
4. Levantar stack: `docker compose up -d gateway core postgres redis`.  
5. Seeds: `poetry run python scripts/seed_dev.py`.  
6. Acessar:  
   - Core docs: `http://localhost:8020/docs`.  
   - Dashboard local: `http://localhost:3000`.  
7. Testes: `pytest -q`. Todos verdes ⇒ pronto.

---

## 4 · Branch e MR
- Branch naming: `feat/<scope>`, `fix/<scope>`, `hotfix/INC-date`.  
- Commit Conventional: `feat(core): add quote validation`.  
- Run `pre-commit run --all-files` antes de push.  
- Criar MR via `glab mr create --fill`; vincular a issue.

---

## 5 · Pipeline
CI estágios: pre-commit → lint → test → build → scan → pulumi preview (dev).  
Merge em **main** exige pipeline verde + 1 review CODEOWNERS.  
Tag SemVer promove para stack **prod**.

---

## 6 · Chaves e Segredos
- Variáveis sensíveis lidas do **Vault Cloud**; login via TOTP.  
- Nunca commitar `.env`.  
- Use comando: `vault read secret/data/zappro/db`.

---

## 7 · Ambiente Dev Containers
`docker compose` monta:  
gateway (8010) · core (8020) · litellm (4000) · postgres (5432) · redis (6379) · pdf_engine.  
GPU local opcional: export `LOCAL_GPU=true`.

---

## 8 · Debug Rápido
- Logs: `docker compose logs -f core`.  
- Insomnia: coleção `docs/Insomnia_zapprp.json`.  
- Recarregar: salvar arquivo → hot-reload FastAPI.

---

## 9 · Checklist de Saída
- All tests verdes.  
- Endpoint novo documentado em `API_REFERENCE_CORE.md`.  
- Se alterar PRD, atualizar documento correspondente.  
- MR aprovado, squash merge em `main`.

---

## 10 · Dúvidas
Pergunte no Slack `#zap-dev`; ping DevOps Lead @nome.  
Bem-vindo ao time ZapPro!