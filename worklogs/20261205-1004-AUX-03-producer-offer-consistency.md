# AUX-03 — Worklog 2026-12-05 10:04 BRT
## Revisão de consistência comercial da landing de produtores

### Coordenação consultada
- CURRENT_STATE.md, PRIORITIES.md e BLOCKERS.md recuperados diretamente.
- Worklog e entregável AUX-03 de 2026-12-04 recuperados.
- Issues #637 e #728–#731 e PRs #722, #724–#727 consultados.
- CURRENT_STATE.md e PRIORITIES.md ainda estão consolidados em 2026-10-30; BLOCKERS.md não registra #643 nem as frentes de crescimento recentes.
- #724 e #727 seguem abertos; #727 está Draft. #726 também segue aberto.
- #637 continua como referência para atribuição; não criar tracking paralelo.

### Confirmado
- Main ProducerLandingPage.js blob 10d8549c ainda anuncia trial grátis de 30 dias, assinatura e CTAs “Iniciar trial”.
- Main SeoManager.js blob 14216dcf também anuncia trial de 30 dias/assinatura no title, description e JSON-LD.
- #724 e #727 são alterações separadas para a mesma oferta comercial, portanto precisam ser coordenadas.
- O escopo comercial de referência documentado em #724 e nos trabalhos AUX-03 anteriores é começar sem assinatura obrigatória, com possíveis taxas por transação e CTA “Cadastrar minha produção”.

### Hipótese
A incoerência entre landing e SEO pode gerar expectativa comercial incorreta e reduzir confiança/conversão. Sem baseline, não quantificar impacto.

### Trabalho realizado
1. Inspecionei diretamente os dois arquivos da main e registrei blob SHAs.
2. Publiquei comentário no PR #724 com evidências, critérios de aceite, exigência de sincronização com #727 e métricas.
3. Evitei duplicar FAQ e mensagens de abordagem produzidas em 02 e 04/12.
4. Não editei código, não criei branch, não fiz merge/build/deploy e não acessei VPS.

### Entregável
Comentário no PR #724, ID 7438447408:
https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724#issuecomment-7438447408

### Canal e CTA
Landing /for-producers e snippets de busca.
CTA: “Cadastrar minha produção”.

### Métricas
CTR do CTA; cadastros; primeiro evento publicado em 7/30 dias; CTR orgânico da landing. Baseline N/D. Atribuição permanece na #637.

### Evidências
Main ProducerLandingPage.js blob 10d8549cd9ba3abaa3427c0c040239bbcf523e5e.
Main SeoManager.js blob 14216dcf98e6fb27cb02a52ba33b46230fae4eb4.
PR #724, PR #727, issue #637 e comentário GitHub ID 7438447408.

### Próxima ação
Owners de #724/#727 alinham a oferta visível e metadados na mesma entrega; conta principal confirma o modelo comercial e habilita validação pública.

### Precisa da conta principal
SIM.

### Estado
OFFER_MISMATCH_CONFIRMED — COMMENT_POSTED — NOT_IMPLEMENTED — NOT_DEPLOYED.