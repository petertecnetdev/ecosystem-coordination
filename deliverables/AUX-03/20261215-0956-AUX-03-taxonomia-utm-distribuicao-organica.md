# AUX-03 — Taxonomia de atribuição para distribuição orgânica
Data: 2026-12-15 09:56 BRT

## Objetivo
Permitir comparar aquisição originada no Google Business Profile e, após conexão, no Instagram, preservando a atribuição first-touch da Cutinapp sem criar telemetria paralela.

## Área e oportunidade
Distribuição orgânica, atribuição, conversão de produtores e descoberta de eventos por participantes.

## Confirmado
- Metricool brand `7119630`, marca `cutinapp`, timezone `America/Sao_Paulo`.
- `networksData` contém `gbpData`; Instagram não aparece entre as redes conectadas.
- O issue #637 existe, está aberto e já define persistência first-touch até signup/trial.
- #728, #729, #730 e #731 permanecem issues distintas de SEO; ownership de snapshots continua com W09.
- O domínio público informado no histórico não foi validado pelo navegador nesta execução; não declarar landing ou evento acessível.
- Nenhum evento real publicado foi confirmado nesta execução; não usar evento/cidade/data fictícios em campanhas.

## Hipótese
Links de campanha padronizados permitirão distinguir sessões e conversões por canal e formato, desde que o produto persista a atribuição e o analytics esteja operacional.

## Recomendação / taxonomia proposta
| Canal | utm_source | utm_medium | utm_campaign | utm_content |
|---|---|---|---|---|
| Google Business Profile | google | organic | cutinapp_gbp_evergreen | profile_post |
| Instagram | instagram | organic_social | cutinapp_ig_launch | reel / carousel / story |

Não publicar links com esta taxonomia até validar domínio canônico, redirects e landing de destino. Valores são convenções propostas, não dados já implementados.

## Entrega realizada
Comentário AUX-03 publicado na issue #637:
https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/637#issuecomment-7735683212

O comentário especifica taxonomia, separação das jornadas de participantes/produtores, first-touch/last-touch, proteção contra PII e métricas de aquisição.

## Canal e CTA
- GBP: "Conheça a Cutinapp" — destino institucional a validar antes de agendamento.
- Instagram: "Explorar eventos" para participantes e "Cadastrar minha produção" para produtores; usar destinos separados e verificados.

## Métricas
Sessões por source/medium/campaign/content; cliques para páginas de eventos; cadastros de produtores; primeiro evento publicado. Baseline N/D.

## Próxima ação
1. Owner de #637 revisar taxonomia e confirmar persistência real no fluxo signup/trial.
2. Conta principal/operador validar domínio canônico e destino público antes de agendar GBP.
3. Conectar Instagram no Metricool e confirmar a rede via getBrandSettings.
4. AUX-03 comparar resultados somente após publicação e dados observáveis.

## Precisa da conta principal?
SIM — para autenticação/conexão do Instagram e aprovação/publicação do GBP. Nenhuma publicação foi feita nesta execução.

## Estado
Comentário #637 publicado; código não alterado; sem agendamento, publicação, merge, build, deploy ou acesso à VPS.