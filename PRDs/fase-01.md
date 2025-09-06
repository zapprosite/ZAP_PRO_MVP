## 1 · Objetivo  
Criar o **repositório GitLab `zap-pro`** com base de governança sólida para as demais fases, evitando retrabalho de CI, revisão e geração de código IA.

---

## 2 · Escopo desta fase  

| Item | Descrição |
|------|-----------|
| **2.1** | Repo **privado** `zap-pro` em GitLab. |
| **2.2** | Arquivos centrais: <br>• `docs/PRD_ZapPro.md` (índice) <br>• `docs/PRD_F1_Repo_Governance.md` (este) <br>• `docs/PROMPT_CONTRATO.md` (regras IA) |
| **2.3** | Infra-diretórios vazios para guiar IA: <br>• `apps/gateway`, `apps/core`, `infra/pulumi`, `ops/`, cada um com `README.md` e `__init__.py` (quando Python) |
| **2.4** | `LICENSE` MIT, `.gitignore` Python/Node, `README.md` com badge CI e visão do produto. |
| **2.5** | Branches protegidos: `main`, `prod`. MR obrigatório, pipeline verde. |
| **2.6** | **CODEOWNERS** (`* @you @reviewer`) — força revisão técnica. |
| **2.7** | **Conventional Commits** (`feat(scope): …`, `fix(scope): …`). |
| **2.8** | **pre-commit** config (`pre-commit-config.yaml`) rodando ruff, black, markdownlint. |
| **2.9** | **GitLab CI** (`.gitlab-ci.yml`) estágios: `pre-commit → lint → test (placeholder) → build (hello) → scan (Trivy)`. |
| **2.10** | Templates: MR (`.gitlab/merge_request_templates/Default.md`) e Issue por fase (`.gitlab/issue_templates/Fase_Template.md`). |

---

## 3 · PromptContrato (referência curta)  
1. Arquivo completo sempre.  
2. Shell `sudo tee … <<'EOF' … EOF`.  
3. Dependências do PRD.  
4. Temperaturas fixas.  
5. PT-BR, cabeçalho padrão.

---

## 4 · Governança — Regras de Branch & Versão  
| Regra | Detalhe |
|-------|---------|
| **R1** | `dev` → trabalho; `main` → código validado; `prod` → release. |
| **R2** | SemVer a partir da Fase 3 (`v0.1.0`). |
| **R3** | Cada fase gera `PRD_F<n>.md` + IA code. |
| **R4** | MR requer reviewer do CODEOWNERS + pipeline verde. |

---

## 5 · Métricas de sucesso Fase 1  
- Pipeline inicial verde, pre-commit bloqueando local.  
- Push direto em `main` bloqueado.  
- README mostra badge CI verde.

---

## 6 · Testes caixa-preta (T-F1-)  

| ID | Cenário | Resultado esperado |
|----|---------|--------------------|
| **T-F1-01** | Push direto em `main` | Bloqueado. |
| **T-F1-02** | Commit sem padrão Conventional | pre-commit falha. |
| **T-F1-03** | MR com erro Ruff | Pipeline falha `lint`. |
| **T-F1-04** | README sem badge | markdownlint falha. |
| **T-F1-05** | MR aprovado + pipeline verde | Merge permitido. |

---

## 7 · Pulumi / Deploy nesta fase  
> **Nenhum recurso** — apenas estrutura `infra/pulumi/` com `README_pulumi.md`.

---

## 8 · Checklist de entrega  

- [ ] Repo `zap-pro` criado privado.  
- [ ] Arquivos centrais adicionados.  
- [ ] Diretórios-esqueleto com `README.md`.  
- [ ] `LICENSE`, `.gitignore`, `README` com badge.  
- [ ] CODEOWNERS.  
- [ ] pre-commit configurado.  
- [ ] GitLab CI stages mínimos.  
- [ ] Templates MR + Issue.  
- [ ] Branch protection ativo.  
- [ ] Todos testes T-F1-0x passam.
