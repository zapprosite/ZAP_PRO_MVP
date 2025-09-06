## 1 · Objetivo
Adicionar as primeiras funcionalidades SaaS de valor financeiro imediato para o público MEI/ME:

1. Emissão de **Recibo formal (PDF com logo)**.  
2. **Orçamento rápido** em texto pronto para WhatsApp.  
3. **Caixa completo** com CRUD de entradas/saídas e exportação CSV mensal.

---

## 2 · Escopo

### 2.1 Recibo PDF
- Comando no WhatsApp: `recibo R$<valor> <cliente> <descrição>`.  
- Bot devolve: link seguro (`https://app.zappro.site/recibos/<id>.pdf`).  
- PDF formato A4, logo ZapPro, campos cliente, serviço, valor, data.

### 2.2 Orçamento Rápido
- Comando: `orçamento <serviço> <valor> <nota opcional>`.  
- Bot responde texto 9 × 16 com título, valor, observação, CTA: “Se aprovarem, digite OK para formalizar”.

### 2.3 Caixa Completo
- Atalho `X +valor/-valor <descrição>` para lançamentos instantâneos.  
- Widget Caixa no painel agora exibe filtros por período, tabela entradas/saídas.  
- Exportação CSV mensal disponível para download.

### 2.4 Permissões & Planos
- Recursos SaaS Básicos liberados no **Plano Profissional (CNPJ)** e no **Combo**.  
- Usuários trial recebem watermark “versão demonstrativa” no PDF.

---

## 3 · Fluxo de Uso

1. Usuário envia: `orçamento instalação ar-cond 1200 3x sem juros`.  
2. Bot devolve orçamento rápido com formatação legível.  
3. Cliente responde “OK formalizar”.  
4. Bot gera recibo: `recibo cliente João R$1200 instalação ar-cond`.  
5. Link PDF aparece; usuário também recebe push no painel em **“Recibos”**.  
6. Atalho `X +1200 instalação ar-cond` atualiza saldo caixa.

---

## 4 · Integrações Backend

| Serviço | Detalhe |
|---------|---------|
| **core** | Nova rota `/recibo` gera PDF e grava metadados no Postgres (`recibos` table). |
| **gateway** | Valida comando, chama `/core/recibo` ou `/core/quote`. |
| **PDF Engine** | Utiliza wkhtmltopdf container; arquivo armazenado no bucket `static.zappro.site/recibos/`. |
| **Caixa** | Tabela `cashflow` no Postgres: `id`, `user_id`, `amount`, `type`, `desc`, `ts`. Export CSV via `/core/cash/export`. |

---

## 5 · Testes caixa-preta (T-F5-)

| ID | Cenário | Resultado |
|----|---------|-----------|
| T-F5-01 | Comando orçamento → texto 9 × 16 | Texto gerado, CTA presente |
| T-F5-02 | Cliente “OK formalizar” → recibo | Link PDF funcional, watermark se trial |
| T-F5-03 | Atalho `X +500 venda` | Saldo caixa aumenta 500 |
| T-F5-04 | Export CSV mês atual | Arquivo entregue, colunas corretas |
| T-F5-05 | Usuário plano básico tenta PDF | Mensagem “Requer plano profissional” |

---

## 6 · Pulumi / Deploy (descrição)
- Adicionar bucket subfolder `recibos/` com política privada + signed URL 24 h.  
- Update Compose: incluir container `pdf_engine` (wkhtmltopdf).  
- CI: nova etapa `build-pdf-engine`, smoke adicional `curl -I https://static.zappro.site/recibos/test.pdf` (returns 403 expected).

---

## 7 · Checklist de Entrega

- [ ] Comandos orçamento e recibo ativos via WhatsApp.  
- [ ] PDF gerado, salvos em `recibos/`, link assinado.  
- [ ] Caixa CRUD completo no painel, export CSV.  
- [ ] Permissões por plano aplicadas.  
- [ ] Testes T-F5-xx todos verdes.  
- [ ] Pipeline CI verde; smoke inclui PDF engine check.