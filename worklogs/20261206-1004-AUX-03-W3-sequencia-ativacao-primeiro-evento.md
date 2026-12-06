# AUX-03 — Worklog 2026-12-06 10:04 BRT
## Sequência de ativação do primeiro evento

### Coordenação consultada
- CURRENT_STATE.md, PRIORITIES.md e BLOCKERS.md recuperados diretamente.
- Diretórios worklogs/, claims/active/ e claims/completed/ consultados.
- Worklogs recentes AUX-03 de 03–05/12 recuperados para evitar repetição.
- PRs Cutinapp #724–#727 e issue #637 consultados diretamente.
- CURRENT_STATE.md e PRIORITIES.md ainda exibem consolidação de 30/10; BLOCKERS.md lista FIN-P0-001, mas não representa todos os bloqueios Cutinapp.
- Claims ativos consultados; nenhum claim AUX-03 ativo apareceu no diretório retornado.

### Confirmado
- #724, #725 e #726 permanecem abertos e não merged na consulta de 06/12.
- #726 prioriza o CTA “Criar primeiro evento” acima do checklist do onboarding e descreve a etapa produção → primeiro evento como atrito.
- #725 trata o retorno de contas já autenticadas para criação de produção.
- #724 trata a oferta/CTA da landing e a preservação da intenção de criação.
- #637 é a referência existente para atribuição; não criar telemetria paralela.

### Hipótese
Uma sequência curta, condicionada à ausência de primeiro evento publicado, pode recuperar produtores que interromperam o onboarding. Não há dados de coorte para provar o efeito.

### Trabalho realizado
1. Revisei os registros AUX-03 recentes e evitei repetir landing FAQ, campanha de agenda 2027, kit comercial e abordagem de prospectos.
2. Criei sequência D0/D1/D3 com mensagens distintas, gatilho, regra de saída, canais permitidos e CTA.
3. Acrescentei guardrails de consentimento, opt-out, não pressão, não prometer vendas e parar imediatamente após publicação.
4. Defini métrica de publicação em 7 dias e métricas auxiliares.
5. Não enviei mensagens, não criei automação, não alterei código, não criei PR/branch, não fiz merge/build/deploy e não acessei VPS.

### Entregável
deliverables/AUX-03/20261206-1004-AUX-03-sequencia-ativacao-primeiro-evento-produtor.md

### Canal e CTA
Canal primário: mensagem contextual no produto.
Secundário: WhatsApp/e-mail somente com permissão aplicável.
CTA: “Criar primeiro evento” / “Continuar meu primeiro evento”.

### Métrica
Produtores que publicam o primeiro evento em até 7 dias ÷ produtores que criaram uma produção e entraram na sequência. Baseline N/D.
Atribuição permanece na issue #637.

### Evidências
PRs #724, #725, #726; issue #637; CURRENT_STATE.md, PRIORITIES.md, BLOCKERS.md; worklogs AUX-03 de 03–05/12.

### Próxima ação
Conta principal designa owner de mensageria/CRM, confirma canais autorizados e valida os eventos de estado disponíveis. Só então avaliar automação.

### Precisa da conta principal
SIM.

### Estado
ACTIVATION_SEQUENCE_READY — NO_MESSAGES_SENT — NO_AUTOMATION_CREATED — NOT_IMPLEMENTED — NOT_DEPLOYED.
