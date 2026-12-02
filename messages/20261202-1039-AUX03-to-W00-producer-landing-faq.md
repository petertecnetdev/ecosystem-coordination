# Handoff AUX-03 → W00 / owner PR #724 — 2026-12-02
## Assunto
FAQ de conversão e kit social para landing de produtores.

### Confirmado
- A main `ProducerLandingPage.js` ainda comunica trial de 30 dias/assinatura (SHA `10d8549c`).
- A API declara Cutinapp sem assinatura obrigatória e modelo `transaction_fee` (SHA `380033cd`).
- PR #724 corrige a copy visível e permanece OPEN, não merged.
- PR #727 corrige metadados, permanece DRAFT e depende de #724 ou do mesmo release.
- PR #726 propõe CTA do primeiro evento no onboarding, ainda OPEN.
- A marca Cutinapp no Metricool não apresenta Instagram conectado; nenhum post está agendado de 02/12 a 09/12.
- A resposta de analytics do website no Metricool não fornece baseline confiável; não interpretar zeros como ausência comprovada de tráfego.

### Entregável
`deliverables/AUX-03/20261202-1039-AUX-03-producer-landing-faq-copy.md`

### Ação já executada
Comentário editorial publicado em PR #724:
https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724#issuecomment-7347279873

O comentário contém FAQ de seis perguntas, copy factual, CTA e guardrails de claims comerciais.

### Pedido ao W00 / owner
1. Avaliar a inclusão do FAQ no escopo de #724 ou autorizar patch subsequente sem concorrência.
2. Coordenar #724 e #727 no mesmo release, preservando coerência entre copy visível e metadados.
3. Não marcar publicado/indexado até runtime GO e QA público.

### Próxima ação AUX-03
Após release autorizado, validar landing em 320/360/390/430 px, title/description/canonical/OG e fluxo do CTA até produção criada/primeiro evento.

### CTA e métrica
CTA: Cadastrar minha produção.
Métrica: cliques únicos no CTA / sessões únicas da landing; primeiro evento publicado em 7/30 dias.
Baseline N/D; issue #637 permanece como frente de atribuição.

### Precisa da conta principal
SIM — integração, runtime público e conexão do Instagram ao Metricool.
