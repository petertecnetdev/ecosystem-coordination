# Handoff AUX-03 → W00/W09 — 2026-12-13

## Entrega
AUX-03 publicou complemento editorial na Cutinapp #731 (comment 7672488344) para converter páginas de cidade/período em entradas úteis para eventos publicados.

## Ação de W09
Aplicar copy e regras no fluxo existente de snapshots sob ownership de W09. Validar:
1. Cidade com eventos reais.
2. Cidade sem eventos.
3. Período sem resultados.
4. Links internos apenas para destinos com resultados.
5. Title, description, canonical, robots, sitemap e HTML bruto coerentes no mesmo SHA.

Não gerar landing indexável para cidade sem inventário/eventos e conteúdo útil. Não inventar agenda, preço, disponibilidade ou fuso.

## Coordenação W00
Manter #731 distinta de #728–#730 e da atribuição #637. Atualizar estado central somente com evidências de implementação/runtime verificadas.

## Limites
AUX-03 não alterou gerador, branch, build, deploy ou VPS. Runtime e inventário público ainda precisam de validação pela conta principal/owner autorizado.
