**INDICE PROXIMOS DOCS**


INCIDENT_RESPONSE_PLAYBOOK.md – passos e contatos para cada gravidade.

SECURITY_POLICY.md – requisitos LGPD, rotação de chaves, scanners obrigatórios.

API_REFERENCE_CORE.md – contrato Swagger resumido das rotas públicas.

DEVELOPER_ONBOARDING.md – setup local em 10 min, fluxo MR, testes.

SLA_CLIENTE.md – metas de disponibilidade e tempo de resposta, para marketing e contrato.



API_REFERENCE_CORE.md – contrato Swagger resumido das rotas públicas.


## 1 · Convenções Gerais

- **Base URL**: `https://api.zappro.site/api/core`  
- **Autenticação**: Header `Authorization: Bearer <JWT>`  
- **Formato**: `application/json`  
- **Respostas padrão**:  
  - Sucesso → `200 OK` com campo `ok: true`  
  - Erro validação → `400`  
  - Não autorizado → `401`  
  - Interno → `500`

---

## 2 · Endpoints Principais

| Rota | Método | Descrição |
|------|--------|-----------|
| `/health` | GET | Liveness e readiness, retorna `{ok:true}` |
| `/classify` | POST | Classifica texto em ação (remember, quote, etc.) |
| `/remember` | POST | Armazena nota ou lembrete |
| `/quote` | POST | Gera orçamento rápido texto |
| `/lead_reply` | POST | Gera resposta persuasiva ao lead |
| `/recibo` | POST | Gera PDF de recibo |
| `/cash` | GET | Retorna saldo e movimento |
| `/cash/entry` | POST | Lança entrada ou saída |
| `/cash/export` | GET | Exporta CSV mensal |
| `/summary` | GET | Resumo diário de notas e lembretes |
| `/leads` | GET | Últimos três leads salvos |
| `/health/next_treino` | GET | Retorna treino do dia (Saúde) |
| `/health/checkin` | POST | Registra conclusão do treino |
| `/hvac/diagnose` | POST | Diagnóstico falha inverter |
| `/hvac/checklist` | POST | Gera PDF checklist PMOC |
| `/hvac/quote` | POST | Orçamento técnico HVAC |
| `/inventory` | POST | gin/gou entradas e saídas despensa |
| `/family` | POST | Eventos agenda família |
| `/galpao/upload` | POST | Upload foto, vincula cliente |

---

## 3 · Exemplo de Payloads

### `/remember`  
```json
{
  "text": "pagar luz sexta",
  "type": "note"   // note | reminder
}
/cash/entry
json
￼Copiar código
{
  "amount": 1200,
  "type": "income",   // income | expense
  "description": "instalação ar-cond"
}
/hvac/diagnose
json
￼Copiar código
{
  "code": "U4",
  "brand": "LG"
}
4 · Códigos de Erro Específicos
Código	Significado
1001	Ação não suportada
2001	Plano insuficiente para recurso
3001	Limite trial excedido
4001	PDF engine indisponível
5001	Falha integração pagamento
￼
5 · Versionamento
Versão inicial v1.

Alterações breaking → URL /v2/... ou novo campo com sufixo _v2.

6 · Contato
Dúvidas: dev@zappro.site
Atualizado: 05-Sep-2025

makefile
￼Copiar código
::contentReference[oaicite:0]{index=0}
￼
￼
￼
￼
￼
￼
￼
Fontes
Você disse:
Então seguiu as regras refaça 
￼
￼
O ChatGPT disse:
markdown
￼Copiar código
# API_REFERENCE_CORE.md  
Bloco único Markdown, sem blocos de código.  
Contrato resumido das rotas públicas do serviço **core** do ZapPro.  
Base URL: **https://api.zappro.site/api/core**

---

## 1 · Autenticação e Formato
- Header obrigatório: `Authorization: Bearer <JWT>`.
- Todas as requisições e respostas usam `application/json`.
- Resposta de sucesso contém campo `"ok": true`.
- Erros seguem HTTP padrão (`400`, `401`, `500`) com campo `"code"` para detalhe.

---

## 2 · Endpoints Principais

| Rota | Método | Uso resumido |
|------|--------|-------------|
| `/health` | GET | Verifica serviço; deve retornar `"ok": true`. |
| `/classify` | POST | Recebe texto, devolve ação recomendada (`remember`, `quote`, `lead_reply`). |
| `/remember` | POST | Grava nota ou lembrete. Campos: texto, tipo (`note` ou `reminder`). |
| `/quote` | POST | Cria orçamento rápido em texto; campos: serviço, valor, observação. |
| `/lead_reply` | POST | Gera resposta curta ao lead; campos: conversa bruta. |
| `/recibo` | POST | Gera PDF de recibo; campos: cliente, valor, descrição. |
| `/cash` | GET | Lê saldo, entradas e saídas. |
| `/cash/entry` | POST | Lança entrada ou saída; campos: valor, tipo (`income` ou `expense`), descrição. |
| `/cash/export` | GET | Exporta CSV do mês atual. |
| `/summary` | GET | Resumo diário de notas e lembretes. |
| `/leads` | GET | Últimas conversas salvas com sugestões de resposta. |
| `/health/next_treino` | GET | Retorna treino do dia conforme nível de saúde. |
| `/health/checkin` | POST | Registra conclusão do treino; campos: nível, concluído (`true/false`). |
| `/hvac/diagnose` | POST | Diagnóstico de falha inverter; campos: código, marca. |
| `/hvac/checklist` | POST | Gera PDF checklist PMOC. |
| `/hvac/quote` | POST | Cria orçamento técnico HVAC; campos: serviço, valor, descrição. |
| `/inventory` | POST | Operações gin/gou; campos: item, quantidade, direção (`in` ou `out`). |
| `/family` | POST | Agenda evento familiar; campos: data, hora início/fim, descrição. |
| `/galpao/upload` | POST | Associa foto a cliente; campos: cliente, descrição (arquivo via multipart). |

---

## 3 · Códigos de Erro Específicos

| Código | Descrição |
|--------|-----------|
| `1001` | Ação do `/classify` não reconhecida. |
| `2001` | Plano insuficiente para acessar recurso. |
| `3001` | Limite de uso trial excedido. |
| `4001` | Serviço de geração de PDF indisponível. |
| `5001` | Erro na integração de pagamento. |

---

## 4 · Versionamento
Versão inicial: **v1**.  
Mudanças incompatíveis gerarão nova rota `/v2/...` ou novos campos com sufixo `_v2`.

---

## 5 · Contato
Suporte desenvolvedor: dev@zappro.site  
Documento atualizado em 05-Set-2025.