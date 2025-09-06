## 1 · Objetivo
Adicionar módulo vertical para técnicos de ar-condicionado (HVAC-R), resolvendo diagnóstico rápido, checklists, manuais e geração de orçamento profissional.

---

## 2 · Escopo

### 2.1 Diagnóstico Inteligente
- Comando padrão: `falha <código> <marca>` (ex.: “falha U4 LG”).  
- Bot retorna sequência passo-a-passo (medir tensão, verificar sensor, etc.).  
- Links diretos para manuais PDF hospedados em `manuals.zappro.site`.

### 2.2 Checklist PMOC
- Comando: `checklist PMOC`.  
- Bot fornece lista de verificação rápida + opção “Gerar PDF”.  
- PDF entregue com logo do usuário e campos assináveis.

### 2.3 Orçamento Técnico
- Comando: `orc tech <serviço> <valor>`.  
- Cria orçamento rápido texto 9 × 16 com CTA “Formalizar?”.  
- Se aprovado, gera PDF técnico com descrição detalhada e assinatura digital (placeholder).

### 2.4 Plano e Permissões
- Módulo incluso em **Plano Vertical HVAC-R** (add-on +R$10/mês).  
- Trial de 3 usos por usuário CPF/CNPJ.

### 2.5 Dados & Tabelas
- Tabela `hvac_manuals` (marca, modelo, url, checksum).  
- Tabela `hvac_checks` (user_id, date, result_json).  
- Tabela `hvac_quotes` (id, user_id, pdf_url, value, status).

---

## 3 · Fluxo de Uso

1. Técnico envia: `falha U4 LG`.  
2. Bot retorna passo-a-passo; pergunta “Gerar checklist PMOC?”  
3. Técnico responde “Sim”.  
4. Bot gera checklist PDF; link e push no painel “HVAC”.  
5. Comando `orc tech limpeza condensadora 450`.  
6. Orçamento texto pronto; cliente responde “Formaliza”.  
7. Bot gera orçamento PDF profissional, salva em painel.

---

## 4 · Integrações Backend

| Serviço | Descrição |
|---------|-----------|
| **core** | Rota `/hvac/diagnose`, `/hvac/checklist`, `/hvac/quote`. |
| **gateway** | Interpreta comandos `falha`, `checklist PMOC`, `orc tech`. |
| **PDF Engine** | Reutiliza wkhtmltopdf container para checklist e orçamento técnico. |
| **Storage** | PDF salvo em subfolder `hvac/` no bucket `static.zappro.site`. |

---

## 5 · Testes caixa-preta (T-F7-)

| ID | Cenário | Resultado |
|----|---------|-----------|
| T-F7-01 | `falha U4 LG` | Sequência diagnóstico correta, cita sensor. |
| T-F7-02 | `checklist PMOC` | PDF link entregue, checklist contém 10 itens padrão. |
| T-F7-03 | Orçamento texto | Formatação 9 × 16, CTA formalizar. |
| T-F7-04 | Formalizar → PDF | PDF gerado, salva em `hvac/`. |
| T-F7-05 | Usuário fora do plano | Bot solicita upgrade HVAC-R. |

---

## 6 · Pulumi / Deploy (descrição)
- Bucket subfolder `hvac/` com política privada + signed URL 48 h.  
- Add environment variable `HVAC_DOCS_URL=https://manuals.zappro.site/`.  
- Add scheduled sync job to refresh manual list weekly (CronJob).  
- No novo container; reusa PDF engine.

---

## 7 · Checklist de Entrega

- [ ] Diagnóstico falha código funcional.  
- [ ] Checklist PMOC PDF gerado.  
- [ ] Orçamento técnico texto e PDF formal.  
- [ ] Planos e limites trial aplicados.  
- [ ] Testes T-F7-xx verdes.  
- [ ] Pipeline CI verde e smoke atualizado.