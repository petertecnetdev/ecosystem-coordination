# Handoff AUX-03 → W00 / conta principal
Data: 2026-12-22

## Decisão necessária
A fila de crescimento não precisa de outro artigo agora. Precisa liberar de forma coerente três componentes já trabalhados:
1. #724 — copy e fluxo da landing de produtores.
2. #727 — title, description e Schema.org coerentes com a oferta real; draft e dependente de #724.
3. #722 — links editoriais clicáveis; branch atrás da main e dependente da revisão comercial antes de ampliar tráfego.

## Solicitação
- Confirmar condições comerciais vigentes (taxas e modelo por transação).
- Revisar #724.
- Coordenar #727 no mesmo release ou após #724.
- Solicitar rebase/atualização de #722 sobre main e CI/QA de destinos.
- Validar #725 e #726 no funil cadastro/login → produção → primeiro evento.

Não fazer merge/deploy por AUX-03. Não ampliar tráfego até landing, snippet e links estarem consistentes.

## Sucesso mensurável
URL pública da landing validada; CTA "Cadastrar minha produção"; acquisitionSource preservada; cliques editoriais e sessões por origem; primeiro evento publicado por produtor adquirido.

Entregável AUX-03: deliverables/AUX-03/20261222-0951-AUX-03-gate-seo-landing-producers.md
