## 1 · Objetivo  
Provisionar infraestrutura mínima reprodutível e pipeline GitLab para que cada commit valide, construa e publique a stack base automaticamente.

---

## 2 · Escopo  

| Nº | Item |
|----|------|
| 2.1 | Diretório `infra/pulumi` em **TypeScript** com stacks `dev` e `prod`. |
| 2.2 | Recursos criados via Pulumi: VPS Contabo 4 vCPU/8 GB (Docker + Ubuntu 24.04) · DNS `api.zappro.com` · TLS Let’s Encrypt · bucket Backblaze B2 `static.zappro.com` · Aiven Postgres (free) · Upstash Redis (free). |
| 2.3 | **WireGuard** túnel: VPS ↔ GPU local 4090 (`10.50.0.2`). |
| 2.4 | Security-group: portas 80/443/8010/8020/4000 abertas via Cloudflare; 51820 apenas para IP GPU. |
| 2.5 | Diretórios-esqueleto já existentes (Fase 1): `apps/gateway`, `apps/core`, `ops/`, cada qual com README. |
| 2.6 | **GitLab CI** `.gitlab-ci.yml` com estágios: `pre-commit → lint → test → build → scan → pulumi → smoke`. |
| 2.7 | Buildx pusha imagens para Registry `registry.gitlab.com/<namespace>/zap-pro/<service>:${CI_COMMIT_SHORT_SHA}`. |
| 2.8 | Secrets em GitLab CI (masked / protected): `OPENAI_API_KEY` · `JWT_SECRET` · `POSTGRES_URL` · `REDIS_URL` · `WG_PRIVATE_KEY` · `CLOUDFLARE_API_TOKEN`. |
| 2.9 | Smoke job consulta `https://api.zappro.com/health` e espera `{"ok":true}`. |

---

## 3 · Pulumi (estrutura principal)    
*Arquivo completo no repositório; segue PromptContrato.*  
Indentação exemplo:  

    // infra/pulumi/index.ts
    import * as cloud from "@pulumi/cloudflare";
    import * as civo from "@pulumi/civo";
    import * as aiven from "@pulumi/aiven";
    import * as upstash from "@pulumi/upstash";

---

## 4 · Pipeline CI    
Fragmento chave para contexto:  

    stages: [pre-commit, lint, test, build, scan, pulumi, smoke]

    pre-commit:
      stage: pre-commit
      script: [pre-commit run --all-files]

---

## 5 · Testes caixa-preta (prefixo T-F2-)  

| ID | Cenário | Resultado esperado |
|----|---------|--------------------|
| T-F2-01 | `pulumi preview` no CI | Zero diffs destrutivos. |
| T-F2-02 | Pipeline em branch `dev` | Provisão stack `dev`, smoke verde. |
| T-F2-03 | Tag `v0.1.0` em `main` | Desencadeia stack `prod`, smoke verde. |
| T-F2-04 | Vulnerabilidade alta no scan | Pipeline bloqueia merge. |

---

## 6 · Checklist de entrega Fase 2  

- [ ] `infra/pulumi` stacks dev/prod operacionais.  
- [ ] `.gitlab-ci.yml` completo com Buildx e smoke.  
- [ ] Secrets configurados em CI.  
- [ ] VPS + DNS + TLS + Postgres + Redis + WireGuard ativos.  
- [ ] Smoke `/health` retorna ok.  
- [ ] Todos testes T-F2-xx aprovados.