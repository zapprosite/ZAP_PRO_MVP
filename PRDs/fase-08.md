## 1 · Objetivo  
Entregar quatro utilidades que completam a gestão pessoal do brasileiro dentro do ZapPro:

1. **Despensa Zap** – controle simples de estoque doméstico.  
2. **Agenda Família** – bloqueio de horários familiares.  
3. **Check-up Relâmpago** – revisão semanal guiada.  
4. **Galpão Virtual** – galeria de fotos vinculadas a clientes / tarefas.

---

## 2 · Escopo

### 2.1 Despensa Zap
- Atalhos:  
  - `gin <item> <+qty>` para entrada.  
  - `gou <item> <-qty>` para saída.  
- Aviso automático quando item < limite definido.  
- Widget “Estoque Baixo” no painel.

### 2.2 Agenda Família
- Comando: `fam <data> <hora_inic-hora_fim> <desc>`  
- Cria bloqueio de agenda; sincroniza com Google Calendar opcional.  
- Lembrete push 1 h antes.

### 2.3 Check-up Relâmpago
- Comando `C` ou “check-up”.  
- Bot lista pendências da semana agrupadas: Casa, Filhos, Contas, Empresa.  
- Usuário confirma concluído; itens não concluídos viram lembrete automático.

### 2.4 Galpão Virtual
- Usuário envia foto + “galp <cliente> <desc>”.  
- Bot armazena em bucket privado `galpao/`, vincula cliente.  
- Comando `galp list <cliente>` retorna galeria link no painel.

### 2.5 Planos
- Despensa Zap e Agenda Família incluídos no **Plano CPF Básico**.  
- Check-up Relâmpago e Galpão Virtual disponíveis no **Combo** ou superior.

---

## 3 · Fluxo de Uso

1. Usuário digita `gou feijão -1`. Bot responde “Feijão agora: 1 pacote; alerta quando zerar?”.  
2. Comando `fam 12/10 19-21 jantar sogra`. Bot bloqueia agenda e envia link de calendário.  
3. Sexta 18h usuário digita `C`. Bot lista pendências, cria lembretes dos não concluídos.  
4. Técnico envia foto compressor + `galp clienteA desc fuga gás`. Bot confirma upload, mostra link.

---

## 4 · Integrações Backend

| Serviço | Descrição |
|---------|-----------|
| **core** | Rotas `/inventory`, `/family`, `/checkup`, `/galpao`. |
| **Postgres** | Tabelas: `inventory_items`, `family_events`, `galpao_files`. |
| **Storage** | Bucket `static.zappro.site/galpao/` privado com URLs assinadas. |
| **Redis** | Limite estoque e lembretes temporários. |
| **Scheduler** | Job semanal para sugerir Check-up na sexta às 18h.

---

## 5 · Testes caixa-preta (T-F8-)

| ID | Cenário | Resultado |
|----|---------|-----------|
| T-F8-01 | `gin arroz +5` | Estoque arroz +5, bot confirma |
| T-F8-02 | `gou arroz -6` | Alerta estoque abaixo limite |
| T-F8-03 | Criar evento família | Bloqueio aparece no painel |
| T-F8-04 | Executar `C` | Pendências listadas, lembretes criados |
| T-F8-05 | Upload foto galpão | Link privado válido 24 h |

---

## 6 · Pulumi / Deploy (descrição)
- Bucket subfolder `galpao/` com política privada + signed URL 24 h.  
- ENV `INVENTORY_LOW_THRESHOLD=2`.  
- CronJob Friday 18:00 America/Sao_Paulo triggers `/core/checkup/weekly`.

---

## 7 · Checklist de Entrega

- [ ] Despensa atalho gin/gou, alertas estoque baixo.  
- [ ] Agenda Família integração painel + opcional Google Calendar.  
- [ ] Check-up Relâmpago ativo sexta 18h.  
- [ ] Galpão uploads armazenados e listáveis.  
- [ ] Testes T-F8-xx verdes.  
- [ ] CI pipeline verde.