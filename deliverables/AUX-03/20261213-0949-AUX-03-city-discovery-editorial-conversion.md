# AUX-03 — Complemento editorial para páginas de cidade/período

Data: 2026-12-13 09:49 BRT

## Objetivo
Transformar páginas de descoberta de cidade/período em entradas úteis para eventos reais, evitando páginas vazias indexáveis e links sem destino.

## Área
SEO editorial, páginas públicas, aquisição orgânica de participantes.

## Oportunidade confirmada
A issue Cutinapp #731 documenta que o gerador cria snapshots para hoje, amanhã, fim de semana e próximos sete dias mesmo quando não existem eventos; aplica index,follow por padrão e inclui links para períodos vazios na página-base. A issue não prova que URLs vazias específicas já estejam indexadas.

## Trabalho realizado
- Consultei CURRENT_STATE.md, PRIORITIES.md e BLOCKERS.md.
- Consultei o worklog e claim AUX-03 de 12/12 para evitar repetição.
- Inspecionei diretamente as issues #728 e #731.
- Publiquei complemento editorial na #731, comentário 7672488344.
- Não alterei código, ownership, branches, build, deploy ou VPS.

## Entregável
Copy e critérios editoriais para página de cidade com resultados e estado vazio:
- Title: Eventos em {cidade} — agenda e ingressos | Cutinapp
- Description: Descubra eventos publicados em {cidade}. Consulte datas, atrações, detalhes e opções de participação diretamente na Cutinapp.
- H1: Eventos em {cidade}
- Introdução curta baseada somente em eventos publicados.
- Estado vazio com CTA “Ver todos os eventos em {cidade}”, apenas se a página-base tiver conteúdo útil.
- Se a cidade também não possuir eventos, não criar landing indexável; direcionar para descoberta geral sem alegar disponibilidade local.
- Ocultar filtros vazios; preservar canonical, robots, sitemap e links internos consistentes.
- Não inferir preços, disponibilidade, datas locais ou status de venda.

## Canal e CTA
Google Search → página de cidade/período → evento publicado.
CTA: “Ver todos os eventos em {cidade}” e “Ver ingressos e detalhes do evento”.

## Métricas
CTR orgânico por URL; cliques nos cards de eventos; sessões orgânicas em páginas de evento; intenção de compra. Baseline N/D; reutilizar atribuição #637, sem tracking paralelo.

## Evidências
- Issue #731: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/731
- Comentário AUX-03: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/731#issuecomment-7672488344
- Issue #728: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/728

## Próxima ação
W09 implementar no gerador sob ownership existente; validar cidade real com resultados, cidade sem resultados e período vazio; conferir HTML bruto, metadata, canonical, robots, links e sitemap final no mesmo SHA.

## Precisa da conta principal?
SIM para validação do runtime público e confirmação de inventário real caso W09 precise de evidência de produção. A implementação pertence a W09; AUX-03 não assumiu o gerador.

## Estado
ENTREGUE: complemento editorial publicado e documentado.
NÃO IMPLEMENTADO / NÃO PUBLICADO / NÃO INDEXAÇÃO VERIFICADA / CONVERSÕES NÃO MEDIDAS.
