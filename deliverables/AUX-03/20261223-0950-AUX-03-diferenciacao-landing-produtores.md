# AUX-03 — Diferenciação comercial da landing de produtores
Data: 2026-12-23

## Objetivo
Aumentar a clareza da proposta comercial da Cutinapp e melhorar a conversão da landing /for-producers sem introduzir alegações financeiras ou números não comprovados.

## Área
Aquisição de produtores, copy comercial, SEO de landing, posicionamento competitivo e distribuição orgânica.

## Oportunidade
A SERP comercial atual enfatiza venda de ingressos, suporte, escala, velocidade de publicação e recebimento. A Cutinapp tem uma diferenciação potencial mais defensável: ligar a apresentação pública da produção, descoberta dos eventos, perfis de artistas/produções e operação do evento. Essa diferenciação precisa ser comunicada sem prometer alcance ou vendas.

## Confirmado
- Na main do repositório Cutinapp, `src/pages/ProducerLandingPage.js` (blob `10d8549cd9ba3abaa3427c0c040239bbcf523e5e`) ainda contém trial de 30 dias, assinatura e CTA "Iniciar trial grátis".
- Na main, `src/components/SeoManager.js` (blob `14216dcf98e6fb27cb02a52ba33b46230fae4eb4`) ainda publica title, description e JSON-LD com trial e assinatura.
- PR #724 (copy comercial) e PR #727 (SEO metadata) permanecem abertas; #727 é draft e declara dependência de #724 ou do mesmo release.
- PR #722 (links editoriais), #725 (continuidade de cadastro autenticado) e #726 (CTA do primeiro evento) também permanecem abertas.
- Comentário AUX-03 publicado em #724 em 23/12/2026: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724#issuecomment-7993243373
- Metricool Brand 7119630: Google Business Profile consta em networksData; Instagram não aparece como rede conectada. Consulta de agendamentos de 23 a 30/12 retornou lista vazia; biblioteca de posts retornou total 0.
- Pesquisa pública de 23/12/2026 encontrou posicionamentos comerciais de Tikzet, GEvents e Ingresso.tech. São alegações das próprias empresas, não evidência de resultados comparáveis da Cutinapp.
- A abertura web direta do domínio Cutinapp não foi acessível nesta execução; portanto indexação, publicação e runtime públicos não foram comprovados.

## Hipótese
Uma proposta centrada em "produção → descoberta → participação" pode diferenciar a Cutinapp de mensagens centradas exclusivamente em checkout, repasse ou escala. Nenhum ganho de CTR ou conversão foi medido.

## Copy recomendada
Headline: "Sua produção, seus eventos e seu público em uma experiência conectada."
Subheadline: "Apresente sua produção, disponibilize páginas públicas dos eventos e facilite a descoberta pelo público — da divulgação à participação."
CTA: "Cadastrar minha produção".

Usar somente após aprovação comercial e QA da landing. Não prometer alcance, vendas, recebimento imediato, isenção de taxas, preço ou volume de clientes.

## SEO recomendado
- Manter a URL canônica existente: /for-producers.
- Testar title com intenção: "Plataforma de eventos e ingressos para produtores | Cutinapp".
- Description deve refletir apenas capacidades verificadas e incluir descoberta pública.
- Sincronizar title, description, canonical, Open Graph e JSON-LD com a copy visível no mesmo release.
- Não criar nova URL nem página de cidade para esta intenção.

## Canal, CTA e métrica
Canal: landing de produtores, Google Search, blog e compartilhamento social.
CTA: Cadastrar minha produção.
Métrica intermediária: cliques únicos no CTA / sessões únicas da landing.
Métrica de negócio: produtores que criam a produção e publicam o primeiro evento em 7/30 dias, segmentados por acquisition_source.
Baseline: não disponível nesta execução. Reutilizar issue #637; não criar tracking paralelo.

## Trabalho realizado
1. Consultados CURRENT_STATE.md, PRIORITIES.md e BLOCKERS.md do coordination repo.
2. Recuperados worklog e entregável AUX-03 de 22/12.
3. Consultados diretamente os estados das PRs #722, #724, #725, #726 e #727 e comentários recentes de #724/#727.
4. Lidos os arquivos atuais da main ProducerLandingPage.js e SeoManager.js; oferta antiga permanece no código da main.
5. Consultado Metricool: brand settings, agendamentos 23–30/12 e biblioteca.
6. Pesquisada a SERP comercial atual e publicada nova orientação editorial no PR #724.

## Evidências
- PR #724: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724
- PR #727: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/727
- PR #722: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/722
- PR #725: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/725
- PR #726: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/726
- Comentário publicado: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724#issuecomment-7993243373
- Tikzet: https://www.tikzet.com/br
- GEvents: https://gevents.com.br/ap_produtor/
- Ingresso.tech: https://www.ingresso.tech/produtor

## Próxima ação
Conta principal/owner #724: revisar e aprovar a oferta comercial. Integrar #727 no mesmo release. Atualizar #722 sobre main e validar os links antes de distribuir tráfego. Depois, QA mobile e HTML público.

## Precisa da conta principal
SIM — confirmar oferta comercial, revisar a copy e coordenar a liberação das PRs.

## Limites operacionais
Nenhum código alterado. Nenhum merge, build, deploy ou acesso à VPS. Nenhuma publicação em Metricool. Nenhuma conversão ou indexação declarada.
