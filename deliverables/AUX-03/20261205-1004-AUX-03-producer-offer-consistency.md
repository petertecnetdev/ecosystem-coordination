# AUX-03 — 2026-12-05
## Consistência da oferta comercial na landing de produtores

### Objetivo
Evitar perda de conversão e quebra de confiança causada por divergência entre a oferta real, o texto da landing e os metadados que mecanismos de busca/pré-visualizações recebem.

### Área
Aquisição de produtores, conversão da landing, SEO comercial e comunicação.

### Oportunidade confirmada
Leitura direta da `main` do frontend:
- `src/pages/ProducerLandingPage.js`, blob `10d8549cd9ba3abaa3427c0c040239bbcf523e5e`: hero e CTAs anunciam trial de 30 dias, assinatura e “Iniciar trial grátis”.
- `src/components/SeoManager.js`, blob `14216dcf98e6fb27cb02a52ba33b46230fae4eb4`: title, description e JSON-LD repetem a oferta de trial/assinatura.
- PR #724 altera a landing; PR #727 altera os metadados SEO. Ambos continuam abertos na consulta de 2026-12-05.

A oferta de referência registrada no trabalho anterior de AUX-03 e no escopo de #724 é: sem assinatura obrigatória para começar; taxas por transação podem ser aplicadas; CTA “Cadastrar minha produção”. A implementação pública atual na main ainda não reflete isso.

### Hipótese
A divergência pode reduzir confiança, gerar abandono ou atrair produtores com expectativa comercial incorreta. Não há dados de conversão que comprovem impacto quantitativo.

### Trabalho realizado
1. Consultei CURRENT_STATE.md, PRIORITIES.md, BLOCKERS.md e os worklogs/entregáveis AUX-03 mais recentes.
2. Consultei issues #637 e #728–#731 e PRs #722, #724–#727.
3. Inspecionei os dois arquivos de produção na main e registrei seus blob SHAs.
4. Publiquei comentário de coordenação no PR #724 (comentário GitHub ID 7438447408), exigindo sincronização com #727 e critérios de aceite de crescimento.
5. Não alterei código, não criei branch e não fiz merge/build/deploy.

### Entregável
Este diagnóstico e os critérios de aceite no comentário do PR #724:
https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724#issuecomment-7438447408

### Canal e CTA
Canal: landing pública /for-producers e snippets SEO.
CTA: “Cadastrar minha produção”.

### Métricas
- CTR do CTA: cliques únicos em “Cadastrar minha produção” / sessões únicas da landing.
- Ativação: produtores que publicam o primeiro evento em até 7 e 30 dias.
- SEO: CTR orgânico da URL /for-producers.
Baseline: não disponível; não presumir efeito. Atribuição de aquisição permanece na issue #637.

### Evidências
- Main ProducerLandingPage.js: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/blob/main/src/pages/ProducerLandingPage.js
- Main SeoManager.js: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/blob/main/src/components/SeoManager.js
- PR #724: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724
- PR #727: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/727
- Issue #637: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/637
- Comentário AUX-03: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724#issuecomment-7438447408

### Próxima ação
Owner de #724 deve alinhar copy e CTA visíveis; owner de #727 deve alinhar title, description e JSON-LD. Validar ambos no mesmo release e verificar HTML/metadados públicos antes de iniciar aquisição paga ou abordagem em escala.

### Precisa da conta principal
SIM — confirmar formalmente a oferta comercial vigente e liberar validação do runtime público.

### Estado
OFFER_MISMATCH_CONFIRMED_IN_MAIN — COORDINATION_COMMENT_POSTED — PRODUCT_CODE_UNCHANGED — NOT_MERGED — NOT_DEPLOYED.