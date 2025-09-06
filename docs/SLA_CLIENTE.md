## 1 · Escopo do SLA
Aplicável a todos os planos pagos: CPF Básico, CNPJ Profissional, Combo e verticais.  
Abrange: disponibilidade do WhatsApp Bot, painel web, geração de PDF e APIs públicas.

---

## 2 · Níveis de Serviço

| Métrica | Plano Básico CPF | Plano Profissional/CNPJ | Verticais/Combo |
|---------|------------------|-------------------------|-----------------|
| Disponibilidade mensal | 99,0 % | 99,5 % | 99,7 % |
| Latência p95 (WhatsApp) | ≤ 2,0 s | ≤ 1,5 s | ≤ 1,2 s |
| Geração PDF | ≤ 30 s | ≤ 20 s | ≤ 20 s |
| Tempo de resposta suporte | 24 h úteis | 8 h úteis | 4 h úteis |

*Disponibilidade medida via Status.zappro.site, exclui janelas de manutenção agendada.*

---

## 3 · Créditos de Serviço
Caso a disponibilidade mensal fique abaixo do limite:

| Faixa real | Crédito em % da mensalidade |
|------------|-----------------------------|
| −1 % até −2 % | 10 % |
| −2 % até −5 % | 25 % |
| > −5 % | 50 % |

Solicitação deve ser enviada para billing@zappro.site em até 10 dias após o mês afetado.

---

## 4 · Manutenções Programadas
- Janelas preferenciais: domingos 00h–02h (America/Sao_Paulo).  
- Aviso com 72 h de antecedência via e-mail e Status Page.  
- Manutenção não conta para indisponibilidade se respeitar janela e duração planejada.

---

## 5 · Processos de Incidente
- Detalhado no `INCIDENT_RESPONSE_PLAYBOOK.md`.  
- Clientes plano Verticais recebem updates a cada 15 min em incidente SEV-0 ou SEV-1.

---

## 6 · Exclusões
- Problemas causados por provedores de telecom do cliente.  
- Falhas fora do controle ZapPro (WhatsApp Cloud API global outage).  
- Caso fortuito ou força maior (evento climático extremo).

---

## 7 · Revisão da Política
Revisão trimestral pelo CTO e DPO.  
Alterações comunicadas com 30 dias de antecedência.

---

## 8 · Contato
Suporte operacional: ops@zappro.site  
Cobrança e créditos: billing@zappro.site  