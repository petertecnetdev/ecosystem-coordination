# AUX-03 — 2026-12-06
## Sequência de ativação: cadastro do produtor → primeiro evento

### Objetivo
Reduzir o intervalo entre o cadastro do produtor e a criação/publicação do primeiro evento, com mensagens acionadas apenas enquanto não houver primeiro evento publicado.

### Área
Ativação, onboarding, comunicação e conversão de produtores.

### Oportunidade confirmada
Os PRs de crescimento da Cutinapp descrevem três pontos distintos da jornada:
- #724: landing com CTA “Cadastrar minha produção” e preservação da intenção de criar produção após cadastro/login.
- #725: correção do retorno de usuário já autenticado para /production/create.
- #726: CTA “Criar primeiro evento” acima do checklist de onboarding.
Esses PRs estavam abertos na consulta de 2026-12-06; não tratei a implementação como disponível em produção.

O #726 identifica a etapa produção → primeiro evento como ponto de atrito. A sequência abaixo complementa o CTA do produto; não substitui nem duplica sua implementação.

### Hipótese
Lembretes contextuais e curtos, enviados apenas a produtores que ainda não publicaram o primeiro evento, podem reduzir esquecimento e incerteza. Não há baseline nem evidência de uplift.

### Entregável — sequência operacional
**Gatilho de entrada:** produtor concluiu cadastro e possui uma produção, mas ainda não publicou o primeiro evento.
**Regra de saída imediata:** parar a sequência assim que first_event_published for verdadeiro, houver descadastro/opt-out, ou o produtor pedir para não receber contato.
**Canal:** preferir mensagem dentro da própria Cutinapp. WhatsApp/e-mail somente com base legal, consentimento/permissão aplicável e canal autorizado. Não usar disparo em massa.

#### D0 — logo após a criação da produção
**Assunto/notificação:** Sua produção está criada. Vamos preparar o primeiro evento?
**Mensagem:**
Sua produção já está na Cutinapp. O próximo passo é criar o primeiro evento para apresentar ao público.

Abra sua produção, toque em **Criar primeiro evento** e preencha as informações essenciais: nome, data, horário, local e apresentação.

Você pode revisar os detalhes antes de publicar.
**CTA:** Criar primeiro evento.

#### D1 — se ainda não existir evento
**Assunto/notificação:** Falta pouco para apresentar sua primeira data
**Mensagem:**
Você já iniciou sua produção, mas ainda não encontramos um primeiro evento publicado.

Comece pelo essencial: título, data, horário, local e uma descrição clara. Depois revise as informações e avance conforme as etapas exibidas na Cutinapp.

Se houver uma etapa que esteja impedindo o avanço, responda indicando qual é.
**CTA:** Continuar meu primeiro evento.

#### D3 — se continuar sem evento publicado
**Assunto/notificação:** Podemos ajudar a destravar sua primeira publicação
**Mensagem:**
Sua produção continua sem um primeiro evento publicado.

Se ainda estiver planejando a data, tudo bem: retome quando estiver pronta. Se já tiver as informações, volte à Cutinapp e conclua a revisão do evento.

Se ficou preso em alguma etapa, diga qual tela ou informação está faltando. Assim conseguimos identificar o obstáculo real.
**CTA:** Retomar meu primeiro evento.

### Guardrails
- Não afirmar que evento foi publicado, aprovado, divulgado ou está vendendo sem estado confirmado.
- Não prometer venda, alcance, aprovação instantânea ou ausência de taxas.
- Não pressionar quem ainda não definiu data.
- Não enviar D1/D3 se o evento já foi publicado.
- Não incluir dados pessoais ou informações sensíveis em links/UTMs.
- Não criar automação de envio sem owner, consentimento, templates aprovados e mecanismo de opt-out.
- Se houver pendência de contrato, recebimento ou verificação, orientar apenas conforme o estado real mostrado pelo produto; publicação e recebimento podem ter requisitos distintos.

### Canal e CTA
Canal primário: mensagem contextual no produto.
Canal secundário: WhatsApp/e-mail autorizado.
CTA principal: **Criar primeiro evento**.
CTA de recuperação: **Continuar meu primeiro evento**.

### Métrica principal
**Taxa de primeiro evento publicado em até 7 dias após a criação da produção**:
produtores únicos que publicaram o primeiro evento em até 7 dias ÷ produtores únicos que criaram uma produção e entraram na sequência.

Métricas auxiliares:
- clique no CTA por mensagem entregue;
- conclusão do formulário de evento por clique;
- publicação em 7 e 30 dias;
- opt-out/reclamações por canal.

Baseline: N/D. Atribuição e origem devem reutilizar a issue #637, sem criar tracking paralelo.

### Evidências
- PR #724: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724
- PR #725: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/725
- PR #726: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/726
- Issue #637: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/637

### Próxima ação
Conta principal/W00 designa owner de CRM/mensageria e confirma quais canais consentidos e eventos de produto existem. Owner de produto verifica se os eventos de estado necessários já estão disponíveis. Implementar somente após aprovação do fluxo e medição.

### Precisa da conta principal
SIM — aprovar canal, política de contato, owner operacional e eventual automação.

### Estado
ACTIVATION_SEQUENCE_READY — NO_MESSAGES_SENT — NO_AUTOMATION_CREATED — NOT_IMPLEMENTED — NOT_DEPLOYED.
